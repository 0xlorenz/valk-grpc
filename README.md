# valk-grpc

Pure-[Valk](https://valk-lang.dev) gRPC server and client over HTTP/2 (`h2c` cleartext and TLS ALPN `h2`) with full streaming, metadata, trailers, deadlines, `sync.CancelToken` cancellation, `gzip`/`deflate`/`zstd` compression, unary retries, connection pooling, keepalive, health checking, server reflection, gRPC-Web bridge, and `valk-protobuf` integration.

Requires Valk 0.12.0 or newer. See [docs/api.md](docs/api.md) (or [docs/api-full.md](docs/api-full.md)) for the full API reference.

## Install

```
vman install github.com/0xlorenz/valk-grpc
```

## Features

- **Full gRPC over HTTP/2 (`h2c` & TLS `h2`)**:
  - Multiplexed concurrent streams over a single HTTP/2 connection with RFC 9113 framing, backpressured receive flow control (`WINDOW_UPDATE`), `PING`/`PONG` keepalive, `RST_STREAM`, `GOAWAY`, and RFC 7541 HPACK (dynamic table encoding + Huffman decoding).
  - Supports cleartext HTTP/2 (`h2c` prior knowledge) and TLS with HTTP/2 ALPN (`h2`), including mutual TLS (`tls_client_ca`, `client_cert_file`, `client_key_file`).
- **All 4 RPC modes**:
  - Unary, server-streaming, client-streaming, and full-duplex bidirectional streaming on both client and server.
- **Simple & High-Performance Dual APIs**:
  - Ergonomic `String`-based APIs (`unary`, `recv`, `register_unary`, `encode_frame`, `decode_frame`) alongside zero-copy / buffer-reusing APIs (`unary_into`, `recv_into`, `register_unary_into`, `encode_frame_in`, `encode_frame_into`, `decode_frame_view`, `decode_frame_into`, `FrameDecoder.next_into`, `format_timeout_ms_in`, `percent_encode_into`, `percent_decode_into`).
  - Coalesced single-write unary framing on both client and server, pooled frame buffers, O(1) `Deque` HPACK tables/waiter queues, zero-copy HTTP/2 frame parsing, and no idle polling loops.
- **Protocol conformance & safety**:
  - Standard gRPC `StatusCode` (`0`–`16`), HTTP-to-gRPC status mapping, tagged `GrpcError` union (`code`, `message`, binary `details`, `to_string() $auto`), and `google.rpc.Status` rich error details (`RichStatus`, `StatusDetail`, `with_rich_details`, `rich_details`).
  - Length-prefixed message framing with `identity`, `gzip`, `deflate`, and `zstd` compression negotiation (`grpc-encoding` / `grpc-accept-encoding`) and configurable max message size enforcement (`RESOURCE_EXHAUSTED`).
  - Request headers, response headers, response trailers, trailers-only error responses, binary `-bin` base64 metadata, header value control-byte validation, `grpc-message` percent-encoding/decoding, `grpc-timeout` deadline propagation, and cooperative `sync.CancelToken` cancellation (`CallOptions.cancel`, `CallContext.cancel_token`, `CallContext.propagate_options`).
- **Interceptors, Retries, Pooling, Keepalive, Health, Reflection & gRPC-Web**:
  - Composable server and client unary & streaming interceptors (`add_unary_interceptor`, `add_stream_interceptor`).
  - Unary retries with exponential backoff, jitter, deadline awareness, `grpc-previous-rpc-attempts`, and cancellation support (`RetryPolicy`).
  - Multi-connection pooling (`ClientOptions.pool_size`) and multi-target least-loaded failover (`GrpcClient.connect_pool`), HTTP/2 keepalive PINGs (`keepalive_time_ms`, `keepalive_timeout_ms`), explicit `client.ping()`, graceful server & client `shutdown()`, and `auto_reconnect` / `reconnect()`.
  - Built-in `grpc.health.v1.Health` (`Check` + `Watch`) and gRPC Server Reflection (`grpc.reflection.v1` / `v1alpha`: `register_reflection_service`, `list_services`, `file_descriptor_by_symbol`, `file_descriptor_by_filename`) with zero external dependencies, plus unknown-method fallback handler (`set_unknown_stream_handler`) and method introspection (`has_method`, `registered_methods`).
  - gRPC-Web framing & HTTP bridge (`application/grpc-web` binary and `application/grpc-web-text` base64 via `enable_grpc_web`, `handle_grpc_web`, `handle_grpc_web_direct`).
- **Seamless `valk-protobuf` integration**:
  - Generic protobuf helpers (`call_unary[Req, Res]`, `call_unary_response[Req, Res]`, `TypedClientStream[Req, Res]`, `TypedServerStream[Req, Res]`) plus generated service interfaces, registrars, and client stubs via `valk-protoc --grpc`.

## Usage

### Server & Client (Simple API)

```valk
use grpc

fn main() {
    let srv = grpc.GrpcServer.new("127.0.0.1", 50051)

    srv.register_unary("/demo.Echo/Say", fn(ctx: grpc.CallContext, req: String) String !grpc.GrpcError {
        ctx.set_header("x-server", "valk-grpc")
        ctx.set_trailer("x-done", "1")
        return "echo: " + req
    })

    srv.register_bidi_stream("/demo.Echo/Chat", fn(stream: grpc.ServerStream) void !grpc.GrpcError {
        while true {
            let msg = (stream.recv() !>) ?? break
            stream.send("reply: " + msg) !>
        }
    })

    let port = srv.bind() ! panic("Bind failed: %{E}")
    co srv.start()
    defer srv.shutdown(5000)

    let client = grpc.GrpcClient.connect("127.0.0.1:%{port}") ! panic("Connect failed: %{E}")
    defer client.shutdown(2000)

    let resp = client.unary("/demo.Echo/Say", "hello") ! panic("RPC failed: %{E}")
    println(resp.body)
}
```

### Zero-Copy / Buffer-Reusing High-Performance API

Avoid intermediate `String` allocations on hot paths by writing directly into reusable `ByteBuffer`s on both server and client:

```valk
use grpc

srv.register_unary_into("/demo.Echo/Fast", fn(ctx: grpc.CallContext, req: &[u8], out: ByteBuffer) void !grpc.GrpcError {
    let _ = ctx
    out.write("fast:")
    out.write(req)
})

let out = ByteBuffer.new(256)
let headers, trailers = client.unary_into("/demo.Echo/Fast", "payload", out) ! panic(E.to_string())
// Reuse `out` across calls with `out.clear()`
// Streams also expose `ServerStream.recv_into(out)` and `ClientStream.recv_into(out)`.
```

### Interceptors, Retries, Pooling, Cancellation, Health & Reflection

```valk
use grpc
use valk.sync

// Register standard grpc.health.v1.Health (Check + Watch) and Server Reflection (v1 & v1alpha)
let health = srv.register_health_service()
health.set_serving_status("demo.Echo", .serving)
let reflection = srv.register_reflection_service()

// Configure client keepalive, auto-reconnect, retries, pooling, and auth interceptor
let client = grpc.GrpcClient.connect("127.0.0.1:50051", grpc.ClientOptions {
    keepalive_time_ms: 30_000
    keepalive_timeout_ms: 10_000
    auto_reconnect: true
    pool_size: 2
    compression: .zstd
    retry_policy: grpc.RetryPolicy { max_attempts: 3, initial_backoff_ms: 50, max_backoff_ms: 1_000 }
}) ! panic(E.to_string())

client.add_unary_interceptor(fn(method: String, req: local &[u8], opts: ?grpc.CallOptions, next: grpc.ClientUnaryInvoker) grpc.UnaryResponse !grpc.GrpcError {
    let o = opts ?? grpc.CallOptions {}
    o.set_header("authorization", "Bearer my-token")
    return next(method, req, o) !>
})

let status = client.health_check("demo.Echo") ! panic(E.to_string())
let services = client.list_services() ! panic(E.to_string())
let rtt_ms = client.ping(2000) ! panic(E.to_string())

// Cooperative cancellation with sync.CancelToken
let tok = sync.CancelToken.new() ! panic("token")
let resp = client.unary("/demo.Echo/Say", "hi", grpc.CallOptions { cancel: tok, timeout_ms: 2000 }) ! panic(E.to_string())
```

### With `valk-protobuf` Generated Stubs (`valk-protoc --grpc`)

Generate typed messages, `<Service>Service`, `register_<Service>_service`, and `<Service>Client` from a `.proto` file:

```sh
valk-protoc greeter.proto --grpc -o greeter.valk
```

Implement the generated service interface and call via the generated client:

```valk
use grpc

class MyGreeter is GreeterService {
    + fn say_hello(ctx: grpc.CallContext, req: HelloRequest) HelloReply !grpc.GrpcError {
        ctx.set_header("x-handler", "greeter")
        return HelloReply { message: "Hello, %{req.name}!" }
    }
}

fn run() {
    let srv = grpc.GrpcServer.new("127.0.0.1", 0)
    register_Greeter_service(srv, MyGreeter {})
    let port = srv.bind() ! panic(E.to_string())
    co srv.start()
    defer srv.shutdown(2000)

    let conn = grpc.GrpcClient.connect("127.0.0.1:%{port}") ! panic(E.to_string())
    defer conn.close()
    let stub = GreeterClient.new(conn)

    let reply = stub.say_hello(HelloRequest { name: "Valk" }) ! panic(E.to_string())
    println(reply.message)

    // Or inspect response headers & trailers on a typed unary call:
    let full = conn.call_unary_response[HelloRequest, HelloReply]("/greeter.v1.Greeter/SayHello", HelloRequest { name: "Valk" }) ! panic(E.to_string())
    println(full.headers.get("x-handler") ?? "")
}
```

### TLS & Mutual TLS (`h2`)

```valk
let srv = grpc.GrpcServer.new("127.0.0.1", 50051)
srv.tls("cert.pem", "key.pem") ! panic(E.to_string())
srv.tls_client_ca("ca.pem", true) ! panic(E.to_string()) // optional mTLS

let client = grpc.GrpcClient.connect("https://127.0.0.1:50051", grpc.ClientOptions {
    tls: true
    ca_cert_path: "ca.pem"
    client_cert_file: "client.pem" // optional mTLS
    client_key_file: "client.key"  // optional mTLS
}) ! panic(E.to_string())
```

### Configuration & Tuning

- **`GrpcServer` fields**: `max_recv_message_size`, `max_send_message_size`, `max_concurrent_streams`, `max_header_list_size`, `initial_window_size`, `initial_conn_window_size`, `max_frame_size`, `idle_timeout_ms`, `keepalive_time_ms`, `keepalive_timeout_ms`, `write_timeout_ms`, `enable_gzip`, `enable_deflate`, `enable_zstd`, `enable_grpc_web`.
- **`ClientOptions` fields**: `tls`, `verify_tls`, `ca_cert_path`, `client_cert_file`, `client_key_file`, `authority`, `connect_timeout_ms`, `default_timeout_ms`, `write_timeout_ms`, `max_recv_message_size`, `max_send_message_size`, `initial_window_size`, `initial_conn_window_size`, `max_frame_size`, `max_header_list_size`, `keepalive_time_ms`, `keepalive_timeout_ms`, `auto_reconnect`, `compression`, `retry_policy`, `pool_size`, `user_agent`.
- **`CallOptions` fields**: `metadata`, `timeout_ms`, `compression`, `max_recv_size`, `max_send_size`, `cancel`, `retry_policy` (with helpers `set_header`, `append_header`, `set_bin_header`, `append_bin_header`).

### Behind an HTTP server

Unary RPCs can share the port of a `valk.http.Server` with regular routes, instead of
`srv.start()`. Use `handle_http` in a regular handler or `handle_http_direct` in a direct
handler:

```valk
fn handler(req: &http.RequestView, res: http.ResponseWriter) {
    if req.path.starts_with("/demo.Greeter/") {
        grpc_server.handle_http_direct(req, res)
        return
    }
    res.send("ok")
}
```

Both wrap `call_unary`, which uses no HTTP library. To serve from another HTTP/2 or HTTP/3
server, fill a `grpc.UnaryCall` from its request and send the `grpc.UnaryReply`:

```valk
let call = grpc.UnaryCall { path: path, body: body, encoding: grpc_encoding, timeout: grpc_timeout }
let reply = grpc_server.call_unary(&call)
// 200 with content type application/grpc: reply.headers(), reply.body, then reply.trailers()
```

## Development

- `make lint` checks sources with `--lint --deny-warnings`
- `make test` runs unit, RFC 9113/HPACK protocol, HTTP/2 loopback (`h2c`, TLS `h2`, mTLS), HTTP adapter, and `valk-protoc --grpc` end-to-end tests
- `make example` runs the runnable example
- `make docs` regenerates `docs/api.md` and `docs/api-full.md`

## License

[MIT](LICENSE).

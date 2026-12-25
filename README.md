# valk-grpc

Pure-[Valk](https://valk-lang.dev) gRPC server and client over HTTP/2 — all 4 streaming modes, interceptors, retries, connection pooling, health checks, server reflection, and `valk-protobuf` stubs.

**[Example](example/) · [API Reference](docs/api.md) · [Full API](docs/api-full.md)**

## Install

Requires Valk 0.12.0 or newer.

```sh
vman install github.com/0xlorenz/valk-grpc
```

## Quick start

```rust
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

Or generate typed service interfaces and clients from `.proto` files with `valk-protoc --grpc`:

```rust
class MyGreeter is GreeterService {
    + fn say_hello(ctx: grpc.CallContext, req: HelloRequest) HelloReply !grpc.GrpcError {
        ctx.set_header("x-handler", "greeter")
        return HelloReply { message: "Hello, %{req.name}!" }
    }
}

register_Greeter_service(srv, MyGreeter {})
let stub = GreeterClient.new(client)
let reply = stub.say_hello(HelloRequest { name: "Valk" }) ! panic(E.to_string())
```

## Highlights

- **Full HTTP/2 (`h2c` & TLS `h2`)** — Multiplexed RFC 9113 streams, backpressured flow control, HPACK dynamic tables + Huffman decoding, `PING` keepalive, `GOAWAY` graceful shutdown, and mutual TLS (mTLS).
- **All 4 RPC modes** — Unary, server-streaming, client-streaming, and full-duplex bidirectional streaming on both client and server.
- **Built for production** — Composable unary/stream interceptors, jittered `RetryPolicy`, multi-connection & multi-target pooling (`connect_pool`), auto-reconnect, `grpc-timeout` deadlines, and `sync.CancelToken` cancellation.
- **Compression, metadata & rich errors** — `identity`/`gzip`/`deflate`/`zstd` negotiation, binary `-bin` metadata, trailers, `google.rpc.Status` (`RichStatus`), max message size guards, and gRPC-Web (`application/grpc-web` & `-text`) bridging.
- **Health checks & server reflection** — Built-in `grpc.health.v1.Health` (`Check` + `Watch`) and `grpc.reflection.v1`/`v1alpha` with zero external dependencies.
- **Typed `valk-protobuf` & HTTP integration** — Generic typed RPC helpers (`call_unary[Req, Res]`, `TypedClientStream`), `valk-protoc --grpc` stubs, and `handle_http` / `handle_http_direct` to share a port with `valk.http.Server`.

<details>
<summary><strong>Ergonomic vs. high-performance zero-copy APIs</strong></summary>

| Task | Ergonomic API | High-performance / zero-copy API |
| :--- | :--- | :--- |
| Server unary | `register_unary(path, fn(ctx, String) String)` | `register_unary_into(path, fn(ctx, &[u8], out: ByteBuffer))` |
| Client unary | `client.unary(path, body)` | `client.unary_into(path, body, out: ByteBuffer)` |
| Stream receive | `stream.recv() ?String` | `stream.recv_into(out: ByteBuffer)` |
| Message framing | `encode_frame` / `decode_frame` | `encode_frame_in`, `encode_frame_into`, `decode_frame_view`, `decode_frame_into`, `FrameDecoder.next_into` |
| Wire helpers | `format_timeout_ms` / `percent_encode` | `format_timeout_ms_in`, `percent_encode_into`, `percent_decode_into` |

```rust
srv.register_unary_into("/demo.Echo/Fast", fn(ctx: grpc.CallContext, req: &[u8], out: ByteBuffer) void !grpc.GrpcError {
    let _ = ctx
    out.write("fast:")
    out.write(req)
})

let out = ByteBuffer.new(256)
let headers, trailers = client.unary_into("/demo.Echo/Fast", "payload", out) ! panic(E.to_string())
```

</details>

<details>
<summary><strong>Interceptors, TLS/mTLS, health/reflection, HTTP bridge & tuning</strong></summary>

- **Health, reflection, retries, pooling & cancellation**:
  ```rust
  let health = srv.register_health_service()
  health.set_serving_status("demo.Echo", .serving)
  srv.register_reflection_service()

  let client = grpc.GrpcClient.connect("127.0.0.1:50051", grpc.ClientOptions {
      keepalive_time_ms: 30_000, keepalive_timeout_ms: 10_000, auto_reconnect: true,
      pool_size: 2, compression: .zstd,
      retry_policy: grpc.RetryPolicy { max_attempts: 3, initial_backoff_ms: 50, max_backoff_ms: 1_000 }
  }) ! panic(E.to_string())

  client.add_unary_interceptor(fn(method: String, req: local &[u8], opts: ?grpc.CallOptions, next: grpc.ClientUnaryInvoker) grpc.UnaryResponse !grpc.GrpcError {
      let o = opts ?? grpc.CallOptions {}
      o.set_header("authorization", "Bearer my-token")
      return next(method, req, o) !>
  })
  ```
- **TLS & mTLS (`h2`)**: `srv.tls("cert.pem", "key.pem")` + `srv.tls_client_ca("ca.pem", true)`; on client pass `ClientOptions { tls: true, ca_cert_path, client_cert_file, client_key_file }`.
- **Behind `valk.http.Server` (or custom HTTP/2/3 server)**: Route unary RPCs on a shared HTTP port with `grpc_server.handle_http(req)` / `grpc_server.handle_http_direct(req, res)` (or gRPC-Web via `enable_grpc_web` / `handle_grpc_web`), or dispatch raw `grpc.UnaryCall`s via `grpc_server.call_unary(&call)`.
- **Tuning options**:
  - `GrpcServer`: `max_recv_message_size`, `max_send_message_size`, `max_concurrent_streams`, `max_header_list_size`, `initial_window_size`, `initial_conn_window_size`, `max_frame_size`, `idle_timeout_ms`, `keepalive_time_ms`, `keepalive_timeout_ms`, `write_timeout_ms`, `enable_gzip`, `enable_deflate`, `enable_zstd`, `enable_grpc_web`.
  - `ClientOptions`: `tls`, `verify_tls`, `ca_cert_path`, `client_cert_file`, `client_key_file`, `authority`, `connect_timeout_ms`, `default_timeout_ms`, `write_timeout_ms`, `max_recv_message_size`, `max_send_message_size`, `initial_window_size`, `initial_conn_window_size`, `max_frame_size`, `max_header_list_size`, `keepalive_time_ms`, `keepalive_timeout_ms`, `auto_reconnect`, `compression`, `retry_policy`, `pool_size`, `user_agent`.
  - `CallOptions`: `metadata`, `timeout_ms`, `compression`, `max_recv_size`, `max_send_size`, `cancel`, `retry_policy` (plus `set_header`, `append_header`, `set_bin_header`, `append_bin_header`).

</details>

## Development

```sh
make test     # Run unit, HTTP/2, TLS/mTLS, HTTP bridge & valk-protoc E2E tests
make lint     # Lint with --deny-warnings
make example  # Run the runnable example
make docs     # Regenerate docs/api.md and docs/api-full.md
```

## License

[MIT](LICENSE).

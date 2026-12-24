
# Documentation

Namespaces: [main](#main)

---

# main

## Aliases for 'main'

```js
type BidiStreamHandler (fn(ServerStream)(!GrpcError))
type ClientStreamHandler (fn(ServerStream)(String !GrpcError))
type ClientStreamInterceptor (fn(String, ?CallOptions, fn(String, ?CallOptions)(ClientStream !GrpcError))(ClientStream !GrpcError))
type ClientStreamInvoker (fn(String, ?CallOptions)(ClientStream !GrpcError))
type ClientUnaryInterceptor (fn(String, local &[u8], ?CallOptions, fn(String, local &[u8], ?CallOptions)(UnaryResponse !GrpcError))(UnaryResponse !GrpcError))
type ClientUnaryInvoker (fn(String, local &[u8], ?CallOptions)(UnaryResponse !GrpcError))
// Default maximum gRPC message size (4 MiB).
+ value DEFAULT_MAX_MESSAGE_SIZE (4 * 1024 * 1024)
type ServerStreamHandler (fn(CallContext, String, ServerStream)(!GrpcError))
type StreamInterceptor (fn(ServerStream, fn(ServerStream)(!GrpcError))(!GrpcError))
type UnaryHandler (fn(CallContext, String)(String !GrpcError))
type UnaryInterceptor (fn(CallContext, String, fn(CallContext, String)(String !GrpcError))(String !GrpcError))
type UnaryIntoHandler (fn(CallContext, &[u8], ByteBuffer)(!GrpcError))
```

### DEFAULT_MAX_MESSAGE_SIZE

Default maximum gRPC message size (4 MiB).

## Enums for 'main'

```js
// gRPC message compression algorithm.
+ enum Compression : u8 { identity (0), gzip (1), deflate (2), zstd (3) }
// Serving status values defined by the standard `grpc.health.v1.HealthCheckResponse.ServingStatus` enum.
+ enum HealthStatus : i32 { unknown (0), serving (1), not_serving (2), service_unknown (3) }
// Standard gRPC status codes (0 through 16).
+ enum StatusCode : i32 { ok (0), cancelled (1), unknown (2), invalid_argument (3), deadline_exceeded (4), not_found (5), already_exists (6), permission_denied (7), resource_exhausted (8), failed_precondition (9), aborted (10), out_of_range (11), unimplemented (12), internal (13), unavailable (14), data_loss (15), unauthenticated (16) }
```

### Compression

gRPC message compression algorithm.

### HealthStatus

Serving status values defined by the standard `grpc.health.v1.HealthCheckResponse.ServingStatus` enum.

### StatusCode

Standard gRPC status codes (0 through 16).

## Functions for 'main'

```js
// Returns true if a `grpc-accept-encoding` header list includes `comp`.
+ fn accepts_compression(accept_encoding: local &[u8], comp: Compression) bool
// Returns true if a `grpc-accept-encoding` header list includes `gzip`.
+ fn accepts_gzip(accept_encoding: local &[u8]) bool
// Parses a `grpc-encoding` header value into `Compression`. Throws `StatusCode.unimplemented` for unsupported encodings per gRPC spec.
+ fn compression_from_name(name: local &[u8]) Compression !GrpcError
// Returns the wire `grpc-encoding` header name (`"identity"`, `"gzip"`, `"deflate"`, or `"zstd"`).
+ fn compression_name(c: Compression) String
// Decodes one complete length-prefixed gRPC message from `data`.
+ fn decode_frame(data: local &[u8], compression: Compression (.identity), max_size: uint (DEFAULT_MAX_MESSAGE_SIZE)) ?(String, uint) !GrpcError
// Decodes one complete length-prefixed gRPC message from `data` directly into `out`.
+ fn decode_frame_into(data: local &[u8], out: ByteBuffer, compression: Compression (.identity), max_size: uint (DEFAULT_MAX_MESSAGE_SIZE)) ?uint !GrpcError
// Zero-copy view of one complete length-prefixed gRPC message frame in `data`.
+ fn decode_frame_view(data: &[u8], max_size: uint (DEFAULT_MAX_MESSAGE_SIZE)) ?(&[u8], bool, uint) !GrpcError
// Decodes a gRPC-Web trailer frame (`flag = 0x80`) from `data`.
+ fn decode_grpc_web_trailers(data: local &[u8]) ?(Metadata, uint) !GrpcError
// Decodes a `grpc.health.v1.HealthCheckRequest` protobuf message, returning its `service` name.
+ fn decode_health_check_request(data: local &[u8]) String !GrpcError
// Decodes a `grpc.health.v1.HealthCheckResponse` protobuf message, returning its `HealthStatus`.
+ fn decode_health_check_response(data: local &[u8]) HealthStatus !GrpcError
// Decodes wire bytes into a `valk-protobuf` message (`T` with `static fn decode_proto`).
+ fn decode_proto[T](data: local &[u8]) T !GrpcError
// Decodes a `ServerReflectionResponse` containing `file_descriptor_response`.
+ fn decode_reflection_file_descriptors_response(data: local &[u8]) Array[String] !GrpcError
// Decodes a `ServerReflectionResponse` containing `list_services_response`.
+ fn decode_reflection_list_services_response(data: local &[u8]) Array[String] !GrpcError
// Encodes `payload` into a 5-byte length-prefixed gRPC message frame.
+ fn encode_frame(payload: local &[u8], compression: Compression (.identity), max_size: uint (DEFAULT_MAX_MESSAGE_SIZE)) String !GrpcError
// Encodes an uncompressed `payload` into a 5-byte length-prefixed gRPC frame directly into caller-owned buffer `out` with zero heap allocations, returning the number of bytes written.
+ fn encode_frame_in(payload: local &[u8], out: local mut &[u8], max_size: uint (DEFAULT_MAX_MESSAGE_SIZE)) uint !GrpcError
// Encodes `payload` into a 5-byte length-prefixed gRPC message frame written directly into `out`, returning the number of bytes written.
+ fn encode_frame_into(payload: local &[u8], out: ByteBuffer, compression: Compression (.identity), max_size: uint (DEFAULT_MAX_MESSAGE_SIZE)) uint !GrpcError
// Encodes `trailers` as a gRPC-Web trailer frame (`flag = 0x80`).
+ fn encode_grpc_web_trailers(trailers: Metadata) String
// Encodes `trailers` as a gRPC-Web trailer frame (`flag = 0x80`) written directly into `out`, returning the number of bytes written.
+ fn encode_grpc_web_trailers_into(trailers: Metadata, out: ByteBuffer) uint
// Encodes a `grpc.health.v1.HealthCheckRequest` protobuf message for `service`.
+ fn encode_health_check_request(service: String ("")) String
// Encodes a `grpc.health.v1.HealthCheckResponse` protobuf message for `status`.
+ fn encode_health_check_response(status: HealthStatus) String
// Encodes any `valk-protobuf` message (`T` with `to_proto_bytes() String`) to wire bytes.
+ fn encode_proto[T](msg: T) String
// Encodes a `ServerReflectionRequest` querying `file_by_filename`.
+ fn encode_reflection_file_by_filename_request(filename: String, host: String ("")) String
// Encodes a `ServerReflectionRequest` querying `file_containing_symbol`.
+ fn encode_reflection_file_by_symbol_request(symbol: String, host: String ("")) String
// Encodes a `ServerReflectionRequest` querying `list_services`.
+ fn encode_reflection_list_services_request(host: String ("")) String
// Shorthand constructor for a `GrpcError` from a `StatusCode` and optional message/details.
+ fn err(code: StatusCode, message: String (""), details: String ("")) GrpcError
// Formats a timeout in milliseconds as a gRPC `grpc-timeout` header value (e.g. `"500m"`, `"30S"`).
+ fn format_timeout_ms(timeout_ms: uint) String
// Formats a timeout in milliseconds as a gRPC `grpc-timeout` header value directly into `out` (up to 9 bytes, e.g. `"500m"`, `"30S"`), returning the number of bytes written.
+ fn format_timeout_ms_in(timeout_ms: uint, out: local mut &[u8]) uint
// Returns true if `content_type` is a base64 text-mode gRPC-Web content-type (`application/grpc-web-text*`).
+ fn is_grpc_web_text_content_type(content_type: local &[u8]) bool
// Returns true if `content_type` is a valid gRPC content-type (`application/grpc`, `application/grpc+...`, or `application/grpc;...`).
+ fn is_valid_grpc_content_type(content_type: local &[u8]) bool
// Returns true if `content_type` is a valid gRPC-Web content-type (`application/grpc-web`, `application/grpc-web+...`, `application/grpc-web;...`, `application/grpc-web-text`, etc.).
+ fn is_valid_grpc_web_content_type(content_type: local &[u8]) bool
// Returns true if `key` is a valid lowercase gRPC metadata header name.
+ fn is_valid_metadata_key(key: local &[u8]) bool
// Returns true if `value` is a safe HTTP/2 metadata header value (no NUL, CR, LF, or non-printable control characters).
+ fn is_valid_metadata_value(value: local &[u8]) bool
// Parses a gRPC `grpc-timeout` header value into milliseconds. Supports units `H` (hours), `M` (minutes), `S` (seconds), `m` (milliseconds), `u` (microseconds), and `n` (nanoseconds).
+ fn parse_timeout_ms(value: local &[u8]) uint !GrpcError
// Percent-decodes a `grpc-message` header value per the gRPC HTTP/2 specification.
+ fn percent_decode(encoded: String) String
// Percent-decodes `encoded` into `out` per the gRPC HTTP/2 `grpc-message` specification and returns the number of bytes written.
+ fn percent_decode_into(encoded: local &[u8], out: ByteBuffer) uint
// Percent-encodes a `grpc-message` header value per the gRPC HTTP/2 specification. Characters outside printable ASCII (0x20..=0x7E) and `%` are encoded as `%XX`.
+ fn percent_encode(msg: String) String
// Percent-encodes `msg` into `out` per the gRPC HTTP/2 `grpc-message` specification and returns the number of bytes written.
+ fn percent_encode_into(msg: local &[u8], out: ByteBuffer) uint
// Maps an HTTP status code to a gRPC `StatusCode` per the gRPC HTTP/2 specification.
+ fn status_code_from_http(http_status: u16) StatusCode
// Converts a raw numeric gRPC status code into `StatusCode`. Out-of-range values map to `StatusCode.unknown`.
+ fn status_code_from_int(code: i32) StatusCode
```

### accepts_compression

Returns true if a `grpc-accept-encoding` header list includes `comp`.

### accepts_gzip

Returns true if a `grpc-accept-encoding` header list includes `gzip`.

### compression_from_name

Parses a `grpc-encoding` header value into `Compression`.
Throws `StatusCode.unimplemented` for unsupported encodings per gRPC spec.

### compression_name

Returns the wire `grpc-encoding` header name (`"identity"`, `"gzip"`, `"deflate"`, or `"zstd"`).

### decode_frame

Decodes one complete length-prefixed gRPC message from `data`.

Returns `(payload, bytes_consumed)` or `null` if `data` does not yet contain a full frame.

### decode_frame_into

Decodes one complete length-prefixed gRPC message from `data` directly into `out`.

Returns the number of bytes consumed from `data`, or `null` if `data` does not yet
contain a complete frame.

### decode_frame_view

Zero-copy view of one complete length-prefixed gRPC message frame in `data`.

Returns `(raw_payload_slice, is_compressed, bytes_consumed)` or `null` if `data` does
not yet contain a complete frame. Does not decompress compressed payloads.

### decode_grpc_web_trailers

Decodes a gRPC-Web trailer frame (`flag = 0x80`) from `data`.

Returns `(trailers, bytes_consumed)` or `null` if `data` does not yet contain the full frame.

### decode_health_check_request

Decodes a `grpc.health.v1.HealthCheckRequest` protobuf message, returning its `service` name.

### decode_health_check_response

Decodes a `grpc.health.v1.HealthCheckResponse` protobuf message, returning its `HealthStatus`.

### decode_proto

Decodes wire bytes into a `valk-protobuf` message (`T` with `static fn decode_proto`).

### decode_reflection_file_descriptors_response

Decodes a `ServerReflectionResponse` containing `file_descriptor_response`.

### decode_reflection_list_services_response

Decodes a `ServerReflectionResponse` containing `list_services_response`.

### encode_frame

Encodes `payload` into a 5-byte length-prefixed gRPC message frame.

Format: `[compressed: u8][length: u32 big-endian][bytes...]`.
Throws `StatusCode.resource_exhausted` when the payload exceeds `max_size`.

### encode_frame_in

Encodes an uncompressed `payload` into a 5-byte length-prefixed gRPC frame directly into
caller-owned buffer `out` with zero heap allocations, returning the number of bytes written.

Throws `StatusCode.resource_exhausted` when `payload` exceeds `max_size` or
`StatusCode.invalid_argument` when `out` is smaller than `5 + payload.length`.

### encode_frame_into

Encodes `payload` into a 5-byte length-prefixed gRPC message frame written directly
into `out`, returning the number of bytes written.

Format: `[compressed: u8][length: u32 big-endian][bytes...]`.
Throws `StatusCode.resource_exhausted` when the payload exceeds `max_size`.

### encode_grpc_web_trailers

Encodes `trailers` as a gRPC-Web trailer frame (`flag = 0x80`).

### encode_grpc_web_trailers_into

Encodes `trailers` as a gRPC-Web trailer frame (`flag = 0x80`) written directly into `out`,
returning the number of bytes written.

### encode_health_check_request

Encodes a `grpc.health.v1.HealthCheckRequest` protobuf message for `service`.

### encode_health_check_response

Encodes a `grpc.health.v1.HealthCheckResponse` protobuf message for `status`.

### encode_proto

Encodes any `valk-protobuf` message (`T` with `to_proto_bytes() String`) to wire bytes.

### encode_reflection_file_by_filename_request

Encodes a `ServerReflectionRequest` querying `file_by_filename`.

### encode_reflection_file_by_symbol_request

Encodes a `ServerReflectionRequest` querying `file_containing_symbol`.

### encode_reflection_list_services_request

Encodes a `ServerReflectionRequest` querying `list_services`.

### err

Shorthand constructor for a `GrpcError` from a `StatusCode` and optional message/details.

### format_timeout_ms

Formats a timeout in milliseconds as a gRPC `grpc-timeout` header value (e.g. `"500m"`, `"30S"`).

### format_timeout_ms_in

Formats a timeout in milliseconds as a gRPC `grpc-timeout` header value directly into `out`
(up to 9 bytes, e.g. `"500m"`, `"30S"`), returning the number of bytes written.

### is_grpc_web_text_content_type

Returns true if `content_type` is a base64 text-mode gRPC-Web content-type (`application/grpc-web-text*`).

### is_valid_grpc_content_type

Returns true if `content_type` is a valid gRPC content-type (`application/grpc`,
`application/grpc+...`, or `application/grpc;...`).

### is_valid_grpc_web_content_type

Returns true if `content_type` is a valid gRPC-Web content-type (`application/grpc-web`,
`application/grpc-web+...`, `application/grpc-web;...`, `application/grpc-web-text`, etc.).

### is_valid_metadata_key

Returns true if `key` is a valid lowercase gRPC metadata header name.

### is_valid_metadata_value

Returns true if `value` is a safe HTTP/2 metadata header value (no NUL, CR, LF,
or non-printable control characters).

### parse_timeout_ms

Parses a gRPC `grpc-timeout` header value into milliseconds.
Supports units `H` (hours), `M` (minutes), `S` (seconds), `m` (milliseconds),
`u` (microseconds), and `n` (nanoseconds).

### percent_decode

Percent-decodes a `grpc-message` header value per the gRPC HTTP/2 specification.

### percent_decode_into

Percent-decodes `encoded` into `out` per the gRPC HTTP/2 `grpc-message` specification
and returns the number of bytes written.

### percent_encode

Percent-encodes a `grpc-message` header value per the gRPC HTTP/2 specification.
Characters outside printable ASCII (0x20..=0x7E) and `%` are encoded as `%XX`.

### percent_encode_into

Percent-encodes `msg` into `out` per the gRPC HTTP/2 `grpc-message` specification
and returns the number of bytes written.

### status_code_from_http

Maps an HTTP status code to a gRPC `StatusCode` per the gRPC HTTP/2 specification.

### status_code_from_int

Converts a raw numeric gRPC status code into `StatusCode`.
Out-of-range values map to `StatusCode.unknown`.

## Classes for 'main'

```js
// Server-side context for an active gRPC call.
+ class CallContext {
    // Compression used for outgoing response messages (falls back to `identity` if client does not accept it).
    + compression: Compression
    // Monotonic deadline timestamp in milliseconds (0 means no deadline).
    + deadline_ms: uint
    // Full gRPC method path (e.g. `"/helloworld.Greeter/SayHello"`).
    + method: String

    // Appends an outgoing initial response header without replacing existing values.
    + fn append_header(key: String, value: String) void
    // Appends an outgoing response trailer without replacing existing values.
    + fn append_trailer(key: String, value: String) void
    // Request `:authority` header value.
    + get authority: String
    // Cooperative cancellation token cancelled automatically when the client cancels the stream, the connection closes, or the RPC finishes.
    + get cancel_token: CancelToken
    // Returns true if the client advertised support for `c` in `grpc-accept-encoding`.
    + fn client_accepts_compression(c: Compression) bool
    // Whether the client advertised `gzip` in `grpc-accept-encoding`.
    + get client_accepts_gzip: bool
    // Returns true if the client cancelled the RPC or the call has ended.
    + fn is_cancelled() bool
    // Returns true if this call has a deadline that has already passed.
    + fn is_expired() bool
    // Incoming request metadata (headers).
    + get metadata: Metadata
    // Remote peer address string.
    + get peer_address: String
    // Builds `CallOptions` for a downstream RPC propagating this call's remaining deadline and a linked child `sync.CancelToken`.
    + fn propagate_options(base: ?CallOptions (null)) CallOptions
    // Returns milliseconds remaining until the deadline, or `0` if none or already expired.
    + fn remaining_ms() uint
    // Initial response metadata sent before the first response message.
    + get response_headers: Metadata
    // Trailing response metadata sent after the response body alongside `grpc-status`.
    + get response_trailers: Metadata
    // Sets a binary (`-bin`) outgoing initial response header.
    + fn set_bin_header(key: String, data: local &[u8]) void
    // Sets a binary (`-bin`) outgoing response trailer.
    + fn set_bin_trailer(key: String, data: local &[u8]) void
    // Sets an outgoing initial response header.
    + fn set_header(key: String, value: String) void
    // Sets an outgoing response trailer.
    + fn set_trailer(key: String, value: String) void
}
```

### CallContext

Server-side context for an active gRPC call.

#### compression

Compression used for outgoing response messages (falls back to `identity` if client does not accept it).

#### deadline_ms

Monotonic deadline timestamp in milliseconds (0 means no deadline).

#### method

Full gRPC method path (e.g. `"/helloworld.Greeter/SayHello"`).

#### append_header

Appends an outgoing initial response header without replacing existing values.

#### append_trailer

Appends an outgoing response trailer without replacing existing values.

#### authority

Request `:authority` header value.

#### cancel_token

Cooperative cancellation token cancelled automatically when the client cancels the
stream, the connection closes, or the RPC finishes.

#### client_accepts_compression

Returns true if the client advertised support for `c` in `grpc-accept-encoding`.

#### client_accepts_gzip

Whether the client advertised `gzip` in `grpc-accept-encoding`.

#### is_cancelled

Returns true if the client cancelled the RPC or the call has ended.

#### is_expired

Returns true if this call has a deadline that has already passed.

#### metadata

Incoming request metadata (headers).

#### peer_address

Remote peer address string.

#### propagate_options

Builds `CallOptions` for a downstream RPC propagating this call's remaining deadline
and a linked child `sync.CancelToken`.

#### remaining_ms

Returns milliseconds remaining until the deadline, or `0` if none or already expired.

#### response_headers

Initial response metadata sent before the first response message.

#### response_trailers

Trailing response metadata sent after the response body alongside `grpc-status`.

#### set_bin_header

Sets a binary (`-bin`) outgoing initial response header.

#### set_bin_trailer

Sets a binary (`-bin`) outgoing response trailer.

#### set_header

Sets an outgoing initial response header.

#### set_trailer

Sets an outgoing response trailer.

```js
// Per-RPC client call configuration.
+ class CallOptions {
    // Optional cooperative cancellation token; cancelling sends HTTP/2 `RST_STREAM(CANCEL)`.
    + cancel: ?CancelToken
    // Request message compression algorithm (`identity`, `gzip`, `deflate`, or `zstd`).
    + compression: Compression
    // Overrides the client's maximum incoming message size (0 uses client default).
    + max_recv_size: uint
    // Overrides the client's maximum outgoing message size (0 uses client default).
    + max_send_size: uint
    // Custom request metadata sent as HTTP/2 headers.
    + metadata: ?Metadata
    // Optional unary retry policy override (overrides `ClientOptions.retry_policy`).
    + retry_policy: ?RetryPolicy
    // Per-call deadline in milliseconds (0 uses client default or no deadline).
    + timeout_ms: uint

    // Appends a binary (`-bin`) metadata header entry on this call.
    + fn append_bin_header(key: String, data: local &[u8]) void
    // Appends a metadata header entry on this call without replacing existing values.
    + fn append_header(key: String, value: String) void
    // Returns `metadata`, allocating an empty `Metadata` if unset.
    + fn get_metadata() Metadata
    // Sets a binary (`-bin`) metadata header entry on this call.
    + fn set_bin_header(key: String, data: local &[u8]) void
    // Sets a metadata header entry on this call.
    + fn set_header(key: String, value: String) void
}
```

### CallOptions

Per-RPC client call configuration.

#### cancel

Optional cooperative cancellation token; cancelling sends HTTP/2 `RST_STREAM(CANCEL)`.

#### compression

Request message compression algorithm (`identity`, `gzip`, `deflate`, or `zstd`).

#### max_recv_size

Overrides the client's maximum incoming message size (0 uses client default).

#### max_send_size

Overrides the client's maximum outgoing message size (0 uses client default).

#### metadata

Custom request metadata sent as HTTP/2 headers.

#### retry_policy

Optional unary retry policy override (overrides `ClientOptions.retry_policy`).

#### timeout_ms

Per-call deadline in milliseconds (0 uses client default or no deadline).

#### append_bin_header

Appends a binary (`-bin`) metadata header entry on this call.

#### append_header

Appends a metadata header entry on this call without replacing existing values.

#### get_metadata

Returns `metadata`, allocating an empty `Metadata` if unset.

#### set_bin_header

Sets a binary (`-bin`) metadata header entry on this call.

#### set_header

Sets a metadata header entry on this call.

```js
// Connection and default RPC settings for `GrpcClient`.
+ class ClientOptions {
    // Custom `:authority` header override (defaults to `host:port` or `[host]:port` for IPv6).
    + authority: ?String
    // Automatically establish a fresh HTTP/2 connection on the next RPC after GOAWAY or disconnect.
    + auto_reconnect: bool
    // Optional CA certificate PEM file for verifying the server certificate.
    + ca_cert_path: ?String
    // Optional client certificate PEM file for mutual TLS.
    + client_cert_file: ?String
    // Optional client private key PEM file for mutual TLS.
    + client_key_file: ?String
    // Default request compression algorithm.
    + compression: Compression
    // TCP connect + TLS handshake timeout in milliseconds.
    + connect_timeout_ms: uint
    // Default per-RPC timeout in milliseconds (0 disables default timeout).
    + default_timeout_ms: uint
    // Initial connection-level HTTP/2 receive flow-control window size in bytes.
    + initial_conn_window_size: u32
    // Initial per-stream HTTP/2 receive flow-control window size in bytes.
    + initial_window_size: u32
    // Interval between client-initiated HTTP/2 keepalive PINGs in milliseconds (0 disables).
    + keepalive_time_ms: uint
    // Maximum time to wait for a keepalive PING ACK before closing the connection.
    + keepalive_timeout_ms: uint
    // Maximum HTTP/2 frame payload size advertised to peers (16384..16777215).
    + max_frame_size: u32
    // Maximum HPACK header list size in bytes.
    + max_header_list_size: uint
    // Maximum incoming message size in bytes.
    + max_recv_message_size: uint
    // Maximum outgoing message size in bytes.
    + max_send_message_size: uint
    // Number of HTTP/2 connections to maintain per target (0 or 1 uses a single connection).
    + pool_size: uint
    // Default unary retry policy (null disables automatic retries).
    + retry_policy: ?RetryPolicy
    // Use TLS with HTTP/2 ALPN (`h2`). Automatically enabled for `https://` targets and disabled for explicit `http://` targets.
    + tls: bool
    // `user-agent` header value sent on RPCs.
    + user_agent: String
    // Verify the server TLS certificate (disable only for self-signed test servers).
    + verify_tls: bool
    // Socket write timeout in milliseconds.
    + write_timeout_ms: uint
}
```

### ClientOptions

Connection and default RPC settings for `GrpcClient`.

#### authority

Custom `:authority` header override (defaults to `host:port` or `[host]:port` for IPv6).

#### auto_reconnect

Automatically establish a fresh HTTP/2 connection on the next RPC after GOAWAY or disconnect.

#### ca_cert_path

Optional CA certificate PEM file for verifying the server certificate.

#### client_cert_file

Optional client certificate PEM file for mutual TLS.

#### client_key_file

Optional client private key PEM file for mutual TLS.

#### compression

Default request compression algorithm.

#### connect_timeout_ms

TCP connect + TLS handshake timeout in milliseconds.

#### default_timeout_ms

Default per-RPC timeout in milliseconds (0 disables default timeout).

#### initial_conn_window_size

Initial connection-level HTTP/2 receive flow-control window size in bytes.

#### initial_window_size

Initial per-stream HTTP/2 receive flow-control window size in bytes.

#### keepalive_time_ms

Interval between client-initiated HTTP/2 keepalive PINGs in milliseconds (0 disables).

#### keepalive_timeout_ms

Maximum time to wait for a keepalive PING ACK before closing the connection.

#### max_frame_size

Maximum HTTP/2 frame payload size advertised to peers (16384..16777215).

#### max_header_list_size

Maximum HPACK header list size in bytes.

#### max_recv_message_size

Maximum incoming message size in bytes.

#### max_send_message_size

Maximum outgoing message size in bytes.

#### pool_size

Number of HTTP/2 connections to maintain per target (0 or 1 uses a single connection).

#### retry_policy

Default unary retry policy (null disables automatic retries).

#### tls

Use TLS with HTTP/2 ALPN (`h2`). Automatically enabled for `https://` targets
and disabled for explicit `http://` targets.

#### user_agent

`user-agent` header value sent on RPCs.

#### verify_tls

Verify the server TLS certificate (disable only for self-signed test servers).

#### write_timeout_ms

Socket write timeout in milliseconds.

```js
// Client-side handle for an open gRPC stream (server-streaming, client-streaming, or bidi).
+ class ClientStream {
    // Cancels the active RPC stream by sending HTTP/2 `RST_STREAM(CANCEL)`.
    + fn cancel() void
    // Half-closes the client send direction (`END_STREAM`).
    + fn close_send() void !GrpcError
    // Convenience for client-streaming RPCs: closes send side, reads the single response message, verifies trailers, and returns `(body, trailers)`.
    + fn finish() (String, Metadata) !GrpcError
    // Waits for initial response metadata headers from the server and returns them.
    + fn headers() Metadata !GrpcError
    // Returns true if the stream has been cancelled locally or via its `CancelToken`.
    + fn is_cancelled() bool
    // Receives the next response message from the server, or `null` on clean OK EOF. Throws `GrpcError` when the server returns a non-OK gRPC status, deadline expires, or transport/framing fails.
    + fn recv() ?String !GrpcError
    // Receives the next response message directly into `out`, returning `true` when a message was written or `false` on clean OK EOF.
    + fn recv_into(out: ByteBuffer) bool !GrpcError
    // Sends one length-prefixed request message on the stream.
    + fn send(payload: local &[u8]) void !GrpcError
    // Returns response trailers (populated once the server closes the stream).
    + fn trailers() Metadata
}
```

### ClientStream

Client-side handle for an open gRPC stream (server-streaming, client-streaming, or bidi).

#### cancel

Cancels the active RPC stream by sending HTTP/2 `RST_STREAM(CANCEL)`.

#### close_send

Half-closes the client send direction (`END_STREAM`).

#### finish

Convenience for client-streaming RPCs: closes send side, reads the single response message,
verifies trailers, and returns `(body, trailers)`.

#### headers

Waits for initial response metadata headers from the server and returns them.

#### is_cancelled

Returns true if the stream has been cancelled locally or via its `CancelToken`.

#### recv

Receives the next response message from the server, or `null` on clean OK EOF.
Throws `GrpcError` when the server returns a non-OK gRPC status, deadline expires,
or transport/framing fails.

#### recv_into

Receives the next response message directly into `out`, returning `true` when a
message was written or `false` on clean OK EOF.

#### send

Sends one length-prefixed request message on the stream.

#### trailers

Returns response trailers (populated once the server closes the stream).

```js
// Incremental buffer that reassembles length-prefixed gRPC messages across HTTP/2 DATA frames.
+ class FrameDecoder {
    + compression: Compression
    + max_size: uint

    // Number of undecoded bytes currently buffered.
    + get buffered_bytes: uint
    // Returns true if buffered undecoded bytes remain (indicates truncation at EOF).
    + fn has_partial() bool
    + static fn new(compression: Compression (.identity), max_size: uint (DEFAULT_MAX_MESSAGE_SIZE)) FrameDecoder
    // Extracts the next complete message, or returns `null` if more bytes are needed.
    + fn next() ?String !GrpcError
    // Decodes the next complete message directly into `out`, returning `true` if a message was decoded or `false` if more bytes are needed.
    + fn next_into(out: ByteBuffer) bool !GrpcError
    // Appends raw HTTP/2 DATA bytes into the decoder buffer.
    + fn push(chunk: local &[u8]) void
    // Clears all buffered bytes for reuse.
    + fn reset() void
    // Validates the pending 5-byte gRPC frame header if at least 5 bytes are buffered, rejecting invalid compression flags or oversized frame lengths immediately.
    + fn validate_header() void !GrpcError
}
```

### FrameDecoder

Incremental buffer that reassembles length-prefixed gRPC messages across HTTP/2 DATA frames.

#### buffered_bytes

Number of undecoded bytes currently buffered.

#### has_partial

Returns true if buffered undecoded bytes remain (indicates truncation at EOF).

#### next

Extracts the next complete message, or returns `null` if more bytes are needed.

#### next_into

Decodes the next complete message directly into `out`, returning `true` if a message
was decoded or `false` if more bytes are needed.

#### push

Appends raw HTTP/2 DATA bytes into the decoder buffer.

#### reset

Clears all buffered bytes for reuse.

#### validate_header

Validates the pending 5-byte gRPC frame header if at least 5 bytes are buffered,
rejecting invalid compression flags or oversized frame lengths immediately.

```js
// Multiplexed gRPC HTTP/2 client supporting cleartext `h2c` and TLS ALPN `h2`.
+ class GrpcClient {
    // Adds a client-side streaming interceptor (first added runs outermost).
    + fn add_stream_interceptor(interceptor: fn(String, ?CallOptions, fn(String, ?CallOptions)(ClientStream !GrpcError))(ClientStream !GrpcError)) void
    // Adds a client-side unary interceptor (first added runs outermost).
    + fn add_unary_interceptor(interceptor: fn(String, local &[u8], ?CallOptions, fn(String, local &[u8], ?CallOptions)(UnaryResponse !GrpcError))(UnaryResponse !GrpcError)) void
    // Opens a bidirectional streaming RPC.
    + fn bidi_stream(method: String, options: ?CallOptions (null)) ClientStream !GrpcError
    // Generic bidirectional streaming RPC helper for `valk-protobuf` message types `Req` and `Res`.
    + fn call_bidi_stream[Req, Res](method: String, options: ?CallOptions (null)) TypedClientStream[Req, Res] !GrpcError
    // Generic client-streaming RPC helper for `valk-protobuf` message types `Req` and `Res`.
    + fn call_client_stream[Req, Res](method: String, options: ?CallOptions (null)) TypedClientStream[Req, Res] !GrpcError
    // Generic server-streaming RPC helper for `valk-protobuf` message types `Req` and `Res`.
    + fn call_server_stream[Req, Res](method: String, req: Req, options: ?CallOptions (null)) TypedClientStream[Req, Res] !GrpcError
    // Generic unary RPC helper for any `valk-protobuf` message types `Req` and `Res`.
    + fn call_unary[Req, Res](method: String, req: Req, options: ?CallOptions (null)) Res !GrpcError
    // Generic unary RPC helper returning the decoded `Res` message along with response headers and trailers (`TypedUnaryResponse[Res]`).
    + fn call_unary_response[Req, Res](method: String, req: Req, options: ?CallOptions (null)) TypedUnaryResponse[Res] !GrpcError
    // Opens a client-streaming RPC. Send messages with `send()`, then call `finish()`.
    + fn client_stream(method: String, options: ?CallOptions (null)) ClientStream !GrpcError
    // Closes all underlying HTTP/2 connections immediately and fails any in-flight streams.
    + fn close() void
    // Connects to a gRPC server at `target` (e.g. `"127.0.0.1:50051"`, `"[::1]:50051"`, `"http://host:port"`, `"https://host:port"`, or `"dns:///host:port"`). Set `ClientOptions.pool_size > 1` to open multiple pooled HTTP/2 connections.
    + static fn connect(target: String, options: ?ClientOptions (null)) GrpcClient !GrpcError
    // Connects a pooled, least-loaded gRPC client across multiple backend `targets`.
    + static fn connect_pool(targets: Array[String], options: ?ClientOptions (null)) GrpcClient !GrpcError
    // Queries gRPC Server Reflection for raw `FileDescriptorProto` bytes for `filename`.
    + fn file_descriptor_by_filename(filename: String, options: ?CallOptions (null)) Array[String] !GrpcError
    // Queries gRPC Server Reflection for raw `FileDescriptorProto` bytes containing `symbol`.
    + fn file_descriptor_by_symbol(symbol: String, options: ?CallOptions (null)) Array[String] !GrpcError
    // Queries the standard `grpc.health.v1.Health/Check` unary endpoint for `service`.
    + fn health_check(service: String (""), options: ?CallOptions (null)) HealthStatus !GrpcError
    // Opens a server-streaming `grpc.health.v1.Health/Watch` RPC for `service`. Decode each received message with `decode_health_check_response`.
    + fn health_watch(service: String (""), options: ?CallOptions (null)) ClientStream !GrpcError
    // True if the client or all of its underlying HTTP/2 connections are closed.
    + get is_closed: bool
    // True if at least one underlying HTTP/2 connection is open and accepting new RPC streams.
    + get is_ready: bool
    // Queries gRPC Server Reflection (`v1`, falling back to `v1alpha`) for all advertised services.
    + fn list_services(options: ?CallOptions (null)) Array[String] !GrpcError
    // Sends an HTTP/2 `PING` frame and waits up to `timeout_ms` for its `ACK`, returning the round-trip time in milliseconds.
    + fn ping(timeout_ms: uint (5_000)) uint !GrpcError
    // Number of HTTP/2 connections managed by this client (`1` for a single connection).
    + get pool_size: uint
    // Opens fresh HTTP/2 connection(s) to the configured target(s) and switches subsequent RPCs to them. In-flight streams on draining prior connections continue until done.
    + fn reconnect() void !GrpcError
    // Opens a server-streaming RPC, immediately sends `request`, and half-closes the send side.
    + fn server_stream(method: String, request: local &[u8], options: ?CallOptions (null)) ClientStream !GrpcError
    // Gracefully shuts down the client: sends HTTP/2 `GOAWAY(NO_ERROR)`, waits up to `timeout_ms` for active streams to complete, and closes all connections.
    + fn shutdown(timeout_ms: uint (5_000)) void
    // Executes a unary RPC with raw request bytes and returns `UnaryResponse`.
    + fn unary(method: String, request: local &[u8], options: ?CallOptions (null)) UnaryResponse !GrpcError
    // Executes a unary RPC, writing the decoded response message directly into `out` and returning `(headers, trailers)`.
    + fn unary_into(method: String, request: local &[u8], out: ByteBuffer, options: ?CallOptions (null)) (Metadata, Metadata) !GrpcError
}
```

### GrpcClient

Multiplexed gRPC HTTP/2 client supporting cleartext `h2c` and TLS ALPN `h2`.

#### add_stream_interceptor

Adds a client-side streaming interceptor (first added runs outermost).

#### add_unary_interceptor

Adds a client-side unary interceptor (first added runs outermost).

#### bidi_stream

Opens a bidirectional streaming RPC.

#### call_bidi_stream

Generic bidirectional streaming RPC helper for `valk-protobuf` message types `Req` and `Res`.

#### call_client_stream

Generic client-streaming RPC helper for `valk-protobuf` message types `Req` and `Res`.

#### call_server_stream

Generic server-streaming RPC helper for `valk-protobuf` message types `Req` and `Res`.

#### call_unary

Generic unary RPC helper for any `valk-protobuf` message types `Req` and `Res`.

#### call_unary_response

Generic unary RPC helper returning the decoded `Res` message along with response
headers and trailers (`TypedUnaryResponse[Res]`).

#### client_stream

Opens a client-streaming RPC. Send messages with `send()`, then call `finish()`.

#### close

Closes all underlying HTTP/2 connections immediately and fails any in-flight streams.

#### connect

Connects to a gRPC server at `target` (e.g. `"127.0.0.1:50051"`, `"[::1]:50051"`,
`"http://host:port"`, `"https://host:port"`, or `"dns:///host:port"`).
Set `ClientOptions.pool_size > 1` to open multiple pooled HTTP/2 connections.

#### connect_pool

Connects a pooled, least-loaded gRPC client across multiple backend `targets`.

#### file_descriptor_by_filename

Queries gRPC Server Reflection for raw `FileDescriptorProto` bytes for `filename`.

#### file_descriptor_by_symbol

Queries gRPC Server Reflection for raw `FileDescriptorProto` bytes containing `symbol`.

#### health_check

Queries the standard `grpc.health.v1.Health/Check` unary endpoint for `service`.

#### health_watch

Opens a server-streaming `grpc.health.v1.Health/Watch` RPC for `service`.
Decode each received message with `decode_health_check_response`.

#### is_closed

True if the client or all of its underlying HTTP/2 connections are closed.

#### is_ready

True if at least one underlying HTTP/2 connection is open and accepting new RPC streams.

#### list_services

Queries gRPC Server Reflection (`v1`, falling back to `v1alpha`) for all advertised services.

#### ping

Sends an HTTP/2 `PING` frame and waits up to `timeout_ms` for its `ACK`,
returning the round-trip time in milliseconds.

#### pool_size

Number of HTTP/2 connections managed by this client (`1` for a single connection).

#### reconnect

Opens fresh HTTP/2 connection(s) to the configured target(s) and switches subsequent
RPCs to them. In-flight streams on draining prior connections continue until done.

#### server_stream

Opens a server-streaming RPC, immediately sends `request`, and half-closes the send side.

#### shutdown

Gracefully shuts down the client: sends HTTP/2 `GOAWAY(NO_ERROR)`, waits up to
`timeout_ms` for active streams to complete, and closes all connections.

#### unary

Executes a unary RPC with raw request bytes and returns `UnaryResponse`.

#### unary_into

Executes a unary RPC, writing the decoded response message directly into `out` and
returning `(headers, trailers)`.

```js
// Error thrown by gRPC calls, servers, codecs, and transport operations.
+ union GrpcError {
    cancelled(String, String)
    unknown(String, String)
    invalid_argument(String, String)
    deadline_exceeded(String, String)
    not_found(String, String)
    already_exists(String, String)
    permission_denied(String, String)
    resource_exhausted(String, String)
    failed_precondition(String, String)
    aborted(String, String)
    out_of_range(String, String)
    unimplemented(String, String)
    internal(String, String)
    unavailable(String, String)
    data_loss(String, String)
    unauthenticated(String, String)

    // Returns the gRPC `StatusCode` represented by this error.
    + get code: StatusCode
    // Returns optional raw binary error details (`grpc-status-details-bin`), or `""`.
    + get details: String
    // Creates a `GrpcError` for `code`, `message`, and optional binary `details`. Passing `StatusCode.ok` produces `.unknown`.
    + static fn from_status(code: StatusCode, message: String (""), details: String ("")) GrpcError
    // Returns the human-readable error message.
    + get message: String
    // Decodes `google.rpc.Status` detail entries from `this.details` (`grpc-status-details-bin`). Returns an empty array when `this.details` is empty.
    + fn rich_details() Array[StatusDetail] !GrpcError
    + fn to_string() String
    // Returns a copy of this error with `details` encoded as a standard `google.rpc.Status` binary payload (`grpc-status-details-bin`).
    + fn with_rich_details(details: Array[StatusDetail]) GrpcError
}
```

### GrpcError

Error thrown by gRPC calls, servers, codecs, and transport operations.

Each variant corresponds to a non-OK gRPC status code and carries `(message, details)`
where `details` holds optional raw bytes (such as serialized `grpc-status-details-bin`).

#### code

Returns the gRPC `StatusCode` represented by this error.

#### details

Returns optional raw binary error details (`grpc-status-details-bin`), or `""`.

#### from_status

Creates a `GrpcError` for `code`, `message`, and optional binary `details`.
Passing `StatusCode.ok` produces `.unknown`.

#### message

Returns the human-readable error message.

#### rich_details

Decodes `google.rpc.Status` detail entries from `this.details` (`grpc-status-details-bin`).
Returns an empty array when `this.details` is empty.

#### with_rich_details

Returns a copy of this error with `details` encoded as a standard `google.rpc.Status`
binary payload (`grpc-status-details-bin`).

```js
// Pure-Valk gRPC server over HTTP/2 (`h2c` cleartext prior knowledge or TLS ALPN `h2`).
+ class GrpcServer {
    // Actual bound port once `bind()` or `start()` has been called.
    ~ bound_port: u16
    // Advertise deflate (zlib) compression support in `grpc-accept-encoding`.
    + enable_deflate: bool
    // Accept `application/grpc-web` and `application/grpc-web-text` requests in `handle_http` / `handle_http_direct`.
    + enable_grpc_web: bool
    // Advertise gzip compression support in `grpc-accept-encoding`.
    + enable_gzip: bool
    // Advertise zstd compression support in `grpc-accept-encoding`.
    + enable_zstd: bool
    // Listen host/address.
    + host: String
    // Idle connection timeout in milliseconds (0 disables idle timeout).
    + idle_timeout_ms: uint
    // Initial connection-level HTTP/2 receive flow-control window size in bytes.
    + initial_conn_window_size: u32
    // Initial per-stream HTTP/2 receive flow-control window size in bytes.
    + initial_window_size: u32
    // Server-initiated HTTP/2 keepalive PING interval in milliseconds (0 disables).
    + keepalive_time_ms: uint
    // Maximum wait for a keepalive PING ACK before closing the connection.
    + keepalive_timeout_ms: uint
    // Maximum concurrent HTTP/2 streams advertised per connection.
    + max_concurrent_streams: u32
    // Maximum HTTP/2 frame payload size advertised to peers (16384..16777215).
    + max_frame_size: u32
    // Maximum HPACK header list size in bytes.
    + max_header_list_size: uint
    // Maximum incoming message size in bytes.
    + max_recv_message_size: uint
    // Maximum outgoing message size in bytes.
    + max_send_message_size: uint
    // Configured port (`0` selects an ephemeral OS port).
    + port: u16
    // Socket write timeout in milliseconds.
    + write_timeout_ms: uint

    // Adds a stream interceptor (first added runs outermost).
    + fn add_stream_interceptor(interceptor: fn(ServerStream, fn(ServerStream)(!GrpcError))(!GrpcError)) void
    // Adds a unary interceptor (first added runs outermost).
    + fn add_unary_interceptor(interceptor: fn(CallContext, String, fn(CallContext, String)(String !GrpcError))(String !GrpcError)) void
    // Binds the TCP listening socket and returns the actual bound port.
    + fn bind() u16 !GrpcError
    // Runs one unary call and returns what to answer: the gRPC part of serving a unary RPC, without any HTTP library.
    + fn call_unary(call: local &UnaryCall) UnaryReply
    // Handles a unary gRPC-Web (`application/grpc-web` or `application/grpc-web-text`) request received through `valk.http.Server`, encoding trailers in a `0x80` body frame.
    + fn handle_grpc_web(request: Request) Response
    // The direct-handler form of `handle_grpc_web` for `valk.http` direct handlers.
    + fn handle_grpc_web_direct(request: &RequestView, response: ResponseWriter) void
    // Handles a unary gRPC request received through `valk.http.Server`, sharing its HTTP/2 listener alongside regular HTTP/WebSocket routes; see `call_unary`. When `enable_grpc_web` is true, also handles `application/grpc-web*` requests.
    + fn handle_http(request: Request) Response
    // The direct-handler form of `handle_http`, for a `valk.http` handler that gets a `&http.RequestView` and an `http.ResponseWriter`: the reply goes straight to the writer, without a `Response`.
    + fn handle_http_direct(request: &RequestView, response: ResponseWriter) void
    // Returns true if a handler is registered for `method`.
    + fn has_method(method: String) bool
    // Creates a new `GrpcServer` bound to `host` and `port` on `bind()` / `start()`.
    + static fn new(host: String ("127.0.0.1"), port: u16 (50051)) GrpcServer
    // Registers a bidirectional streaming RPC handler for `method`.
    + fn register_bidi_stream(method: String, handler: fn(ServerStream)(!GrpcError)) void
    // Registers a client-streaming RPC handler for `method`.
    + fn register_client_stream(method: String, handler: fn(ServerStream)(String !GrpcError)) void
    // Registers the standard `grpc.health.v1.Health` service (`Check` and `Watch`) on this server. Creates a new `HealthService` if `health` is `null` and returns the registered instance.
    + fn register_health_service(health: ?HealthService (null)) HealthService
    // Registers the standard gRPC Server Reflection service (`grpc.reflection.v1.ServerReflection` and `grpc.reflection.v1alpha.ServerReflection`) on this server.
    + fn register_reflection_service(reflection: ?ReflectionService (null)) ReflectionService
    // Registers a server-streaming RPC handler for `method`.
    + fn register_server_stream(method: String, handler: fn(CallContext, String, ServerStream)(!GrpcError)) void
    // Registers a unary RPC handler for `method` (e.g. `"/pkg.Service/Method"`).
    + fn register_unary(method: String, handler: fn(CallContext, String)(String !GrpcError)) void
    // Registers a zero-copy unary RPC handler that decodes from `&[u8]` and writes directly into `out`.
    + fn register_unary_into(method: String, handler: fn(CallContext, &[u8], ByteBuffer)(!GrpcError)) void
    // Returns all registered full gRPC method paths (e.g. `"/pkg.Service/Method"`).
    + fn registered_methods() Array[String]
    // Sets an optional fallback stream handler invoked for unregistered method paths (useful for transparent gRPC proxies and gateways). Pass `null` to restore `UNIMPLEMENTED`.
    + fn set_unknown_stream_handler(handler: ?fn(ServerStream)(!GrpcError)) void
    // Gracefully shuts down the server: stops accepting new connections, sends HTTP/2 `GOAWAY`, waits up to `timeout_ms` for in-flight RPCs to drain, and closes remaining connections.
    + fn shutdown(timeout_ms: uint (5000)) void
    // Binds (if not already bound) and serves incoming HTTP/2 gRPC connections until `shutdown()`.
    + fn start() void !GrpcError
    // Enables TLS with HTTP/2 ALPN (`h2`) using PEM certificate and key files.
    + fn tls(cert_file: String, key_file: String, min_version: TlsVersion (net.TlsVersion.tls_1_2)) void !GrpcError
    // Configures mutual TLS client certificate verification against `ca_file`.
    + fn tls_client_ca(ca_file: String, required: bool (true)) void !GrpcError
}
```

### GrpcServer

Pure-Valk gRPC server over HTTP/2 (`h2c` cleartext prior knowledge or TLS ALPN `h2`).

#### bound_port

Actual bound port once `bind()` or `start()` has been called.

#### enable_deflate

Advertise deflate (zlib) compression support in `grpc-accept-encoding`.

#### enable_grpc_web

Accept `application/grpc-web` and `application/grpc-web-text` requests in `handle_http` / `handle_http_direct`.

#### enable_gzip

Advertise gzip compression support in `grpc-accept-encoding`.

#### enable_zstd

Advertise zstd compression support in `grpc-accept-encoding`.

#### host

Listen host/address.

#### idle_timeout_ms

Idle connection timeout in milliseconds (0 disables idle timeout).

#### initial_conn_window_size

Initial connection-level HTTP/2 receive flow-control window size in bytes.

#### initial_window_size

Initial per-stream HTTP/2 receive flow-control window size in bytes.

#### keepalive_time_ms

Server-initiated HTTP/2 keepalive PING interval in milliseconds (0 disables).

#### keepalive_timeout_ms

Maximum wait for a keepalive PING ACK before closing the connection.

#### max_concurrent_streams

Maximum concurrent HTTP/2 streams advertised per connection.

#### max_frame_size

Maximum HTTP/2 frame payload size advertised to peers (16384..16777215).

#### max_header_list_size

Maximum HPACK header list size in bytes.

#### max_recv_message_size

Maximum incoming message size in bytes.

#### max_send_message_size

Maximum outgoing message size in bytes.

#### port

Configured port (`0` selects an ephemeral OS port).

#### write_timeout_ms

Socket write timeout in milliseconds.

#### add_stream_interceptor

Adds a stream interceptor (first added runs outermost).

#### add_unary_interceptor

Adds a unary interceptor (first added runs outermost).

#### bind

Binds the TCP listening socket and returns the actual bound port.

#### call_unary

Runs one unary call and returns what to answer: the gRPC part of serving a unary RPC,
without any HTTP library.

Applies gRPC framing, compression, deadlines, unary interceptors and status encoding.
`handle_http` wraps it for `valk.http`; another HTTP/2 or HTTP/3 server fills a
`UnaryCall` from its own request and sends the `UnaryReply`. Streaming RPCs require
`GrpcServer.start()`.

#### handle_grpc_web

Handles a unary gRPC-Web (`application/grpc-web` or `application/grpc-web-text`)
request received through `valk.http.Server`, encoding trailers in a `0x80` body frame.

#### handle_grpc_web_direct

The direct-handler form of `handle_grpc_web` for `valk.http` direct handlers.

#### handle_http

Handles a unary gRPC request received through `valk.http.Server`, sharing its
HTTP/2 listener alongside regular HTTP/WebSocket routes; see `call_unary`.
When `enable_grpc_web` is true, also handles `application/grpc-web*` requests.

#### handle_http_direct

The direct-handler form of `handle_http`, for a `valk.http` handler that gets a
`&http.RequestView` and an `http.ResponseWriter`: the reply goes straight to the
writer, without a `Response`.

#### has_method

Returns true if a handler is registered for `method`.

#### new

Creates a new `GrpcServer` bound to `host` and `port` on `bind()` / `start()`.

#### register_bidi_stream

Registers a bidirectional streaming RPC handler for `method`.

#### register_client_stream

Registers a client-streaming RPC handler for `method`.

#### register_health_service

Registers the standard `grpc.health.v1.Health` service (`Check` and `Watch`) on this server.
Creates a new `HealthService` if `health` is `null` and returns the registered instance.

#### register_reflection_service

Registers the standard gRPC Server Reflection service (`grpc.reflection.v1.ServerReflection`
and `grpc.reflection.v1alpha.ServerReflection`) on this server.

#### register_server_stream

Registers a server-streaming RPC handler for `method`.

#### register_unary

Registers a unary RPC handler for `method` (e.g. `"/pkg.Service/Method"`).

#### register_unary_into

Registers a zero-copy unary RPC handler that decodes from `&[u8]` and writes directly into `out`.

#### registered_methods

Returns all registered full gRPC method paths (e.g. `"/pkg.Service/Method"`).

#### set_unknown_stream_handler

Sets an optional fallback stream handler invoked for unregistered method paths
(useful for transparent gRPC proxies and gateways). Pass `null` to restore `UNIMPLEMENTED`.

#### shutdown

Gracefully shuts down the server: stops accepting new connections, sends HTTP/2 `GOAWAY`,
waits up to `timeout_ms` for in-flight RPCs to drain, and closes remaining connections.

#### start

Binds (if not already bound) and serves incoming HTTP/2 gRPC connections until `shutdown()`.

#### tls

Enables TLS with HTTP/2 ALPN (`h2`) using PEM certificate and key files.

#### tls_client_ca

Configures mutual TLS client certificate verification against `ca_file`.

```js
// Built-in implementation of the standard gRPC Health Checking protocol (`grpc.health.v1.Health`).
+ class HealthService {
    // Removes `service` from the health map so `Check` returns `NOT_FOUND` and `Watch` streams emit `HealthStatus.service_unknown`.
    + fn clear_serving_status(service: String) void
    // Returns the registered serving status for `service`, or `null` if unknown.
    + fn get_serving_status(service: String) ?HealthStatus
    // Creates a new `HealthService`. When `initial_serving` is true (default), sets the overall server health (`""`) to `HealthStatus.serving`.
    + static fn new(initial_serving: bool (true)) HealthService
    // Registers `/grpc.health.v1.Health/Check` and `/grpc.health.v1.Health/Watch` on `server`.
    + fn register(server: GrpcServer) void
    // Sets the serving status for `service` (use `""` for overall server health) and notifies any active `Watch` streams for that service.
    + fn set_serving_status(service: String, status: HealthStatus) void
    // Marks all registered services as `HealthStatus.not_serving` and notifies all watchers.
    + fn shutdown() void
}
```

### HealthService

Built-in implementation of the standard gRPC Health Checking protocol (`grpc.health.v1.Health`).

Supports both unary `Check` and server-streaming `Watch` with zero external dependencies,
compatible with Kubernetes gRPC health probes and load balancers.

#### clear_serving_status

Removes `service` from the health map so `Check` returns `NOT_FOUND` and `Watch`
streams emit `HealthStatus.service_unknown`.

#### get_serving_status

Returns the registered serving status for `service`, or `null` if unknown.

#### new

Creates a new `HealthService`. When `initial_serving` is true (default), sets the
overall server health (`""`) to `HealthStatus.serving`.

#### register

Registers `/grpc.health.v1.Health/Check` and `/grpc.health.v1.Health/Watch` on `server`.

#### set_serving_status

Sets the serving status for `service` (use `""` for overall server health) and notifies
any active `Watch` streams for that service.

#### shutdown

Marks all registered services as `HealthStatus.not_serving` and notifies all watchers.

```js
// Ordered gRPC metadata (headers or trailers) with lowercase ASCII keys.
+ class Metadata {
    // Appends a key/value entry without removing existing entries for `key`.
    + fn append(key: String, value: String) void
    // Appends a binary (`-bin`) metadata entry, base64-encoding `data`.
    + fn append_bin(key: String, data: local &[u8]) void
    // Removes all entries.
    + fn clear() void
    // Returns an independent copy of this metadata.
    + fn copy() Metadata
    // Returns the first value for `key`, or `null` when absent.
    + fn get(key: local &[u8]) ?String
    // Returns all values associated with `key` in insertion order.
    + fn get_all(key: local &[u8]) Array[String]
    // Returns all decoded binary values for a `-bin` key.
    + fn get_all_bin(key: String) Array[String] !GrpcError
    // Returns the decoded binary value for a `-bin` key, or `null` when absent.
    + fn get_bin(key: String) ?String !GrpcError
    // Returns true if at least one entry exists for `key`.
    + fn has(key: local &[u8]) bool
    // Total number of key/value entries (including repeated keys).
    + get length: uint
    // Creates an empty `Metadata` collection.
    + static fn new() Metadata
    // Removes all entries matching `key`.
    + fn remove(key: local &[u8]) void
    // Replaces all entries for `key` with a single `value`.
    + fn set(key: String, value: String) void
    // Sets a binary (`-bin`) metadata entry, base64-encoding `data` for wire transport. Automatically appends `-bin` to `key` if not already present.
    + fn set_bin(key: String, data: local &[u8]) void
}
```

### Metadata

Ordered gRPC metadata (headers or trailers) with lowercase ASCII keys.

Keys ending in `-bin` carry raw binary values encoded as base64 on the wire; use
`set_bin`, `append_bin`, `get_bin`, and `get_all_bin` for those entries.

#### append

Appends a key/value entry without removing existing entries for `key`.

#### append_bin

Appends a binary (`-bin`) metadata entry, base64-encoding `data`.

#### clear

Removes all entries.

#### copy

Returns an independent copy of this metadata.

#### get

Returns the first value for `key`, or `null` when absent.

#### get_all

Returns all values associated with `key` in insertion order.

#### get_all_bin

Returns all decoded binary values for a `-bin` key.

#### get_bin

Returns the decoded binary value for a `-bin` key, or `null` when absent.

#### has

Returns true if at least one entry exists for `key`.

#### length

Total number of key/value entries (including repeated keys).

#### new

Creates an empty `Metadata` collection.

#### remove

Removes all entries matching `key`.

#### set

Replaces all entries for `key` with a single `value`.

#### set_bin

Sets a binary (`-bin`) metadata entry, base64-encoding `data` for wire transport.
Automatically appends `-bin` to `key` if not already present.

```js
// Built-in implementation of the standard gRPC Server Reflection protocol (`grpc.reflection.v1.ServerReflection` and `grpc.reflection.v1alpha.ServerReflection`).
+ class ReflectionService {
    // Registers a serialized `google.protobuf.FileDescriptorProto` for reflection lookups. When `filename` or `symbols` are omitted, they are extracted automatically from the descriptor.
    + fn add_file_descriptor(descriptor_proto: String, filename: ?String (null), symbols: ?Array[String] (null)) void
    // Adds an explicit service name to `list_services` responses.
    + fn add_service(service_name: String) void
    // Returns the deduplicated list of service names advertised by this reflection service.
    + fn list_services() Array[String]
    // Creates a new `ReflectionService`.
    + static fn new() ReflectionService
    // Registers both `grpc.reflection.v1.ServerReflection/ServerReflectionInfo` and `grpc.reflection.v1alpha.ServerReflection/ServerReflectionInfo` on `server`.
    + fn register(server: GrpcServer) void
}
```

### ReflectionService

Built-in implementation of the standard gRPC Server Reflection protocol
(`grpc.reflection.v1.ServerReflection` and `grpc.reflection.v1alpha.ServerReflection`).

Automatically lists all services registered on the `GrpcServer`, and optionally serves
registered `FileDescriptorProto` binaries for `file_by_filename` and `file_containing_symbol`.

#### add_file_descriptor

Registers a serialized `google.protobuf.FileDescriptorProto` for reflection lookups.
When `filename` or `symbols` are omitted, they are extracted automatically from the descriptor.

#### add_service

Adds an explicit service name to `list_services` responses.

#### list_services

Returns the deduplicated list of service names advertised by this reflection service.

#### new

Creates a new `ReflectionService`.

#### register

Registers both `grpc.reflection.v1.ServerReflection/ServerReflectionInfo` and
`grpc.reflection.v1alpha.ServerReflection/ServerReflectionInfo` on `server`.

```js
// Retry configuration for unary client RPCs with exponential backoff and jitter.
+ class RetryPolicy {
    // Exponential multiplier applied to backoff after each retry attempt.
    + backoff_multiplier: float
    // Delay before the first retry in milliseconds.
    + initial_backoff_ms: uint
    // Symmetric random jitter factor in `0.0..=1.0` applied to backoff delays.
    + jitter: float
    // Maximum total attempts including the initial attempt (`<= 1` disables retries).
    + max_attempts: uint
    // Upper bound for backoff delay in milliseconds.
    + max_backoff_ms: uint
    // Status codes eligible for retry. When `null`, defaults to `UNAVAILABLE` and `RESOURCE_EXHAUSTED`.
    + retryable_codes: ?Array[StatusCode]

    // Computes the backoff delay in milliseconds for retry index `attempt` (0 = first retry).
    + fn backoff_ms(attempt: uint) uint
    // Returns true if `code` is retryable under this policy.
    + fn is_retryable(code: StatusCode) bool
}
```

### RetryPolicy

Retry configuration for unary client RPCs with exponential backoff and jitter.

#### backoff_multiplier

Exponential multiplier applied to backoff after each retry attempt.

#### initial_backoff_ms

Delay before the first retry in milliseconds.

#### jitter

Symmetric random jitter factor in `0.0..=1.0` applied to backoff delays.

#### max_attempts

Maximum total attempts including the initial attempt (`<= 1` disables retries).

#### max_backoff_ms

Upper bound for backoff delay in milliseconds.

#### retryable_codes

Status codes eligible for retry. When `null`, defaults to `UNAVAILABLE` and `RESOURCE_EXHAUSTED`.

#### backoff_ms

Computes the backoff delay in milliseconds for retry index `attempt` (0 = first retry).

#### is_retryable

Returns true if `code` is retryable under this policy.

```js
// Standard `google.rpc.Status` payload encoded in `grpc-status-details-bin`.
+ class RichStatus {
    // gRPC status code.
    + code: StatusCode
    // Attached structured error details (`google.protobuf.Any`).
    + details: Array[StatusDetail]
    // Human-readable error message.
    + message: String

    // Appends a structured detail entry.
    + fn add_detail(type_url: String, value: String) void
    // Decodes protobuf wire bytes of a `google.rpc.Status` message.
    + static fn decode(data: local &[u8]) RichStatus !GrpcError
    // Encodes this `google.rpc.Status` message to protobuf wire bytes.
    + fn encode() String
    // Encodes this `google.rpc.Status` message into `out`, returning bytes written.
    + fn encode_into(out: ByteBuffer) uint
    // Converts this `RichStatus` into a `GrpcError` with `details` populated.
    + fn to_error() GrpcError
}
```

### RichStatus

Standard `google.rpc.Status` payload encoded in `grpc-status-details-bin`.

#### code

gRPC status code.

#### details

Attached structured error details (`google.protobuf.Any`).

#### message

Human-readable error message.

#### add_detail

Appends a structured detail entry.

#### decode

Decodes protobuf wire bytes of a `google.rpc.Status` message.

#### encode

Encodes this `google.rpc.Status` message to protobuf wire bytes.

#### encode_into

Encodes this `google.rpc.Status` message into `out`, returning bytes written.

#### to_error

Converts this `RichStatus` into a `GrpcError` with `details` populated.

```js
// Server-side stream handle for reading request messages and sending response messages.
+ class ServerStream {
    // Metadata, deadline, and response header/trailer state for this RPC.
    ~ ctx: CallContext

    // Returns true if the client cancelled the stream or the connection closed.
    + fn is_cancelled() bool
    // Receives the next length-prefixed request message, or `null` when the client closes its send side.
    + fn recv() ?String !GrpcError
    // Receives the next length-prefixed request message directly into `out`, returning `true` when a message was written or `false` on clean client EOF.
    + fn recv_into(out: ByteBuffer) bool !GrpcError
    // Sends one length-prefixed response message to the client.
    + fn send(payload: local &[u8]) void !GrpcError
    // Sends initial response headers explicitly before sending any response message.
    + fn send_header(headers: ?Metadata (null)) void !GrpcError
    // Sets a trailing metadata header sent when the RPC completes.
    + fn set_trailer(key: String, value: String) void
    // Returns the outgoing response trailers collection.
    + fn trailers() Metadata
}
```

### ServerStream

Server-side stream handle for reading request messages and sending response messages.

#### ctx

Metadata, deadline, and response header/trailer state for this RPC.

#### is_cancelled

Returns true if the client cancelled the stream or the connection closed.

#### recv

Receives the next length-prefixed request message, or `null` when the client closes its send side.

#### recv_into

Receives the next length-prefixed request message directly into `out`, returning
`true` when a message was written or `false` on clean client EOF.

#### send

Sends one length-prefixed response message to the client.

#### send_header

Sends initial response headers explicitly before sending any response message.

#### set_trailer

Sets a trailing metadata header sent when the RPC completes.

#### trailers

Returns the outgoing response trailers collection.

```js
// A typed error detail entry (`google.protobuf.Any`) carried inside `google.rpc.Status`.
+ struct StatusDetail {
    // Type URL identifying the protobuf message in `value` (e.g. `"type.googleapis.com/google.rpc.ErrorInfo"`).
    + type_url: String
    // Serialized protobuf wire bytes for the detail payload.
    + value: String
}
```

### StatusDetail

A typed error detail entry (`google.protobuf.Any`) carried inside `google.rpc.Status`.

#### type_url

Type URL identifying the protobuf message in `value` (e.g. `"type.googleapis.com/google.rpc.ErrorInfo"`).

#### value

Serialized protobuf wire bytes for the detail payload.

```js
// Typed wrapper over `ClientStream` for `valk-protobuf` request/response messages.
+ class TypedClientStream[Req, Res] {
    + raw: ClientStream

    // Cancels the stream.
    + fn cancel() void
    // Half-closes the client send direction (`END_STREAM`).
    + fn close_send() void !GrpcError
    // Closes send side and reads the single `Res` message (for client-streaming RPCs).
    + fn finish() Res !GrpcError
    // Waits for and returns initial response headers.
    + fn headers() Metadata !GrpcError
    + static fn new(raw: ClientStream) TypedClientStream[Req, Res]
    // Receives and decodes the next `Res` message, or `null` on clean OK EOF.
    + fn recv() ?Res !GrpcError
    // Encodes and sends a `Req` message to the server.
    + fn send(msg: Req) void !GrpcError
    // Returns response trailers after stream completion.
    + fn trailers() Metadata
}
```

### TypedClientStream

Typed wrapper over `ClientStream` for `valk-protobuf` request/response messages.

#### cancel

Cancels the stream.

#### close_send

Half-closes the client send direction (`END_STREAM`).

#### finish

Closes send side and reads the single `Res` message (for client-streaming RPCs).

#### headers

Waits for and returns initial response headers.

#### recv

Receives and decodes the next `Res` message, or `null` on clean OK EOF.

#### send

Encodes and sends a `Req` message to the server.

#### trailers

Returns response trailers after stream completion.

```js
// Typed wrapper over `ServerStream` for `valk-protobuf` request/response messages.
+ class TypedServerStream[Req, Res] {
    + raw: ServerStream

    // Returns the call context (metadata, deadline, response headers/trailers).
    + fn context() CallContext
    // Returns true if the stream was cancelled or the connection closed.
    + fn is_cancelled() bool
    + static fn new(raw: ServerStream) TypedServerStream[Req, Res]
    // Receives and decodes the next `Req` message, or `null` at client EOF.
    + fn recv() ?Req !GrpcError
    // Encodes and sends a `Res` message to the client.
    + fn send(msg: Res) void !GrpcError
    // Explicitly sends initial response headers before sending messages.
    + fn send_header(headers: ?Metadata (null)) void !GrpcError
    // Sets a response trailer.
    + fn set_trailer(key: String, value: String) void
    // Returns the response trailers collection.
    + fn trailers() Metadata
}
```

### TypedServerStream

Typed wrapper over `ServerStream` for `valk-protobuf` request/response messages.

#### context

Returns the call context (metadata, deadline, response headers/trailers).

#### is_cancelled

Returns true if the stream was cancelled or the connection closed.

#### recv

Receives and decodes the next `Req` message, or `null` at client EOF.

#### send

Encodes and sends a `Res` message to the client.

#### send_header

Explicitly sends initial response headers before sending messages.

#### set_trailer

Sets a response trailer.

#### trailers

Returns the response trailers collection.

```js
// Typed result of a unary `valk-protobuf` gRPC client call, including response headers and trailers.
+ class TypedUnaryResponse[Res] {
    // Initial response metadata received from the server.
    + headers: Metadata
    // Decoded response message.
    + message: Res
    // Trailing response metadata received from the server.
    + trailers: Metadata
}
```

### TypedUnaryResponse

Typed result of a unary `valk-protobuf` gRPC client call, including response headers and trailers.

#### headers

Initial response metadata received from the server.

#### message

Decoded response message.

#### trailers

Trailing response metadata received from the server.

```js
// One unary gRPC call as an HTTP/2 or HTTP/3 server received it; the input of `GrpcServer.call_unary`.
+ struct UnaryCall {
    // The `grpc-accept-encoding` request header; empty when absent.
    + accept_encoding: String
    // The `:authority` (or `Host`) of the request, for `CallContext.authority`.
    + authority: String
    // The request body: one length-prefixed gRPC message, or empty.
    + body: String
    // The `grpc-encoding` request header; empty when absent.
    + encoding: String
    // The other request headers, for `CallContext.metadata`.
    + metadata: ?Metadata
    // The request path, such as `/pkg.Service/Method`.
    + path: String
    // The client's address, for `CallContext.peer_address`.
    + peer_address: String
    // The `grpc-timeout` request header; empty when absent.
    + timeout: String
}
```

### UnaryCall

One unary gRPC call as an HTTP/2 or HTTP/3 server received it; the input of
`GrpcServer.call_unary`.

Fill it from the request of any HTTP library. The server must have checked that the
method is `POST` and the content type starts with `application/grpc`.

#### accept_encoding

The `grpc-accept-encoding` request header; empty when absent.

#### authority

The `:authority` (or `Host`) of the request, for `CallContext.authority`.

#### body

The request body: one length-prefixed gRPC message, or empty.

#### encoding

The `grpc-encoding` request header; empty when absent.

#### metadata

The other request headers, for `CallContext.metadata`.

#### path

The request path, such as `/pkg.Service/Method`.

#### peer_address

The client's address, for `CallContext.peer_address`.

#### timeout

The `grpc-timeout` request header; empty when absent.

```js
// The answer to a unary call; the output of `GrpcServer.call_unary`.
+ struct UnaryReply {
    // The framed response message; empty when the call failed.
    + body: String
    // The compression of `body`.
    + compression: Compression
    // The binary error details of a failed call.
    + details: String
    // The error message of a failed call.
    + message: String
    // The status of the call; `ok` when it succeeded.
    + status: StatusCode

    // Returns the response headers to send before the body.
    + fn headers() Metadata
    // Returns the trailers to send after the body: the gRPC status and what the handler set.
    + fn trailers() Metadata
}
```

### UnaryReply

The answer to a unary call; the output of `GrpcServer.call_unary`.

Send it as a `200` response with content type `application/grpc`: `headers()` as
response headers, `body` as the body and `trailers()` as trailers.

#### body

The framed response message; empty when the call failed.

#### compression

The compression of `body`.

#### details

The binary error details of a failed call.

#### message

The error message of a failed call.

#### status

The status of the call; `ok` when it succeeded.

#### headers

Returns the response headers to send before the body.

#### trailers

Returns the trailers to send after the body: the gRPC status and what the handler set.

```js
// Raw result of a unary gRPC client call, including response headers and trailers.
+ class UnaryResponse {
    // Raw decoded response message bytes (e.g. protobuf wire bytes).
    + body: String
    // Initial response metadata received from the server.
    + headers: Metadata
    // Trailing response metadata received from the server.
    + trailers: Metadata
}
```

### UnaryResponse

Raw result of a unary gRPC client call, including response headers and trailers.

#### body

Raw decoded response message bytes (e.g. protobuf wire bytes).

#### headers

Initial response metadata received from the server.

#### trailers

Trailing response metadata received from the server.

# giong 1.3 documentation

> v1.3.0 · https://giong.run/docs/1.3/

Every crate's README and the guides as they were released in v1.3.0, for code that depends on giong 1.3. The API reference is on docs.rs at the same version.

- [giong](https://giong.run/docs/1.3/giong.md): The runtime: TCP, UDP, Unix sockets, files, timers, DNS, channels and graceful shutdown.
- [giong-http](https://giong.run/docs/1.3/giong-http.md): A small, strict HTTP/1.1, HTTP/2 and HTTP/3 server with one async handler, and a client that speaks all three.
- [giong-tls](https://giong.run/docs/1.3/giong-tls.md): TLS 1.2 and 1.3 for servers and clients on rustls' handshake, with its own TLS 1.3 record layer and its own ML-KEM, ML-DSA, X25519 and P-384. No OpenSSL.
- [giong-proto](https://giong.run/docs/1.3/giong-proto.md): Protocol Buffers decoded as views over the receive buffer. Strings, bytes, repeated fields and maps borrow from the input; encoding writes message structs whose fields borrow too.
- [giong-quic](https://giong.run/docs/1.3/giong-quic.md): QUIC (RFC 9000) on giong's UDP sockets, one endpoint per worker, with TLS 1.3 from rustls. It carries giong-http's HTTP/3 server and client.
- [giong-grpc](https://giong.run/docs/1.3/giong-grpc.md): gRPC servers and clients on giong-http's HTTP/2. Messages are read as giong-proto views without copies.
- [giong-grpc-build](https://giong.run/docs/1.3/giong-grpc-build.md): Generates giong-proto messages and, for each service, a trait, a server and a client from .proto files in build.rs. Parsed in Rust: no protoc to install.
- [giong-postgres](https://giong.run/docs/1.3/giong-postgres.md): A PostgreSQL client and pool. The statements of every task pipeline over a few connections.
- [giong-mysql](https://giong.run/docs/1.3/giong-mysql.md): A client and pool for MySQL 8 and MariaDB 10.6 or newer, built the same way as giong-postgres.
- [giong-redis](https://giong.run/docs/1.3/giong-redis.md): A Redis client and pool on RESP3. The commands of every task pipeline over one connection.
- [giong-web](https://giong.run/docs/1.3/giong-web.md): A router, middleware, JSON and HTML forms on giong-http. Handlers are plain async fns; every error is a coded problem+json answer.
- [giong-mcp](https://giong.run/docs/1.3/giong-mcp.md): A read-only MCP server that lets an AI agent look inside a running service: which task blocks a worker, which line spawned the tasks that leak, how full the pools are.
- [giong-compat](https://giong.run/docs/1.3/giong-compat.md): AsyncRead, AsyncWrite and AsyncBufRead from Tokio and futures-io for giong's streams, so protocol crates that take a stream run on giong with no Tokio runtime.
- [Deployment](https://giong.run/docs/1.3/deployment.md): io_uring in Docker, Docker Compose and Kubernetes, the locked-memory limit, kernel quirks, restarting on the same port.
- [Stability](https://giong.run/docs/1.3/stability.md): What the 1.x promise covers: the API and its documented behaviour, error codes, environment variables, the minimum Rust version and the kernels.
- [Error codes](https://giong.run/docs/1.3/errors.md): Every GIONG-E code: what went wrong and how to fix it.

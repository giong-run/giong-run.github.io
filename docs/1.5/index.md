# giong 1.5 documentation

> v1.5.7 · https://giong.run/docs/1.5/

Every crate's README and the guides as they were released in v1.5.7, for code that depends on giong 1.5. The API reference is on docs.rs at the same version.

- [Best practices](https://giong.run/docs/1.5/best-practices.md): How to build a service on giong that is correct the first time, fast without tuning and easy to run: the shape of a service, state, blocking, timeouts, databases, deployment, tests.
- [giong](https://giong.run/docs/1.5/giong.md): The runtime: TCP, UDP, Unix sockets, files, timers, DNS, channels and graceful shutdown.
- [giong-http](https://giong.run/docs/1.5/giong-http.md): A small, strict HTTP/1.1, HTTP/2 and HTTP/3 server with one async handler, and a client that speaks all three.
- [giong-tls](https://giong.run/docs/1.5/giong-tls.md): TLS 1.2 and 1.3 for servers and clients on rustls' handshake, with its own TLS 1.3 record layer and its own ML-KEM, ML-DSA, X25519 and P-384. No OpenSSL.
- [giong-proto](https://giong.run/docs/1.5/giong-proto.md): Protocol Buffers decoded as views over the receive buffer. Strings, bytes, repeated fields and maps borrow from the input; encoding writes message structs whose fields borrow too.
- [giong-quic](https://giong.run/docs/1.5/giong-quic.md): QUIC (RFC 9000) on giong's UDP sockets, one endpoint per worker, with TLS 1.3 from rustls. It carries giong-http's HTTP/3 server and client.
- [giong-grpc](https://giong.run/docs/1.5/giong-grpc.md): gRPC servers and clients on giong-http's HTTP/2. Messages are read as giong-proto views without copies.
- [giong-grpc-build](https://giong.run/docs/1.5/giong-grpc-build.md): Generates giong-proto messages and, for each service, a trait, a server and a client from .proto files in build.rs. Parsed in Rust: no protoc to install.
- [giong-postgres](https://giong.run/docs/1.5/giong-postgres.md): A PostgreSQL client and pool. The statements of every task pipeline over a few connections.
- [giong-mysql](https://giong.run/docs/1.5/giong-mysql.md): A client and pool for MySQL 8 and MariaDB 10.6 or newer, built the same way as giong-postgres.
- [giong-redis](https://giong.run/docs/1.5/giong-redis.md): A Redis client and pool on RESP3. The commands of every task pipeline over one connection.
- [giong-web](https://giong.run/docs/1.5/giong-web.md): A router, middleware, JSON and HTML forms on giong-http. Handlers are plain async fns; every error is a coded problem+json answer.
- [giong-mcp](https://giong.run/docs/1.5/giong-mcp.md): A read-only MCP server that lets an AI agent look inside a running service: which task blocks a worker, which line spawned the tasks that leak, how full the pools are.
- [Dev kit overview](https://giong.run/docs/1.5/cli.md): The giong command: start a project, run it with a restart on every save, check it, test it and ship it. One small binary; every command answers people in text and agents in JSON with --json.
- [giong new](https://giong.run/docs/1.5/cli/new.md): Start a project from a template (web, gRPC or worker) that builds, lints and passes its tests at once.
- [giong ai init](https://giong.run/docs/1.5/cli/ai.md): Teach the project to coding agents: AGENTS.md, CLAUDE.md, Cursor rules, the skill and .mcp.json.
- [giong dev](https://giong.run/docs/1.5/cli/dev.md): Build, run and restart on every save; a new build takes over without refusing a request. One runner per project, also in the background.
- [giong check](https://giong.run/docs/1.5/cli/check.md): Compiler errors, clippy and giong's own checks (blocking calls, host names, borrows across .await) in one report.
- [giong fix](https://giong.run/docs/1.5/cli/fix.md): Apply the fixes that need no judgement, whole or not at all.
- [giong test](https://giong.run/docs/1.5/cli/test.md): Run the tests with .env, on io_uring and on epoll, with a time limit.
- [giong doctor](https://giong.run/docs/1.5/cli/doctor.md): Is this machine and this project ready: toolchain, kernel, io_uring, limits, ports, disk.
- [giong db](https://giong.run/docs/1.5/cli/db.md): A development PostgreSQL, MySQL or Redis in a container, and forward-only SQL migrations.
- [giong env](https://giong.run/docs/1.5/cli/env.md): Where each setting comes from, what is missing, secrets masked.
- [giong routes and giong openapi](https://giong.run/docs/1.5/cli/routes.md): The routes the running service serves, and an OpenAPI 3.1 document made from them.
- [giong record](https://giong.run/docs/1.5/cli/record.md): Turn real requests into test cases, with secrets kept out of the files, and replay them.
- [giong dashboard](https://giong.run/docs/1.5/cli/dashboard.md): One page on localhost: build state, live requests, routes, workers, pools and warnings.
- [giong top](https://giong.run/docs/1.5/cli/top.md): The running service seen from inside: workers, tasks, memory, pools, warnings.
- [giong bench](https://giong.run/docs/1.5/cli/bench.md): Load at a fixed rate without coordinated omission, and compare a change against a branch.
- [giong image](https://giong.run/docs/1.5/cli/image.md): An OCI image of the service without Docker or a Dockerfile.
- [giong upgrade](https://giong.run/docs/1.5/cli/upgrade.md): Move every giong crate of a project to the newest release in one step, or put it all back; --self renews the command.
- [giong clean](https://giong.run/docs/1.5/cli/clean.md): Free the disk old builds take, keeping what the next build needs.
- [giong cache](https://giong.run/docs/1.5/cli/cache.md): The build store that projects on one machine share: its size, what is in it, and a limit.
- [giong mcp](https://giong.run/docs/1.5/cli/mcp.md): giong's commands as tools for coding agents over MCP, read-only unless allowed.
- [giong-compat](https://giong.run/docs/1.5/giong-compat.md): AsyncRead, AsyncWrite and AsyncBufRead from Tokio and futures-io for giong's streams, so protocol crates that take a stream run on giong with no Tokio runtime.
- [Build with a coding agent](https://giong.run/docs/1.5/guides/coding-agents.md): Set a project up for an agent once, then the loop it follows: one runner, checks in JSON, tools over MCP, and the docs as Markdown.
- [Safe defaults of the dev kit](https://giong.run/docs/1.5/guides/safe-defaults.md): What the giong command keeps safe by default: loopback only, a dashboard token, secrets out of recordings, read-only agents, development code out of production.
- [Use a database](https://giong.run/docs/1.5/guides/database.md): A development database in one command, forward-only migrations, and one pool per worker.
- [Test a service](https://giong.run/docs/1.5/guides/testing.md): Async unit tests, handler tests without a socket, recorded requests replayed, and giong test on both drivers.
- [Ship a service](https://giong.run/docs/1.5/guides/ship.md): Measure the change, build an image without Docker, and the few settings production needs.
- [Coming from Tokio](https://giong.run/docs/1.5/guides/from-tokio.md): The runtime model, Tokio's names in giong, and the giong crate for each job.
- [Deployment](https://giong.run/docs/1.5/deployment.md): io_uring in Docker, Docker Compose and Kubernetes, the locked-memory limit, kernel quirks, restarting on the same port.
- [Stability](https://giong.run/docs/1.5/stability.md): What the 1.x promise covers: the API and its documented behaviour, error codes, environment variables, the minimum Rust version and the kernels.
- [Benchmark tables](https://giong.run/docs/1.5/benchmark-tables.md): Every benchmark with its method, machine and raw output, losses next to wins.
- [Error codes](https://giong.run/docs/1.5/errors.md): Every GIONG-E code: what went wrong and how to fix it.

# Dev kit overview

> giong 1.6.45 · https://giong.run/docs/cli/ · source: https://github.com/giong-run/Giong/blob/v1.6.45/giong-cli/README.md

The `giong` command: start, run, check and ship services on the [Gióng](https://github.com/giong-run/Giong) async runtime. One small binary (the standard library, giong-json, and libc on Unix), the same on Linux, macOS and Windows.

```sh
curl -fsSL https://giong.run/install.sh | sh                 # Linux, macOS
powershell -c "irm https://giong.run/install.ps1 | iex"     # Windows
cargo install giong-cli --locked                            # anywhere Rust runs
```

The install scripts download the prebuilt binary of the latest release from GitHub, check its SHA-256 and put it in `~/.giong/bin` (`%USERPROFILE%\.giong\bin` on Windows) without asking for root; where no binary is published they build it with cargo. `GIONG_VERSION=1.5.0` picks a version, `GIONG_INSTALL=/path` another folder, `GIONG_DOWNLOAD_URL` a mirror of the release downloads.

Each release archive, and the binary in it, has a signed [build provenance attestation](https://docs.github.com/en/actions/security-guides/using-artifact-attestations-to-establish-provenance-for-builds) saying which workflow built it from which commit, and a CycloneDX SBOM (`giong-<version>-<target>.cdx.json` on the Release) listing every crate compiled in. With the GitHub CLI, check an installed command or a downloaded archive:

```sh
gh attestation verify ~/.giong/bin/giong --repo giong-run/Giong \
  --signer-workflow giong-run/Giong/.github/workflows/release.yml
```

The binary also carries that list of crates itself ([cargo auditable](https://github.com/rust-secure-code/cargo-auditable), a few hundred bytes), so `cargo audit bin ~/.giong/bin/giong`, Trivy, Grype or osv-scanner can check it for known advisories. Then:

```sh
giong new api    # a users API on SQLite that builds and passes its tests now, nothing to install
giong doctor     # is this machine (and project) ready?
giong dev --background  # build, run on localhost and rebuild on every save; returns once it serves
giong dev status        # what runs, where, and how the last build went (logs, restart, stop: the same way)
giong dev wait          # after an edit: returns once the files as they are now serve, or with the error
giong add redis  # put PostgreSQL, MySQL or Redis into the project you have
giong check      # compiler errors, clippy and giong's own checks in one report
giong upgrade    # move the project (and this command) to the newest giong release
```

## Commands

| Command | What it does |
|---|---|
| [`giong new`](https://giong.run/docs/cli/new.md) | Start a project from a template (web, gRPC or worker) that builds, lints and passes its tests at once. |
| [`giong add`](https://giong.run/docs/cli/add.md) | Put PostgreSQL, MySQL or Redis into the project you have: the crate, the variable, the files, and the lines for your code. |
| [`giong ai init`](https://giong.run/docs/cli/ai.md) | Teach the project to coding agents: `AGENTS.md`, `CLAUDE.md`, Cursor rules, the skill and `.mcp.json`. |
| [`giong dev`](https://giong.run/docs/cli/dev.md) | Build, run and restart on every save; a new build takes over without refusing a request. One runner per project, also in the background. |
| [`giong check`](https://giong.run/docs/cli/check.md) | Compiler errors, clippy and giong's own checks (blocking calls, host names, borrows across `.await`) in one report. |
| [`giong fix`](https://giong.run/docs/cli/fix.md) | Apply the fixes that need no judgement, whole or not at all. |
| [`giong test`](https://giong.run/docs/cli/test.md) | Run the tests with `.env`, on io_uring and on epoll, with a time limit. |
| [`giong doctor`](https://giong.run/docs/cli/doctor.md) | Is this machine and this project ready: toolchain, kernel, io_uring, limits, ports, disk. |
| [`giong db`](https://giong.run/docs/cli/db.md) | A development PostgreSQL, MySQL or Redis in a container, and forward-only SQL migrations. |
| [`giong env`](https://giong.run/docs/cli/env.md) | Where each setting comes from, what is missing, secrets masked. |
| [`giong routes and giong openapi`](https://giong.run/docs/cli/routes.md) | The routes the running service serves, and an OpenAPI 3.1 document made from them. |
| [`giong record`](https://giong.run/docs/cli/record.md) | Turn real requests into test cases, with secrets kept out of the files, and replay them. |
| [`giong dashboard`](https://giong.run/docs/cli/dashboard.md) | One page on localhost: build state, live requests, routes, workers, pools and warnings. |
| [`giong top`](https://giong.run/docs/cli/top.md) | The running service seen from inside: workers, tasks, memory, pools, warnings. |
| [`giong bench`](https://giong.run/docs/cli/bench.md) | Load at a fixed rate without coordinated omission, and compare a change against a branch. |
| [`giong image`](https://giong.run/docs/cli/image.md) | An OCI image of the service without Docker or a Dockerfile. |
| [`giong serve and giong gateway`](https://giong.run/docs/cli/serve.md) | A local model for your agents in one command, or `giong-gateway` in front of several engines. |
| [`giong upgrade`](https://giong.run/docs/cli/upgrade.md) | Move every giong crate of a project to the newest release in one step, or put it all back; `--self` renews the command. |
| [`giong clean`](https://giong.run/docs/cli/clean.md) | Free the disk old builds take, keeping what the next build needs. |
| [`giong cache`](https://giong.run/docs/cli/cache.md) | The build store that projects on one machine share: its size, what is in it, and a limit. |
| [`giong sandbox check`](https://giong.run/docs/cli/sandbox.md) | What the service may touch: compare the effects a test run learned with the manifest you committed. |
| [`giong mcp`](https://giong.run/docs/cli/mcp.md) | giong's commands as tools for coding agents over MCP, read-only unless allowed. |

## One shape for every command

`giong --help` (`-h`) lists the commands, `giong <command> --help` tells how to use one, and `giong --version` (`-V`) which release this is. Every command prints text for people, or one JSON document with `--json` for agents and scripts. Every problem it reports is a finding with a code, a severity, the place in the source when there is one, the cause and the fix:

```json
{"command": "check", "version": "1.5.0", "ok": true,
 "findings": [{"code": "GIONG-E5006", "severity": "warning",
               "title": "std::fs blocks the worker inside an async function", "detail": "...", "fix": "...",
               "url": "https://github.com/giong-run/Giong/blob/v1.5.0/docs/errors/E5006.md",
               "file": "src/main.rs", "line": 14, "column": 19, "fixable": false}],
 "data": {"tool": "cargo clippy", "took_ms": 812}}
```

The exit status is 0 when nothing is wrong, 1 when a finding is an error, and 2 when the command could not do its job at all (no project here, cargo missing). `giong explain GIONG-E5006` prints the page of any giong error code, of the runtime, every giong crate or this command, without the network; a code written without `GIONG-` that giong has no page for, such as the compiler's `E0425`, is explained by `rustc --explain`. Fields of the JSON document are only ever added, never renamed.

## The build sandbox

```sh
giong check --sandbox
giong check --no-sandbox
```

A build runs programs that strangers wrote: the build script (`build.rs`) of every dependency, and every procedural macro, which runs inside the compiler. In the sandbox they have no network, see neither your home directory nor the `.env` files of your project nor variables that look like secrets, and write only their own output. One that asks for such a thing fails the build with `GIONG-E5089`, which names the crate and what it asked for, also when the crate hid that. A build script that fails over a variable or a file that it did not get has that beside its own error. Of the variables that `giong test` takes from `.env`, those that look like secrets reach no crate, and the others only your own crates and the macros they use. The sandbox needs Linux 5.19 or newer on x86-64 or arm64, and neither root nor a container; `giong doctor` says whether it works here, and has an error when it is asked for and does not.

It is off unless something switches it on, and the first of these that says anything decides:

1. `--sandbox` or `--no-sandbox`, on `giong check`, `test`, `dev`, `fix`, `bench` and `image`;
2. `GIONG_BUILD_SANDBOX`, for a machine or a CI job: `1`, `on`, `true` or `yes`, and `0`, `off`, `false` or `no`;
3. the project's line in `Cargo.toml`, for everyone who works on it.

```toml
[package.metadata.giong]
build-sandbox = true
```

In a workspace the line goes under `[workspace.metadata.giong]` in the workspace's `Cargo.toml`; a member's own is not read, and giong says so. `giong new` writes the line switched on where the sandbox works. Elsewhere, and in a member of a workspace, the line is a comment, and giong says why. `giong upgrade` follows the variable and the line when it checks that the project still builds.

One `giong dev` builds one way: `giong dev --background` that asks for another way than the one that runs ends with `GIONG-E5022`, and `giong dev status` says which it is. A changed line counts from the next build on. While cargo cannot read `Cargo.toml`, nothing is built.

A build that cannot be in the sandbox then fails with `GIONG-E5052` rather than run outside it. On macOS and Windows, which have no sandbox yet, a project's line is not a reason to fail: the build goes on without it and says so on standard error. The JSON document of a command that builds has `build_sandbox`: `on`, `by` (`flag`, `variable`, `project` or `null`) and `notes`.

What it does not do:

- The program that comes out is not sandboxed, and neither are the tests while they run: a hostile crate's code runs there as you. The sandbox stops what happens at build time only.
- It does not hide the rest of the project from your own crates and the macros they use: a `.env` in a directory without a `Cargo.toml`, or a token that a checkout left in `.git/config`. They cannot send it while the project is built, but a macro can put it into the program.
- `cargo build`, `cargo test`, an editor's rust-analyzer and the project's Dockerfile do not go through giong, so they build without it. cargo then takes what they built as it is: `cargo clean` before the first build in the sandbox has everything built in it.
- There is no exception for a single crate: one that has to download something in its build script needs `--no-sandbox`, which is for the whole build.
- `giong dev --warm` and cross builds with zig are not covered and refuse to run with it, and so does `giong upgrade` where it would build the `giong` command itself with `cargo install` while `GIONG_BUILD_SANDBOX` is on. `sccache` does not work inside it.
- `giong fix` shows the compiler's suggestions instead of applying them when procedural macros of others ran in that compiler, since a macro can write one (`GIONG-E5082`). Most projects that use serde's derive are such a project; `giong fix --no-sandbox` applies them.

How it works, what it was tested against and what it costs: [docs/design/build-sandbox.md](https://github.com/giong-run/Giong/blob/v1.6.45/docs/design/build-sandbox.md).

## Error codes

The command reports `GIONG-E5000` to `GIONG-E5099`; each has a page in [docs/errors](https://github.com/giong-run/Giong/blob/main/docs/errors/README.md) and in `giong explain`. Its findings can also carry the runtime's own codes, such as `GIONG-E0001` when io_uring is blocked.

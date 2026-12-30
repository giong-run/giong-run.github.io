# giong mcp

> giong 1.6.44 · https://giong.run/docs/cli/mcp/ · source: https://github.com/giong-run/Giong/blob/v1.6.44/giong-cli/README.md#giong-mcp

```sh
claude mcp add giong -- giong mcp
```

Serves giong's commands as tools to coding agents over the Model Context Protocol on standard input and output, each answering with the command's JSON document. The tools only read unless the server is started with `giong mcp --allow-writes`, which adds what changes the project but can be undone (`fix`, `clean`, `env init`, `db up`, ...); what destroys data or reveals secrets (`db reset`, `db down`, `clean --all`, `env get`, `--reveal`, `image --push`) is never a tool. Neither is `test`, which runs the project's own code (an agent runs `giong test` in its shell, where the person approves it), nor `new`, `add`, `ai`, `gateway`, `dashboard`, `serve`, `help` and `version`. `upgrade` is a tool with `--dry-run` (read-only) and, with `--allow-writes`, without it; `--self` never is. `dev` is a tool for `status`, `wait` and `logs` (read-only; not `logs --follow`, which does not return) and, with `--allow-writes`, `--background` and `stop`; `dev_status` reads `.giong/dev.json` as it is.

It speaks MCP 2026-07-28, where every request names its version and there is no handshake, and the versions that begin with `initialize`: 2025-06-18, 2025-03-26 and 2024-11-05.

The tools take named parameters: each command's flags by name (`{"dry-run": true}`, `{"lines": 100}`), `explain` its `code` (`{"code": "GIONG-E5009"}`), and `dev`, `db`, `env`, `record` and `cache` their subcommand as `action` (`dev`: `status`, `logs`, `stop`, `wait`; `db`: `up`, `down`, `status`, `new`, `migrate`, `reset`; `env`: `show`, `check`, `init`, `get`; `record`: `list`, `show`, `save`, `replay`; `cache`: `status`, `share`, `fill`, `gc`) with what follows it named: `name` for `db new`, `exchanges` for `record show` and `save`, `dirs` for `cache share`. An action the policy above refuses is still refused. `words`, the array of words after the command that the tools took before, is still accepted alone but deprecated; given with the named parameters it is a usage error (`GIONG-E5000` in the error's `data.code`). Commands without named parameters (`bench`'s URL, `clean`'s directories, `sandbox`) take their words as `words`.

Each tool's description is the command's summary and what the tool may do, so the tool list costs an agent about 16 KB of context (20 KB with `--allow-writes`). The usage is behind `giong <command> --help`, and a call with arguments the tool does not take is refused with JSON-RPC's invalid params (-32602) and the command's usage in the error's `data.usage`.

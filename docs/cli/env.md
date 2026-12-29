# giong env

> giong 1.6.42 · https://giong.run/docs/cli/env/ · source: https://github.com/giong-run/Giong/blob/v1.6.42/giong-cli/README.md#giong-env

```sh
giong env [show|check|init|get <KEY>]
```

The service's configuration comes from the environment only; `.env` is for development. `show` lists every key of `.env.example`, `.env` and the environment with where its value comes from, secrets masked (`--reveal` shows them). `check` reports a key with no value at the line of `.env.example` that lists it, a key only in `.env` (but not `GIONG_RECORD_*`, the secrets `giong record replay` reads), and a line `.env` cannot read. `init` writes `.env` from `.env.example`, and leaves an existing `.env` as it is (its JSON then says `"written": false, "reason": "exists"`); `get` prints one value for scripts. In a member of a workspace it reads the root's files too, as `giong dev` does, and says which file a value or a finding is from; `init` writes the member's own.

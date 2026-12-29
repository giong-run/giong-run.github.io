# giong add

> giong 1.6.43 · https://giong.run/docs/cli/add/ · source: https://github.com/giong-run/Giong/blob/v1.6.43/giong-cli/README.md#giong-add

```sh
giong add <postgres|mysql|redis> [--dry-run]
```

Puts a store into the project you have, as `giong new --db` would have: one command, safe to run twice. In the project of the current directory (a member of a workspace when you are in one) it

- adds the crate to `Cargo.toml` in the form giong itself has there: the same version, a path beside it, or `workspace = true`;
- adds `DATABASE_URL` or `REDIS_URL` to `.env.example`, and to the package's `.env` when there is one (the workspace's is every member's, so `giong db up` writes the member its own); a key that is there already stays as it is, also when it is the workspace's file that has it, whose variables a member gets too (the address of another database in the workspace's `.env.example` is another member's, and does not count);
- writes the template's files: for PostgreSQL and MySQL `build.rs`, `src/migrations.rs`, `migrations/0001_init.sql` and a users API in `src/users.rs`, for Redis counters in `src/counters.rs`;
- prints the lines that connect them in your own code, each with its file and line (`snippets` in the JSON document; the line numbers are those before any of them is put in), then the commands that come next.

```text
$ giong add redis
Added Redis to api:

  changed     Cargo.toml  (+ giong-redis)
  changed     .env.example  (+ REDIS_URL)
  created     src/counters.rs

Your code is not edited. These lines connect it:
(The numbers are those of the files as they are now: start with the last of a file.)

src/lib.rs
  before line 23: pub mod db;
    mod counters;
  after line 28: pub struct State {
        pub redis: giong_redis::Pool,
...
```

It never edits Rust code and never replaces a file: one that is there already is named and left alone. Everything is worked out before the first write, and a step that fails puts back what was written. In a project that `giong new` wrote, the lines fit as printed. In a project laid out in another way, the worker and grpc templates included, it adds the crate, the variable and the migrations, and prints the lines that connect any service, without an example; where `build.rs` is the project's own, the migrations are not embedded and `giong db migrate` applies them. Nor are they embedded where `migrations/` holds files that are not named `NNNN_name.sql`, another tool's for example: the template's `build.rs` stops the build at such a file, so it is not written, and the output names the file. A crate that `Cargo.toml` has under another name (`pg = { package = "giong-postgres", .. }`) is called by that name in what is written and printed. With serde under another name there is no example, since serde's derive macros need its own.

A project has one SQL database: `postgres` and `mysql` are refused beside another one, SQLite included, with `GIONG-E5032`, and nothing changes. `giong new <name> --db postgres` starts a project on PostgreSQL with the same layout to move your code to. Redis goes with any of them. Other crates come with `cargo add`.

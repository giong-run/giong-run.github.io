# giong fix

> giong 1.6.42 · https://giong.run/docs/cli/fix/ · source: https://github.com/giong-run/Giong/blob/v1.6.42/giong-cli/README.md#giong-fix

```sh
giong fix [--dry-run] [--allow-dirty] [--sandbox | --no-sandbox] [-- cargo arguments]
```

Applies the fixes that need no judgement: the compiler's and clippy's machine-applicable suggestions and the `edits` of `giong check`'s findings, then looks again, up to three rounds, and formats the code with `cargo fmt` at the end, in the packages that the cargo arguments choose (not a project in which more than ten files and more than half of all differ, whatever its CI runs: it says so, and leaves `cargo fmt` to you). Each fix is applied whole or not at all, two fixes that touch the same code are never both applied, an edit outside the project is refused, and a file that changed while it ran is not written (`GIONG-E5082`). Nothing is written while the code does not compile (`GIONG-E5081`), and a round of fixes after which it no longer compiles is taken back. It refuses a git repository with changes that are not committed (`GIONG-E5080`), files git does not track and a repository without a commit included, unless `--allow-dirty`; `--dry-run` shows the diff. What it leaves needs a decision: `giong check` lists it.

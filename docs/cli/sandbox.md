# giong sandbox check

> giong 1.6.13 · https://giong.run/docs/cli/sandbox/ · source: https://github.com/giong-run/Giong/blob/v1.6.13/giong-cli/README.md#giong-sandbox-check

```text
GIONG_EFFECTS_LEARN=effects.learned cargo test
giong sandbox check effects.manifest effects.learned
```

A service built with giong's `unstable-grants` feature can give the runtime an effect manifest (`Builder::effects`, read with `Grant::parse`): the directories it may read or change, the ports it may listen on and connect to. `giong::sandbox::seal()` turns it into kernel rules. Run the service or its tests with `GIONG_EFFECTS_LEARN` set and the run refuses nothing and adds each effect it had to the file, as manifest lines. `giong sandbox check` then fails (`GIONG-E5026`, exit 1) for each effect no manifest rule allows, so a CI run catches the code reaching for something the sealed service would be refused. Rules the run did not use are listed as `GIONG-E5027`, without failing. Remove the learned file before the run: each process adds its lines.

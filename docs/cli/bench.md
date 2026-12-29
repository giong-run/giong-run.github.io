# giong bench

> giong 1.6.42 · https://giong.run/docs/cli/bench/ · source: https://github.com/giong-run/Giong/blob/v1.6.42/giong-cli/README.md#giong-bench

```sh
giong bench [<url>] [--rate <n>|auto|max] [--conns 50] [--duration 10] [--sandbox | --no-sandbox]
giong bench --against main [--rounds 5] [--max-regression 5]
```

Load at a fixed rate, with each request's latency counted from when it was due, so a stall is charged for every request behind it (no coordinated omission): p50, p99, p99.9 and the maximum. `auto` finds the most the service answers and measures at half of it; `max` measures throughput. Without a URL it builds the service in release mode and starts it on a free port with every core, and without `--path` it measures `/health`, or `/` where that does not answer with success, and says which. Where neither does, it stops, and names the GET routes to choose from where the service's giong-mcp lists them (not on Windows): a route that nobody named gets no load, because it may call somebody else's service. The request goes out by itself first: a path the service refuses ends the run before any load (`GIONG-E5063`). The URL of a service that `giong dev` runs is that of a debug build, and the report warns so (`GIONG-E5077`). `--against <ref>` builds that commit too and alternates the two builds round by round; `--max-regression` fails only when the change is slower in every round of at least three. Every round goes to `.giong/bench/<time>.csv`. The load generator shares the machine with the service: numbers to publish come from two machines.

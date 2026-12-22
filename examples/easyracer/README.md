# EasyRacer (15 structured-concurrency scenarios)

Readable, standalone Blood implementations of all 15 [EasyRacer](https://github.com/jamesward/easyracer) scenarios on `std.tasks.PoolTasks` and `pkg/http` (`http.Client.Reactor` and `http.ClientReactorCore`).

Per EasyRacer's `RULES.md`, scenarios under `src/scenario1.blood`..`src/scenario15.blood` do not share helper code beyond `easyracer.url`, the CLI entry point, and the library-configured `http.Client` / `http.ClientReactorConfig`.

## How each scenario runs

| Scenario | Pattern | Primitives used |
|---|---|---|
| 1–2 | Race 2 GETs (2: one connection error) | `race_ok`, `http.Client.get` |
| 3 | Race 10,000 concurrent GETs on 1 OS thread | `http.ClientReactorCore` |
| 4 | Race 2 GETs, one with a 1 s timeout | `race_ok`, `with_timeout` |
| 5–6 | Race 2 or 3 GETs, non-2xx loses | `race_ok`, `ClientResponse.filter_status_ok` |
| 7 | Hedged request (3 s delay) | `race_ok`, `std.tasks.sleep` |
| 8 | Race 2 open/use/close resources | `race_ok`, `defer`, `http.ClientReactorCore` for uncancelled close |
| 9 | 10 GETs joined in completion order | `std.tasks.for_n_unordered`, `std.sync.Channel.unbounded` |
| 10 | All-core CPU burn + cancel + 1 s load report | `scope`, `fork`, `CancelToken`, `std.sys.Fs` (`/proc/self/stat`) |
| 11 | Nested race (inner all-fail) | Nested `race_ok` |
| 12 | Cancel during `Retry-After` sleep + async release | `race_ok`, `std.tasks.sleep`, `defer`, `http.ClientReactorCore` |
| 13 | 200 GETs, strictly 10 open | `std.tasks.for_n_unordered(200, 10)` |
| 14 | 100 items, strictly 10 open, 1 s timeout + retry | `std.tasks.all_n(100, 10)`, `with_timeout` |
| 15 | 5 GETs fail-fast (cancel 4 losers in <= 500 ms) | `all` |

Documented `RULES.md` exceptions for `http.ClientReactorCore`: scenario 3 drives 10,000 concurrent GETs on one OS thread directly through `http.ClientReactorCore` because `PoolTasks` caps parallel fan-out at `PAR_MAX_RUNS = 64`; scenarios 8 and 12 send their `defer` cleanup requests (`?close` / `?release`) directly via `http.ClientReactorCore` because `http.Client.Reactor` aborts on `std.tasks.scope_cancelled()` (those revert to plain `http.Client.get` once auto-masked `defer` lands). Scenarios 3, 8, and 12 pass `.None` for the TLS trust store, so pass plain `http://` base URLs (matching EasyRacer's local server).

Scenario 10 reads process CPU ticks from `/proc/self/stat` (Linux) to stay zero-FFI. `src/easyracer_tests.blood` covers scenarios 1–9 and 11–15 offline over loopback (including real overlap on scenario 3, release counts on 8 and 12, release-before-after ordering on 12, peak concurrency on 13 and 14, and fail-fast cancellation on 15).

## Use from Easy Racer

This fork packages the scenarios as a library: each scenario is in namespace `easyracer.scenario<n>`, and the CLI
entry point is in the Easy Racer repository's
[`blood-stdlib`](https://github.com/jamesward/easyracer/tree/main/blood-stdlib) client, which depends on this
folder as a Blood Git package. Blood refuses a `main` that reads the command line (`std.sys.Env`) when it's in a
dependency, so `main` can't live here. Build and verify the client from that directory.

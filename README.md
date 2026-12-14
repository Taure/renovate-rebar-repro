# renovate-rebar-repro

Minimal reproduction for the Renovate `rebar` manager lock file and range strategy support:

- [renovatebot/renovate#42224](https://github.com/renovatebot/renovate/pull/42224): `rebar.lock` updates and lock file maintenance
- [renovatebot/renovate#42225](https://github.com/renovatebot/renovate/pull/42225): `rangeStrategy=auto`

## Layout

An umbrella rebar3 project. The root `rebar.lock` was generated with `rebar3 lock` and is behind the latest releases on purpose.

| File                        | Dependency  | Requirement            | Locked   | Case                                |
| :-------------------------- | :---------- | :--------------------- | :------- | :---------------------------------- |
| `rebar.config`              | `cowboy`    | `~> 2.10`              | `2.10.0` | Simple range, newer version in range |
| `rebar.config`              | `jsx`       | `3.0.0`                | `3.0.0`  | Exact version                       |
| `rebar.config`              | `telemetry` | `>= 1.0.0 and < 1.2.0` | `1.1.0`  | Complex range                       |
| `rebar.config` (`test`)     | `meck`      | `0.9.0`                | none     | Profile dependency, not in the lock |
| `apps/my_app/rebar.config`  | `jsone`     | `1.8.0`                | `1.8.0`  | Umbrella app, uses the root lock    |

`cowlib` and `ranch` are transitive dependencies of `cowboy`, locked at `2.12.1` and `1.8.0`.

## Current behaviour

The `rebar` manager only extracts dependencies:

- Updates change `rebar.config` and leave `rebar.lock` stale, so it no longer matches `rebar.config`.
- `rangeStrategy=auto` acts as `replace`, so `cowboy` gets no update while `2.10.0` is locked and newer `2.x` releases are in range.
- Lock file maintenance does nothing, so `cowlib` and `ranch` stay at their locked versions.

## Expected behaviour with the PRs

- `cowboy`: a lock file only update, `rebar3 upgrade cowboy` moves `rebar.lock` to the newest `2.x`. `rebar.config` is unchanged.
- `jsx` and `telemetry`: `rebar.config` is updated (`telemetry` by widening its range) and `rebar.lock` is refreshed with `rebar3 upgrade`. Grouped updates pass every dependency, `rebar3 upgrade jsx,telemetry`.
- `meck`: only `rebar.config` changes, as `test` profile dependencies are not in `rebar.lock`.
- `jsone`: `apps/my_app/rebar.config` is updated and `rebar3 upgrade jsone` runs in the root directory, so the root `rebar.lock` is refreshed.
- Lock file maintenance: one PR, `rebar3 upgrade --all` in the root directory refreshes `rebar.lock`, transitive dependencies included. It does not run again for `apps/my_app/rebar.config`.

`rebar3` needs to be on the `PATH` (`binarySource=global`) until containerbase ships a `rebar3` tool.

## Reproduce

```sh
rebar3 upgrade cowboy,telemetry   # what Renovate runs for a grouped update
rebar3 upgrade --all              # what lock file maintenance runs
git diff rebar.lock
```

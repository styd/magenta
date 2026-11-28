# streamlog

## Overview
A Go program that streams a made-up unicorn server log (Ruby Logger format, with Rails request lines) that keeps growing, to try `mgnt` on a log that keeps coming. Example: `go run ./test/streamlog unicorn.log &` then `tail -f unicorn.log | mgnt` [main.go:package doc]. Part of the [test](../README.md) directory.

## Interface
Usage: `streamlog [flags] FILE` [main.go:run].

| Flag | Default | Meaning |
| --- | --- | --- |
| `-interval` | `300ms` | Average pause between events. Must be above 0 [main.go:run] |
| `-workers` | `4` | Number of unicorn workers. Must be at least 1 [main.go:run] |
| `-lines` | `0` | Stop after this many lines. 0 runs until interrupted [main.go:run, stream] |
| `-seed` | current time in ns | Random seed, for the same log again [main.go:run] |
| `-truncate` | `false` | Empty FILE first instead of appending [main.go:run] |

- `FILE` is required (exactly one argument). `-` writes to standard output instead of a file [main.go:run].
- Exit codes: `0` on a normal end (`-lines` reached, SIGINT or SIGTERM, or `-h`), `1` when FILE cannot be opened or a write fails, `2` for a bad flag, a wrong argument count, or an invalid `-workers`, `-interval` or `-lines` [main.go:run].
- Event kinds, chosen by weight out of 124 [gen.go:newGenerator, generator.next]:

| Event | Weight | What it logs |
| --- | --- | --- |
| request | 100 | A Rails request: `Started`, `Processing by`, optional `Parameters`, optional `Redirected to`, `Completed` [requests.go:request, begin, finish] |
| debugNote | 12 | A DEBUG housekeeping line [gen.go:debugNote] |
| deprecation | 4 | An unprefixed stderr line such as a DEPRECATION WARNING [gen.go:deprecation] |
| slowRequest | 2 | A request of 3 to 8 seconds, then a WARN `slow request` line [requests.go:slowRequest] |
| timeout | 2 | A WARN kill of a worker, then a respawn [gen.go:timeout] |
| recycle | 2 | A worker exits and is respawned [gen.go:recycle] |
| appError | 1 | A request that raises, with a backtrace [requests.go:appError] |
| reload | 1 | SIGHUP, reloading config, done reloading [gen.go:reload] |

- Boot lines come first: gem list, listening, master ready, worker spawns, worker ready [gen.go:start].
- Request outcomes: about 90% the route's normal status, 5% 304 (GET HTML), 2% 404, 3% 422 (non-GET) [requests.go:outcome]. The route table is `routes` [requests.go:routes].
- Backtrace shape: one `ERROR` line with the logger prefix holding the raise place and message, followed by indented lines starting with `    from ` and no prefix [requests.go:appError].

## Invariants
- Timestamps never go backwards. The generator owns a clock that only moves forward [gen.go:generator.tick, generator.line, generator.next, requests.go:finish].
- The same `-seed` gives the same log, since all choices come from one seeded `rand.Rand` (the times are relative to the start time) [gen.go:newGenerator, TestSameSeedSameLog in streamlog_test.go].
- A reaped worker pid never logs again. `respawn` replaces the pid before any later event picks the worker [gen.go:respawn, TestWorkersKeepToTheirPids in streamlog_test.go].
- `mgnt` must detect the output as the unicorn rule [streamlog_test.go:TestMgntDetectsItAsUnicorn].
- Each line is one `io.WriteString` call, so a reader following the file never sees half a line [main.go:stream].

## Side Effects
- Opens FILE with create and append (mode 0644), and truncates it first with `-truncate`. Nothing is opened for `-` [main.go:run].
- Sleeps until each line's virtual time before writing it, so output happens in real time [main.go:stream].
- Writes errors and usage to stderr, and handles SIGINT and SIGTERM by stopping cleanly [main.go:run].

## Verification
- Run: `go test ./test/streamlog`

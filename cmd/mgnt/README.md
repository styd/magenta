# cmd/mgnt

## Overview
Thin `main` package for the `mgnt` log viewer. It holds no logic and hands the process arguments to the `internal/mgnt` package, which wires up reading, rules, rendering and the pager. See [internal/mgnt](../../internal/mgnt/README.md).

## Interface
- Binary `mgnt`, built from `main` [main.go:main].
- `main` calls `mgnt.Run(mgnt.DefaultEnv(), os.Args[1:])` and passes the result to `os.Exit` [main.go:main].
- Flags and behavior seen through the tests: `--version` prints a line starting with `mgnt `, `--no-interactive` filters stdin to stdout, and a missing file argument exits non-zero [main_test.go].

## Invariants
- The exit code is always the integer returned by `mgnt.Run` [main.go:main].
- `main` does not parse flags or read input itself [main.go:main].

## Side Effects
- Calls `os.Exit` and so ends the process [main.go:main].
- Reads `os.Args`, and the environment through `mgnt.DefaultEnv` [main.go:main].
- Everything else (stdin, files, terminal, config under `XDG_CONFIG_HOME`) happens inside `internal/mgnt`.

## Verification
- Run: `go test ./cmd/mgnt/...`

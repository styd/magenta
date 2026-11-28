# cmd/magenta

## Overview
Thin `main` package for the `magenta` command, which manages mgnt's rules, colorschemes and settings. It holds no logic and hands the process arguments to the `internal/magentacli` package. See [internal/magentacli](../../internal/magentacli/README.md).

## Interface
- Binary `magenta`, built from `main` [main.go:main].
- `main` calls `magentacli.Run(magentacli.DefaultEnv(), os.Args[1:])` and passes the result to `os.Exit` [main.go:main].
- Commands seen through the tests: `--version` prints a line starting with `magenta `, `colorscheme list` lists schemes (including `mono`), and an unknown command exits non-zero [main_test.go].

## Invariants
- The exit code is always the integer returned by `magentacli.Run` [main.go:main].
- `main` does not parse arguments itself [main.go:main].

## Side Effects
- Calls `os.Exit` and so ends the process [main.go:main].
- Reads `os.Args`, and the environment through `magentacli.DefaultEnv` [main.go:main].
- Any config file access happens inside `internal/magentacli`.

## Verification
- Run: `go test ./cmd/magenta/...`

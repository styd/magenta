# cli

## Overview
Small pieces shared by the `mgnt` and `magenta` commands. These are the list of admin subcommand words, which options belong to `mgnt`, and the version string.

## Interface
- `Version`, `Commit`, `Date` vars, set with `-ldflags -X` [cli.go:Version]
- `VersionString(prog) string` [cli.go:VersionString]
- `AdminWords` (`init`, `rule`, `colorscheme`, `theme`, `config`, `doctor`) [cli.go:AdminWords]
- `AdminCommand(w)` maps `theme` to `colorscheme` and returns other words unchanged [cli.go:AdminCommand]
- `IsAdminWord(w)` [cli.go:IsAdminWord]
- `MgntOnlyFlag(arg)` is true for `--no-interactive`, `--set`, `--colorscheme`, `--theme`, `--ansi`, `--buffer`, `--fzf-opts`, `--no-preview`, with or without `=value` [cli.go:MgntOnlyFlag]

## Invariants
- `VersionString` uses the ldflags values first. It falls back to `debug.ReadBuildInfo` only for a `dev` version (module version unless `(devel)`), an `unknown` commit (`vcs.revision` cut to 12 characters) and an `unknown` date (`vcs.time`) [cli.go:VersionString]
- `MgntOnlyFlag` only recognizes the `--name` form, single dash options are never matched [cli.go:flagName]
- `theme` is the old name of `colorscheme` and stays a recognized admin word [cli.go:AdminWords]

## Side Effects
- None. `VersionString` only reads build info [cli.go:VersionString]

## Verification
- Run: `go test ./internal/cli`

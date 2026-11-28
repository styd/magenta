# magentacli

## Overview
Implements the `magenta` command (a cobra tree): it manages mgnt's rule files, colorschemes and settings and never shows logs [app.go]. Files are read and written through [config](../config/README.md). It uses [rules](../rules/README.md), [colorscheme](../colorscheme/README.md), [engine](../engine/README.md), [detect](../detect/README.md), [search](../search/README.md), [background](../background/README.md), [cli](../cli/README.md) and [mgnt](../mgnt/README.md) (`mgnt.Startup`, for the doctor timing).

## Interface
- `Env` (Stdin, Stdout, Stderr, Getenv, StdinIsTTY, RunEditor, LookPath, FzfVersion) replaces the outside world for tests. `DefaultEnv()` describes the real process [app.go:Env, DefaultEnv].
- `Run(env, args) int` returns the exit status [app.go:Run].
- Commands: `init`, `rule` and `colorscheme` (each with list, show, new, edit, check, and `use` for colorschemes only), `preview`, `detect`, `config` (path, get, set), `doctor` [app.go:root, commands.go, manage.go:kindCmd]. `theme` is a deprecated alias of `colorscheme` [app.go:Run].

## Invariants
- Exit status: 0 success, 1 for an `exitError` (message printed as `magenta: ...`), 2 for cobra usage errors [app.go:Run, fail].
- `guard` runs before cobra and never reads stdin. It exits 2 with a pointer to mgnt when a mgnt-only flag is used (except `--theme` with `preview`), when no arguments are given and stdin is not a terminal, or when the first positional is not a subcommand but is an existing file [guard.go:guard, subcommands].
- New rule and colorscheme names must match `^[a-z0-9][a-z0-9_-]*$`, and an existing built-in or user name is refused [manage.go:nameOK, create].
- `rule check` reports file errors via `Validate` and warns for scopes that neither the magenta colorscheme nor the configured one styles [manage.go:checkRule, colorschemesForVocabulary].
- `check` exits 1 if any problem is found. With no argument it checks every file [manage.go:report, checkCmd].
- `edit` uses `$VISUAL`, then `$EDITOR`, then `vi`, and checks the file afterwards [manage.go:editor, edit].
- `detect` reads a file only, never stdin (`-` is refused) [commands.go:detectCmd].
- `config set` stops flag parsing after the key so values such as `--exact` work [commands.go:setCmd].
- The editor runs through `sh -c` (so `EDITOR="code -w"` works), or `cmd /C` on Windows [app.go:runEditor].

## Side Effects
- `init` creates the config directory, `config.toml` with defaults, and copies built-in rules and colorschemes to the user directory. Existing files are kept [commands.go:initCmd].
- `rule new`, `colorscheme new` and `edit` (of a built-in) write `<name>.toml` in the user directory [manage.go:writeUser].
- `config set` and `colorscheme use` change `config.toml` through `config.Set` [commands.go:setCmd, manage.go:useColorscheme].
- `edit` starts the editor on the terminal's stdio [app.go:runEditor].
- `doctor` runs `fzf --version`, detects the theme from the environment through `background.Detect` (with no terminal asker), and times `mgnt.Startup("generic")` [commands.go:doctorCmd, doctorFzf].
- Deprecation notices go to stderr [app.go:Run, commands.go:setCmd].

## Verification
- Run: `go test ./internal/magentacli`

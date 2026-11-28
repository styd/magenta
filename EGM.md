# magenta Blueprint

## System Overview

A Go module (`github.com/styd/magenta`) with two commands. `mgnt` reads a log from a pipe or a file, picks a rule file by looking at the first lines, colors each line, and on a terminal shows the result in a follow view or a pager with fzf search. `magenta` manages the rule files, colorschemes, and config.toml, and never shows logs. Rules and colorschemes are TOML files. The built-in ones are embedded in both binaries and a user's own files in the config directory override them by name.

`README.md` in this directory is the human-written project page. This file is the architectural index.

## Local Interface & Invariants

- `magenta.FS` is an `embed.FS` holding `rules/*.toml` and `colorschemes/*.toml` [assets.go:FS].
- Invariant: the embedded files are the only built-in rules and colorschemes, so a new file under `rules/` or `colorschemes/` is built in once the module is rebuilt [assets.go:FS].
- `man_test.go` fails when a flag of `mgnt` or a command of `magenta` is missing from its manual page under `man/`.
- Side effects: None.

## Subdirectories & System Boundaries

- cmd: [./cmd/README.md](./cmd/README.md) - the two binaries, each a thin main.
- internal: [./internal/README.md](./internal/README.md) - every package behind the commands.
- test: [./test/README.md](./test/README.md) - the tmux smoke check and `streamlog`, a made-up log that keeps growing.
- Not documented as code: `rules/` and `colorschemes/` (TOML data), `testdata/` (an `in.log` and golden `out.dark.ansi` and `out.light.ansi` per rule), `man/` (hand-written manual pages), `docs/` (user and development guides), `images/` and `logo/`.

## Global Invariants

- Removing the escape sequences from colored output gives the input back, byte for byte (after overstrikes are resolved) [internal/engine/README.md](./internal/engine/README.md).
- Reading a log never blocks on the terminal, and the terminal mode is always restored on exit [internal/mgnt/README.md](./internal/mgnt/README.md).
- Flag overrides win over config.toml and are never written back to it [internal/mgnt/README.md](./internal/mgnt/README.md).
- A user file overrides a built-in one of the same name [internal/config/README.md](./internal/config/README.md).

## Global Side Effects

- `mgnt` reads stdin or files, writes the terminal, and starts `fzf` processes and a preview helper that talks over a private Unix socket [internal/search/README.md](./internal/search/README.md).
- `magenta` writes files in the config directory (`init`, `new`, `edit`, `config set`, `colorscheme use`) and may start the user's editor [internal/magentacli/README.md](./internal/magentacli/README.md).
- `test/streamlog` appends to a file the user chooses [test/streamlog/README.md](./test/streamlog/README.md).

## System Verification

- Run: `go test ./...`
- Also: `make lint`, `make race`, and `make smoke` (needs tmux and fzf).

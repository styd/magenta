# test

## Overview
Checks and helpers that sit outside the packages they exercise. `smoke.sh` is an end to end check of `mgnt` as a pager with the real fzf, driven through tmux. The `streamlog` subdirectory is a log generator for trying `mgnt` by hand.

## Interface
- `smoke.sh`: run from the repository root with `sh test/smoke.sh` or `make smoke`. It needs `go`, `tmux` and `fzf`, and exits 2 with `smoke: <tool> is required` when one is missing [smoke.sh:tool check]. It builds `./cmd/mgnt`, then checks two scenarios and prints `smoke: ok` [smoke.sh]:
  - A 201 line log is paged from its top. `/` opens fzf (`201/201`), a search narrows to the matching line, Enter opens a preview marked `▶ `, Esc closes it, Esc leaves the search, and `q` exits with status 0 [smoke.sh:wait_for, wait_gone].
  - Piped man output with backspace bold marks has its NAME heading colored, which shows that the man rule saw plain text. The search finds the bold word (`1/67`), and `q` exits with status 0 [smoke.sh].
- [streamlog](./streamlog/README.md): a made-up unicorn log that keeps growing.

## Invariants
- The script runs under `set -eu` and fails with the captured screen when expected text does not appear within 10 seconds [smoke.sh:wait_for, wait_gone].
- It uses a private tmux server (`tmux -L mgsmoke$$`), so the user's own tmux is never touched [smoke.sh:sock].
- The terminal setup is fixed (`XDG_CONFIG_HOME` in the temp dir, `MGNT_BACKGROUND=dark`, `TERM=xterm-256color`, 100x30) so results do not depend on the machine [smoke.sh].

## Side Effects
- Creates a temp directory with the built `mgnt`, a test log and a man page, and removes it on exit [smoke.sh:work, trap].
- Starts tmux sessions `main` and `man` on the private server, and kills that server on exit [smoke.sh:trap].
- Runs `go build` for `./cmd/mgnt` into the temp directory [smoke.sh].

## Verification
- Run: `make smoke` (needs tmux and fzf) [Makefile:smoke]
- Run: `go test ./test/streamlog` for the generator

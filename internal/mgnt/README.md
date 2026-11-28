# mgnt

## Overview
The log highlighter behind the `mgnt` command. It has two paths. The plain filter colors inputs and writes them out. On a terminal, an interactive view reads lines into a ring buffer and either streams them to scrollback (follow mode), or opens a full-screen pager, with an fzf `/` search in both. Coloring is done by [pipe](../pipe/README.md), reading by [lines](../lines/README.md), storage by [buffer](../buffer/README.md), keys by [tty](../tty/README.md), search by [search](../search/README.md). Settings come from [config](../config/README.md), colors from [colorscheme](../colorscheme/README.md) and [render](../render/README.md), and the theme from [background](../background/README.md).

## Interface
- `Env` with `DefaultEnv()`: every outside dependency (Stdin, Stdout, Stderr, Getenv, StdinIsTTY, StdoutIsTTY, LookPath, OpenTTY, Signals, Executable, FzfVersion, Environ), replaceable in tests [mgnt.go:Env, DefaultEnv].
- `Run(env, args) int`: parses flags `--no-interactive`, `--colorscheme`, `--theme`, `--ansi`, `--buffer`, `--fzf-opts`, `--no-preview`, `--set key=value`, `--help`, `--version`, then files [mgnt.go:Run].
- `Startup(ruleName) error`: what mgnt does before the first line (config, colorscheme, detectors, one rule), used by `magenta doctor` [mgnt.go:Startup].
- Unexported pieces: the plain `session.plain` and `filter`, the interactive `session.interactive` and `view` (modes `undecided`, `follow`, `paging`), the `keyParser` [keys.go], `readSources` [sources.go], and the pager in [pager.go].

## Invariants
- If `args[0]` is `search.PreviewSubcommand`, `Run` hands off to `search.PreviewHelper` before any flag parsing [mgnt.go:Run].
- Usage errors exit 2. Flag overrides apply last, so they win over `config.toml`, and are never written to disk [mgnt.go:Run, setup].
- Config or colorscheme problems are warnings (`mgnt: warning: ...`) and defaults are used, so a typo never stops a log [mgnt.go:setup, loadColorscheme].
- The old use of `theme` as a colorscheme name is translated, with a deprecation warning [mgnt.go:deprecatedTheme].
- Interactive mode needs `!--no-interactive`, stdout being a terminal, and `OpenTTY` being set. Otherwise it is a plain filter that does not touch the terminal. If the terminal cannot be opened or put in cbreak, it falls back to plain [mgnt.go:interactiveAvailable, interactive.go:interactive].
- The ring is at least `pagerMinRing` (65536) lines [interactive.go:pagerMinRing].
- Mode choice: more than a screenful ready at once opens the pager (unless `TERM=dumb`). Otherwise, once input ends or is quiet for `decideAfter` (60 ms), lines are printed (follow) [interactive.go:decide, decideAfter, canRepaint].
- Reading is throttled so the producer is held back by the pipe: a quarter of the ring in follow mode, a few screens ahead in the pager, and never so far that the top line is evicted [interactive.go:backlogFull, mayRead, pager.go:wantMore, readAheadScreens, reserveLines].
- Exit status is 130 for SIGINT and 143 for SIGTERM, 1 on read or open errors, and a broken pipe ends quietly with 0 [interactive.go:interactive, mgnt.go:plain, sigpipe_unix.go:isEPIPE].
- The terminal is restored on every way out, panics included, and the alternate screen and painted colors are undone [interactive.go:interactive, finish].
- Pager footer: two rows, key hints (dropped by lowest `keep` first, `q: quit` never dropped) then the position line [pager.go:footer, hints].
- The pager keys: j/k, space/b, d/u, g/G, F (follow), w (chop or wrap), h/l, `#` (numbers), n/N (match jump), `/` (search), q [pager.go:pagerKey, interactive.go].
- `keyParser` turns escape sequences into arrows, Home, End and PgUp/PgDn, drops a lone ESC, and swallows OSC replies [keys.go:keyParser].
- Platform: SIGWINCH is delivered on Unix only (`isResize` is always false on Windows). SIGPIPE is ignored on Unix, and Windows maps `ERROR_BROKEN_PIPE` to EPIPE and enables VT output processing [sigpipe_unix.go, sigpipe_windows.go].

## Side Effects
- `DefaultEnv` ignores SIGPIPE (Unix) and enables VT processing on stdout (Windows) [mgnt.go:DefaultEnv].
- Reads stdin or opens the named files, and writes colored output to stdout. Warnings go to stderr [mgnt.go:plain, sources.go:readSources].
- Interactive: puts the controlling terminal in cbreak mode, switches the alternate screen (`altOn`, `altOff`) and may set terminal colors with OSC 10, 11, 110 and 111 from the colorscheme's `ui.background` [pager.go:altOn, paintOff, interactive.go:paintSequence].
- With `theme = auto` it queries the terminal for its background before reading keys [interactive.go:interactive].
- `/` stops key reading, restores the terminal, and runs fzf through `search.Searcher`. After the pager search it runs `Matches` in a goroutine for n/N [interactive.go, pager.go:findMatches].
- Extra fzf options come from the `MGNT_FZF_OPTS` variable [interactive.go:mgntFzfOpts].
- Spawns goroutines for reading sources, searching and matching [sources.go:readSources, interactive.go].

## Verification
- Run: `go test ./internal/mgnt`

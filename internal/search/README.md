# search

## Overview
Runs fzf over the lines mgnt has seen in a [buffer](../buffer/README.md) ring, adapts the fzf flags to the installed fzf version, and serves a live preview pane through a hidden `mgnt __preview` helper [search.go, fzfversion.go, preview.go]. Configured by [config](../config/README.md) and driven by [mgnt](../mgnt/README.md). `magenta doctor` in [magentacli](../magentacli/README.md) can use `Describe`.

## Interface
- `New(Options) *Searcher` with `Run(mgntOpts, order) Result`, `Matches(query, mgntOpts) ([]uint64, error)` and `Stop()` [search.go:Searcher].
- `Options` (FzfPath, Config, Ring, Environ, Stderr, Version, Preview, Colors, ColorBase), `Result` (Code, Selected, Query, Err, Notices), `Selection{Seq, Text}`, `Order` (`NewestLast`, `FromTop`) [search.go].
- `BuildArgs(plan, previewCmd, cfg, mgntOpts, order)` and `SplitArgs(s)` [search.go].
- `Version`, `ParseVersion`, `Plan`, `PlanFor(v, known, cfg)`, `Describe(v, known, cfg)`, `SupportsTail`, `Color`, the `Ver*` constants and `DefaultToggleKey` [fzfversion.go].
- `PreviewOptions{Exe, Color}`, `RenderWindow(ring, seq, rows, cols, color)`, `PreviewHelper(args, getenv, stdout) int` and `PreviewSubcommand` ("__preview") [preview.go].

## Invariants
- `New` runs nothing. `fzf --version` is read once, on the first `Run`, through `Options.Version` [search.go:New, detectVersion].
- fzf input is `seq<TAB>line`, with the sequence hidden from display and matching (`--delimiter \t --with-nth 2..`). `--print-query` is always added. User options (`fzf_opts` then `mgntOpts`) come last so they override [search.go:baseArgs, BuildArgs, Run].
- `NewestLast` adds `--tac`, and `FromTop` does not [search.go:Order, BuildArgs].
- `Result.Code` is -1 if fzf did not start, otherwise its exit status. Codes 0 and 1 parse query and selections, and any code other than 0, 1 or 130 sets `Err`. Notices are returned only once [search.go:Run, takeNotices].
- When fzf supports `--tail`, it is set to the ring capacity [search.go:detectVersion].
- An unreadable fzf version is treated as recent. Features are gated by `Ver*` minimum versions, and unsupported colors are dropped [fzfversion.go:PlanFor, colorArg, SupportsTail].
- A user-set `preview_window` is used exactly as given (`PreviewWindowSet`) [fzfversion.go:PlanFor].
- While the preview is open the feed to fzf is paused (gate), and new lines wait in the ring [search.go:gate, feed, preview.go:handle].
- `PreviewHelper` always returns 0 and writes nothing to stderr. On any failure it prints one line "[mgnt] preview unavailable" [preview.go:PreviewHelper].
- Preview windows clamp at the ends of the buffer, and a missing line shows a "no longer in the buffer" message [preview.go:renderShifted].
- `quoteArg` uses double quotes on Windows and single quotes elsewhere [preview.go:quoteArg].

## Side Effects
- Starts the `fzf` process (`exec.Command`) with `Options.Environ`, and `Stop` kills it. `WaitDelay` is 2 seconds [search.go:Run, Stop].
- `Matches` starts a second fzf with `--filter` over the ring [search.go:Matches].
- A preview server creates a private (0700) temp directory `mgnt-*` with a Unix socket, falls back to `/tmp` when the path is too long, and removes the directory on `Close` [preview.go:startPreview, Close].
- The server handles requests `open`, `close`, `scroll N|reset` and `seq rows cols`, with a 5 second deadline per connection [preview.go:serve, handle].

## Verification
- Run: `go test ./internal/search`

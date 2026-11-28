# background

## Overview
Decides whether the terminal background is dark or light so the right colorscheme palette can be chosen. It does no I/O itself. The terminal query goes through the `Asker` interface and environment access through a `getenv` function, both supplied by the caller.

## Interface
- `Auto`, `Dark`, `Light`: theme name constants [background.go:Auto]
- `Timeout` (150ms): how long to wait for a terminal reply [background.go:Timeout]
- `Source*` constants: where an answer came from (`MGNT_BACKGROUND`, terminal, `COLORFGBG`, assumed) [background.go:SourceOverride]
- `Result{Dark, Source}` with `Theme()` (returns `"dark"` or `"light"`) and `String()` [background.go:Result]
- `Asker` interface: `Query(request, timeout) (reply, ok)` [background.go:Asker]
- `Detect(asker, getenv) Result` [background.go:Detect]
- `ParseReply(reply)` reads an OSC 11 `rgb:R/G/B` answer into floats in 0..1 [background.go:ParseReply]
- `IsDark(r, g, b)` [background.go:IsDark]
- `FromColorFgBg(v)` [background.go:FromColorFgBg]

## Invariants
- `Detect` order is fixed: `MGNT_BACKGROUND` (`dark` or `light`, case-insensitive), then the terminal answer (only when `asker` is not nil and the reply parses), then `COLORFGBG`, then dark with `SourceAssumed` [background.go:Detect]
- `IsDark` is true when `0.299*r+0.587*g+0.114*b < 0.5` [background.go:IsDark]
- `ParseReply` accepts 1 to 4 hex digits per channel and rejects anything else [background.go:ParseReply]
- `COLORFGBG` backgrounds 0 to 6 and 8 are dark, 7 and 9 to 15 are light, other values are rejected [background.go:FromColorFgBg]

## Side Effects
- None in this package. The OSC 11 background color request is only passed to `Asker.Query`, which is implemented by the caller [background.go:queryBackground]

## Verification
- Run: `go test ./internal/background`

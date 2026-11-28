# engine

## Overview
Applies a compiled rule file ([../rules/README.md](../rules/README.md)) to lines of text and emits ANSI-colored output using [../render/README.md](../render/README.md) helpers.

## Interface
- `MaxLine` (64 KiB) [engine.go:MaxLine]
- `Highlighter` [engine.go:Highlighter]
- `New(c *rules.Compiled, starts []string, ansiMode string) *Highlighter` where `starts` is indexed like `c.Scopes` (see `colorscheme.Colorscheme.Starts`) and `ansiMode` is `strip` or `keep` [engine.go:New]
- `Highlight(dst, line) []byte` appends the colored line [engine.go:Highlighter.Highlight]
- `Reset()` returns to the default context [engine.go:Highlighter.Reset]

## Invariants
- Lines must arrive in order, one `Highlighter` per stream. It is not safe for concurrent use [engine.go:Highlighter]
- `line` has no trailing newline. A trailing `\r` is kept after the colors [engine.go:Highlighter.Highlight]
- Lines over `MaxLine`, or any line in `keep` mode, are appended unchanged [engine.go:Highlighter.Highlight]
- Stripping the escapes from the output gives the input, except overstrikes (man page bold/underline) are resolved first by `render.Plain` [engine.go:Highlighter.Highlight]
- If no start sequence is non-empty, text passes through without painting [engine.go:New]
- Exits run first (at most two context moves per line), then rules, then enters. The earliest rule that claims a byte keeps it, and a matching `Stop` rule ends rule processing [engine.go:Highlighter.process]
- Rules with a `Prefix` are skipped unless the line starts with it [engine.go:Highlighter.process]
- Each colored run ends with `render.Reset` [engine.go:Highlighter.emit]

## Side Effects
- Mutates the context state `ctx` between lines and reuses internal `paint` and `clean` buffers [engine.go:Highlighter]

## Verification
- Run: `go test ./internal/engine`

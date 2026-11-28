# render

## Overview
Turns styles into ANSI escape sequences, downgrades colors to what the terminal supports, and measures, wraps and cuts text with color sequences and wide characters in mind [color.go, cut.go, strip.go, width.go]. Used by [pipe](../pipe/README.md), [colorscheme](../colorscheme/README.md), [engine](../engine/README.md) and the pager in [mgnt](../mgnt/README.md).

## Interface
- `Depth` (`None`, `Basic16`, `Palette256`, `TrueColor`) with `String()`, and `DetectDepth(getenv)` [color.go].
- `Color{Kind, Index, R, G, B}`, `Kind` (`KindNone`, `KindANSI`, `KindIndex`, `KindRGB`), `ParseColor(s)`, `(Color).Hex()`, `(Color).RGB()` [color.go].
- `Style{FG, BG, Bold, Dim, Italic, Underline}`, `(Style).Start(d)` and `Reset` [color.go].
- `StripSGR(dst, src)`, `Plain(dst, src)`, `NeedsPlain(b)`, `VisibleWidth(b)`, `Rows(b, cols)` [strip.go].
- `Wrap(text, width) [][]byte`, `Count(text, width)`, `Cut(text, from, width)`, `Width(text)` [cut.go].

## Invariants
- `DetectDepth` returns `None` when `NO_COLOR` is non-empty or `TERM=dumb`. It does not look at whether output is a terminal. `COLORTERM` of truecolor or 24bit, or `TERM` containing "direct", gives `TrueColor`, `TERM` containing "256color" gives `Palette256`, otherwise `Basic16` [color.go:DetectDepth].
- `ParseColor` accepts `#rrggbb`, `#rgb`, an index 0..255, or the 16 ANSI names (`bright_` prefix for the upper 8). Anything else is an error [color.go:ParseColor].
- `Style.Start` returns "" when depth is `None` or the style is empty. RGB colors downgrade to the 256 cube or gray ramp, or to 16 colors by hue (not nearest RGB) [color.go:Style.Start, sgr, to256, to16].
- Only SGR sequences (`ESC [`, then digits, semicolons or colons, then `m`) are recognized as escapes. Others count as ordinary bytes [strip.go:sgrLen, StripSGR].
- `Plain` also resolves overstrike (X, backspace, X is bold, `_`, backspace, X is underline). Other backspaces are kept [strip.go:Plain].
- `Wrap`, `Count`, `Cut` and `Width` expand tabs to the next multiple of 8 and give color sequences zero width. `width` is clamped to at least 1 [cut.go:tokenize, Wrap, Count, Cut].
- `Wrap` carries active colors to the next row and ends each row with `Reset` if a color is active. An empty line is one empty row. `Count` equals `len(Wrap(...))` [cut.go:Wrap, Count].
- `Cut` replays colors set before the window, and turns a wide character cut in half into a space [cut.go:Cut].
- Character width is an approximation: control and combining characters are 0, East Asian wide and emoji ranges are 2, others 1 [width.go:runeWidth].
- `Rows` uses 80 columns when `cols < 1` [strip.go:Rows].

## Side Effects
None. All functions are pure. They append to the `dst` slice they are given.

## Verification
- Run: `go test ./internal/render`

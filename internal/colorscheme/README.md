# colorscheme

## Overview
Parses colorscheme TOML files and resolves scope names to styles for one theme (dark or light). Colors come from [../render/README.md](../render/README.md). TOML error line handling comes from [../config/README.md](../config/README.md).

## Interface
- `Dark`, `Light`, `Themes` [colorscheme.go:Themes]
- `Colorscheme{Name, Theme, Palette}` [colorscheme.go:Colorscheme]
- `Parse(path, data, theme) (*Colorscheme, error)` [colorscheme.go:Parse]
- `Check(path, data) error` parses for every theme [colorscheme.go:Check]
- `Error{Path, Line, Msg}` formatted as `path:line: msg` (no line when 0) [colorscheme.go:Error]
- `Resolve(scope) (render.Style, bool)` [colorscheme.go:Colorscheme.Resolve]
- `Scopes()` sorted scope names [colorscheme.go:Colorscheme.Scopes]
- `Starts(depth, scopes) []string` ANSI start sequences indexed like `scopes` [colorscheme.go:Colorscheme.Starts]

## Invariants
- A file needs a non-empty `name`, and unknown keys are errors [colorscheme.go:Parse]
- Palette tables must be `palette.dark` or `palette.light`. If the requested theme has none, the other palette is used for both [colorscheme.go:Parse]
- Style colors resolve first as palette names, then as literal colors via `render.ParseColor` [colorscheme.go:Parse]
- `Resolve` is a longest-prefix match on dotted names (`string.quoted` falls back to `string`) [colorscheme.go:Colorscheme.Resolve]
- Unstyled scopes get `""` in `Starts` [colorscheme.go:Colorscheme.Starts]

## Side Effects
- None. `Parse` works on bytes and does no file access [colorscheme.go:Parse]

## Verification
- Run: `go test ./internal/colorscheme`

# config

## Overview
Locates the user's config directory, reads and edits `config.toml`, and finds rule and colorscheme files, both built-in (embedded via `magenta.FS`) and user-provided.

## Interface
- `Config`, `Keys`, `Default()`, `DefaultPreviewWindow`, `Themes` [config.go:Config]
- `Dir()`, `Path()`, `UserDir(kind)` [config.go:Dir]
- `Load()`, `LoadFile(path)` [config.go:LoadFile]
- `Config.Validate()`, `Config.Apply(key, value)` (one run only), `Config.Get(key)`, `SettingKeys()` [config.go:Config.Apply]
- `Set(key, value)`, `SetFile(path, key, value)` edit the file in place [config.go:SetFile]
- `LegacyTheme(value)` maps old `theme` values such as `magenta-dark` [config.go:LegacyTheme]
- `ParseErrorLine(err)` [tomlerr.go:ParseErrorLine]
- `Kind` (`Rules`, `Colorschemes`), `File`, `BuiltinNames`, `Builtin`, `Find`, `List` [files.go:Find]

## Invariants
- `Dir` is `$XDG_CONFIG_HOME/magenta`, else `~/.config/magenta` [config.go:Dir]
- A missing config file gives `Default()`. Any load error returns `Default()` with the error [config.go:LoadFile]
- Unknown settings are errors. `Validate` requires a non-empty colorscheme, theme in `Themes`, buffer of at least 1, ansi `strip` or `keep` [config.go:Config.Validate]
- Old theme values load as a colorscheme and are listed in `Deprecated`. An explicit `colorscheme` wins [config.go:LoadFile]
- `Apply` changes `c` only when the whole new value validates [config.go:Config.Apply]
- A user file with the same name as a built-in overrides it. A file's name comes from its `name` key, else its file name [files.go:Find]
- `List` is sorted by name [files.go:List]
- `ParseErrorLine` subtracts one when the parser reports the line after an unexpected newline [tomlerr.go:ParseErrorLine]

## Side Effects
- `SetFile` creates the directory, writes `path.tmp`, validates it with `LoadFile`, then renames over the target. Comments and other lines are kept [config.go:SetFile]
- `Dir` reads `XDG_CONFIG_HOME` and the home directory [config.go:Dir]
- `Find`, `List` read the user's `rules` or `colorschemes` directory [files.go:userFiles]

## Verification
- Run: `go test ./internal/config`

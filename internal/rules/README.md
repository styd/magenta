# rules

## Overview
Parses, validates and compiles TOML rule files [file.go]. Rule files come from [config](../config/README.md) (built-in rules plus user overrides). The compiled form is run by [engine](../engine/README.md), and [detect](../detect/README.md) and [pipe](../pipe/README.md) use `Detector` to pick a rule. The `magenta` commands in [magentacli](../magentacli/README.md) use `Validate` and `File`.

## Interface
- Parsed types: `File` (name, detect, filenames, sample, contexts), `ContextDef`, `RuleDef`, `EnterDef`, `ExitDef` [file.go].
- `Parse(path, data) (*File, error)` and `Error{Path, Line, Msg}` whose text is `path:line: message` [file.go:Parse, Error].
- `(*File).Compile() (*Compiled, error)` returns the first error. `(*File).Validate() []*Error` returns all of them [compile.go:Compile, Validate].
- Compiled types: `Compiled{Name, Scopes, Contexts}`, `Context`, `Rule`, `Enter`, `Exit` [compile.go].
- `(*Compiled).MatchesAny(line)` and `(*Rule).Matches(line)` [compile.go].
- `Loader` interface (`Detectors`, `Load`, `File`), the implementation `ConfigLoader`, and `Detector`/`Pattern` with `(*Detector).MatchFilename(file)` and `(*File).Detector()` [loader.go].

## Invariants
- Unknown TOML keys and a missing `name` fail `Parse` [file.go:Parse].
- `Contexts[0]` is "default", the rest are sorted by name. A file without a "default" context is an error [file.go:contextNames, compile.go:build].
- Scopes are interned into `Compiled.Scopes` and rules refer to them by index. A scope must match lowercase dotted names, and the file name must match `[A-Za-z0-9][A-Za-z0-9._-]*` [compile.go:scope, scopeRe, nameRe].
- A rule needs `regex` or `prefix`, and needs either `scope` or `captures` but not both. The number of `captures` must equal the regex capture groups, and `""` skips a group (id -1) [compile.go:context].
- An enter needs a `regex` and a known `to`. An exit needs exactly one of `regex` or `unless`, and `to` defaults to "default" [compile.go:context].
- Cycles in enter transitions are rejected. Exit transitions are not edges [compile.go:checkCycles].
- `Validate` also reports sample lines that no rule matches, but only when compiling succeeded [compile.go:Validate, checkSamples].
- Filename globs are matched against the base name with `path.Match` [loader.go:MatchFilename].
- `Detectors` skips files with problems and returns their errors separately. `Compile` errors surface only at `Load` [loader.go:ConfigLoader.Detectors, Load].
- `Detector` compiles only the detect regexes and globs, not the whole file [loader.go:Detector].

## Side Effects
- `ConfigLoader` reads rule files through `config.List` and `config.Find` for `config.Rules` [loader.go:ConfigLoader]. Nothing else touches disk or the network.
- Other functions are pure.

## Verification
- Run: `go test ./internal/rules`

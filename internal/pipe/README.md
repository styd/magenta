# pipe

## Overview
Turns raw input lines into colored lines. It samples the start of a log, picks a rule file with [detect](../detect/README.md), locks on, and re-checks the choice after a long run of lines the rule does not recognize. Used by the plain filter (`Drive`) and by the interactive view (`Driver`). See also [engine](../engine/README.md), [rules](../rules/README.md), [lines](../lines/README.md), [render](../render/README.md) and [colorscheme](../colorscheme/README.md).

## Interface
- `Config{ANSI, Colorscheme, Depth, Loader, Filename, Warn}`: inputs for one pipeline. `ANSI` is "strip" or "keep", `Filename` is "" for stdin, `Warn` may be nil [pipe.go:Config].
- `Emit func(line []byte, nl bool)`: sink for colored lines [pipe.go:Emit].
- `New(cfg) *Pipeline` and the methods `Line`, `EndBatch(late, emit)`, `Timeout`, `Finish`, `Rule()`, `Decided()` [pipe.go:Pipeline].
- `NewDriver(p, emit) *Driver` with `C()`, `Tick()`, `Handle(*lines.Batch) (eof, err)`, `Stop()` [pipe.go:Driver].
- `Drive(in <-chan *lines.Batch, p, emit, idle func() bool) error`: runs a whole input to its end [pipe.go:Drive].

## Invariants
- A Pipeline is not safe for concurrent use, one per input [pipe.go:Pipeline].
- The bytes passed to `Emit` are valid only during the call [pipe.go:Emit].
- Until the rule is decided, lines are copied and held back. They are emitted in order by `decide`, which runs when `detect.SampleLines` lines are pending, on a late `EndBatch`, on `Timeout` (with at least one pending line), or on `Finish` [pipe.go:Line, EndBatch, Timeout, Finish, decide].
- Detection runs on ANSI-stripped text (`render.Plain`) [pipe.go:decide].
- If `Depth == render.None` or `ANSI == "keep"`, the pipeline starts decided in passthrough and never loads detectors [pipe.go:New].
- If a rule fails to load, it falls back to `detect.Fallback`. If that fails too, it warns and passes lines through without coloring [pipe.go:lockOn].
- After `detect.RedetectAfter` consecutive lines that match none of the locked rule's detect patterns, detection reruns on the last `detect.SampleLines` lines. It switches only if the pick is not the fallback, differs from the current rule, and its top score covers at least 4/5 of the sample [pipe.go:watch].
- Passthrough with `ANSI != "keep"` strips escapes from the text [pipe.go:emitLine].
- `Drive` calls `Finish` when the channel closes. `idle` is called when the input has drained, and if it returns true Drive stops [pipe.go:Drive].
- `Handle` releases the batch before returning [pipe.go:Driver.Handle].

## Side Effects
- `New` starts a goroutine that calls `Loader.Detectors()`. The first decision blocks on its result [pipe.go:New, detectors].
- `NewDriver` starts a `time.Timer` of `detect.SampleWait` unless already decided. `Stop` releases it [pipe.go:NewDriver, Stop].
- Rule file problems are reported through `Config.Warn` [pipe.go:warn].

## Verification
- Run: `go test ./internal/pipe`

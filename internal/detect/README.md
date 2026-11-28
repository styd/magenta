# detect

## Overview
Chooses which rule file fits a log by scoring each rule's detect patterns against a sample of lines. Both `mgnt` and `magenta detect` call `Choose`, so they agree. Rule types come from [../rules/README.md](../rules/README.md).

## Interface
- `SampleLines` (10), `SampleWait` (50ms), `FilenameBonus` (10), `RedetectAfter` (100), `Fallback` (`"generic"`) [detect.go:SampleLines]
- `PatternHit`, `Score`, `Result` [detect.go:Result]
- `Threshold(sampled) int` [detect.go:Threshold]
- `Choose(dets []*rules.Detector, lines [][]byte, filename string) Result` [detect.go:Choose]

## Invariants
- Threshold is 1 when fewer than 4 lines were sampled, else 2 [detect.go:Threshold]
- Total is the count of lines matching at least one pattern plus `FilenameBonus` when a filenames glob matches. `filename` may be empty [detect.go:Choose]
- Scores are sorted by total, then matched lines, then name, all deterministic [detect.go:Choose]
- The top rule is picked only if its total reaches the threshold, else `Fallback` [detect.go:Choose]
- Input lines must have no ANSI escapes. A trailing `\r` is trimmed before matching [detect.go:Choose]

## Side Effects
- None. `Choose` is pure over its inputs [detect.go:Choose]

## Verification
- Run: `go test ./internal/detect`

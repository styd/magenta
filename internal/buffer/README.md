# buffer

## Overview
A bounded, concurrency-safe ring of the most recent colored lines. Each line gets a global sequence number so the search and preview code can find it again. Lines are copied in and copied out.

## Interface
- `Line{Seq, Text}` [ring.go:Line]
- `New(capacity) *Ring` (capacity below 1 becomes 1) [ring.go:New]
- `Append(text) uint64` stores a copy and returns the sequence number [ring.go:Ring.Append]
- `Close()`, `Closed()` [ring.go:Ring.Close]
- `Changed() <-chan struct{}` closed on the next append or close [ring.go:Ring.Changed]
- `Bounds()`, `Capacity()`, `Next()` [ring.go:Ring.Bounds]
- `Get(seq)` and `Collect(from, max)` return copies [ring.go:Ring.Get]
- `Window(seq, rows, rowsOf)` returns lines centered on `seq` plus the focus index [ring.go:Ring.Window]
- `From(start, rows, rowsOf)` and `MaxStart(rows, rowsOf)` for scrolling by terminal rows [ring.go:Ring.From]

## Invariants
- Sequence numbers start at 1, rise by one per line and are never reused, even after eviction [ring.go:Ring]
- Line `seq` lives in slot `(seq-1) % capacity`, so the ring keeps the newest `capacity` lines [ring.go:Ring.Append]
- `Get` and `Window` return false or `nil, 0` for seq 0, evicted, or not yet stored lines [ring.go:Ring.Get]
- `Collect` starts at the oldest stored line when `from` was evicted [ring.go:Ring.Collect]
- A line costs at least 1 row, whatever `rowsOf` returns. `From` returns at least one line when any is stored [ring.go:Ring.from]
- Fetch `Changed()` before inspecting the ring so no change is missed [ring.go:Ring.Changed]
- All methods lock internally, so the Ring is safe for concurrent use [ring.go:Ring]

## Side Effects
- `Append` and `Close` (first call only) close the current `changed` channel and replace it, waking all waiters [ring.go:Ring.notify]
- `Append` reuses the evicted slot's byte slice (`s.Text[:0]`) [ring.go:Ring.Append]

## Verification
- Run: `go test ./internal/buffer`

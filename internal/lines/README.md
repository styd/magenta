# lines

## Overview
Reads an `io.Reader` on its own goroutine and delivers lines in batches over a channel, so the consumer can also wait on timers and keys.

## Interface
- `Read(r io.Reader, done <-chan struct{}) <-chan *Batch` [lines.go:Read]
- `Batch` with `Len()`, `At(i) ([]byte, hasNewline bool)`, `Release()`, and fields `EOF`, `Err` [lines.go:Batch]
- `MaxChunk` (1 MiB) [lines.go:MaxChunk]
- `Split(data) [][]byte` for tests and small inputs [lines.go:Split]

## Invariants
- A batch ends when the reader has nothing more buffered, or at 4096 lines or 1 MiB, so consumers can flush after each batch [lines.go:Read]
- The last batch has `EOF` true, then the channel is closed. `Err` is a read error other than EOF [lines.go:Read]
- A line longer than `MaxChunk` is split into pieces, all but the last reported with no newline, so writing them in order reproduces the input [lines.go:MaxChunk]
- A final line without a newline is delivered with `nl` false [lines.go:Read]
- Text from `At` is valid only until `Release`. The batch must not be used afterwards [lines.go:Batch.At]
- The channel has a buffer of 4 batches [lines.go:Read]

## Side Effects
- `Read` starts a goroutine with a 256 KiB `bufio.Reader`. Closing `done` stops it [lines.go:Read]
- Batches come from a `sync.Pool`, `Release` returns them [lines.go:pool]

## Verification
- Run: `go test ./internal/lines`

# tty

## Overview
Puts the controlling terminal into cbreak mode and reads keys from it. mgnt's stdin is the log, so keys come from the terminal device instead [tty.go]. Used by the interactive view in [mgnt](../mgnt/README.md) and by [search](../search/README.md) hand-offs to fzf.

## Interface
- `Terminal` interface: `Cbreak`, `Restore`, `StartKeys() <-chan byte`, `StopKeys`, `Query(request, timeout) (reply, ok)`, `Size() (rows, cols)`, `Close` [tty.go:Terminal].
- `ErrUnsupported` [tty.go:ErrUnsupported].
- Key constants `KeySearch` ('/'), `KeyQuit` ('q'), `KeyPage` (' '), `KeyLine` ('\r') [tty.go].
- `Open() (Terminal, error)` on every platform. On Unix it opens `/dev/tty`, on Windows it opens CONIN$ and CONOUT$ [tty_unix.go:Open, tty_windows.go:Open].
- `OpenPath(path) (*Dev, error)` and the `Dev` type, Unix only (darwin, the BSDs and linux) [tty_unix.go:OpenPath].

## Invariants
- `Cbreak` clears line editing and echo only. Output processing and Ctrl-C stay on [tty.go:Terminal, tty_unix.go:Cbreak, tty_windows.go:Cbreak].
- `Restore` restores the mode saved at the first `Cbreak`. It is a no-op if cbreak is not active or after Close, so it is safe to call repeatedly [tty_unix.go:Restore].
- `StopKeys` returns only after the reader goroutine has exited, so another program can take the terminal. Unread keys stay in the terminal queue [tty.go:Terminal, tty_unix.go:StopKeys].
- `StartKeys` returns an already closed channel if a reader is running or the device is closed. Keys are dropped when the 64-byte channel buffer is full [tty_unix.go:StartKeys, readKeys].
- `Query` must not run while keys are being read. A reply is complete when it contains BEL or ESC followed by a backslash. No reply in time gives `ok` false [tty.go:Terminal, endsReply].
- `Size` returns 24 rows by 80 columns when unknown [tty_unix.go:Size, tty_windows.go:Size].
- Platform split: termios ioctls are `TIOCGETA/TIOCSETA` on darwin and the BSDs, and `TCGETS/TCSETS` on linux [tty_bsd.go, tty_linux.go].
- On platforms other than those and Windows, `Open` returns `ErrUnsupported`, so mgnt is then a plain filter [tty_other.go:Open].

## Side Effects
- Unix: opens the device with `O_NOCTTY|O_CLOEXEC`, creates a wake-up pipe, changes termios of the terminal, and writes a byte to the pipe in `StopKeys` [tty_unix.go:OpenPath, Cbreak, StopKeys].
- Windows: changes console input and output modes. Cbreak enables virtual terminal input and output processing so escapes work as on Unix. It uses a manual-reset event to stop the reader [tty_windows.go:Cbreak, Open].
- `Query` writes the request to the terminal [tty_unix.go:Query, tty_windows.go:Query].
- `Close` stops the reader, restores the mode, and closes the handles [tty_unix.go:Close, tty_windows.go:Close].

## Verification
- Run: `go test ./internal/tty`

# cmd

## Overview
Entry points for the two binaries of the module. Each is a one-line `main` that calls a `Run` function in `internal` and exits with its code.

## Subdirectories & Boundaries
- mgnt: [./mgnt/README.md](./mgnt/README.md) - the `mgnt` log viewer, delegates to `internal/mgnt`.
- magenta: [./magenta/README.md](./magenta/README.md) - the `magenta` rule, colorscheme and settings manager, delegates to `internal/magentacli`.

# internal

## Overview

The packages behind both commands. A line of input goes from `lines` through `pipe` (which picks a rule with `detect`) and `engine` (which colors it with a compiled `rules` file and a `colorscheme`, through `render`). In `mgnt` the colored lines go into a `buffer` ring, a view shows them, and `search` runs fzf over the ring. `tty` and `background` serve the terminal side. `config` finds the config directory and the built-in and user rule and colorscheme files. `cli` holds what `mgnt` and `magenta` share.

## Subdirectories & Boundaries

- background: [./background/README.md](./background/README.md) - dark or light terminal background, from an override, the terminal's reply, or COLORFGBG.
- buffer: [./buffer/README.md](./buffer/README.md) - the concurrency-safe ring of recent lines with sequence numbers that are never reused.
- cli: [./cli/README.md](./cli/README.md) - admin subcommand words, mgnt-only flag detection, and the version string.
- colorscheme: [./colorscheme/README.md](./colorscheme/README.md) - colorscheme files and scope resolution (longest dotted prefix wins).
- config: [./config/README.md](./config/README.md) - config.toml, the config directory, and lookup of built-in and user files.
- detect: [./detect/README.md](./detect/README.md) - scores rule detect patterns against sampled lines and picks a rule.
- engine: [./engine/README.md](./engine/README.md) - applies a compiled rule file to one line at a time.
- lines: [./lines/README.md](./lines/README.md) - reads input on a goroutine and delivers batches of lines.
- magentacli: [./magentacli/README.md](./magentacli/README.md) - the `magenta` command (cobra).
- mgnt: [./mgnt/README.md](./mgnt/README.md) - the `mgnt` command: plain filter, follow view, pager.
- pipe: [./pipe/README.md](./pipe/README.md) - samples the start of the input, picks a rule, and colors the lines.
- render: [./render/README.md](./render/README.md) - ANSI output, color depth, and cutting and wrapping colored lines.
- rules: [./rules/README.md](./rules/README.md) - parsing, validating, and compiling rule files, and the Loader interface.
- search: [./search/README.md](./search/README.md) - fzf, its version handling, and the preview helper.
- tty: [./tty/README.md](./tty/README.md) - cbreak mode and key reading on the controlling terminal.

# logfile-analyzer

A desktop application for viewing and searching large log files, built with
Tauri. It memory-maps log files on the Rust side so you can open and search
gigabyte-scale logs without waiting for the whole file to load, then filter,
search, and navigate the results from a fast native UI. It's aimed at
developers and ops engineers who need to dig through verbose log output to
find what actually matters.

## Features

- Memory-mapped viewing and search of large log files, with regex support
  and parallelized scanning (`memmap2`, `regex`, `rayon`)
- Saved workspaces, so you can reopen a log file with its search, filter,
  and highlight state intact
- Timestamp-range filtering, including support for extended/non-standard
  timestamp formats
- Search history, so previous queries are easy to re-run
- Highlight-and-navigate: mark matches and jump between them in the log view
- Embedded MCP (Model Context Protocol) server for integrating with AI
  agents and other tools
- Auto-update support with signature verification
- SQLite-backed persistence for workspaces and settings

## Prerequisites

- [Node.js](https://nodejs.org/) and [pnpm](https://pnpm.io/) (see
  `pnpm-lock.yaml`)
- [Rust](https://www.rust-lang.org/) via [rustup](https://rustup.rs/) — the
  toolchain version is pinned in `rust-toolchain.toml` and will be installed
  automatically
- Tauri v2's platform-level system dependencies for your OS (Linux, macOS,
  or Windows) — see the
  [Tauri prerequisites guide](https://v2.tauri.app/start/prerequisites/)

## Installation & Development

Install dependencies:

```bash
pnpm install
```

Run the full desktop app in development mode:

```bash
pnpm tauri dev
```

## Testing

Run the automated test suite:

```bash
pnpm test
```

## Building for Production

Produce a distributable, packaged application for your platform:

```bash
pnpm tauri build
```

## License

This project is licensed under the [GNU General Public License v3.0](./LICENSE)
(GPL-3.0). In short: you're free to use, study, modify, and redistribute
this software, but any modified or redistributed version must also be
released under GPL-3.0 with its accompanying source code — closed-source or
proprietary derivatives are not permitted. See the [LICENSE](./LICENSE) file
for the full terms.

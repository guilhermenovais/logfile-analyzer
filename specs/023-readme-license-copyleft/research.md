# Phase 0 Research: README and Copyleft License

All items from the spec's Assumptions section were already resolved with the
project owner during specification, so there are no outstanding
`NEEDS CLARIFICATION` markers. This document records the rationale behind
each resolved decision for traceability.

## Decision: License choice - GPL-3.0

- **Decision**: Use the GNU General Public License, version 3 (GPL-3.0), as
  the project's copyleft license.
- **Rationale**: logfile-analyzer is an end-user desktop application, not a
  library or network service. GPL-3.0 is the standard strong-copyleft choice
  for that shape of project: it requires that modified or redistributed
  versions remain under the same license and that source code accompanies
  binary distribution, without imposing library-linking exceptions (LGPL) or
  network-use triggers (AGPL) that don't apply here.
- **Alternatives considered**:
  - **LGPL-3.0**: Rejected - designed for libraries where proprietary code
    links against the project; not applicable to a standalone desktop app.
  - **AGPL-3.0**: Rejected - its distinguishing clause covers network/SaaS
    use of a modified version; logfile-analyzer has no server-hosted mode.
  - **MIT/Apache-2.0 (permissive)**: Rejected - these are not copyleft; the
    user explicitly asked for a copyleft license.

## Decision: License text source and placement

- **Decision**: Copy the official, unmodified GPL-3.0 license text
  (https://www.gnu.org/licenses/gpl-3.0.txt) into a `LICENSE` file at the
  repository root; do not duplicate it inline in the README.
- **Rationale**: GitHub's and other platforms' automated license detectors
  match against the canonical license text; any paraphrasing or partial text
  would fail detection (violates SC-003 / FR-007). Keeping the full text out
  of the README keeps the README scannable (Principle III, Simplicity).

## Decision: `package.json` / `Cargo.toml` metadata

- **Decision**: Set `"license": "GPL-3.0-or-later"` in `package.json`
  (current npm/SPDX convention for "this version or any later version of
  GPL-3.0", matching standard GPL-3.0 boilerplate language "either version 3
  of the License, or (at your option) any later version"). Set the matching
  `license = "GPL-3.0-or-later"` field in `src-tauri/Cargo.toml` for
  consistency across both halves of the Tauri project, even though the spec
  only requires the `package.json` field (FR-008).
- **Rationale**: Tooling (npm, cargo, GitHub's dependency graph, SPDX
  scanners) reads these fields to report license metadata programmatically;
  leaving them absent or mismatched from the LICENSE file would contradict
  FR-008 and confuse downstream tooling.
- **Alternatives considered**: `"GPL-3.0-only"` - rejected because the
  standard GPL-3.0 license text itself grants the "or later version" option
  by default unless the copyright notice restricts it, and the owner did not
  request that restriction.

## Decision: Copyright notice holder and year

- **Decision**: The LICENSE file's suggested copyright notice (and any
  copyright line surfaced in the README) uses "Guilherme Novais" and the
  current year (2026), per the spec's Assumptions section.
- **Rationale**: Confirmed directly with the project owner (git user
  identity matches: `Guilherme Novais`) during specification; no further
  research needed.

## Decision: README scope and audience

- **Decision**: Single `README.md` combining both prospective-user framing
  (what the app does) and prospective-contributor framing (how to build/run
  it), rather than splitting into README + separate CONTRIBUTING/SETUP docs.
- **Rationale**: Matches spec Assumptions; no CONTRIBUTING.md or similar
  governance doc currently exists or is requested. Keeping one file matches
  Principle III (Simplicity & Minimal Footprint) - no new doc files beyond
  README + LICENSE.

## Decision: Source of "what the app does" and feature list content

- **Decision**: Derive the description and feature list from the existing
  codebase (`src/pages`, `src/components`, `src-tauri/Cargo.toml`
  dependencies, and `specs/` feature history) rather than inventing
  capabilities. Confirmed observed capabilities include: viewing/searching
  large log files (memory-mapped, Rust-side parsing via `memmap2`/`regex`/
  `rayon`), saved workspaces, timestamp-range filtering (including extended
  timestamp formats per `specs/021-extended-timestamp-parsing`), search
  history, highlight-and-navigate, an embedded MCP server
  (`rmcp`/`axum`/`tokio`) for agent/tool integration, auto-update support
  (`tauri-plugin-updater` with `minisign-verify` signature checks), and a
  SQLite-backed persistence layer (`rusqlite`).
- **Rationale**: FR-001/FR-002/FR-003 require accurate, project-specific
  content; reading actual source avoids describing aspirational or
  nonexistent features.

## Decision: Prerequisites and commands to document

- **Decision**: Document prerequisites as Node.js + pnpm (per
  `pnpm-lock.yaml`) and Rust (via `rust-toolchain.toml`) plus platform-level
  Tauri v2 system dependencies. Document commands read directly from
  `package.json` scripts: `pnpm install`, `pnpm dev` (or `pnpm tauri dev` for
  the full desktop shell), `pnpm test`, and `pnpm tauri build` for a
  distributable package.
- **Rationale**: FR-004/FR-005 require these to be accurate and directly
  runnable; sourcing them from the actual `package.json`/lockfile/toolchain
  files (rather than guessing) satisfies SC-002 (zero additional questions
  to the project owner).

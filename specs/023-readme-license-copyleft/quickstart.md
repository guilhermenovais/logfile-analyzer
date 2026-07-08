# Quickstart: Verifying the README and License Feature

This feature has no automated test suite (it's documentation/licensing
content), so verification is manual. Use these steps to confirm each user
story and acceptance scenario from `spec.md` is satisfied.

## 1. Verify README conveys purpose (User Story 1)

1. Open `README.md` fresh, as if unfamiliar with the project.
2. Confirm the first section (before any setup instructions) states in
   plain language what logfile-analyzer does and who it's for.
3. Confirm no leftover "Tauri + React + Typescript" template boilerplate
   remains anywhere in the file (FR-001, SC-004).
4. Confirm a scannable list of key features/capabilities is present
   (FR-003).

## 2. Verify setup instructions work (User Story 2)

On a clean checkout (or a machine without the toolchain installed):

1. Read the README's Prerequisites section and install exactly what it
   lists (Node.js + pnpm, Rust via `rust-toolchain.toml`, any OS-level Tauri
   v2 system dependencies) - nothing more, nothing less (FR-004).
2. Run the documented install command:
   ```bash
   pnpm install
   ```
3. Run the documented dev command and confirm the app launches:
   ```bash
   pnpm tauri dev
   ```
4. Run the documented test command and confirm it executes the suite:
   ```bash
   pnpm test
   ```
5. Run the documented production build command and confirm it produces a
   packaged application:
   ```bash
   pnpm tauri build
   ```
6. Confirm all four commands match what's actually in `package.json` -
   no drift between README and scripts (FR-005, SC-002).

## 3. Verify licensing (User Story 3)

1. Confirm a `LICENSE` file exists at the repository root.
2. Diff its contents against the canonical GPL-3.0 text
   (https://www.gnu.org/licenses/gpl-3.0.txt) to confirm it is complete and
   unmodified (FR-007).
3. Confirm `package.json` has `"license": "GPL-3.0-or-later"` (FR-008).
4. Confirm the README's License section names GPL-3.0, gives a plain-
   language summary (must distribute source for modified/distributed
   versions; no closed-source/proprietary derivatives), and links to
   `LICENSE` rather than repeating its full text (FR-006, FR-009).
5. Push/view the repository on GitHub (or run a local SPDX/license
   detector) and confirm it identifies the license as GPL-3.0 from the
   `LICENSE` file alone (SC-003).

## Done criteria

All three sections above pass with no manual corrections needed and no
questions back to the project owner (SC-001, SC-002).

---

description: "Task list for README and Copyleft License feature"
---

# Tasks: README and Copyleft License

**Input**: Design documents from `/specs/023-readme-license-copyleft/`
**Prerequisites**: plan.md, spec.md, research.md, data-model.md (N/A), quickstart.md

**Tests**: Not applicable. Per plan.md's Constitution Check (Principle IV), this
feature produces only prose/licensing artifacts with no executable behavior;
verification is manual via `quickstart.md`, tracked in the Polish phase below.

**Organization**: Tasks are grouped by user story (from spec.md) to enable
independent verification of each story's acceptance scenarios. Most tasks edit
`README.md`, so within-file tasks are sequential regardless of story grouping
(see Dependencies section) — the [P] marker is reserved for tasks touching
distinct files (`LICENSE`, `package.json`, `src-tauri/Cargo.toml`).

## Path Conventions

Repository-root files only: `README.md`, `LICENSE`, `package.json`,
`src-tauri/Cargo.toml`. No `src/` or `tests/` changes (per plan.md's Project
Structure).

---

## Phase 1: Setup

**Purpose**: Confirm the baseline state before any content is written

- [X] T001 Confirm baseline: verify no `LICENSE` file exists at the repository root and that `README.md` still contains only the generic "Tauri + React + Typescript" template text and "Recommended IDE Setup" section (establishes the "before" state for SC-004's 100%-replaced check)

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Remove all template boilerplate and lay down the section skeleton that every user story fills in

**⚠️ CRITICAL**: No user story content can be written until this phase is complete

- [X] T002 Replace all content in `README.md`: remove the generic "Tauri + React + Typescript" heading, intro paragraph, and "Recommended IDE Setup" section entirely, and replace with a `# logfile-analyzer` title plus empty section headings, in order: Description (no heading text needed, sits directly under title), `## Features`, `## Prerequisites`, `## Installation & Development`, `## Testing`, `## Building for Production`, `## License` (FR-001, SC-004)

**Checkpoint**: Skeleton in place — user story content can now be added (sequentially, since all stories but US3's non-README tasks share this one file)

---

## Phase 3: User Story 1 - Understand the project at a glance (Priority: P1) 🎯 MVP

**Goal**: A first-time visitor can state in their own words what logfile-analyzer does within the first few lines of the README, and see a scannable feature list

**Independent Test**: Hand `README.md` to someone unfamiliar with the project; confirm they can describe what the app does and who it's for within a minute of reading just the top section and Features list

### Implementation for User Story 1

- [X] T003 [US1] In `README.md`, write the plain-language description directly under the `# logfile-analyzer` title (before any other section): what the app is (a desktop log-file viewing/searching tool built with Tauri), the problem it solves (making large log files searchable and navigable), and who it's for (developers/ops engineers analyzing log output) — no jargon, no setup instructions yet (FR-002, SC-001)
- [X] T004 [US1] In `README.md`, fill in the `## Features` section as a scannable bulleted list derived from the codebase per research.md: memory-mapped large-file viewing & search (memmap2/regex/rayon), saved workspaces, timestamp-range filtering including extended timestamp formats, search history, highlight-and-navigate, embedded MCP server for agent/tool integration, auto-update support with signature verification, SQLite-backed persistence (FR-003)

**Checkpoint**: User Story 1 is independently verifiable — README's opening section + Features list convey purpose without needing setup or license content

---

## Phase 4: User Story 2 - Get the app running locally (Priority: P1)

**Goal**: A developer with nothing but the README can install prerequisites, run the app in dev mode, run tests, and produce a packaged build

**Independent Test**: On a clean checkout, follow only the README's Prerequisites/Installation & Development/Testing/Building sections and confirm the app builds, runs, and packages with zero additional questions

### Implementation for User Story 2

- [X] T005 [US2] In `README.md`, fill in the `## Prerequisites` section listing required tooling: Node.js + pnpm (per `pnpm-lock.yaml`), Rust via `rust-toolchain.toml`, and a note plus link pointing to Tauri v2's platform-level system dependencies (Linux/macOS/Windows) (FR-004)
- [X] T006 [US2] In `README.md`, fill in the `## Installation & Development` section documenting `pnpm install` (install dependencies) and `pnpm tauri dev` (run the full desktop app in development mode), matching `package.json` scripts exactly (FR-005)
- [X] T007 [US2] In `README.md`, fill in the `## Testing` section documenting `pnpm test` to run the automated test suite, matching the `test` script in `package.json` (FR-005)
- [X] T008 [US2] In `README.md`, fill in the `## Building for Production` section documenting `pnpm tauri build` to produce a distributable packaged application (FR-005)

**Checkpoint**: User Stories 1 AND 2 both independently satisfied — README now fully explains what the app is and how to build/run it

---

## Phase 5: User Story 3 - Understand usage and redistribution rights (Priority: P2)

**Goal**: A downstream user or contributor can find the full GPL-3.0 license text at the repo root, see it correctly reflected in project metadata, and understand its implications from the README

**Independent Test**: Confirm a `LICENSE` file exists at the repository root with recognizable GPL-3.0 text, `package.json`/`Cargo.toml` report the matching license, and the README's License section names the license and links to the file

### Implementation for User Story 3

- [X] T009 [P] [US3] Create `LICENSE` at the repository root containing the complete, unmodified GNU General Public License v3.0 text from https://www.gnu.org/licenses/gpl-3.0.txt (verbatim, no paraphrasing) (FR-007, SC-003)
- [X] T010 [P] [US3] In `package.json`, add `"license": "GPL-3.0-or-later"` (FR-008)
- [X] T011 [P] [US3] In `src-tauri/Cargo.toml`, add `license = "GPL-3.0-or-later"` to the `[package]` section, matching `package.json` for consistency across both halves of the Tauri project (research.md decision)
- [X] T012 [US3] In `README.md`, fill in the `## License` section: name GPL-3.0 explicitly, give a plain-language summary (modified/distributed versions must also be released under GPL-3.0 with accompanying source; no closed-source/proprietary derivatives permitted), and link to the `LICENSE` file rather than duplicating its text (depends on T009 for an accurate link target) (FR-006, FR-009)

**Checkpoint**: All three user stories independently functional — README is complete and licensing artifacts are consistent across `LICENSE`, `package.json`, and `Cargo.toml`

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Final consistency checks spanning all three stories

- [X] T013 Proofread `README.md` end-to-end: confirm headings alone convey purpose, setup, and license to a skim reader (Edge Cases); confirm no leftover "Tauri + React + Typescript" template text remains anywhere via `grep -ri "tauri + react" README.md` returning no matches (FR-001, SC-004); confirm no single-OS assumption is implied where the app is in fact cross-platform
- [X] T014 Run `specs/023-readme-license-copyleft/quickstart.md` end-to-end: verify all three sections (README conveys purpose, setup instructions work against actual `package.json` scripts, licensing files/fields/README are consistent and match the canonical GPL-3.0 text) pass with no corrections needed

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies — start immediately
- **Foundational (Phase 2)**: Depends on Setup (T001) — BLOCKS all user story README content (T003-T008, T012)
- **User Story 1 (Phase 3)**: Depends on Foundational (T002)
- **User Story 2 (Phase 4)**: Depends on Foundational (T002); independent of User Story 1's content but shares the same file, so sequence after Phase 3 to avoid merge conflicts
- **User Story 3 (Phase 5)**: T009/T010/T011 depend only on Setup (T001) — can run any time, in parallel with Phases 3-4. T012 depends on Foundational (T002) and, for an accurate link, on T009; it also shares `README.md` with Phases 3-4, so sequence last within the README edit track
- **Polish (Phase 6)**: Depends on all of the above being complete

### Important: Same-File Sequencing

T002, T003, T004, T005, T006, T007, T008, and T012 all edit `README.md`. Even
though they're grouped by user story for traceability, they must be applied
**in task-ID order** to avoid clobbering each other's edits — none of them
carry a `[P]` marker for this reason.

### Parallel Opportunities

- T009 (`LICENSE`), T010 (`package.json`), T011 (`src-tauri/Cargo.toml`) touch three distinct files with no dependencies on each other — run these three together, and they may run concurrently with the entire README edit track (T002-T008, T012 excepted since T012 wants T009 done first)

---

## Parallel Example: User Story 3 non-README tasks

```bash
# Launch together — three distinct files, no shared state:
Task: "Create LICENSE at repository root with full unmodified GPL-3.0 text"
Task: "Add \"license\": \"GPL-3.0-or-later\" to package.json"
Task: "Add license = \"GPL-3.0-or-later\" to src-tauri/Cargo.toml [package] section"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup (T001)
2. Complete Phase 2: Foundational (T002)
3. Complete Phase 3: User Story 1 (T003-T004)
4. **STOP and VALIDATE**: hand README to someone unfamiliar with the project and confirm they can describe the app in one sentence (SC-001)

### Incremental Delivery

1. Setup + Foundational → skeleton README ready
2. Add User Story 1 (T003-T004) → validate → README explains the product
3. Add User Story 2 (T005-T008) → validate on a clean checkout → README explains setup/build
4. Add User Story 3 (T009-T012, can start T009-T011 as early as Phase 1 finishes) → validate license detection → README explains rights/obligations
5. Polish (T013-T014) → final sign-off via quickstart.md

---

## Notes

- No automated tests are generated for this feature (prose/licensing content only — see plan.md Constitution Check, Principle IV); verification is manual via T014/quickstart.md
- [P] tasks here = different files (`LICENSE`, `package.json`, `Cargo.toml`) only; all `README.md` edits are sequential
- Commit after each phase checkpoint
- Total: 14 tasks (US1: 2, US2: 4, US3: 4, Setup: 1, Foundational: 1, Polish: 2)

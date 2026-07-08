# Implementation Plan: README and Copyleft License

**Branch**: `023-readme-license-copyleft` | **Date**: 2026-07-08 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/023-readme-license-copyleft/spec.md`

**Note**: This template is filled in by the `/speckit-plan` command. See `.specify/templates/plan-template.md` for the execution workflow.

## Summary

Replace the generic Tauri+React+TypeScript starter README with project-specific
documentation (what logfile-analyzer is, its key features, prerequisites, and
build/run/test/package commands), and adopt GPL-3.0 as the project's copyleft
license: add a `LICENSE` file with the full unmodified GPL-3.0 text at the
repository root, set `"license": "GPL-3.0-or-later"` in `package.json` (and the
matching field in `src-tauri/Cargo.toml` for consistency), and add a README
License section that names the license, summarizes it in plain language, and
links to the `LICENSE` file rather than duplicating its text.

## Technical Context

**Language/Version**: N/A (documentation/licensing artifacts only - no source code changes)
**Primary Dependencies**: N/A
**Storage**: N/A
**Testing**: Manual verification only (see quickstart.md) - no automated tests apply to prose/license files
**Target Platform**: Repository root (GitHub-hosted git repo); README targets Tauri desktop build on Linux/macOS/Windows
**Project Type**: desktop-app (Tauri v2 + React + TypeScript, existing project) - this feature only touches docs/metadata
**Performance Goals**: N/A
**Constraints**: LICENSE file text must be the complete, unmodified official GPL-3.0 text (no paraphrasing) so automated license detectors (e.g., GitHub) identify it correctly
**Scale/Scope**: 2 new/modified root files (`README.md` rewrite, new `LICENSE`) + 1-2 metadata edits (`package.json`, optionally `src-tauri/Cargo.toml`)

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

This feature produces only documentation and licensing metadata; it touches no
application source, IPC boundary, UI, or parsing/performance-critical code.
Reviewed against each principle for relevance:

- **I. Type-Safe IPC & Shared Contracts**: N/A - no Tauri commands, `invoke()`
  calls, or shared types are added or modified.
- **II. Security & Least Privilege**: N/A - no capabilities, CSP, or command
  input handling is touched.
- **III. Simplicity & Minimal Footprint**: Applies. The README stays a single
  file with scannable sections; the license text is copied verbatim from the
  canonical GPL-3.0 source (no custom license text authored) and not
  duplicated inline in the README (FR-009), keeping the addition minimal.
- **IV. Test-First Quality Gates**: N/A for prose/license content - there is no
  executable behavior to unit test. Verification is manual (documented in
  quickstart.md): follow the README's own setup steps on a clean checkout and
  confirm GitHub's license detection recognizes GPL-3.0.
- **V. Accessible, Native-Feeling Desktop UI**: N/A - no UI changes.
- **VI. Performance for Large Log Volumes**: N/A - no parsing/IPC changes.

**Result**: PASS. No violations; Complexity Tracking table is not needed.

## Project Structure

### Documentation (this feature)

```text
specs/[###-feature]/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output (/speckit-plan command)
├── quickstart.md        # Phase 1 output (/speckit-plan command)
├── contracts/           # Phase 1 output (/speckit-plan command)
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

### Source Code (repository root)

```text
README.md              # Rewritten: project description, features, setup, license section
LICENSE                # New: full, unmodified GPL-3.0 text
package.json           # Edited: "license" field set to "GPL-3.0-or-later"
src-tauri/Cargo.toml   # Edited: "license" field set to match, for consistency
```

**Structure Decision**: No new source directories. This is an existing
Tauri v2 + React + TypeScript desktop app (`src/` frontend,
`src-tauri/` Rust backend); this feature only adds/edits root-level
documentation and metadata files listed above.

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |

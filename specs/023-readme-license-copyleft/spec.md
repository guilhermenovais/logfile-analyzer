# Feature Specification: README and Copyleft License

**Feature Branch**: `023-readme-license-copyleft`
**Created**: 2026-07-08
**Status**: Draft
**Input**: User description: "I want to create a nice README.md for this project. I also want to add a copyleft license to it."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Understand the project at a glance (Priority: P1)

A visitor lands on the repository (e.g., via GitHub) and wants to quickly understand what logfile-analyzer is, what problem it solves, and what it looks like, without having to read source code.

**Why this priority**: This is the first and most common interaction anyone has with the project. If the README doesn't explain the product, every other benefit (adoption, contribution, trust) is blocked.

**Independent Test**: Can be fully tested by handing the README to someone unfamiliar with the project and confirming they can describe what the app does and who it's for within a minute of reading.

**Acceptance Scenarios**:

1. **Given** a visitor with no prior context, **When** they open README.md, **Then** they can state in their own words what the application does within the first few lines.
2. **Given** the current README (generic Tauri+React+TypeScript template text), **When** the feature is complete, **Then** none of the original template boilerplate remains.

---

### User Story 2 - Get the app running locally (Priority: P1)

A developer wants to clone the repository and get the application building and running on their own machine, using only the README as a guide.

**Why this priority**: Without working setup instructions, the project is unusable by anyone other than its original author, which defeats the purpose of open-sourcing it.

**Independent Test**: Can be fully tested by following the README's setup steps on a clean checkout and confirming the app launches successfully without needing to ask the project owner for help.

**Acceptance Scenarios**:

1. **Given** a machine with none of the project's tooling installed, **When** the developer reads the README, **Then** they know which prerequisites (runtime, toolchain, package manager) they need to install first.
2. **Given** prerequisites are installed, **When** the developer follows the documented commands, **Then** they can build and run the application in development mode.
3. **Given** the developer wants a distributable build, **When** they follow the README, **Then** they know the command to produce a packaged application.

---

### User Story 3 - Understand usage and redistribution rights (Priority: P2)

A contributor, packager, or downstream user wants to know what they're legally allowed to do with the code (use, modify, redistribute) and what obligations that comes with.

**Why this priority**: Without a license, the project is "all rights reserved" by default, which discourages contributions and forks even though that may not be the owner's intent. This is lower priority than the first two stories only because it doesn't block someone from evaluating or running the app, but it does block anyone from legally reusing or redistributing it.

**Independent Test**: Can be fully tested by checking that a LICENSE file exists at the repository root with recognizable license text, and that the README states which license applies and what that means in plain terms.

**Acceptance Scenarios**:

1. **Given** a downstream user viewing the repository, **When** they look for licensing terms, **Then** they find a LICENSE file at the repository root containing the full license text.
2. **Given** a reader of the README, **When** they reach the license section, **Then** they can identify the license by name and understand, at a high level, that modified/distributed versions must also be released under the same license.
3. **Given** a code hosting platform that auto-detects licenses (e.g., GitHub's license badge), **When** it scans the repository, **Then** it correctly identifies the license from the LICENSE file.

---

### Edge Cases

- What happens if a reader only skims headings? The README structure (headings, short sections) must still convey purpose, setup, and license without requiring full reads.
- How does the README handle the project's multi-platform nature (desktop app targeting more than one OS)? It should not imply a single-OS assumption unless that's actually a current limitation.
- What happens if someone wants to use the code in a closed-source or proprietary product? The license section should make clear that this copyleft license does not permit that without releasing derivative source code.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The README MUST replace the current generic template content entirely with project-specific content; no leftover boilerplate text from the starter template may remain.
- **FR-002**: The README MUST describe, near the top, what the application does and who it's for, in plain, non-technical language before any setup instructions.
- **FR-003**: The README MUST list the application's key features or capabilities as a scannable list.
- **FR-004**: The README MUST document the prerequisites required to build/run the project (required runtimes/toolchains and package manager), without requiring the reader to inspect config files first.
- **FR-005**: The README MUST document the commands to install dependencies, run the app in development mode, run the automated tests, and produce a production/distributable build.
- **FR-006**: The README MUST include a License section that names the chosen license and gives a plain-language summary of what it permits and requires.
- **FR-007**: The repository MUST include a `LICENSE` file at the repository root containing the complete, unmodified text of the GNU General Public License, version 3 (GPL-3.0).
- **FR-008**: The `package.json` MUST reflect the chosen license (e.g., a `"license"` field consistent with the LICENSE file) so that tooling that reads project metadata reports the correct license.
- **FR-009**: The README MUST link to or reference the LICENSE file rather than duplicating its full legal text inline.

### Key Entities

*(Not applicable — this feature produces documentation and licensing artifacts, not application data.)*

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A person unfamiliar with the project can correctly describe, in one sentence, what logfile-analyzer does after reading only the first section of the README.
- **SC-002**: A developer with the documented prerequisites installed can go from a fresh clone to a running local instance of the app using only README instructions, with zero additional questions to the project owner.
- **SC-003**: An automated license-detection tool (such as GitHub's repository license badge) correctly identifies the project's license as GPL-3.0 from the LICENSE file alone.
- **SC-004**: 100% of the original template-generated README content (the generic "Tauri + React + Typescript" starter text) is removed and replaced.

## Assumptions

- The project is a desktop application (Tauri + React + TypeScript, packaged for desktop OSes), so the README's setup instructions target local development/build workflows rather than a hosted/server deployment.
- "A copyleft license" refers to the GNU General Public License v3.0 (GPL-3.0), the most common strong copyleft license for end-user applications (as opposed to LGPL, intended for libraries, or AGPL, intended for network services) — confirmed with the project owner.
- The README targets both prospective users (what does this do) and prospective contributors/developers (how do I run/build it), combined in a single document rather than split across multiple files.
- No existing CONTRIBUTING.md, CODE_OF_CONDUCT.md, or similar governance documents are required as part of this feature; only README.md and LICENSE are in scope.
- Screenshots or demo media are not required for this feature since no such assets currently exist in the repository; the README will rely on descriptive text instead.
- The current copyright holder for the LICENSE file's copyright notice is the repository's git user (Guilherme Novais), using the current year.

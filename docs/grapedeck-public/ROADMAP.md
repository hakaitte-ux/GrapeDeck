# Roadmap and progress

Snapshot: 2026-12-16. Status based on supplied local agent reports; not an independent reproduction.

| Milestone | Status | Scope |
|---|---|---|
| M0 | Complete for planning | Foundation, reference research |
| M1 | Approved | Product identity and eight design areas |
| M2 | Approved / complete | Design package and implementation mapping |
| M3.1 | Implemented locally | Identity, shared tokens, localization, navigation contracts |
| M3.2 | Next | Neon shell, grouped navigation and working tool discovery |
| M3.3 | Pending | Integrated verification and bounded localization completion |
| M4 | Planned | Natural Bunch and Vine |
| M5 | Planned | Compression and utilities |
| M6 | Planned | Markdown Studio |
| M7 | Planned | Image and media editors |
| M8 | Planned | Advanced PDF content editing |
| M9 | Planned | Workflows and ecosystem |
| M10 | Planned | Release verification and distribution |

## Evidence
M0: Release build 31 warnings, no errors; engines 4,751 passed, 8 failed, 786 skipped; focused app tests 176 passed, 2 skipped. Remaining suites incomplete. Missing optional engines and inherited issues deferred.
M3.1: initial and corrective Release builds passed (19 and 18 warnings), 15 focused tests passed, native Windows launch/shutdown, mixed-script Faruma rendering, image editor and Markdown conversion reported passed. No known critical introduced regression reported. Not a full regression certification.
M3.1 translation: 109 catalog entries, 2,042 fallback entries. Full localization not complete.

## Next acceptance gate
M3.2 must preserve real working settings and editors, account for 26 destinations, implement approved shell and themes, localize new/redesigned surfaces, document actual runtime screenshots and focused checks. Codex stays idle during Neon source edits. M3.3 follows separately authorized review.

## Open gates
Faruma licensing; public source/history and engine/asset clearance; native overlay interaction verification in M4; advanced PDF and Dhivehi OCR feasibility; comprehensive release testing. No release dates promised.

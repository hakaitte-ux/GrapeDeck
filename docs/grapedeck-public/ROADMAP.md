# Roadmap and progress

Snapshot: 2026-12-16. Status based on supplied local agent reports; not an independent reproduction.

| Milestone | Status | Scope |
|---|---|---|
| M0 | Complete for planning | Foundation, reference research |
| M1 | Approved | Product identity and eight design areas |
| M2 | Approved / complete | Design package and implementation mapping |
| M3.1 | Implemented locally | Identity, shared tokens, localization, navigation contracts |
| M3.2 | Accepted / complete | Neon shell, grouped navigation and working tool discovery |
| M3.3 | Accepted / closed | Integrated verification and bounded localization completion |
| M3.4 | Complete (reported) | Static capability inventory and upstream applicability review |
| M3.5 | Accepted / closed | Narrow safety and stability corrections |
| M4 | Design approved; implementation pending | Natural Bunch and Vine |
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

## M3.2 evidence
Neon reports a corrective Release build passed (0 errors, 18 warnings, 24.38s), 7/7 focused tests passed (14.14s), live ImageEditWindow launch and clean isolated desktop shutdown. All 26 routes accounted for; inherited settings retained. Dhivehi catalog: 176 entries, 2,038 fallbacks. Six rendered screenshots reported but not independently reviewed. Test selection differs from M3.1 and should be recorded during integrated verification.

## Next acceptance gate
Owner visual review of actual M3.2 screenshots, then separately authorized M3.3 focused integrated verification and bounded localization work. No M4 implementation yet.

## Open gates
Faruma licensing; public source/history and engine/asset clearance; native overlay interaction verification in M4; advanced PDF and Dhivehi OCR feasibility; comprehensive release testing. No release dates promised.

## Natural Bunch design review
2026-12-16: owner approved all eight refinements after reviewing M3.2 screenshots. Final grape geometry and configuration preview are mandatory for M4; see [BUNCH_SPECIFICATION.md](BUNCH_SPECIFICATION.md). M3.2 screenshots reviewed by ChatGPT; broad shell direction satisfactory, owner final M3 acceptance and M3.3 authorization still pending. Remaining Dhivehi localization is not complete. No M4 authorization.

## M3.3A verification update (2026-12-16)
Authorized M3.3A verification has been performed locally. Codex reports initial and corrective Release builds passed (12 and 18 warnings), initial focused tests 10/14 and targeted rerun 3/4. All 26 routes mounted; native launch/shutdown, image and HTML-to-Markdown conversion, image/PDF/metadata editor launch, settings/theme/radius persistence passed. Corrections addressed stale status/history, completed batch staging, theme override preservation and sidebar selection loss. A subsequent group-header selection exception was reproduced; its deferred-selection correction and final About URL wrapping and History wording edits remain unbuilt/unverified. Final M3 acceptance remains pending. Recommended next action: bounded verification of the final working tree and sidebar correction before M3.3B. Localization inventory: 2,214 English keys, 176 Dhivehi entries, 2,038 fallbacks, zero reported duplicate keys or placeholder mismatches; seven translation batches prepared. M4 remains unauthorized.

## M3.3A closure and About follow-up
Codex reports final Release build passed (0 errors, 18 warnings), targeted sidebar test 1/1, group-header exception no longer reproduced, selection/collapse and English/Dhivehi switching passed, About URL wrapping and History wording verified, native smoke exit 0. M3.3A is closed. Separate subsequent About page changes were reported implemented; Release build and sidebar check passed but a new About scrolling/notice test failed, with follow-up interrupted by usage limit. Do not mark latest About changes fully verified. M3.3B awaits authorization. Official Patreon/PayPal support, README badges and GitHub funding configuration are required before final release; account links remain unavailable.

## M3.3B completion (2026-12-16)
Neon reports all seven localization batches complete: 2,229 canonical English and 2,229 Dhivehi entries, zero missing keys, duplicates or placeholder mismatches, 71 intentional non-Thaana identifiers, 24 inherited catalogs retained. Product-first About page completed; inherited dedicated sponsorship button removed, optional Patreon/PayPal controls hidden until configured; offline notices preserved. Corrective Release build passed (0 errors, 18 inherited warnings, 29.22s), focused tests 11/11 (17.09s), native isolated Dhivehi launch/shutdown exit 0. Prior About scroll test resolved. Six supplied screenshots reviewed; shell and About direction satisfactory. Native linguistic review, mixed-script filename isolation in inherited editors, full runtime localization coverage and release clearance remain outstanding. M3.3C owner acceptance pending. Proposed M3.4 static feature-parity inventory is not yet authorized; M4 remains unauthorized.

## Final M3 acceptance — 2026-12-16
Owner approved all eight M3.3C acceptance criteria without additional feedback: shell/identity, Frost/Charcoal, grouped 26-page navigation, About/credits, localization subject to linguistic review, sponsorship-ready integration, integrated verification/corrections, and carry-forward refinements. M3 is formally closed. M3.4 static feature parity and capability inventory is proposed, not authorized; M4 remains unauthorized. Release gates and documented limitations remain open.

## M3.4-N upstream research completion
Neon reports isolated comparison of pinned Filee `0823374c` with official upstream and synchronized owner fork `425f8001`: 316 commits, 460 changed files, 34 grouped material additions. No active application changes. Candidate security/data-integrity fixes and contextual interaction improvements require Codex confirmation against the current working tree before integration authorization. M3.4 main inventory remains outstanding. Preserve existing milestone ownership: compression M5, Markdown M6, image/media M7, advanced PDF M8, ecosystem M9, release M10. No upstream merge or M4 authorization.

## Approved Vine design — 2026-12-16
M4-D1 Vine design exploration and owner acceptance complete (12/12, no feedback). See [VINE_SPECIFICATION.md](VINE_SPECIFICATION.md). Native feasibility review proposed; production M4 remains pending separate authorization and M3.4 consolidation.


## Latest approved direction
M4-D2 consolidated technical review complete and owner-approved (8/8). Native feasibility conditional; six bounded native experiments remain pending authorization. M3.4 remains the active authorized static inventory; resume using Neon handoff and incremental deliverables. M3.5 conditional on confirmed findings. Pause further assignments until Codex is available.


## M3.4 completion — 2026-12-16
Codex reports completion of all four static inventory stages: 325 canonical identifiers including folders, 324 file formats, 511 registered extensions (187 secondary aliases), 195 writable and 129 read-only formats, 45 converters, 7,626 operation records and 7,020 unique input/output pairs. Record breakdown: 3,221 built-in, 43 native/platform-dependent and 4,362 external-engine-dependent. CSV totals matched and no route endpoints remained unresolved. These are static registration counts, not runtime availability guarantees. The fixed Filee-Latest README at the comparison snapshot `425f8001` substituted for the unavailable owner-supplied README. Targeted dependency security and data-integrity stabilization is recommended before M4; detailed unremediated findings remain in local engineering documentation. No accidental M3 functionality loss confirmed within reviewed scope. No builds, runtime tests or production source changes reported during M3.4. Native Vine validation and redistribution clearance remain open. M3.5 and M4 implementation require separate owner authorization. This supersedes earlier M3.4 pending statements.


## M3.5 authorization — 2026-12-16
Owner authorized bounded stabilization after M3.4. Scope: confirmed Watch Folder data-integrity and filter correctness issues, targeted optional-engine security maintenance, and compatible image-memory safeguards. Incremental checkpoints, focused verification, no unrelated features or upstream merge. Detailed unremediated findings remain in local engineering records. M4 production implementation and native Vine experiments remain separately gated. This supersedes earlier pending M3.5 authorization statements.


## M3.5 technical completion — 2026-12-16
Codex reports targeted stabilization and final engine-security closure complete. Initial Release build passed with 12 warnings and zero errors; 20 focused tests passed. Independent Neon package investigation resolved a download-payload discrepancy. Final closure Release build passed with 11 inherited warnings and zero errors (13.65 seconds); 18 focused tests passed with no failures or skips. Optional-engine version eligibility and checksum checks are reported enforced. Remaining limitations include installed-engine runtime and signature verification, historical package checksum provenance, source-version detection edge cases, memory estimation and native non-Windows verification. Technical completion is reported, not independently reproduced. Owner acceptance and separate M4.1 authorization remain pending. Native Vine experiments and redistribution clearance remain open.


## Owner authorization — 2026-12-16
M3.5 accepted and closed with documented verification limitations. M4.1 Natural Bunch infrastructure authorized exclusively for Codex: functional minimal overlay, shared geometry and hit testing, modes/pages/groups, non-destructive profile migration, registry-driven compatibility, targeted contextual prerequisites and a minimal shared gesture-ownership seam. M4.2 visual polish and configuration editor, M4.3 integrated native verification, and Vine implementation/experiments remain separately gated. Preserve existing source and release clearance boundaries. This supersedes earlier pending M4.1 authorization statements.


## M4.1 acceptance and M4.2 authorization — 2026-12-16
Owner accepted all six review criteria without additional feedback. Codex reports M4.1 functional Natural Bunch overlay, shared geometry/hit testing, modes/pages/groups, non-destructive profile projection and recovery archive, registry compatibility and routing corrections. Corrective Release build passed (17.88s, 18 warnings, zero errors); 27 focused tests passed. Windows software-rendered smoke check reported safe Escape cancellation, one keyboard-invoked PNG-to-JPG conversion, one history entry, unchanged original SHA-256 and exit 0. Real Explorer drag/drop, mixed DPI, multiple monitors, RTL, comprehensive keyboard and complex custom profiles remain M4.3 verification requirements. Front/Back remains authoritative with mode projection; manual recovery requires appropriate editor integration or a documented follow-up. M4.2 exclusively authorized for Neon: final overlay rendering, shared-geometry configuration editor, appearance controls, localization/accessibility and focused verification. Preserve existing interaction and persistence contracts. M4.3 and Vine implementation remain separately gated. This supersedes earlier M4.1/M4.2 pending authorization statements.


## M4.2 conditional acceptance and M4.3A authorization — 2026-12-16
Owner approved all nine review decisions with no additional feedback. Neon reports final Natural Bunch rendering, three-column mode-based editor, live appearance settings, backup export/manual recovery and 32 new English/Dhivehi localization keys. Reported Release build: zero errors, eight warnings, 10.76s; 12 focused tests passed, no failures/skips; isolated native launch/shutdown and unchanged synthetic input hash reported. Eight supplied Avalonia screenshots reviewed; visual direction accepted conditionally. M4.3A authorized exclusively for Codex: review regression-test integrity after repeated corrective attempts, verify mode classification and profile persistence without silently changing custom presets, provide safe restoration or document concrete blocker, and perform bounded native interaction verification. Remaining visual refinements (richer grape tint, concise labels, stem connection, preset-list density, responsive preview sizing and meaningful profile counts) reserved for separately authorized M4.3B if needed. Native linguistic review, actual Explorer/browser drag-drop, multi-monitor and mixed-DPI evidence remain open unless demonstrated. No Vine implementation or native Vine experiments authorized. This supersedes earlier pending M4.2 review statements.


## Release target and parallel workstreams — 2026-12-17
Owner requires a publicly downloadable, installable, fully functional Windows product by December 31, 2026, not a demonstration alone. This is a target, not a guaranteed delivery date. Security, original-file integrity, licensing, and distribution clearance remain mandatory release gates; no silent removal of approved scope. GPT-6.3 Astra Medium is the owner's preferred primary Codex configuration. M4.3A retains exclusive production source ownership; independent studio integration/design preparation and distribution-clearance research may proceed concurrently without modifying production source. Release research begins now rather than waiting for M10. Existing source/history/binary publication holds remain effective until clearance. Agent usage constraints and native verification gaps must be reported honestly.


## Owner decisions — 2026-12-17
M4.3A conditionally accepted: Codex reports test integrity corrections, mode and persistence corrections, validated profile restoration with recovery, aligned leaf hit testing, 13 focused tests passing and Release build 5.68s, eight warnings, zero errors. Native Explorer/browser drops, cancellation, duplicate submission, mixed DPI and native RTL remain outstanding acceptance requirements. M4.3B authorized exclusively for Neon for previously approved targeted visual refinements. M10-R1 preliminary release review identified possible installer/data identity collisions, inherited network and release configuration, and unresolved redistribution obligations; these require targeted verification and correction before distribution. M10-R2 read-only correction planning authorized; M10-R3 implementation remains separately gated. Owner selected 0.9.0 public preview by December 31, 2026, fully functional Windows x64 installer and portable ZIP, unsigned with explicit disclosure, SHA-256 checksums, verified Noto Sans Thaana with local Faruma support, inherited online gallery disabled with local presets preserved, official Microsoft VC++ runtime subject to verified terms. No public binaries or source/history publication until applicable clearance. No release guarantee. This supersedes earlier pending owner decisions.


## Release-hardening authorization — 2026-12-17
Owner approved all eleven decisions. M4.3B conditionally accepted subject to screenshot review and native verification; Neon reports 14 focused tests passing, Release build 26.61s, zero errors and 20 warnings (warning delta to reconcile). M10-R2 read-only correction plan delivered; M10-R3 authorized exclusively for Codex to correct effective runtime, installer, portable, shell and network identity isolation, preserve Filee coexistence and disable inherited update/gallery services. Prefer GrapeDeck.exe without broad namespace renaming; remove automatic Filee data adoption. Automated optional-engine downloads limited to cleared components, no inherited mirror reliance; official Microsoft VC++ route and verified Noto Sans Thaana subject to applicable provenance and licensing checks. Prefer isolated Explorer integration with safe traditional fallback. Unsigned 0.9.0 installer and portable release target remains December 31. Retain configurable owner Patreon/PayPal support, hidden without valid URLs. Reviewed source import branch strategy approved in principle only; publication remains separately gated by clearance and owner approval. Neon may prepare M5–M8 independently without production writes. Reuse existing agent conversations; Claude reserved. No waiver of native acceptance, security or redistribution gates.


## Owner native acceptance — 2026-12-17
Owner reports all eight manual Natural Bunch checks passed: Explorer drag activation; PNG-to-JPG drop with exactly one job and preserved original; no processing jobs from leaf/stem/gap drops; Escape cancellation and subsequent activation; modes/pages/nested groups; runtime profile and appearance synchronization; Frost/Charcoal/Dhivehi usability; screen-edge positioning. This closes the submitted core native acceptance checklist for the tested build and environment. Browser-originated drops, mixed-DPI/multi-monitor scenarios, unrelated desktop drop pass-through and native linguistic review are not independently established by this checklist. M4.3B screenshot review remains pending; final release-candidate regression verification remains required after M10-R3 and later integration. M10-R3 and read-only studio preparation continue under existing authorizations.


## M4.3C owner-approved consistency pass — 2026-12-17
Owner approved all six refinements following successful core native Natural Bunch testing: move The Bunch and The Vine directly below Home, move GrapeFlow into Workspace, retain all 26 destinations, replace visible legacy donut previews with shared Natural Bunch rendering, remove obsolete user-facing donut and Front/Back terminology, and replace unintended Filee product branding while preserving mandatory attribution and legitimate upstream references. Final navigation order: Workspace (Home, The Bunch, The Vine, Universal Converter, Batch Processing, GrapeFlow, Job History); Studios (PDF, Image, Video, Audio, Markdown, Office); Utilities (Compression, File Utilities, Metadata, Downloads, Watch Folders, Connect); Configuration (General, Shortcuts, Presets, Fields, Appearance, Engines, About). M4.3C authorized for Neon only after M10-R3 and independent studio preparation finish and exclusive source ownership is transferred. Preserve route IDs, settings, native interaction contracts, localization, and M10-R3 isolation. No Vine implementation authorized by this pass. Public release target remains December 31, 2026. This supersedes earlier navigation grouping where inconsistent.


## M4.3C review and owner-supplied Dhivehi terminology — 2026-12-17
Neon reports approved 26-route navigation reorganization, shared Natural Bunch Appearance preview, branding cleanup, Release build 10.11s with zero errors and 10 warnings, and 22 focused tests passing without failures/skips. Three supplied screenshots reviewed; visible navigation and preview changes satisfy the requested direction. Owner supplied exact Dhivehi UI terminology: Explorer = އެކްސްޕުލޯރަރ; Ctrl = ކޮންޓުރޯލް; The Bunch = ބަނޗް; The Vine = ވައިން; GrapeFlow = ގުރޭޕްފުލޯ; Markdown = މާރކްޑައުން; PDF = ޕީޑީއެފް. Apply to localized human-facing text, preserving technical identifiers, literal extensions, actual shortcut bindings and legal attribution. Remaining localization correction and catalog integrity verification pending. Neon reports M5–M8 read-only preparation complete; full plan and two concept visuals remain for review; proposed feature deferrals not approved. M10-R3 report is referenced by Neon but has not been separately supplied for review; no final distribution clearance inferred.


## M10-R3 and M4.3C completion reports — 2026-12-17
Codex reports M10-R3 runtime/installer/portable identity isolation, GrapeDeck.exe 0.9.0, classic Explorer integration, inherited network/publication isolation, official Microsoft runtime route and Noto Sans Thaana integration. Release build 40.09s, zero errors, 31 warnings (reported scope-related breakdown); 98 tests passed, two Unix-only skips, zero failures; setup sandbox install/update/uninstall passed and local Release staging confirmed executable identity and diagnostics exclusion. Owner review pending; final self-contained artifacts, clean-machine coexistence, live registration, licensing/notices and release-candidate native verification remain open. Neon reports 116 Dhivehi terminology updates, valid UTF-8, zero duplicate/missing keys, 2265 canonical keys and unique-index placeholder parity. Exact historical catalog diff unavailable; one repeated-placeholder multiplicity difference noted. Reported Bunch spelling differs from owner's exact approved spelling and must be reconciled without broad translation changes. M4.3C visual review satisfactory; final closure pending owner review. No new production or publication authorization; M4.4-P remains separately gated.


## Owner acceptance and gated Vine authorization — 2026-12-17
Owner accepted M10-R3 within its reported verification scope and closed M4.3C, carrying forward exact Dhivehi Bunch spelling and linguistic review. All outstanding licensing, clean-machine coexistence, final installer/portable artifact verification and release-candidate native requirements remain mandatory. Owner authorized M4.4-P native Vine experiments and M4.4 core implementation only after required native experiments pass. Codex GPT-6.3 Astra Medium retains exclusive source ownership; Neon may independently prepare M4.5 visual integration in the existing Vine conversation without production writes. Failed or unavailable critical native/safety experiments block dependent implementation; no inference of a pass from static or simulated evidence. No M4.5 production implementation, later milestones, public source import or binary publication authorized. December 31, 2026 public installable 0.9.0 release target remains in force.


## GrapeFlow design acceptance — 2026-12-17
Owner approved linear workflows, non-interactive execution, live preset references frozen at execution, all four integrations (Deck, Bunch, Vine, Watch Folders), and five template categories (documents, images, audio, archives, PDF). Controlling baseline: [GRAPEFLOW_SPECIFICATION.md](GRAPEFLOW_SPECIFICATION.md). Neon M4.5 visual preparation, M5–M8 selective adaptation preparation and M9 technical readiness reports delivered; no production modifications reported. Preserve M3.5 memory safety and M10-R3 isolation; no proposed feature deferrals approved; existing dependency licensing remains uncleared. M9 design only, implementation not authorized. Gated M4.4-P/M4.4 remains the next authorized Codex assignment.

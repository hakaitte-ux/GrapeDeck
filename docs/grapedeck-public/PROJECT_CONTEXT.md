# Project context

Updated: 2026-12-16. Public continuity snapshot, consolidated from owner-approved designs and supplied agent reports. It does not replace the detailed local implementation records.

## Mission
Build a professional Windows-first, local-first file toolkit. Preserve Filee's capabilities and Git history subject to clearance; adapt relevant YummyOrange ideas into C# rather than merging incompatible codebases. Prefer extending working components to rewriting them. Core use should not require accounts or paid AI.

## Foundation
- Filee reference and local foundation pinned at 0823374c during M0.
- YummyOrange reference pinned at 32edd33 during M0.
- C#, .NET 10, Avalonia/MVVM; existing routing, processing engines, presets, jobs, editors and configuration.
- Reference repositories remain read-only.
- Local workspace separates the development repository, reference clones and design materials.
- Public documentation lives in docs/grapedeck-public; detailed local records remain under docs/grapedeck and the workspace Design directory.

## Current state
M0–M3 complete and owner-accepted. M3.4 static inventory completed by Codex, with targeted M3.5 stabilization recommended and not yet authorized. M4 design approved; production implementation pending. The shell includes grouped navigation, Ctrl+K search, real Home history and pinned tools, and display-only v0.1.0-dev. M3.1 report identifies DeckIdentity.cs, DeckTokens.cs, DeckFonts.cs, DeckNavigation.cs, LocalizationService.cs and ThemeService.cs. Preserve these contracts; inspect actual interfaces before modifying them.

Inherited editor windows are exposed first, integrated into shared studios later. All 26 destinations are mapped, not all are implemented. Do not label planned functionality as available.

## Localization
Full English and Dhivehi UI, Faruma, RTL and mixed-script editing are requirements. M3.1 reported 109 catalog entries (six unchanged brand names) and 2,042 English fallbacks. M3.2 reports 176 Dhivehi entries and 2,038 inherited English fallbacks; new shell/destination strings are reported complete. Remaining inherited strings require a separately bounded localization pass. Preserve inherited languages. Verify text shaping, fili, direction isolation, caret/selection and document fidelity. OCR remains feasibility pending.

## Release gates
Public source/history and binaries remain blocked pending asset, engine, licence, sensitive-history, signing and update infrastructure clearance. Faruma redistribution is not established; use authorized local resolution only. Public documentation is not authorization to publish source. No local machine paths, logs, SDKs, personal files or restricted fonts belong here.

## Reference hierarchy
Owner's latest explicit decision > approved design specification and assets > latest implementation handoff > earlier plans. If a material conflict arises, record it and obtain approval. This public snapshot cannot certify unseen local source.

## Latest approved refinement
2026-12-16: owner approved the Natural Bunch revision (8/8). [BUNCH_SPECIFICATION.md](BUNCH_SPECIFICATION.md) controls final M4 visual and interaction behavior. Current inherited donut is transitional only. M3.3 verification and localization remain ahead of M4; no new implementation authorization.

## M3.3A handoff (2026-12-16)
Owner authorized M3.3A; Codex reports integrated verification performed, with representative workflows passed and one outstanding sidebar regression correction awaiting build/runtime verification. Final working tree has not been verified after the last edits. Localization handoff ready: 2,214 English keys, 176 Dhivehi entries, 2,038 fallbacks, no reported duplicate keys or placeholder mismatches. Faruma mixed-script input/selection and RTL placement reported verified. Recommended next step is a narrowly bounded correction verification before authorizing Neon localization. Earlier pending-authorization statements are historical. No M4 authorization.

## Latest implementation status
M3.3A blocker closure reported successful; integrated milestone closed. Subsequent product-first About copy and project links were implemented by Codex, with separate About test verification interrupted by usage limit. Latest About working state must be inspected before further edits. Owner requests independent GrapeDeck sponsorship via Patreon and PayPal before release, with upstream recognition in dedicated credits. M3.3B localization remains pending authorization. No M4 authorization.

## M3.3B current state
M3.3B implemented locally and reported verified within scope. Canonical desktop localization catalog coverage is complete (2,229/2,229), not linguistic certification or proof of exhaustive runtime coverage. About page now prioritizes GrapeDeck, with Filee/YummyOrange credits and offline notices; inherited sponsorship button removed. Centralized DeckIdentity.PatreonUrl / PayPalUrl and ValidHttpsUrl reported implemented, hidden when unconfigured. Native linguistic review and inherited mixed-script filename display remain tracked. Final owner M3 acceptance pending. A static upstream capability inventory has been proposed before M4, not authorized.

## Current owner decision — 2026-12-16
M3 formally accepted and closed, 8/8 owner approvals, no additional feedback. Carry forward minor licence introduction wording, mixed-script filename presentation, native linguistic review, Faruma and public redistribution clearance, and M10 sponsorship configuration. M3.4 feature parity inventory proposed before M4; no new implementation authorization. This supersedes earlier pending M3 acceptance statements.

## Upstream research snapshot
Neon reports separate latest reference at `425f800169957356cf1e62a09c546984e4f20dd5`, owner fork `https://github.com/hakaitte-ux/Filee`, original baseline unchanged. Research identifies target-size compression, native Windows OCR, PDF signing/flattening/editable PPTX, RAW development, privacy redaction, expanded formats/routing and safety fixes as candidates. Static research only; current GrapeDeck presence, applicability, licensing and runtime behavior remain subject to confirmation. Codex owns consolidation; no new implementation authorized.

## Approved Vine design — 2026-12-16
The owner approved all twelve Adaptive Vine design decisions on 2026-12-16. [VINE_SPECIFICATION.md](VINE_SPECIFICATION.md) is the controlling approved design reference. Native feasibility remains unverified; no production implementation authorized.


## Latest approved direction
Adaptive Vine technical architecture approved after consolidated M4-D2 review. See VINE_SPECIFICATION.md. No native proof of concept or production implementation performed. Codex M3.4 remains outstanding; other agents idle pending consolidation.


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

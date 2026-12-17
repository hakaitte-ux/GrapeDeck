# Approved design baseline

Updated 2026-12-16. Owner-approved M1/M2 concepts and M3 refinements. Implementation is incremental.

## Identity and tokens
Organic Modular logo: six circular grapes in a natural 3–2–1 formation, sage leaf and stem. Light, dark and monochrome variants. Tagline: One deck. Every file.
- Grape #7958A7; Lavender #B49BD8; Vine #92AD7D; Frost #F6F5F8; brand charcoal #211C29.
- Frost surfaces: window #F6F5F8, sidebar #EAE6F0, panel #FFFFFF, selection #D9CBEA, text #211C29.
- Charcoal surfaces: window #211F26, sidebar #29262F, panel #2C2933, selection #49385E, text #F5F3F8.
- Semantic bases: success #4E9468, warning #C79B48, error #C65C63, information #6089BA. Use contrast-safe foregrounds; verify 4.5:1 normal text and relevant 3:1 non-text contrast.
- Default radius **8 DIP**, supersedes 6 DIP. Preserve customization. System theme default.
- Compact desktop layout: proposed 216 DIP sidebar (48 collapsed), 44 title bar, 26 status bar, 32 controls, 900×600 minimum target, 120–180 ms transitions. Adapt for accessibility and Thaana.
- Segoe UI Variable, Faruma for Thaana, Cascadia Mono with fallback for source editing. Reduced motion, visible focus and consistent outlined icons.

## The Deck: 26 destinations
| Group | Pages |
|---|---|
| Workspace | Home, Universal Converter, Batch Processing, Job History |
| Studios | PDF Studio, Image Studio, Video Studio, Audio Studio, Markdown Studio, Office Studio |
| Utilities | Compression, File Utilities, Metadata, Downloads, The Vine, GrapeFlow, Watch Folders, Connect |
| Configuration | General, Shortcuts, The Bunch, Presets, Fields, Appearance, Engines, About |

Collapsible groups, persistent search, language selector and job status. Home has real drop handling, pinned available tools and actual history. Retain every inherited setting and editor. Future destinations must be honest about availability. Launch existing tool windows before embedding studios.

## The Bunch
Transparent contextual overlay, natural 3–2–1 cluster, leaf cancels, Escape alternative. Convert / Tools / Actions modes, per-file-type profiles, format filters, presets, more pages, configurable triggers, keyboard access, screen-edge and DPI safety. Hover highlights; drop runs configured action or opens editor. Cancellation must never submit work. Retain inherited donut until M4.

## The Vine
Right-edge default; left or floating configurable. Staged Inputs and Fresh Outputs, named collections, drag out, batch actions, optional persistence and opt-in screenshot catching. Clearing removes references, never originals.

## Studios
Markdown: resizable source / editor / rendered preview, quality warnings, OCR review, assets, portable and combined exports, AI-ready packaging. PDF: thumbnails, document canvas and properties; verified removal for redaction. Image: live adjustments, non-destructive export, privacy controls. Video/audio: timeline or waveform, precise cuts, redaction and subtitle support. Office: document, spreadsheet and presentation tools. Compression: verify actual output against target limit, report inability honestly. GrapeFlow: reusable sequences built on existing services where practical.

## Localization and safety
Full application-wide English and Dhivehi, Faruma preferred locally, mirrored navigation, flow-aware tooltips and menus. Preserve conventional timelines and code direction; isolate mixed-script display strings without changing underlying paths. Maintain inherited languages. Verify fallback glyph coverage and Thaana line height (starting around 1.45× where required). Never distribute restricted font without permission. Preserve originals by default, use explicit destructive confirmations and shared processing logic.

## Not approved for immediate implementation
Advanced PDF editing, OCR, new engines, target-size algorithms, Vine, Natural Bunch and full Markdown Studio are later milestones. Media link downloading needs scoped evaluation. No release or public source publication until clearance.

## Approved Natural Bunch refinement (2026-12-16)
All eight refinements approved by owner. The final overlay and configuration preview must use independent circular grapes in a natural 3–2–1 cluster: no donut ring, wedges or central hub. The inherited donut remains transitional until M4. See [BUNCH_SPECIFICATION.md](BUNCH_SPECIFICATION.md) for the controlling geometry, interaction, migration, customization and acceptance criteria.

## About page and sponsorship
Owner requested a product-first About page: GrapeDeck identity, tagline, display version, description and official project links first; dedicated Filee technical-foundation and YummyOrange inspiration credits second; preserve full applicable notices and offline licence access. Avoid implying upstream authors own or endorse GrapeDeck. Owner also requested official Patreon and PayPal sponsorship before final release. Prepare voluntary support UI, hide until valid owner-provided URLs are available, and add README badges and GitHub funding configuration before release. No embedded payments or intrusive prompts. Removal of inherited dedicated donation controls is proposed for owner approval; retain proper upstream acknowledgement.

## Approved Vine design — 2026-12-16
The Adaptive Vine design is owner-approved (12/12). See [VINE_SPECIFICATION.md](VINE_SPECIFICATION.md) for controlling layout, lifecycle, safety, localization and interaction requirements. Prototype exports are design evidence only.


## M4.3C owner-approved consistency pass — 2026-12-17
Owner approved all six refinements following successful core native Natural Bunch testing: move The Bunch and The Vine directly below Home, move GrapeFlow into Workspace, retain all 26 destinations, replace visible legacy donut previews with shared Natural Bunch rendering, remove obsolete user-facing donut and Front/Back terminology, and replace unintended Filee product branding while preserving mandatory attribution and legitimate upstream references. Final navigation order: Workspace (Home, The Bunch, The Vine, Universal Converter, Batch Processing, GrapeFlow, Job History); Studios (PDF, Image, Video, Audio, Markdown, Office); Utilities (Compression, File Utilities, Metadata, Downloads, Watch Folders, Connect); Configuration (General, Shortcuts, Presets, Fields, Appearance, Engines, About). M4.3C authorized for Neon only after M10-R3 and independent studio preparation finish and exclusive source ownership is transferred. Preserve route IDs, settings, native interaction contracts, localization, and M10-R3 isolation. No Vine implementation authorized by this pass. Public release target remains December 31, 2026. This supersedes earlier navigation grouping where inconsistent.


## M4.3C review and owner-supplied Dhivehi terminology — 2026-12-17
Neon reports approved 26-route navigation reorganization, shared Natural Bunch Appearance preview, branding cleanup, Release build 10.11s with zero errors and 10 warnings, and 22 focused tests passing without failures/skips. Three supplied screenshots reviewed; visible navigation and preview changes satisfy the requested direction. Owner supplied exact Dhivehi UI terminology: Explorer = އެކްސްޕުލޯރަރ; Ctrl = ކޮންޓުރޯލް; The Bunch = ބަނޗް; The Vine = ވައިން; GrapeFlow = ގުރޭޕްފުލޯ; Markdown = މާރކްޑައުން; PDF = ޕީޑީއެފް. Apply to localized human-facing text, preserving technical identifiers, literal extensions, actual shortcut bindings and legal attribution. Remaining localization correction and catalog integrity verification pending. Neon reports M5–M8 read-only preparation complete; full plan and two concept visuals remain for review; proposed feature deferrals not approved. M10-R3 report is referenced by Neon but has not been separately supplied for review; no final distribution clearance inferred.


## Revised release target and experience direction — 2026-12-17
The owner extended the publicly downloadable, installable GrapeDeck 0.9.0 release target to January 15, 2027, superseding the December 31 target. All security, original-file safety, dependency licensing, source publication and clean-machine verification gates remain in force. Owner favors the proposed productivity-oriented Home direction and requires a distinct product-wide navigation, UI and interaction experience rather than inherited presentation with changed branding. Detailed shell, studio/editor, settings, activity, onboarding and feedback designs remain subject to owner review before production implementation. Owner requested consistent language-selector dimensions in Dhivehi and English first, Dhivehi second, remaining languages preserved. A unique branded support/feedback notification and image enhancement/upscaling are requested directions; exact trigger rules, UI, engine/model selection, licensing and capability scope remain to be reviewed. No blanket lossless raster-upscaling claim. Compare pinned Filee and YummyOrange references and later upstream capabilities before adopting additional features; no silent feature deferrals or broad upstream merge. Existing gated M4.4-P/M4.4 authorization remains valid with unchanged native/safety gate. Parallel read-only design and comparative preparation may proceed without production source changes. M9 remains design-approved only. No public source or binary publication authorization.


## Experience redesign acceptance — 2026-12-17
Owner approved seven experience decisions. See [EXPERIENCE_SPECIFICATION.md](EXPERIENCE_SPECIFICATION.md). ChatGPT visual direction controls; Neon technical findings retained. Final exact Dhivehi Bunch spelling: ބަންޗް, with sukun, superseding prior spelling. Compact signature-first navigation, remembered expandable categories, customizable quick access, stable language selector with English then Dhivehi, and local idle-only Help us grow feedback approved. Unified Enhance and Smart Comparison in 0.9.0; prioritized YummyOrange-inspired improvements and separate PDF content-editing feasibility. M4.8A bounded Neon implementation queued after Codex relinquishes source ownership. M4.4-P probe reported 18 DIP requested / 32 DIP measured handle, partial focus/gesture evidence and unverified remaining native experiments; production Vine remains gated. January 15, 2027 target and all release gates retained. No publication or later milestone implementation authorized.


## Owner-approved experience foundation finalization — 2026-12-17
M4.8A-R is accepted as the foundation, with major refinements authorized in M4.8A-F. Retain Frost and Charcoal; add Forest (dark) and Mushy Brown (light), using shared theme tokens and preserving existing preferences. Forest starting palette: window #18251F, sidebar #202E26, panel #293A30, selection #3D5042, border #425448, text #EDF1E8, secondary #ABBCAF, botanical #A6BB8C. Mushy Brown: window #EDE7DD, sidebar #DFD5C8, panel #F7F2EA, selection #D4C2D9, border #CFC2B3, text #3B302A, secondary #6F6257, botanical #6D8756. Primary grape #7958A7 retained; verify contrast and adjust semantic tokens as necessary. Four theme previews, explicit selection and follow-system preferred light/dark pair; preserve existing settings migration. Signature Dock: 2×2 Home/Bunch/Vine/GrapeFlow tiles, 68–76 DIP height, 24–28 DIP icons, existing approximately 216 DIP sidebar and 48 DIP collapsed rail, Process/Manage hierarchy and all 26 route IDs retained. Retain existing original signature assets with optical sizing/contrast refinements, not replacement logo or icon family. Subtle botanical accents only. Preserve accepted homepage wide Recent Outputs panel, compact stacked layout, feedback composition, Dhivehi RTL and exact ބަންޗް spelling; adaptive studio tile wrapping and improved Thaana readability. M4.8A-F authorized with exclusive Neon production ownership after any Codex work stops. M4.8B remains separate. M4.8A-R reported 33 passing, 3 platform skips, 24 warnings; review test changes, warning delta, feedback eligibility and populated history evidence. Vine prototype 16 owner-confirmed checks accepted, live arbitration/mixed DPI/symlink safety and presentation passed per agent reports; exclusive fullscreen classification last known unresolved. Owner explicitly deferred full Narrator compatibility to M10, retaining basic keyboard accessibility; no safety waiver. January 15, 2027 target and publication gates unchanged.

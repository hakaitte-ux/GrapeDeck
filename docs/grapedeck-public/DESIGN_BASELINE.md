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

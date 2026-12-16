<p align="center"><img src="docs/grapedeck-public/media/logo.svg" width="112" alt="GrapeDeck logo"></p>
<h1 align="center">GrapeDeck</h1>
<p align="center"><b>One deck. Every file.</b></p>
<p align="center">A Windows-first workspace for converting, editing, compressing and organizing files.</p>
<p align="center"><img src="https://img.shields.io/badge/status-in%20development-7958A7" alt="In development"> <img src="https://img.shields.io/badge/platform-Windows-7958A7" alt="Windows"> <img src="https://img.shields.io/badge/stack-C%23%20%7C%20.NET%2010%20%7C%20Avalonia-555" alt="C# .NET 10 Avalonia"></p>
<p align="center"><a href="#the-experience">Experience</a> · <a href="#capabilities">Capabilities</a> · <a href="#dhivehi-support">Dhivehi</a> · <a href="#development-status">Development</a> · <a href="docs/grapedeck-public/ROADMAP.md">Roadmap</a></p>

> **Early development:** This repository currently contains project documentation only. The local application foundation has been implemented; no public binary, installer or source release is available yet.

## Why GrapeDeck?

Everyday file work should not require a different website or application for each format. GrapeDeck builds on the extensive conversion and editing infrastructure of [Filee](https://github.com/KnifeLemon/Filee), taking interaction inspiration from [YummyOrange](https://github.com/furqan4545/yummyorange) and adding an original Windows-focused identity.

The goal is a local-first toolkit with quick actions at the cursor, dedicated editing workspaces, reusable presets and transparent control over file processing. Original files should remain intact by default. Network-dependent operations are explicit exceptions, not a requirement for ordinary conversion.

## The experience

| Component | Purpose | Status |
|---|---|---|
| **The Deck** | Main workspace with searchable tools, grouped navigation and job history | Shell implemented locally; visual review pending |
| **The Bunch** | Natural six-grape contextual menu with Convert, Tools and Actions modes; leaf cancels | Planned; inherited radial menu retained locally |
| **The Vine** | Desktop shelf for staged inputs, collections and draggable results | Planned |
| **Markdown Studio** | Source document, editable Markdown and rendered preview side by side | Planned; inherited Markdown routes available locally |
| **GrapeFlow** | Reusable multi-step processing workflows | Planned; builds on existing automation |

Three levels of interaction are intended: immediate preset-based actions, configurable quick operations and full editing studios. The same processing infrastructure supports each level.

## Capabilities

The following describes inherited foundations and approved expansion targets, not a claim that every format or feature has been verified in GrapeDeck.

| Area | Inherited foundation | Approved expansion |
|---|---|---|
| Conversion | Format routing, queues, presets and multiple file inputs | Better discovery, output review and recovery |
| PDF | Page organization, merge, split and conversion | Content editing, annotation and verified redaction |
| Images | Crop, resize, editing, metadata and upscaling | Live adjustments, collage, privacy-safe redaction and QR tools |
| Video and audio | Clip tools, conversion and transcription foundations | Multipart splitting, timed redaction and bleeping |
| Documents and spreadsheets | Office conversion, table extraction and print tools | Improved document workspaces and fidelity |
| Markdown | Existing extraction and conversion routes | Editable review, assets, quality warnings and portable export |
| Compression | Existing compression routes | Verified target-file-size processing |
| File management | Ordered staging, renaming and metadata | Desktop shelf, comparisons and improved organization |
| Automation | Watch folders, presets and routing | Visual workflow composition |
| Connectivity | Local-network Filee Connect foundation | Rebranded local sharing; authorized download tools to be evaluated |

### Format families

Examples inherited from Filee include JPG, PNG, WebP, SVG, PDF, DOCX, XLSX, PPTX, HWP/HWPX, EPUB, Markdown, HTML, CSV, JSON, MP4, MKV, MP3, WAV, FLAC, archives, fonts, CAD, 3D and geospatial formats. Supported routes depend on the input, output and available engines. A GrapeDeck-specific compatibility matrix will follow verification; no universal conversion guarantee is implied.

### Appearance and customization

Frost (light) and Charcoal (dark) themes follow the system by default. Grape purple accents, an adjustable 8 DIP corner radius, configurable shortcuts, per-format profiles, presets, fields, watch folders and engine priorities preserve the depth of the original toolkit.

## Dhivehi support

Full English and Dhivehi support is a core product requirement. The local foundation supports language switching, RTL layout and authorized local Faruma font resolution. The new shell is reported localized in Dhivehi; inherited translation coverage is currently partial; full coverage, linguistic review, mixed-script editing and document fidelity remain development requirements. Dhivehi OCR is subject to feasibility.

Faruma is not included in this repository or public distributions pending permission.

## Installation and development

No public installation instructions are available yet. Windows is the initial target; other platforms are not currently promised. The local project uses C#, .NET 10, Avalonia and the Filee-derived modular processing architecture. Build instructions will be published with cleared source and reproducible dependencies.

## Development status

As of 16 December 2026, foundation research, design approval and technical preparation are complete. M3.1 delivered local identity, theme, navigation and localization infrastructure. M3.2 has delivered the local grouped shell, global search, Home workspace and existing-tool entry points. Owner visual review and M3.3 integrated verification remain pending. Native Windows launch, mixed-script rendering and selected inherited operations were reported verified in M3.1; comprehensive regression and distribution clearance remain outstanding.

- [Project context](docs/grapedeck-public/PROJECT_CONTEXT.md)
- [Approved design and decisions](docs/grapedeck-public/DESIGN_BASELINE.md)
- [Natural Bunch interaction specification](docs/grapedeck-public/BUNCH_SPECIFICATION.md)
- [Roadmap and progress](docs/grapedeck-public/ROADMAP.md)
- [Agent coordination and handoff policy](docs/grapedeck-public/AGENT_POLICY.md)

## Acknowledgements and licensing

GrapeDeck acknowledges [KnifeLemon/Filee](https://github.com/KnifeLemon/Filee) as its technical foundation and [furqan4545/yummyorange](https://github.com/furqan4545/yummyorange) as a functional and interaction reference. Both upstream projects publish MIT licences. Their original notices and applicable third-party obligations must be preserved. GrapeDeck source, bundled engines and assets are not cleared for public redistribution merely by those upstream licences. Release licensing and notices will be published after review.

Questions and feedback are welcome through [GitHub Issues](https://github.com/hakaitte-ux/GrapeDeck/issues). Please do not submit confidential files or personal data.

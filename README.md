<p align="center"><img src="docs/grapedeck-public/media/logo.svg" width="112" alt="GrapeDeck"></p>
<h1 align="center">GrapeDeck</h1>
<p align="center"><b>One deck. Every file.</b></p>
<p align="center">Convert, compress, edit and organize your files without leaving your desktop.</p>
<p align="center">
  <img src="https://img.shields.io/badge/status-in%20development-7958A7" alt="In development">
  <img src="https://img.shields.io/badge/platform-Windows-7958A7" alt="Windows">
  <img src="https://img.shields.io/badge/stack-C%23%20%7C%20.NET%2010%20%7C%20Avalonia-555" alt="C# .NET 10 Avalonia">
</p>
<p align="center">
  <a href="#the-experience">Experience</a> ·
  <a href="#features">Features</a> ·
  <a href="#formats">Formats</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#development">Development</a> ·
  <a href="https://github.com/hakaitte-ux/GrapeDeck/issues">Feedback</a>
</p>

> **In development:** GrapeDeck is currently being developed and tested locally. Public downloads and source releases are not yet available. The feature overview includes both inherited capabilities and planned additions.

<table>
<tr>
<td width="33%" valign="top"><b>Right where you work</b><br>Quick file actions at the cursor, without opening a separate editor for every conversion.</td>
<td width="33%" valign="top"><b>One toolkit, many formats</b><br>Documents, images, media, archives, spreadsheets and more, with dedicated workspaces for detailed editing.</td>
<td width="33%" valign="top"><b>Local by design</b><br>Ordinary file processing is intended to stay on your computer, with original files preserved by default.</td>
</tr>
</table>

## The experience

GrapeDeck brings together the conversion infrastructure of [Filee](https://github.com/KnifeLemon/Filee), interaction ideas from [YummyOrange](https://github.com/furqan4545/yummyorange), and an original Windows-focused desktop experience.

### The Bunch

Drag a file, activate your configured shortcut and choose an action from a cluster of grapes.

**Convert** for changing formats · **Tools** for editing and processing · **Actions** for file management.

Each grape represents an operation. The leaf cancels. Profiles, presets, additional pages and nested groups keep frequently used actions within reach without sacrificing the rest of the toolkit.

*The Natural Bunch is planned; the working inherited contextual menu remains in the local development build until its replacement is verified.*

### The Deck

A dedicated desktop workspace for file conversion, editing studios, batch processing, history, configuration and engine management. Search for tools, formats and settings, pin frequently used operations and access existing editors directly.

### The Vine

A planned adaptive desktop-edge or floating shelf for collecting files from different folders, organizing them into groups and dragging freshly processed outputs into other applications. Clear a collection without deleting its original files.

### Markdown Studio

A planned document review environment with a source preview, editable Markdown and rendered output side by side. Builds on existing Markdown conversion routes, with asset management, extraction warnings and portable export packages.

### GrapeFlow

A planned visual workflow builder for combining file operations into reusable sequences, extending the existing preset, routing and watch-folder infrastructure.

## Features

### Conversion and everyday utilities

- **Contextual processing:** compatible actions based on the files you select, with configurable shortcuts and file-type profiles.
- **Batch conversion:** ordered file staging, processing queues, automatic conversion routing and reusable presets.
- **PDF tools:** organize pages, merge, split, compress and convert documents.
- **Image tools:** crop, resize, rotate, annotate, convert, inspect metadata and upscale supported images.
- **Media tools:** trim clips, convert audio and video, extract audio and use available transcription engines.
- **Office tools:** document and spreadsheet conversion, table extraction, presentation conversion and spreadsheet printing.
- **File utilities:** bulk renaming, archive operations and metadata management.
- **Automation:** watch folders, configurable output destinations and reusable processing settings.
- **Connectivity:** inherited local-network file and note sharing infrastructure.

These capabilities build on Filee's existing services. A static capability inventory is complete; runtime coverage and optional engine availability remain subject to verification.

### Planned enhancements

| Workspace | Expansion |
|---|---|
| PDF Studio | In-place text editing, markup and verified redaction |
| Image Studio | Live tonal adjustments, collage, QR reading and privacy-focused exports |
| Video and Audio Studios | Multipart splitting, timed concealment, audio bleeping and subtitle tools |
| Compression | Target-file-size compression with output-size verification |
| Markdown Studio | Synchronized document review, asset extraction and structured export |
| The Bunch and The Vine | Original contextual interactions and desktop file staging |
| GrapeFlow | Reusable multi-step workflows |

### Make it yours

- Frost and Charcoal themes, system appearance and custom accents.
- Adjustable interface density, corner radius, menu size, opacity and animation preferences.
- Per-file-type contextual profiles, customizable presets and configurable processing fields.
- Shortcut customization and optional engine management.
- Multilingual interface and right-to-left support, with full Dhivehi integration among the localization goals.

## Formats

The M3.4 static capability inventory identifies **324 registered file formats**, **511 registered extensions**, **45 registered converters** and **7,020 unique input/output pairs** in the current development foundation.

Of these formats, 195 are writable and 129 are read-only. There are 7,626 registered conversion and operation records, including 3,221 built-in, 43 native or platform-dependent and 4,362 external-engine-dependent records. These are registration counts, not a certification of successful runtime conversion. Folder support is counted separately.

Representative format families:

| Category | Examples |
|---|---|
| Images | JPG, PNG, WebP, AVIF, TIFF, BMP, GIF, ICO, HEIC, camera RAW |
| Vector graphics | SVG, SVGZ, EMF, WMF |
| PDF and documents | PDF, DOCX, DOC, ODT, RTF, HWP, HWPX |
| Spreadsheets | XLSX, XLS, ODS, CSV, TSV |
| Presentations | PPTX, PPT, ODP |
| Text and markup | TXT, Markdown, HTML, LaTeX, Jupyter notebooks |
| E-books | EPUB, MOBI, AZW3, CBZ |
| Video | MP4, MOV, MKV, WebM, AVI |
| Audio | MP3, WAV, FLAC, AAC, OGG, M4A |
| Subtitles | SRT, ASS, WebVTT |
| Other | Archives, fonts, CAD, 3D models, structured and geospatial data |

Available conversion routes depend on the input, output and installed engines. A verified GrapeDeck-specific compatibility matrix will accompany the application release.

## Installation

GrapeDeck is not available for public installation yet. Windows is the initial target. Installation instructions and release packages will be added after application verification and redistribution clearance.

## Development

GrapeDeck uses C#, .NET 10 and Avalonia, extending Filee's modular conversion, routing, editor and job-processing architecture.

The local application foundation and redesigned desktop shell are implemented and accepted. Static capability consolidation is complete (M3.4). Targeted stabilization is recommended before production development of the Natural Bunch and The Vine, whose designs are approved. The Vine architecture remains subject to native validation.

This repository currently contains project documentation and original branding. Application source and build instructions will be published once redistribution requirements are resolved.

| Project documentation | Purpose |
|---|---|
| [Project context](docs/grapedeck-public/PROJECT_CONTEXT.md) | Product direction and architecture |
| [Design baseline](docs/grapedeck-public/DESIGN_BASELINE.md) | Approved visual and functional requirements |
| [Natural Bunch specification](docs/grapedeck-public/BUNCH_SPECIFICATION.md) | Contextual interaction design |
| [Adaptive Vine specification](docs/grapedeck-public/VINE_SPECIFICATION.md) | Approved shelf design and conditional technical architecture |
| [Roadmap](docs/grapedeck-public/ROADMAP.md) | Milestones and development progress |
| [Agent policy](docs/grapedeck-public/AGENT_POLICY.md) | Development coordination and verification rules |

## Acknowledgements and licensing

GrapeDeck is built on the work of [KnifeLemon/Filee](https://github.com/KnifeLemon/Filee) and takes functional and interaction inspiration from [furqan4545/yummyorange](https://github.com/furqan4545/yummyorange). Both upstream projects publish MIT licences. Their original notices and applicable third-party obligations will be preserved.

Release licensing and third-party notices will be published after redistribution review.

Feedback and suggestions are welcome through [GitHub Issues](https://github.com/hakaitte-ux/GrapeDeck/issues).

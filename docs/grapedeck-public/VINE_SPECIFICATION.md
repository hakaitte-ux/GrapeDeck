# The Vine — approved design specification

Owner acceptance: 2026-12-16, 12/12 decisions approved, no additional feedback. M4-D1 design exploration and owner acceptance complete. Native feasibility and production implementation remain pending.

## Approved decisions

1. Adaptive Vine: one unified shelf based on Concept C, with Compact, Standard, Tiles and Automatic presentation modes. Remember collection layout preferences.
2. Simplified header: remove prototype labels; consolidate secondary controls in an overflow menu.
3. Real file previews: local thumbnails where supported, recognizable file-type fallback, bounded asynchronous preview work.
4. Configurable shelf dimensions: 320 DIP default width; adjustable width and height.
5. Collapsed edge handle: 18 × 112 DIP default, click and drag activation, movable along selected edge.
6. Non-intrusive desktop behavior: hover expansion off by default, optional pin-open, full-screen suppression, configurable shortcut.
7. Fresh outputs first: separate output and staged sections, meaningful status indicators with accessible descriptions.
8. Safe reference lifecycle: retain staged originals, 24-hour default fresh-output reference retention, persistent pinned items and named collections.
9. Safe removal: remove references only, with undo support; separate handling of application-owned temporary files. Ordinary reference expiry or removal never deletes the underlying file.
10. Smart Bunch compatibility: actual registry-driven applicable actions; disclose partial compatibility and affected files before proceeding, never silently exclude selected files.
11. Optional screenshot collection: explicit opt-in, visible collection status, configurable temporary retention. No monitoring while disabled.
12. Floating and multilingual behavior: right-edge default, left and floating options; physical placement preserved across language changes.

## Design continuity

Use the approved GrapeDeck logo, Frost/Charcoal tokens, configurable 8 DIP default corners, compact desktop utility density, accessible contrast, reduced motion, keyboard access and RTL localization. The shelf is not a permanent duplicate-file repository or a replacement for File Explorer. Keep quick staging/retrieval on the shelf and detailed management in The Deck. Preserve the approved Natural Bunch geometry and processing contracts.

## Engineering gates

Design prototypes are simulated, not proof of native functionality. Review non-activating window/focus behavior, native file drag-in/out and effect safety, global drag/shortcut coordination, full-screen/work-area/mixed-DPI placement, shared staging/job-output services, reference persistence, preview caching and explicit temporary-file lifecycle before implementation. Specific retention limits for app-owned temporary files, detailed dimensions and native mechanics still require specification where not approved above.

M3.4 remains a separate static capability inventory. No production source changes or M4 implementation are authorized by this design acceptance alone.
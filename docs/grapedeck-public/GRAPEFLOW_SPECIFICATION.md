# GrapeFlow — approved 0.9.0 design baseline

Owner approval: 2026-12-17. Design only; M9 implementation remains separately gated.

## Product experience
Linear ordered workflows with reorderable visual step cards, organized into Workflows, Builder and Templates in The Deck. Execute compatible non-interactive operations. Live preset references are resolved and frozen into an immutable execution snapshot at run start. Missing/incompatible presets must be reported before execution. No conditional branching, advanced node graph or interactive mid-workflow editing pauses in initial scope.

## Integrations
All four approved: Deck, Natural Bunch contextual workflow actions, Adaptive Vine selected-file workflows, and Watch Folders unattended workflow composition. Each integration requires focused compatibility, safety and regression verification. Watch Folder recursion prevention is mandatory.

## Built-in template categories
AI-ready document preparation, image optimization, media/audio preparation, batch conversion and archiving, PDF preparation. Actual template steps depend on implemented and verified processing capabilities; no invented or unavailable operations.

## Proposed engineering approach
Reuse existing JobQueue, presets, routing, output reservations, history, work folders and persistence rather than a second engine. Neon technical readiness proposes a sequential barrier orchestrator, versioned workflows.json, one parent progress/history entry with step-level diagnostic evidence, and decoupled integration contracts. These implementation details require source validation during separately authorized M9. Preserve original files, isolate app-owned intermediates, stop on failure by default, cancel remaining steps safely, preserve conflict handling, and limit Undo to verified owned unchanged outputs. Do not silently omit incompatible inputs. No new dependency is proposed, but distribution clearance remains mandatory.

## Sequence
M9.1 core execution and persistence; M9.2 Deck builder/workflows/templates; M9.3 gated Bunch, Vine and Watch Folder integrations. All approved integrations remain in 0.9.0 scope; any deferral requires explicit owner decision. Unspecified connectivity extensions and detailed template settings remain unresolved, not implicitly approved.

Public installable 0.9.0 target: December 31, 2026. No production implementation, agent assignment, source import or publication is authorized by this design baseline.

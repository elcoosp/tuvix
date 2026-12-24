# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
### Added
- M20 `Spinner` + `SpinnerState` — the animated indicator, the M13×M3 convergence: the frame index is a pure function of elapsed time (60 fps and 5 fps loops land on the same glyph), the paused clock freezes the frame in place, five curated single-width glyph sets plus app-supplied sets, theme mapping through the existing `accent`/`muted` slots, stateful through the `RenderWidget` contract; the facade/prelude export and the `spinner` example
- M19 `SelectState::option_at` — the pointer half of the floating dropdown: the inverse of the windowed paint as a pure query next to `visible_window` (absolute option indexes wherever the window scrolled, `None` off the surface and below the painted window, total at every corner)
- M19 the `layers` example completes M18's one-sequence promise — the same `order()` walk paints and registers the hit map; the `MouseMap` routes the clicks and `option_at` feeds the commit path (the trigger toggles, an option click commits, an outside click dismisses the top surface)
- M18 `SurfaceStack` — the floating-surface routing as a type: push opens or raises, `close` removes stably, `close_top` is the Esc precedence, `order()` is the paint and hit-map registration order; the facade/prelude export and the `layers` example rewired to the managed stack
- M17-A `dropdown_rows` — the floating-dropdown sizing decision: content rows capped by the roomiest of the two gaps, so `place`'s flip ladder always opens
- M17-B `SelectState::visible_window` — the pure scroll window that keeps the highlight visible at any surface height (navigation never points at a clipped option)
- M17-C `Select::render_options` — the surface half of the dropdown: the visible option window painted into a placed, erased rect
- M17 the `layers` example rewired to the real floating dropdown, and the `dropdown_rows` facade/prelude export
- M16-A `place` + `Placement` — the flip-then-clamp floating-surface geometry a popup needs (preferred side, mirror side, nearest host edge; total at every `u16` corner)
- M16-B `Overlay` — the erase-then-paint compositor over the buffer's pair-repairing clear; z-order is paint order
- M16 the `layers` example — a floating dropdown and a modal over a dashboard
- M15-A Checkbox — a single-row boolean control with a state-bearing marker glyph
- M15-B RadioGroup — an exclusive-choice list with one highlight
- M15-C Switch — a knob-in-a-track on/off control
- M15-D Select + SelectState — a dropdown whose open/highlight/commit state is a plain data structure
- M15 prelude wiring, the facade doctest and the `forms` example
### Documentation
- M20 architecture decisions, benchmark scorecard and readme (the status header now tracks M20; the stale M0-M18 status line, the six-crates sentence and the changelog compare links are repaired)
- M19 architecture decisions, benchmark scorecard and readme (the status header now tracks M19; the stale M0-M4 subtitle is repaired)
- M18 the layer-module stack decisions, benchmark scorecard and readme
- M17 architecture decisions, benchmark scorecard and readme (the status header now tracks M17)
- M16 the layer module decisions, benchmark scorecard and readme
- M15 architecture decisions, benchmark scorecard and readme
### Fixed
- Stack-pin the `block_on` futures in the async-events surfaces (`async_events` example, the runtime integration gate) — clippy 1.101 denies `unnecessary_box_pin` under `-D warnings`, turning both red on the pinned `stable` toolchain; `std::pin::pin!` (stable since 1.68) replaces the heap pin and the park/wake teaching keeps its shape
- Move the `too_many_lines` exception off the workspace lint table and onto `DiffRuns::next` as an `#[expect]` with its rationale — the `f4100f9` row-equality fast path grew the walk to 103 lines, so a command-line `-W clippy::pedantic` re-raise fired the blanket allow; the function stays whole and the exception now provably names it
- Split the M3 canvas benches into their own `bench_widgets_canvas` criterion group (the file's one-function-per-family shape) and scrub the memgate allocator tests (`PoisonError::into_inner` method references, the `SIZE` const moved above the statements) — the last pedantic violations the blanket allow was hiding, keeping `cargo clippy --workspace --all-targets --all-features -- -D warnings -W clippy::pedantic` exit 0
- Repair the counting allocator's shrinking `realloc` accounting — a shrink credited the released bytes back as live ones (`unsigned_abs` fetch_add), inflating the B13 live-bytes measurement on any shrinking realloc
- Point the workspace `repository` field and the git-cliff compare links at the real repository (`elcoosp/tuvix`)
- Repair `Buffer`'s `Display` row wrapping for buffers larger than 65,535 cells (the flat index truncated to `u16` and mis-rowed giant buffers)
- Make terminal-grid narrowing saturating instead of wrapping: every `usize`/`u32`/`u64` to `u16`/`u8` conversion now goes through `try_from` (escape-sequence cursor addressing, layout segments, table row heights, sparkline rows, snapshot columns)
- Correct the release doc's publish list (seven published crates in dependency order, `tuvix-ffi` included)
### Engineering
- Enforce the pedantic gate workspace-wide: `cargo clippy --all-targets --all-features -- -D warnings -W clippy::pedantic` exits 0 and `grep -rnE '#!?\[allow\('` finds nothing — 340+ pedantic violations fixed in code (`#[must_use]` on every builder, `# Errors`/`# Panics` sections on every fallible public fn, saturating `try_from` narrowing) and 17 enforced `#[expect]`s with reasons on the irreducible float-to-grid casts (the M13 saturating lerp contract, clamped color blends, gauge fills)
### Performance
- M20 the spinner paint benches — the animated indicator under measurement (`spinner_dots_running_200x1` ~1.06 us and `spinner_dots_stopped_200x1` ~1.10 us at 200 columns, the M15 one-row family envelope)
- M19 the pointer bench — the click decision under measurement (B22: hit-test through the registered surface map plus the inverse query on the 100-option windowed surface, ~5 ns against the 1 us event ceiling; the `option_at` query alone ~7.4 ns)
- M18 the stack benches — the routing under measurement (B21: the dropdown + tooltip + modal stacked composite repaints in a median ~101 us at 200x60, ~7x under the gate; the routing decision itself ~3 ns per op)
- M16 the layer benches — the placement decision under measurement (B19: a floating 16-option dropdown composites over a 200x60 dashboard in a median ~91 us, p99 ~122 us, ~8x under the 1 ms gate)
- M15 the form benches — the selection family under measurement (B18: the settings panel repaints in a median ~84 us at 200x60, ~8x under the gate)

## [0.15.0](https://github.com/elcoosp/tuvix/compare/v0.14.0...v0.15.0) - 2026-11-06
### Added
- M14-A the hit map — the click surface resolved by the painter's algorithm
- M14-B the gesture recognizer — clicks, drags and scrolls on an injected clock
- M14-C the mouse map — declarative mouse bindings, the keymap's pointer twin
- M14 prelude wiring, the mouse event types and the mouse example
### Documentation
- M14 architecture decisions, benchmark scorecard and readme
### Performance
- M14 the mouse benches — the pointer layer under measurement (B17: 765 ns per decision)

## [0.14.0](https://github.com/elcoosp/tuvix/compare/v0.13.0...v0.14.0) - 2026-11-05
### Added
- M13 the motion layer — the clock owns the value
- M13 prelude wiring and the animation example
### Documentation
- M13 architecture decisions, benchmark scorecard and readme
### Performance
- M13 the motion benches — the fleet under measurement

## [0.13.0](https://github.com/elcoosp/tuvix/compare/v0.12.0...v0.13.0) - 2026-11-05
### Added
- M12-A the mutation packet — a flat, versioned binary protocol for buffer mutations
- M12-B the applier and the frame snapshot — packets apply, buffers read back
- M12-C the C ABI — the embedding boundary as an audited unsafe surface
- M12 prelude wiring and the embed example
### Documentation
- M12 architecture decisions, benchmark scorecard and readme
### Fixed
- Repair the push branch filter and add tuvix-ffi to the publish order
### Performance
- M12 the embed benches — the boundary under measurement

## [0.12.0](https://github.com/elcoosp/tuvix/compare/v0.11.0...v0.12.0) - 2026-11-05
### Added
- M11-A Scrollable — a viewport over larger content
- M11-B FocusRing — focus routing over the app's own panes
- M11-C Keymap — declarative bindings with multi-key chords
- M11 interaction example — viewport, focus ring and keymap together
### Documentation
- M11 architecture decisions, benchmark scorecard and readme
### Performance
- M11 gates — B14 the viewport scroll step, the interaction benches

## [0.11.0](https://github.com/elcoosp/tuvix/compare/v0.10.0...v0.11.0) - 2026-11-05
### Added
- M10-A TextArea — a multi-line editor with exact undo/redo
- M10-B SessionReplay — replay recorded sessions through a deterministic app
- M10-C OSC 52 clipboard — a write-only clipboard contract
### Documentation
- M10 architecture decisions, benchmark scorecard and readme
### Fixed
- Resolve the TextArea Input intra-doc links
### Performance
- M10 gates — B12 replay golden loop, B13 the memory budget closed

## [0.10.0](https://github.com/elcoosp/tuvix/compare/v0.9.0...v0.10.0) - 2026-11-05
### Added
- M9-A session recorder — a time-travel timeline of frames and input events
- M9-B Screen — parse canonical ANSI snapshots back into cells
- M9-C FrameInspector — replay a recorded frame as a PiP overlay
- M9-D session JSON export/import + the golden-session diff
- M9 prelude wiring, devtools example and differential gates
### Documentation
- M9 architecture decisions, benchmark scorecard and readme
### Performance
- M9 devtools benches and the B11 scrub-latency gate

## [0.9.0](https://github.com/elcoosp/tuvix/compare/v0.8.0...v0.9.0) - 2026-11-05
### Added
- M8-A cancellation tokens with parent-child propagation
- M8-B cancellable frames — abandoned renders are discarded, not committed
- M8-C scheduler — input-priority ticks with render coalescing
- M8-D frame history sink — time-travel capture of every flushed frame
- M8 prelude wiring — Scheduler, CancellationToken, HistorySink
### Documentation
- M8 architecture decisions, benchmark scorecard and readme
### Fixed
- Close the scheduler doctest's closure tail
- Pedantic and rustdoc cleanups over the M8 surface
### Other
- Cargo fmt pass over the M8 surface
### Performance
- M8 scheduler benches and the B10 input-to-paint gate

## [0.8.0](https://github.com/elcoosp/tuvix/compare/v0.7.0...v0.8.0) - 2026-11-05
### Added
- M7-C inline markup parser with strict errors and span!/line!/text! macros
- M7-A BarChart — grouped vertical bars with values and labels
- Wire the BarChart module into the widgets crate
- M7-B Tree — collapsible hierarchy with path-based state
- M7 prelude wiring — BarChart, Tree, markup parser and macros
### Documentation
- M7 architecture decisions, benchmark scorecard and readme
- Fix the intra-doc link to ListState in the tree module
### Fixed
- Restore the bench-compile step in the build job
- Publish the ansi and termion backends before the facade
### Other
- Cargo fmt pass over the M6 surface
### Performance
- M7 markup parser and new widget paint benches
### Tests
- Correct the centered odd-remainder expectation

## [0.7.0](https://github.com/elcoosp/tuvix/compare/v0.6.0...v0.7.0) - 2026-11-05
### Added
- M6 Flex layout — placement pass for the leftover budget
- M6 Rect::centered — clamped popup geometry helper
- M6 Clear — the popup paint primitive
- M6 Tabs — highlighted horizontal tab row
- M6 LineGauge — integer-precise single-row gauge
- M6 Input — single-line text field with an editing state
- M6 prelude wiring — Flex, Clear, Tabs, LineGauge, Input
- M6 inputs example — form with tabs, fields and a popup
### Documentation
- M6 architecture decisions, benchmark scorecard and readme
### Fixed
- Repair the push branch filter
### Performance
- M6 flex placement and new widget paint benches

## [0.6.0](https://github.com/elcoosp/tuvix/compare/v0.5.0...v0.6.0) - 2026-11-05
### Added
- M5 hyperlinks — OSC 8 cell attributes through diff, renderers and previews
- M5 terminal-weighted layout — Constraint::Weight
- M5 structured frame export — serialize_json
- M5 platform backends — dependency-free ANSI + termion (unix)
- M5 facade wiring — backends in the prelude, termion runtime, examples
### Documentation
- M5 architecture decisions, benchmark scorecard and readme
### Other
- Satisfy pedantic clippy on the hyperlink pass

## [0.5.0](https://github.com/elcoosp/tuvix/compare/v0.4.0...v0.5.0) - 2026-11-04
### Added
- M4 persistent-DOM frame journal with the O(1) no-op decision
- M4 theme system — named slots, presets, NO_COLOR and widget mapping
- M4 IPC previews — full-frame ANSI snapshots broadcast to clients
- M4 Windows backend parity and benchmarks-as-CI-gate
### Documentation
- M4 architecture decisions, benchmark scorecard and readme
### Fixed
- Resolve journal and terminal intra-doc links for rustdoc -D warnings
### Miscellaneous
- Drop the stale v0.4.0 copy embedded in the delivered archive

## [0.4.0](https://github.com/elcoosp/tuvix/compare/v0.3.0...v0.4.0) - 2026-11-04
### Added
- **breaking:** Unify stateful authoring behind a RenderWidget contract
- **breaking:** Scroll is configuration for text, state for lists
- M3 family - Gauge, Sparkline, List, Table, Scrollbar, Chart, Canvas
- Facade re-exports, prelude additions and the widgets example
### Documentation
- M3 architecture decisions, benchmark scorecard and readme
### Performance
- M3 widget and dashboard benches
### Tests
- M3 integration gate - dashboard, contract, navigation

## [0.3.0](https://github.com/elcoosp/tuvix/compare/v0.2.0...v0.3.0) - 2026-11-04
### Added
- M2 runtime — input stack, async event stream, panic restore, app runner
- Raw control sequences and background event reader
- One-call runtime init/restore with default runner and async example
### Documentation
- M2 architecture decisions, benchmarks and readme
### Fixed
- Redundant explicit links and a latent private-intra-doc-link failure
### Other
- Rustfmt
### Performance
- M2 event-queue and input-stack benchmarks
### Tests
- M2 runtime integration gate

## [0.2.0](https://github.com/elcoosp/tuvix/compare/v0.1.0...v0.2.0) - 2026-11-04
### Added
- **breaking:** M1 batch A — compact Symbol, zero-copy spans, damage tracker, widget traits, layout cache
- **breaking:** M1 batch B — word wrap, scroll state, widget traits, raster-state ANSI with EL elision
### Changed
- **breaking:** Rename the project to tuvix (crates.io name collision)
### Documentation
- Correct test count (215)
- Rephrase the rename entry without the old name
### Tests
- M1 batch C — corpus gate, B-gates, measured baselines, version 0.2.0

## v0.1.0 - 2026-11-04
### Added
- Geometry and style primitives (TDD green)
- Text model and stylize sugar
- Buffer, cell grid and zero-alloc run-batched diff engine
- Deterministic layout constraint solver
- Event model, backend contract and double-buffered terminal
- Pair-repair invariants, Buffer::clear, and soundness test suite
- Block and Paragraph
- ANSI renderer with SGR memoization + lossless event bridge
- Facade crate with prelude and runnable hello example
### CI/CD
- Latest GitHub Actions pipeline, git-cliff releases, dependabot
### Miscellaneous
- Scaffold cargo workspace with pedantic lint gates
- Satisfy clippy::pedantic and rustdoc gates workspace-wide
### Performance
- Criterion benchmarks for buffer, diff and layout
### Tests
- Geometry and style specs (TDD red)

<!-- generated by git-cliff -->

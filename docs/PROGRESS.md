# OpenMixer Progress Tracker

Where the project stands against the goal: a clean-room, djay-Pro-class DJ application, built in Rust, with a Tauri v2 and Svelte window (ADR 0009; the GPUI window was removed on 2026-11-21).
`TODO.md` is the task list; this page explains **what each task entails, what exists today, and what is still missing**. The "Entails" column is the behavioural spec each Rust task must meet.

Legend: ✅ done · 🟡 partial / in progress · ⬜ not started

_Last updated: 2026-12-04; the status lines were rechecked against the code on 2026-12-21 (openmixer#141), and dated sections below are kept as written. Update this file in the same PR that changes a task's status. Open work is tracked as issues in massive-development/openmixer (see `TODO.md` for the links)._

## At a glance

![OpenMixer progress heatmap](progress-heatmap.svg)

_Regenerate with `python3 tools/progress_heatmap.py` after editing `docs/progress.json`. Weighting: done = 1, partial = 0.5, in progress = 0.25._

| Wave | Area | Status |
|------|------|--------|
| 1 | Foundation | ✅ Repo, Cargo workspace, CI, test harness |
| 2 | Audio engine | 🟡 (debug panel 26a removed with the GPUI window; 8b FFmpeg fallback on sampler, decks, stems and analysis, optional feature; 10-minute soak green on the weekly CI job; no real audio or MIDI device yet, #135, #146) |
| 3 | Analysis | 🟡 (19: htdemucs exported and wired; not run on a real track or heard, #128, #131) |
| 4 | Library | 🟡 (crates open) |
| 5 | UI | 🟡 (Machined Faceplate redesign, ADR 0008, Phases 1 to 6 built: tokens, fonts, controls, Low-Band waveform, layout, polish; checked on offscreen captures only, not on a live display or with real music; stem pads 30 done at logic and view level, not checked by ear; the tracked screenshots still show the E1 window; the Tauri window is the only window since 2026-11-21, with no Library settings page, LUFS panel, FX tabs or cover art yet; live-display pass #136, #137) |
| 6 | Hardware | 🟡 (32 and 33 moved to Wave 2; 36 mapping editor at logic and view level, not verified with hardware; 34 generic maps and selection built, not verified with a device, #146; 35 not started on main, #143) |
| 7 | Intelligence | 🟡 (37 stem DSP, 38 Automix and 39 stem transitions done at engine and logic level, not heard; 40 sampler partial; live stems 52-59: T1 to T7 built at logic level and wired into the app (on by default at track load; Tauri UI built in Todo 71, checked on offscreen captures only), T8 measured on the 7900X (memory cut after it, Todo 70), nothing heard; 69 Automix gap list not started) |
| 8 | Pro surface | 🟡 (41 mix recording built, not heard, #148; 42 to 44 not started, #165 to #167) |
| 9 | Release | ⬜ |

**Current state:** Works, verified headlessly on Linux: the audio engine (two decks, mixer, FX racks, sync, key-lock) on cpal or a mock device; analysis (BPM, key, waveform, structure); the library (ingest, import, search, prep queue); MIDI (`midir`, mapping and feedback); loudness metering; in-process plugins; the Tauri window on Linux (opened under Xvfb in CI). Partial: the UI (decks, mixer, settings; the GPUI window and its debug panel were removed on 2026-11-21), stems (offline and live separation are wired into the app and the htdemucs export has run on generated audio; nothing has been run on a real track or listened to), the hardware wave. The staged and offscreen screenshots were checked by eye (`docs/screenshots/REVIEW.md`); a live window on a real display has not been. Windows and macOS support is later (#164). **Next:** the alpha gate (#128), then the rest of the Before-Wave-7 list in `TODO.md`. See `docs/spikes/DECISIONS.md`.

**What you can do today:** build the Rust workspace (`cargo build`), run the tests (`cargo test --workspace`), check startup with `cargo run -p openmixer -- --headless --smoke`, and open the Tauri window (build the front end first with `npm ci && npm run build` in `crates/om-ui-tauri/web`, then `cargo run -p openmixer -- --mock-device`). Audio, analysis, library, MIDI and the UI are implemented; the wave sections say what is partial.

---

## Wave 1: Foundation ✅

| Task | Entails | Status |
|------|---------|--------|
| Repo, governance, legal | AGPLv3 licence, clean-room ADRs (ADR 0004 records the Rust + GPUI stack), contributing guide and code of conduct, asset provenance record, licence check | ✅ |
| Build system | Cargo workspace (resolver 2, shared lints that forbid `unsafe` except in the per-module exceptions listed in `CONTRIBUTING.md`), toolchain and MSRV Rust 1.95, `rust-toolchain.toml`, `cargo deny` licence policy | ✅ |
| CI | `.github/workflows/rust.yml`: `cargo fmt --check`, `cargo clippy -D warnings`, `cargo test --workspace`, the headless and ffmpeg test runs, and `cargo deny` on Linux | ✅ Linux only (the check matrix is pinned to `ubuntu-24.04`, not `ubuntu-latest`, which moves to Ubuntu 26; macOS and Windows return in the porting phase, see `docs/spikes/DECISIONS.md`, 'CI status by platform'). Also a blocking `onnx` job and a weekly `soak` job (first manual run 2026-10-28, see issue #133; green on main since, #133 closed), and a `web` job that builds and tests the Tauri front end and opens the window under Xvfb. |
| Test harness | `cargo test`; `openmixer --smoke` mode (prints `smoke ok`, exit 0) checked by an integration test | ✅ |

**Missing:** packaging (#169).

---

## Wave 2 — Audio engine 🟡

The Done and Missing cells below describe the Rust code (`crates/om-*`, `openmixer`) and agree with `TODO.md`.

Goal: reliable, low-latency playback of two decks through a mixer, controllable by MIDI, testable headlessly.

| Todo | Entails | Done | Missing |
|------|---------|------|---------|
| 7 Audio device layer | Device abstraction over `cpal` with latency/xrun instrumentation and a headless mock device for CI | `AudioDevice` trait (`om-audio`) with a cpal backend (xrun counters, latency monitor in `om-engine`) and a mock device | Not yet run on a real ALSA or PipeWire device (the WSL device test skips); WASAPI and CoreAudio backends (Windows and macOS support, later) |
| 8 Deck engine | Streaming decode (`symphonia`), lock-free buffer, play/pause/seek/rate | Streaming decode with symphonia (`om-engine` deck source), SPSC ring to the audio callback, play, pause, seek, rate, loop prefetch slots | Optional `ffmpeg` cargo feature: fallback for the sampler (`Sample::load`) and for decks, stems and analysis (`SourceReader::open`); real-ffmpeg tests ran locally on ffmpeg 6.1.1 (Todo 8b) |
| 10 Mixer | Channel gain, 3-band EQ, filter, crossfader (curves), PFL/cue bus, master + headphone out | Channel trim, 3-band EQ, sweep filter (`om-dsp`, `om-engine::mixer`), crossfader with linear and constant-power curves, PFL cue bus, master and headphone outputs | — |
| 10a Plugin API | In-process plugin API (`om-plugins`): plugin and host traits; registry with the id, prefix and collision rules and unload order; stage catalog over the engine insert chains; MIDI maps, parameter targets and themes installed through the composition; plugins settings page model; example plugin (`examples/plugins/gain-plugin`) | All of the above, in-process | Shared-library loading is built over a versioned C ABI (`PluginLoader::load`, ADR in `docs/spikes/DECISIONS.md`); ABI 2 adds `prepare`, parameters and a `process` status (ABI 1 plugins still load), with a C header (`crates/om-plugins/include/openmixer_plugin.h`) and a plugin built from it alone (`examples/plugins/param-plugin-cdylib`); not tried with a plugin from another language or a third party. CLAP hosting (`clap` feature, ADR 0007, off by default; #225 closed): discovery, loader, audio ports, parameters with a generic panel, the plugin window (`om-ui-tauri/src/plugin_window.rs`), the first-run scan prompt and first-load warning, state save and restore and the latency readout are built and tested with a fixture; plugin delay compensation is not built (latency is shown only); no real plugin run yet (#263) |
| 32 MIDI input + mapping | `midir` input → JSON map → engine parameters | Event model, JSON map with typed feedback rules, mapper with hot reload, learn, LED feedback, input and output routing over a backend trait; `MidirBackend` (`midir` 0.11 on every platform, ports named `Client:Port`) and a mock backend; wired into the composition (`om-midi`, `openmixer::midi`) | No real MIDI device has been used; the macOS and Windows builds are untested; the MIDI settings page toggles inputs, loads a map by typed path and starts or cancels learn; the input list refreshes about once a second while the page is open |
| 33 Controller trace harness | Replay recorded MIDI streams headlessly | Trace read, write and replay through the mapper (`om-midi` trace module) | — |
| 26a Debug panel | Two decks, faders, EQ, meters on plain widgets | `--debug-panel` (with `gui`) shows device, latency, xruns, CPU and the parameter list; per-deck path load (`TrackLoader::load_path`, refused on a playing deck unless forced) and play/pause through `DeckBinding` | Removed with the GPUI window on 2026-11-21; `--debug-panel` now only shows the Tauri window's frame counter. Left: whether its figures are wanted elsewhere (#159) |
| 13a Short soak test | 30–60 s headless mix in CI, asserting zero xruns, no steady-state underruns, no NaN/Inf/overflow | Short soak in `om-audio` (`tests/soak.rs`) with the `OutputChecker` decorator counting NaN, Inf and overflow, and an xrun budget | — |
| 9 Key-lock time-stretch | Tempo change without pitch change. Decided: Rubber Band R3 via FFI in `om-stretch`, behind a `Stretcher` trait; no pure-Rust candidate passed the stereo CPU bar (see `docs/spikes/DECISIONS.md`) | `Stretcher` trait; Rubber Band R3 through `rubberband-sys` (the only `unsafe` in `om-stretch`); key-lock in deck playback; `GPL-2.0-or-later` allowed in `deny.toml` | — |
| 12 Sync & quantize | Beat-phase alignment, quantized cue/loop, slip mode, gapless deck loops, 8 hotcues. Control ids `deck.N.sync`, `sync.master`, `deck.N.loop.quantized.<beats>`, `deck.N.slip` | Sync, quantizer and slip in the engine; gapless loops; hotcues, with edits saved per track and restored on load (`CueSaver`); control ids as listed; transport buttons for sync, master, quantize and slip; analysed grids drive sync through `DjEngine::set_grid` | — |
| 11 FX rack | 8 effects (echo, reverb, flanger, phaser, crush, gate, roll, tape stop) with wet/dry and beat-sync; one rack per mixer channel and one on master (`fx.ch<N>.*`, `fx.master.*`); no allocation on the audio thread, buffer clears amortised | `Effect` trait with `FxUnit` wrapper (enable, smoothed wet/dry, tail), `FxRack` per channel and master, name factory, built-in presets, beat-synced times; FX panel widget in `om-ui` | Beat-phase lock to the grid (Todo 62); FX panel not checked by eye |
| 13 Full soak test | 10-minute headless mix with a scripted DJ (loops, hotcues, key-lock toggles, master FX, seeks); glitch and xrun budget (zero xruns, no audio-thread allocation) | 10-minute run as an `#[ignore]` test in `om-audio` (`tests/soak.rs`) | Green on the weekly scheduled `soak` CI job (#133 closed); paced mock device, not real hardware (#135) |
| 60 Sync modes (brief §5) | Decision layer: tempo-only versus beat, bar or phrase lock; keep-sync settings; half or double target tempo; leader choice | — | All (not started; phrase lock needs Todo 63) |
| 61 Phase lock (brief §5a) | Continuous phase lock for followers, per-deck sync state, auto-sync triggers | — | All (not started; needs Todo 60; Ableton Link waits on a licence ADR) |
| 62 FX phase lock (brief §7) | LFO and gate phase locked to the beat grid | — | All (not started) |

**Gap vs. pro DJ apps in this wave:** 4-deck support, recording-quality resampling, FX beat-phase lock (Todo 62).

---

## Wave 3 — Analysis 🟡

| Todo | Entails | Done | Missing |
|------|---------|------|---------|
| 14 Analysis service + cache | Background job runner with progress, cancel and wait; versioned analyzer registry; SQLite result cache keyed by file content hash | `AnalysisService` and `AnalysisJob` (submit, progress, cancel, wait; `Drop` cancels and joins); `AnalyzerRegistry` with interface versions; `SqliteResultCache` keyed by SHA-256 content hash, analyser id and version | — |
| 15 BPM + beat grid | Tempo estimation, beat grid with downbeat, manual correction (tempo markers); accuracy target: click tracks within 0.05 BPM and 3 ms | Tempo estimation and downbeat grid; editable `TempoMarker` segments; `AnalysedBeatGrid` implements `BeatGrid` and drives sync and quantize; tests check the 0.05 BPM and 3 ms targets on click tracks | Variable-tempo detection; other time signatures |
| 16 Key detection | Chroma-based key with Camelot mapping and harmonic compatibility; synthetic cadences in 8 keys detected | Chroma key estimation, Camelot mapping, harmonic compatibility | Tuning-offset estimation (assumes A440); key changes within a track |
| 17 Waveform model | Multi-resolution overview and zoom data; per point the peak range plus loudness, spectral centroid and spread (FFT, format version 2) for colouring; coarser levels rebuilt on load | `WaveformData` with levels and spectral points (`om-analysis`); `om-ui::waveform` colours each column from the theme hue curve (E10), same function in the overview and the zoomed strip; a format 1 cache entry shows a neutral silhouette until it rebuilds; `wave_strips` renders a track to PNG for tuning | Stereo and per-stem waveforms; progressive results while analysing; the colour is tuned on one real track only and not judged on a real display |
| 18 Structure features | Onset picking, energy curve, section boundaries with intro/main/breakdown/outro labels, mix-in/out points (feeds Automix) | Onset picking, energy, segmenter with intro, main, breakdown and outro labels, mix-in and mix-out points | Bar-aligned boundaries and a section classifier (Todo 63); timbre and repetition features; real-music evaluation |
| 19 Stems precompute | Partial (`om-stems`): streamed separator trait, mock separator, htdemucs pipeline, ONNX backend (feature `onnx`), JSON model manifest, licence-gated download of `file://`, `http://` and `https://` URLs (rustls), SHA-256 and size verified, licence digest remembered | Stereo `StemSet`, streamed `StemSeparator` v2 and `MockSeparator`; `StemService` on `WorkerPool` (licence and installed-model gate, cancel, cap, forget) and the on-disk stem cache with migration 8 (S2, S3); model installer with the licence answer gating the download, and the stems UI (settings licence section, Prepare stems, Stems column, auto-prepare, cache clear) (S4); htdemucs pipeline (resampling, 7.8 s segments, overlap-add, normalisation, STFT/iSTFT) tested with fake networks; `OrtInference` behind the off-by-default `onnx` feature (`ort` 2.0.0-rc.13) with a toy ONNX model test; JSON manifest with a model contract; `Downloader` with licence gate, SHA-256 and size checks, licence digest remembered | The real htdemucs model: the export script and the STFT-outside contract were run and match Demucs on a reference segment (2026-10-28, `htdemucs_reference.rs`); nothing listened to; no model file or hosted manifest ships; stems page checked on a staged screenshot only (`docs/screenshots/REVIEW.md`); the `onnx` CI job is green on hosted runners (run 40398196325) and now blocking |
| 63 Sections (brief §3) | Section boundaries snapped to bars and phrases, then a section classifier (intro, verse, build, drop, breakdown, outro) on the Todo 18 segmenter | — | All (not started) |
| 64 Vocal activity (brief §3) | Vocal-activity analyser for automatic cues, transitions and a waveform overlay | — | All (not started; needs separated vocals) |

---

## Wave 4 — Library 🟡

| Todo | Entails | Done | Missing |
|------|---------|------|---------|
| 20 Schema + DAO | Tracks, playlists, crates, cues (hotcues and saved loops in frames), play history; forward-only migrations; WAL and foreign keys | `rusqlite` schema with forward-only migrations, WAL and foreign keys; DAOs for tracks, cues, playlists, watch folders and the prep queue; play history (`play_history`, one row per play recorded at 30 s of playing time); import runs in one transaction; the app opens the library from preferences | Crates and tags |
| 21 Metadata ingest | Tag reading (ID3/Vorbis/MP4 and RIFF INFO), duration, artwork, recursive scan with content-hash change detection, missing-file flags, watch folders with background rescan | `MetadataReaderRegistry` with the built-in `lofty` reader (MP3, FLAC, M4A and others); front cover stored in `artwork` (up to 512 KiB); duration; recursive scan with content-hash checks; watch folders on their own thread and connection, polling rescan | Move detection by content hash; file-system change notifications (polling only) |
| 22 Import | iTunes and Rekordbox XML: ratings, play counts, playlists and folders, cues and loops from Rekordbox; single transaction with rollback; merge by path | iTunes and Rekordbox XML importers behind the `LibraryImporter` registry; neutral import model; one-transaction merge by path with rollback; Rekordbox cues imported; file URL decoding | Traktor, Serato, Engine and VirtualDJ importers (Todos 65 to 68, public or community format docs only); smart-playlist rules; artwork import; path remapping when the library moved; Camelot from Rekordbox tonality (not confirmed in the importer) |
| 23 Search + filter | Text and field queries (`artist:foo bpm:120-128 key:~8A added:7d -genre:techno sort:-bpm limit:50`) compiled to bound parameters; registry of searchable fields that plugins can extend | Query parser with sort and limit; field registry; compiler to parameter-bound SQL; free text is a substring match on the text columns (LIKE, so `ove` finds `Love`) OR-ed with an FTS5 token-prefix match over `tracks_fts` (migration 7, diacritics folded, so `emile` finds `Émile`; user text quoted so it is never query syntax); negation covers both; LIKE only when FTS5 is missing; field filters keep LIKE contains-match with escaped wildcards; a no-FTS5 build refuses to open a database with the FTS5 triggers (`Fts5Required`) | Saved smart filters and smart crates; ranking (no relevance sort yet) |
| 24 Prep queue | Analyse-on-import: persisted order and priority, prioritise/move/requeue/cancel, crash recovery, bounded in-flight analysis, results (BPM, key) written back to the library | Persisted queue with order, priority and urgent enqueue; bounded in-flight analysis through the analysis service; BPM and key written back; progress events for running items; the app timer pumps the queue; a scan enqueues new unanalysed tracks and changed tracks with a finished prep row (`IngestSummary.enqueued`); Automix submits the tracks it skipped as not analysed (a capped number per pick, up to 3 tries each) | Waveform and structure results are not stored in the library (only BPM and key are written back) |
| 65-68 Importers (brief §9) | Traktor (65), Serato crates and tags (66), Engine library (67) and VirtualDJ (68) importers on the `LibraryImporter` registry: cues, loops, grids, colours, ratings, playlists; public or community format documentation only (ADR 0001) | — | All (not started) |

---

## Wave 5 — UI 🟡

| Todo | Entails | Done | Missing |
|------|---------|------|---------|
| 25 Design tokens + LookAndFeel | Original visual identity (no copied layouts or artwork); runtime tokens for colour, spacing and type; a widget set covering knobs, faders, buttons, menus, text fields, toggles, tabs, scroll bars, table headers and tooltips, in dark and light themes; dB meters; translucent window option | `ThemeTokens` in `om-ui::theme`; built-in dark, light "daylight" and "harbour" themes; `om_ui::style::LookAndFeel` derives every control style from the tokens; gpui knobs, faders, buttons, meters, tooltips and drop tint draw from it; headless contrast (3.0 control, 4.5 body) and live-switch tests in both themes; grep test against raw colour literals in views; bundled Sansation, Source Sans 3 and Ubuntu Mono with the DESIGN.md type tiers and every number in mono (`om-ui-gpui::font`, `om_ui::theme::TypeRole`) | The GPUI paths this cell listed went with `om-ui-gpui` (B15 #157 closed); the Tauri window takes every style from the `--om-*` variables built from the tokens. Not checked on a live display (#136); translucent window option |
| 25a Theme/skin loader | JSON themes validated on load (missing keys inherit the dark theme; bad values reject the file); built-in, user-directory and plugin sources with precedence user > plugin > built-in; live switching; `OPENMIXER_THEME` override | All of the above; built-in themes embedded in the binary | Layouts; file-watching of the user theme directory |
| 26 Main window + decks | Layout from data (two decks flank a mixer slot, library below; a 4-deck row optional); deck header (title, artist, BPM, key, elapsed/remaining); overview and zoomed waveforms with seek, grid lines, loop and cue markers; transport (play, cue, sync, master, key-lock, quantize, slip); pitch fader with ±8/16/50% ranges; 8 hotcue pads; loop size, halve/double, exit and reloop | Data-driven `main_layout`; deck cards in GPUI with header (title, BPM and key from the loaded track and its grid), waveforms, transport buttons, pitch fader, hotcue pads and loop controls wired through the control surface; round transport, named pads and the platter (staged screenshots) | A real main-cue point (Cue is "stop and return to start"); overview seek is not in the gate; 4-deck row; not checked on a live display |
| 27 Mixer widgets + metering | Channel strips (trim, filter, 3-band EQ with kill, PFL, FX shortcut, L/Mid/R assign, fader, stereo peak meter with hold and clip); crossfader with Linear/Power curves; master and cue sections; FX panel per rack with unit select, enable, mix and knobs | Channel strips, master, crossfader (linear and constant-power), cue and FX panel drawn in GPUI with drag; stereo peak meter ballistics in `om-ui` | RMS meters; checked on staged screenshots only, not on a live display (#136). The Tauri mixer (`web/src/lib/mixer/`) has no FX tabs and no LUFS panel yet (both were GPUI) |
| 28 Library browser + wiring | Sidebar tree (all tracks, playlists, folders, watch folders, prep queue); search box with the query syntax and debounce; virtualised, paged, sortable table with a harmonic-compatibility tint against the playing deck; Load buttons, double-click, drag onto a deck; import via file chooser; track loader that fills waveform and grid from cache or from the prep queue; `OPENMIXER_LIBRARY_DB` override | Sidebar tree, search box on the query syntax, paged sortable table with the Camelot tint, row selection, Load buttons, double-click and drag onto a deck; track loader fills waveform and grid and refreshes when analysis lands; `--smoke` (gui) ingests generated tracks and loads one | Prep queue reorder and remove; playlist reorder and folders are built (Tauri drag and drop unit-tested in `web/src/lib/library/drag.ts`, not seen on a display); the Tauri window has no control for watch folders or XML import; not checked on a live display (#136) |
| 29 Automix panel + settings | Settings overlay with tabs for audio (driver, device, rate, buffer, master and headphone outputs, live latency/xrun/CPU), MIDI (per-input toggles, map file, learn), library (watch folders, rescan, scan interval, XML import), appearance (theme picker, plugin themes), plugins (folder, loaded list, reload, built-in load and unload); versioned `preferences.json` applied at start-up and on change | Versioned preferences, applier and `AppComposition`; audio, MIDI, library, plugins and appearance pages; overlay in the header (Escape closes); audio device restored at start-up; `--mock-device --smoke` prints the MIDI and plugin status lines | The Tauri settings overlay has Audio, Appearance, Automix, Recording, MIDI, Mapping, Plugins and Stems pages and no Library page; settings pages checked on staged screenshots, not on a live display (#158, #136) |
| 30 Stem pads UI | Per-stem mute, volume, filter, solo and load in the deck card | `om-ui` `StemBinding` (solo with restore, all-on, activity), `TrackLoader` auto-load of cached stems (`stems.autoLoad`, default on) and Load/Stems off toggle, `stem.<d>.<s>.*` MIDI targets and fixture; GPUI stem pads row with `--mock-stems` screenshot | Logic and view are tested; not verified by ear (no audio played, mock device only) |
| 31 UI verification gate | Scripted DJ operates the full window only through widgets (search and load, transport, crossfader, EQ, hotcues, loops, FX, theme switch) on a paced mock device; after each action the widget and engine must agree; xrun, underrun, NaN and overflow budgets; 10-minute opt-in run; `--smoke` opens the window and exits 0 (skipped without a display) | `crates/openmixer/tests/ui_gate.rs`: 8 s test plus a 10-minute `#[ignore]` run, driving the same composition as the binary through the widget and binding models; `--smoke` with `gui` | Window-driven pass (needs a display, #136; the window smoke runs under Xvfb in the `web` CI job); overview seek, settings and drag-and-drop not in the scenario; stem pads not covered |

---

## Wave 6 — Hardware 🟡

| Todo | Entails | Done | Missing |
|------|---------|------|---------|
| 34 Controller maps | Plug-and-play maps | Schema check, port-name selection, two original generic maps (`resources/controllers/`), trace replay tests | Real-device verification; maps for named controllers (`fixtures/controllers` still holds test fixtures only) |
| 35 HID layer | Non-MIDI controllers | — | All on main; the parked `wip/om-hid` work is tracked in #143 |
| 36 Mapping editor UI | In-app learn and edit | Done at logic and view level: `om-midi::MapEditor` (add, delete, duplicate, undo and redo, conflicts, learn, save with `.bak`, import, export, reset), `om-ui::mapping_editor::MappingEditorPage`, the Mapping settings tab, `AppComposition::mapping_editor()`. Learn is polled every frame by the window pump. Not verified with hardware. Below the fold at 1280x800 (form, monitor, status) is documented in `docs/screenshots/REVIEW.md` | Hardware learn not verified; the tab's form and monitor are below the fold at 1280x800 and not in the capture |

## Waves 7–9 🟡

Before Wave 7, the Foundation (typed control surface, pulled engine snapshot, typed errors, job queue) is done. The Before-Wave-7 (A) list in `TODO.md` is what remains.

| Wave | Contents | Status |
|------|----------|--------|
| 7 | Stem-aware mixing, live (real-time) stems, Automix, stem transitions, 8-pad sampler | 🟡 (stem playback and `StemMixer` in the engine, S5; sampler engine and control surface, P1/P3, not heard; Automix planner, controller and queue at logic level, A1-A4, with the settings page and bar at view level (A5-A6); not heard on a real deck; live stems (Todos 52-59) T1 to T7 at logic level and wired into the app, measured with the real model (T8), not heard; the Tauri UI (Todo 71) checked on offscreen captures only; the Automix gap list against the feature brief (Todo 69) and the rest not started) |
| 8 | Mix recording, broadcasting, DVS (timecode vinyl), video mixing | 🟡 (all four built at logic and view level on Linux; recording, broadcasting, DVS and video are wired into the window. Open follow-ups: #165 to #167, #381 to #385; recording not heard, #148. Not yet verified with a real audio device/listening, a real Icecast server or TLS, real vinyl/hardware, or a real ffmpeg; video has only the Settings preview, no output window) |
| 9 | Legal audit, trademark check, packaging, docs, v1.0.0 | ⬜ (#168, #169, #170; v1.0.0 scope: the brief P1 items, Todos 60 to 69, are in the `1.0` milestone and Wave 8 is in `1.x`) |

### Wave 8: mix recording (Todo 41, logic level)

`om-engine::recorder`: a `RecorderTap` in `DjEngineAudio` copies the final master output (after gain and master inserts, not the cue mix) into a preallocated 2 s `rtrb` ring when an atomic flag is on (off costs one relaxed load). A full ring drops frames and counts them (`dropped_frames`); the audio thread never blocks or allocates. A writer thread drains the ring into WAV (16-bit, 24-bit default, float32), flushes every 1 s, rewrites the header sizes every 5 s (a crash leaves a playable file) and splits into `-partN` files before the 4 GiB limit with no lost frame. Disk: start is refused below 200 MB free, a running recording stops with an error below it (`stopOnLowDisk`), and the status warns below 1 GB. Free space is read with `df` (no unsafe code, no new dependency); where `df` is missing the check is skipped. File names are `OpenMixer-YYYY-MM-DD-HHMMSS.wav` in UTC (no time zone database), never overwriting, in `<music dir or home>/OpenMixer Recordings` unless `record.folder` says otherwise; folders with `..` are refused. Ids: `record.start|stop|toggle` (value 0.5 or more), a reserved `record` namespace served by `openmixer::record_service`; reads `record.recording|elapsed|dropped|peak.l|peak.r` from `EngineSnapshot.record`. Prefs version 4 adds `record` (`folder`, `format`, `stopOnLowDisk`); `RecordSettingsPage` edits them; `om_ui::record_bar` is the header button's view-model and geometry. Verified headlessly: WAV re-read through symphonia, recording equals the rendered master within 24-bit quantisation, simulated crash, split, ring-full drop, idempotent start/stop, unwritable folder, injected low disk, `assert_no_alloc` for 200 blocks, and a 30 s soak with two recordings (0 xruns). Recordings are user-visible files, so tests write only to temp dirs. The window draws them now (`om-ui-gpui`: the header Record button with elapsed time, size, dropped-frames badge and L/R peaks; the Recording settings tab; the `r` shortcut, ignored while a text field or the settings card takes keys). `RecordSnapshot` carries `bytes` for the size. Checked by eye on `docs/screenshots/main-record.png` and `settings-recording.png`; not heard.

### Wave 8: broadcasting (Todo 42, logic and view level)

`om-broadcast`: a `BroadcastTap` in `DjEngineAudio` copies the final master (same point as the recorder, before it) into a preallocated 2 s `rtrb` ring while live; off is one relaxed load and the audio thread never allocates or blocks. A worker thread resamples to 48 kHz with rubato, encodes 20 ms stereo Opus frames with `opus-pure` (`Application::Audio`, Ogg Opus via `OggOpusWriter`), and streams over a clean-room HTTP/1.1 Icecast source PUT (Basic auth, `Ice-*` headers, `100 Continue` handling, rustls certificate verification with webpki roots). Status atomics expose state (`Idle`/`Connecting`/`Streaming`/`Error`), bytes, frames, drops, elapsed time and a redacted error. Ids: `broadcast.start|stop|toggle`, a reserved `broadcast` namespace served by `openmixer::broadcast_service`; reads `broadcast.*` from `EngineSnapshot.broadcast`. Prefs version 6 adds `broadcast` (server, mount, username, password, stream name, description, genre, bitrate); the prefs file is written mode 0600. Settings > Broadcast edits them, and the header has an On-air button/status. Verified headlessly: local mock Icecast server (request/headers/auth/status), decode-back through `opus-pure`, 401/refused errors without leaking the password, ring-full drops, 44.1 to 48 kHz resampling, `assert_no_alloc` for 200 blocks and an engine run. Not verified against a real Icecast server or a successful TLS connection; stop can wait on connection/write timeouts; no automatic reconnect.

### Wave 8: DVS (Todo 43, logic and view level)

`om-dvs`: clean-room OpenMixer timecode v1 (left 6 kHz pilot, right linear position tone 400-2000 Hz over a configurable 900 s record plus a small phase-shifted pilot component for direction), a streaming decoder (analytic tone tracking; 44.1-96 kHz, 0.1x-2.4x, swapped-channel detection and correction, locked/acquiring/stopped/unreadable states, remaining vinyl time), and a calibration analyser reporting no signal per channel, low signal, clipping, headroom, mono, swapped, low-frequency interference, noise and invalid signal with fix-it hints. `DvsMode` and `DvsController` emit typed deck actions for absolute, relative, internal and thru modes with seek/rate deadbands. `DvsInput` is a preallocated 1 s `rtrb` ring (`assert_no_alloc`). `om-audio` adds cpal input capture with channel adaptation; `om-engine` mixes captured input into master before the recorder/loudness/broadcast taps when thru is on. `openmixer::dvs_service` runs input, decode, calibration and controller at 60 Hz on a worker; `dvs.enable|mode` ids, `dvs.*` state reads, `DvsSnapshot`, prefs version 7, and Settings > Turntables with live status/diagnostics (Tauri `dvs_status`). Verified with synthetic signals (position <= 20 ms and speed <= 0.01 on clean input; each calibration issue reproduced; service/controller tests; thru alloc guard) and screenshots of the page; not tested with a real turntable, audio interface, wow/flutter or crosstalk. Reverse is silent (the deck cannot play backwards); thru skips the channel strip and limiter; the mode/enable ids are live-only; the app has no timecode record export yet.

### Wave 8: video mixing (Todo 44, logic and view level)

`om-video`: RGBA `VideoFrame` with bounded sizes, linear crossfade mixing and aspect-preserving letterbox scaling; clip sources for PNG stills, PNG frame sequences and container video via an external `ffmpeg` rawvideo subprocess (individually passed args, file protocol only, bounded stderr/timeout, kill on drop, fake-binary tests); `clip_frame_index` maps deck position to clip frames with offsets and optional looping; `VideoEngine` drives decks A/B and the mixer crossfader (one-presented-side rule, black when none). `openmixer::video_service` runs the engine on its own worker at the output fps, builds deck positions from the engine snapshot, maps the mixer crossfader linearly to 0..1, applies prefs live, exposes status/errors and encodes the latest frame as PNG for the preview. Ids: `video.enable|reload`, a reserved `video` namespace; `video.*` state reads; `VideoSnapshot`; prefs version 8; Settings > Video shows clip paths/offsets/loop/size/fps and a live preview via blob URL (CSP unchanged). Verified with 36 core tests, generated PNG clips, fake ffmpeg, service tests and screenshots; real ffmpeg was not run and there is no fullscreen/projector output window, only the Settings preview; decks A/B only; no video audio.

### Wave 7 P1/P3: sampler engine and control surface (Todo 40, engine level)

`om-engine::sampler` has 8 pads of 4 voices each, preallocated. Samples decode off the audio thread (`Sample::load`, capped at 60 s / 64 MiB) and reach the audio side over an `rtrb` command ring; replaced samples return on a second ring and are freed on the control side. It mixes into the master bus before the master gain and inserts. Control: `SamplerControl`, `sampler.pad<N>.trigger|gate|volume|pitch` ids, `StateId::Sampler` reads, `EngineSnapshot.sampler`, `Command::SamplerAssign` through `DjEngine::command_sink`, and `fixtures/controllers/sampler_map.json`. Verified headlessly (render tests, an `assert_no_alloc` run with decks and all pads, a MIDI map test); not listened to. Storage, the pad UI and the soak scenario are in the next section.

Cost (release build, `cargo test -p om-engine --release sampler_cost -- --ignored --nocapture`): per 256-frame block at 44.1 kHz, 12 microseconds with 8 voices, 47 microseconds with 32 voices, 69 microseconds with 32 voices at a fractional pitch (the block budget is 5.8 ms).

### Wave 7 P2/P4/P5: sample bank, pad strip and soak (Todo 40, logic and view level)

| Piece | Behaviour | Tests | Missing |
|-------|-----------|-------|---------|
| Sample bank (`om-ui::sample_bank`) | `<data>/samples/` with `sampler.json` (version 1, pad, file, name, gain, pitch, mode). Load keeps bad entries out with a note, a corrupt file goes to `.bad`, a newer version is refused and never overwritten. Saves are atomic. Decodes run on a worker; `pump` installs them through `Command::SamplerAssign` from the control timer. A failed decode keeps the pad's sample. A missing file leaves the pad empty with a note. Import copies into the folder with `-2`, `-3` suffixes on a clash | 11 integration tests (`crates/om-ui/tests/sample_bank.rs`): round trip, missing file, bad JSON, newer version, import copy, clash, decode failure, hostile pad numbers, clear | Pad settings are not on MIDI; a sample's name is its file stem |
| Start-up and demo | `AppComposition::attach_samples` runs after the device starts, so decodes use the engine rate. `--demo-library` writes eight generated samples (kick, snare, hat, clap, two tones, click, bass loop) into its scratch folder | `openmixer::sampler_demo` test loads all eight files | |
| Pad view-model (`om-ui::sampler_binding`) | Eight `PadView`s from `EngineSnapshot.sampler` and the bank (name, loaded, missing, loading, playing, gain, pitch, mode). Press and release are typed `Command::Param`s: one-shot and loop pads get `trigger` (velocity, then 0 to release), gate pads get `gate` 1.0 and 0 so a press holds. Gain, pitch and mode are stored by the bank. Keys 1 to 8 press pads while the strip has focus | 11 tests (`crates/om-ui/tests/sampler_binding.rs`) with a recording sink: trigger and gate command shapes, bad pads send nothing, the string path, mode cycle, clamps, the view, bank loads and persisted settings | Not heard |
| Sampler strip (`om-ui-gpui::sampler_view`, `om-ui::widgets::sampler_strip`) | In the library band beside the library (34% of its width): a 4x2 grid of pads (lit while playing, filled when loaded and showing its key over its name, outlined when empty, accent border when selected, `!` when the file is missing), a caption, and Mode, Load and Clear, Gain -/+ and Pitch -/+ for the selected pad. Load opens a path field in the caption (typed text, Enter loads, Escape cancels). Style from `LookAndFeel` only (the style lint passes) | Layout: every part inside the strip and no overlap; the strip is at least 250 by 100 px in the library band at 900x600, 1024x640, 1280x800 and 1920x1080 (`main_layout` tests). Screenshots checked by eye (see `docs/screenshots/REVIEW.md`) | Load does not open a file picker; the caption carries the path. The lit (playing) state is not in a capture |
| Soak and gate (P5) | The short and 10-minute soaks play random one-shot and loop pads, hold gates for 0.2 to 1.5 s, mix the three modes and replace pad 3's sample at 10 s, under the existing invariants and xrun retry. The UI gate presses a kick each second and holds a gate from 3 to 3.5 s through the view-model | `soak_short`, `soak_short_with_stems`, `scripted_dj_session_meets_the_gate` pass; the 10-minute variants are ignored and not run in this change | Not run for 10 minutes |

### Wave 7 A1-A4: automix planner, controller and queue (Todo 38, logic level)

| Piece | Behaviour | Tests | Missing |
|-------|-----------|-------|---------|
| Planner (`om-automix::planner`) | `DefaultPlanner` turns two `DeckInfo`s into a `TransitionPlan` (bar-aligned start on the outgoing grid, 8/16/32 beats, crossfader ramp, incoming sync and play, EQ bass swap, echo, stem moves) or a typed `PlanError`. `Auto` chooses by key, tempo gap, sections and stems | 22 planner tests: determinism, bar alignment, equal-power sums, steps ordered and inside the window, infeasible cases with reasons, key preference, a property test over positions, tempo gaps, styles and keys | Sections come from the host; a track without a grid cannot be planned |
| Stem styles (A4) | `BassSwap` and `StemBridge` build `StemFadePlan`s with start gains and mutes read from the `EngineSnapshot`; both fall back to `Crossfade` unless both decks have stems; the outgoing deck's stems are put back after it stops | Planner and controller tests with and without stems | Not heard |
| Controller (`AutomixController`) | Idle, Loading, Armed, Transitioning, Cleanup on the control tick; sends only changed values; lands the crossfader exactly; outgoing deck stops, incoming leads sync | 28 controller tests over simulated 30 Hz ticks with a fake host and sink: happy path, cue point, stalled clock (1.5 s ticks), every cancel trigger, load failure, timeout, empty queue, unplannable pair, a track cued by hand, `start` and `cancel` | Never run on a real deck |
| Cancel rules | A moved watched control, a paused, unloaded or seeked deck, `notify_user_input`, `automix.cancel`, disable, or an underrun cancels; the user's value stays, EQ/FX/filter moves are put back | Included above | The router's input observer calls `notify_user_input` (`composition.rs`), so MIDI and UI input count; stem controls are covered by the same rule |
| Queue (A3) | `select_next` and `LibraryQueue`: playlist in order, or shuffled search; recent plays (last N within H hours) and unanalysed tracks skipped with reasons; smart key (Camelot, relative) and BPM window preference; injected RNG and clock | 7 rule tests, 10 library tests with an in-memory library | The beat-grid check is "has a BPM" by default |
| App wiring (`openmixer::automix_service`) | `automix.*` target registered; the window thread steps the runner from its foreground frame timer (`gui.rs`), at most 30 Hz, and only while automix is on or busy; the host (`automix_host.rs`) is built on the window thread | Composition tests (ids, typed command, host factory, Camelot vs `om-analysis` for all 576 pairs); host and queue tests in `crates/openmixer/tests` | Not heard on a real deck |

### Wave 7 A5-A6: Automix settings, bar, demo and safety (Todo 38 and 29, view level)

| Piece | Behaviour | Tests | Missing |
|-------|-----------|-------|---------|
| Settings page (`om-ui::settings::automix`, tab "Automix") | Enable, style, length (Auto, 8/16/32; Auto lets the planner pick), queue source (whole library, a playlist from the library, the browser's current search), smart picks, tempo gap (0 to 20 %), autostart; each edit saved once and applied live | 6 model tests with a fake control; 2 gpui tests (edits, one save per change, no service) | Not seen by eye |
| Queue sources (`openmixer::automix_queue`) | `CurrentSearch` reads the browser's search text (`SearchFeed`, published on every change); `smart` and the source are read before each pick (`SharedQueueSettings`) | Settings apply test; queue rule tests from A3 | Skipped unanalysed tracks are submitted to the prep queue and retried on later picks (up to 3 submissions); not heard |
| Prefs v3 `automix.queueSearch` | Additive boolean; a file without it keeps its playlist source | Preferences tests | None |
| Bar (`om-ui::automix_bar`, `om-ui-gpui::automix_bar`) | Header strip left part: Enable, style, length, state, next track with BPM and key, progress, beats left, Start now, Cancel, last error | 4 view-model tests; layout test: the bar fits the strip at the four sizes | A Skip button shows while a transition runs; narrow widths not checked by eye |
| Controller fixes | A deck analysed after its load is read again (the grid-less copy was cached and never armed); next track BPM and key in the snapshot | `a_grid_that_lands_after_the_load_is_read_on_a_later_tick` | None |
| Demo (`--demo-automix`, `main-automix`) | Three click tracks at 120, 122, 124 BPM; automix on in memory; deck A starts after every track has a grid. Captured Armed (14 s) and Transitioning (19 s) | Checked by eye, see `docs/screenshots/REVIEW.md` | Not heard |
| A6 tick path | The controller tick names no lock and no engine type (source-level assertion) | `the_controller_tick_path_takes_no_engine_or_audio_locks` | A dynamic fake engine is not used; the runner's `DjEngine::snapshot` call is outside the controller |

Not verified by ear: the mock device is silent, so every transition is checked through the engine, the controller tests and the screenshots only.

### Wave 7 S5: stem-aware deck playback (Todo 37, engine level)

Decision 2026-12-04: real-time stem separation is now in scope (see `docs/TRIAGE-feature-brief.md` and brief sections 1/1a). Offline precompute remains the high-quality path. Live stems are tracked in their own section below (Todos 52-59).

| Piece | Behaviour | Tests | Missing |
|-------|-----------|-------|---------|
| `om-dsp` `StemMixer` / `StemMixerControl` | Four stems (L/R each) fold to stereo per source frame: gain 0 to 1.5 and mute through one-pole smoothers (10 ms, 8 ms), per-stem `SweepFilter` (-1 low-pass, 0 bit-exact bypass, +1 high-pass); control side is atomics, `Send + Sync` | Unity equals the plain sum (1e-6), mute fades without a click, bypass is bit-exact, gain step is monotonic, no subnormals | Filter position is applied per block, not smoothed |
| `Deck::load_stems(dir)` / `clear_stems()` / `stem_control()` | `dir/{drums,bass,vocals,other}.wav` (16-bit or float stereo, same rate, length within 16 frames) are decoded in lockstep into the one frame ring, 8 floats per frame; loop prefetch slots are 8 floats wide; the 8-to-2 mix happens at source-frame pull, before interpolation and key-lock, so a stem deck still has one interpolator and one stretcher. Seek, loop, hotcue, slip, quantize, sync, rate and key-lock are frame-index logic and are untouched. Errors (`DeckError`) leave the deck as it was. `load` of a new track leaves stem mode and resets gains, mutes and filters | Unity stems equal plain render (1e-4), mute drums equals a mix without drums, seek/loop/hotcue land on the same frames, rate moving every block, key-lock (finite, same level), underrun, error cases, `clear_stems` resumes at the same position, PCM16 stems | Switching mode costs a seek-sized gap; a stem file that ends early reads as silence; mute and filter changes are heard after the key-lock look-ahead (up to about 12 ms), not instantly |
| Engine surface | `stem.<d>.<s>.volume\|mute\|filter` typed target (volume is the linear gain, clamped 0 to 1.5; mute from 0.5; filter -1 to 1), `StateId::Stem` reads, `EngineSnapshot.stems`, `DjEngine::register_stem_set` + `command_sink` (`Command::LoadStems`, other commands go to a fallback sink or are rejected) | Router, snapshot, command sink and full-engine render tests | The app's router sink still rejects `LoadStems`; nothing wires a prepared set into a deck yet |
| Real-time guards | `assert_no_alloc` over a full `DjEngine::process`: deck A in stem mode with a loop, key-lock on both decks, FX on, every stem parameter moving each block, 200 blocks; stem soak variant (`soak_short_with_stems`: stem mutes, volumes and filters moving for 30 s, 0 xruns, 0 underruns) | Both pass | Not run on a real device |

Cost of the mix (release build, `cargo test -p om-dsp --release stem_mix_cost -- --ignored --nocapture`): 2.9 microseconds per 256-frame block with all filters bypassed, 4.3 microseconds with four active sweep filters (under 0.1% of the 5.3 ms a 256-frame block lasts at 48 kHz). Four-file decoding is on the decoder thread; the soak showed no underruns. The ring is allocated at eight floats per frame for every deck (2 MiB at the default size) and the loop prefetch slots at eight floats too (4 MiB per deck); plain mode still buffers the same number of frames as before.

### Wave 7: live stems (Todos 52-59, ADR 0010 accepted 2026-12-04)

Design, acceptance metrics M1 to M10 and owner decisions: `docs/spikes/realtime-stems-design.md` (7.3: fallback F1, on by default at track load, reverse kept possible but not built, CPU only first). Since Todo 58 live stems are on by default and start when a track without cached stems loads (`stems.live`, a setting turns them off; offline auto-prepare unchanged). Todo 59 measured the real model on the 7900X (below); nothing has been listened to. Todo 71 added the Tauri UI (below).

| Todo | Entails | Status |
|------|---------|--------|
| 52 Segment core (T1) | `SegmentCore` and random-access segment input in `om-stems`, shared by the offline pipeline and the live worker; offline output unchanged | ✅ logic level (fake networks); not run with the real model |
| 53 Window and reader (T2) | `StemWindow` slot protocol, `LiveStemReader` read-time overlap-add, fixed regions, crossfades, residual last bus, fallback F1 (`om-engine`) | ✅ logic level (unit tests); fed by the decoder since T3; not heard |
| 54 Decoder integration (T3) | Live stem source in the decoder, `Deck::load_live_stems`, lead cap, prefetch refresh, live status, registry entry, `DeckSnapshot` field; `assert_no_alloc` with a live deck | ✅ logic level; not heard |
| 55 Live worker (T4) | `LiveStemService`, deadline-first scheduling across decks, stale runs, `ControlledInference` mock; seek-gap and soak runs on the mock | ✅ logic level (`ControlledInference`); run with the real model by Todo 59's benchmarks; sleeps after 30 s with nothing to separate (memory, below); owned by the app since Todo 58; not heard |
| 56 Benchmark and tiers (T5) | Start-up benchmark, tier choice, `live-bench.json`, runtime downgrade | ✅ logic level; `bench_tiers` run with the real model in Todo 59; policy values placeholders; run by the app at start-up since Todo 58 |
| 57 Compute device (T6) | Device setting with a logged CPU fallback; CPU only first | ✅ logic level (fakes); no GPU provider registered, every GPU device falls back to CPU (logged; the app installs a `tracing` subscriber since Todo 58) |
| 58 App wiring (T7) | `StemsHost` states and reasons, `StemsPrefs` (live on by default, a setting to turn it off), load order cached, then live, then plain; ADR 0010 accepted; docs. Changes the promise that loading never starts a separation | ✅ logic level 2026-12-04 (App wiring, below); no UI (owner UI decision); not heard |
| 59 Measurement (T8) | Real-model tiers, benchmark and seek-gap runs on the 7900X; policy defaults from data | ✅ measured 2026-12-04 (below); policy values proposed, code defaults unchanged; not heard |
| 70 Memory (T8 follow-up) | Where a running session's memory goes; session options, live session sleep, offline session release; before/after on the 7900X | ✅ 2026-12-04 (Memory, below): memory pattern off by default, sleep after 30 s, offline released when idle; the full tier still holds 3.8 GB with two live decks |
| 71 UI (Tauri) | Deck Stems tab states, Live chip, strip and queued pad changes; Live stems settings section with Test speed again | ✅ built 2026-12-05; Rust unit tests (`om-ui` `stem_queue` 11, `tests/stem_pads.rs` separating rig, `om-ui-tauri` `live_dto` 4 and wire forms, `openmixer` `tests/live_stems.rs` re-measure) and vitest (`liveStems.test.ts` 7); checked on offscreen WebKitGTK captures of the components with staged states only; not seen on a live display; not heard |

#### App wiring (Todo 58, 2026-12-04)

| Piece | Behaviour | Tests |
|---|---|---|
| `LiveStems` (`openmixer/src/live_stems.rs`), owned by `StemsHost` | A setup thread (not the UI or audio thread) checks the gate, the memory rule and the benchmark (`live-bench.json` beside the model), picks a tier and starts `LiveStemService::start_on` (sleeps after 30 s idle). States Off, Starting, Ready (tier, device, run time, expected gap, notes) and Unavailable with a reason: no ONNX build, model not installed, licence not accepted, below minimum memory, too slow, failed; each logged once. A refused gate is checked again every 2 s, so an install starts live stems without a restart. Every 2 s the worker's estimate feeds the `DowngradeMonitor`: a step down applies at the next load with no live deck; no tier left makes live stems unavailable | `crates/openmixer/tests/live_stems.rs` (11 tests: off and on, gate and recheck, below minimum memory, half tier below 16 GB, too slow, broken network, device fallback note, cache reuse and re-measure on a device change, offline hold, step down then exhausted, host mock and missing model) |
| Memory and threads (`live_setup.rs`) | Below 16 GB (14 GiB reported) the full tier is not offered; with no smaller tier hosted, live stems are "below minimum memory" and the full model is never loaded. Live sessions use at most 8 threads | `live_setup` unit tests |
| Offline hold (`offline_hold.rs`) | An offline job waits before separating while a deck separates live (or the benchmark runs); a job already separating finishes; cancel works while waiting | unit tests; `registered_decks_hold_offline_jobs_and_unregister_releases_them` |
| `StemsPrefs` (version 5) | `live` (default on), `device` (`auto`, `cpu`, `gpu`, `cuda`, `rocm`, `coreml`, `directml`), `liveTier` (`auto` or a tier id); version 4 files read with live on; bad values fall back one by one. `StemsSettingsPage` has the model fields and `live_state` (no view) | `om-ui` preferences and settings tests |
| `TrackLoader` order | Cached set (with `autoLoad`), else live when ready (register, attach the window through `Command::LoadStems`), else plain with a note giving the reason; a cached track never separates live; another load or stems off unregisters; a track loaded while live stems start gets them on a later pump if stopped | 6 tests in `om-ui/tests/track_loader.rs` with a fake provider |
| `--mock-stems` | Live stems on `ControlledInference` (40 ms per segment). `--headless --smoke --mock-stems` benchmarks, loads a generated track into deck A through the loader and waits for separated audio | `tests/smoke.rs` |
| Logging (`logging.rs`) | The binary installs a small `tracing` subscriber (stderr, `OPENMIXER_LOG`), so the CPU fallback and the reasons are printed; no new dependency | unit tests; the smoke test reads the "live stems: ready" line |

Not done: GPU providers, hosted half-segment or light tier manifests, a laptop run, listening. A settings change restarts live stems, so decks already separating play the plain mix until their next load.

#### Measured with the real model (Todo 59, 2026-12-04)

Hardware: AMD Ryzen 9 7900X (12 cores, 24 threads, AVX-512), 32 GB, WSL2 (Linux 6.18.33). Release build, ONNX Runtime 1.28.0 (`ort` 2.0.0-rc.13), CPU, fp32. Model: Meta's htdemucs (`955717e8-8726e21a.th` from `dl.fbaipublicfiles.com`, MIT; training-data caveat as in `HTDEMUCS_LICENSE_TEXT`) exported with `tools/export_htdemucs.py` (torch 2.14.1 CPU, demucs 4.1.0, onnx 1.23.2, opset 17) to the same file the reference test pins (sha256 `ffef760f...`); `htdemucs_reference` and the ignored `service` real-model test pass. A second export at half the segment (`--segment 171990`, 3.9 s) was measured too. Weights and exports stay outside the repository.

Method: `crates/om-stems/tests/live_bench.rs` (ignored; `--features onnx`, `OPENMIXER_HTDEMUCS_MODEL`). T is the median of 5 runs on the benchmark signal after a warm-up. The decks play a synthetic 120 BPM pattern (kick, hats, bass line, a vowel-like line) and render on a paced stand-in device in the test thread (one 256-frame callback every 5.8 ms, normal priority, not the `om-audio` mock device); an xrun is a callback over 5.8 ms. Worker: one ORT session, 12 threads (half the threads), `LiveStemConfig::default()`.

| Measurement | Full (7.8 s segment) | Half (3.9 s segment) |
|---|---|---|
| T at 1 / 4 / 6 / 8 / 12 threads | 3.12 / 1.27 / 1.13 / 1.03 / 1.02 s | 1.35 / 0.56 / 0.53 / 0.47 / 0.52 s |
| T per second of output (T/H) at 12 threads | 0.17 (5.8x faster than real time) | 0.18 |
| Cores busy during a run, 6 / 12 threads | 4.3 / 6.7 | 3.9 / 5.4 |
| Session load | 0.36-0.55 s | 0.23-0.45 s |
| Resident memory of a running session | about 4.9 GB (3.5 GB with the memory defaults below) | about 2.0-2.3 GB (1.3 GB) |
| T5 benchmark (`bench_tiers`, default config) | T 1.19 s, picked by the placeholder policy | T 0.52 s |
| Seek gap, 1 deck, rate 1.0 and 1.08 (P50 / P95, 20 seeks each) | 1.24 / 1.30 s and 1.20 / 1.24 s | 0.70 / 0.73 s and 0.70 / 0.72 s |
| Seek gap, 2 decks at 1.08, one seeking | 1.22 / 1.51 s | 0.71 / 1.00 s |
| Seek gap, 2 decks at 1.08, both seeking at once | 1.23 / 2.24 s | 0.72 / 1.21 s |
| Soak, 2 live decks (rates 1.0, 1.04), 150 s, a jump every 20 s and 30 s | 0 xruns, 0 late callbacks; callback p99 247 us, max 1.2 ms (plain baseline p99 15 us, max 0.1 ms); separated 93-95% of ring frames; worker busy about 54%; process CPU 3.6 cores on average | not run |

- **Underruns:** one per seek or jump, plus one at start, on live and plain decks alike (the plain baseline shows the same); no live-specific underruns. No hard switches in any run; every seek got stems within the 20 s limit; stale runs were stopped (about one per seek), no run failed.
- **Against the design's estimate** (section 3.2, kept beside these values): T at 6 threads 1.13 s against 1-2.4 s, the fast end of the band; seek gap 1.24 s against 1.3-2.7 s. Memory is far above the guess: about 4.9 GB per full-model session.
- **Caveats:** not heard. Synthetic audio only (no music was used); the separation quality of the half-segment export is not measured. WSL2, not native Linux or Windows; no laptop or GPU measured. The stand-in device is not the real-time `om-audio` mock device, and the deck runs without `DjEngine`, mixer or FX. Single runs, no repeat statistics.
- **Listening files** (outside the repo, for the owner): `render_live_stems_to_listen` wrote the live deck at unity and each bus solo for the synthetic pattern under the session scratchpad, `t8/listen/full/` (17.5 s) and `t8/listen/short-seg171990/` (8.7 s). The four solos sum to the unity render within 6e-8.

#### Memory (Todo 70, 2026-12-04)

Same machine, model and build as above; 12 threads. Resident memory (`VmRSS`, high-water mark `VmHWM`) is read inside the ignored tests in `crates/om-stems/tests/live_bench.rs`: `session_memory` (one session, warm-up plus 5 to 7 timed runs, one configuration per process), `app_memory_with_live_decks` (an offline session beside a live service with two decks at 1.0 and 1.04 playing 30 s on the stand-in device, deck 0 jumping every 10 s) and `sleep_and_wake_with_the_real_model`. Session options are set with `OPENMIXER_STEMS_ORT` (`OrtOptions`). Output is compared with a run of the old defaults: every option stays within 4.2e-7 (largest absolute difference over the four stems), which is the run-to-run spread of identical options (0 or 3.1e-7); `htdemucs_reference` passes with the new defaults; no tolerance changed.

Where a running full-model session's 4.9 GB goes:

- **Weights and load:** 160 MiB of initializers. A loaded session adds 464 MB (274 MB with graph optimisation off: layout changes and prepacking keep reordered copies). Most of it stays with the C allocator when the session is dropped and is reused by the next load.
- **Intermediate tensors:** at most about 0.55 GB alive at once in the graph's order (static count with `onnx` shape inference). The peak is the first cross-transformer layer: self-attention scores and their softmax over 2,688 frequency tokens and 8 heads are 220 MiB each, cross-attention 110 MiB each, plus the U-Net skips. As ONNX Runtime executes it, about 0.95 GB is alive (RSS trace of a run without the arena, aligned with the runtime's profile).
- **Arena:** the CPU arena grows by doubling and never gives memory back: about 2.2 GB after the first run. The memory pattern, planned on the first run and used from the second, adds a separate block of about 2.3 GB, hence 4.9 GB. Without the pattern the arena settles at 3.45 GB. Thread count (1 to 12) and optimisation level do not change any of this.

Each option, one full-model session (RSS above a 12 MB base; T is the median run):

| Options | Between runs | Peak | T |
|---|---|---|---|
| Old defaults (arena on, memory pattern on) | 4.94 GB | 4.99 GB | 0.92-1.13 s |
| **Memory pattern off (new default)** | **3.45 GB** | **3.50 GB** | **0.93-1.01 s** |
| Arena off | 0.49 GB | 2.75 GB | 1.28 s |
| Arena off, pattern off | 0.5-1.7 GB (what the C allocator keeps) | 2.44-2.75 GB | 1.11-1.35 s |
| Arena shrinkage after each run (`memory.enable_memory_arena_shrinkage`) | 0.59 GB | 2.89 GB | 1.39 s |
| Shrinkage, pattern off | 0.60 GB | 2.65 GB | 1.26 s |
| Weights through the device allocator | 4.95 GB | 5.00 GB | 0.99 s |
| Optimisation all / extended / basic (pattern on) | 4.94 / 4.69 / 4.78 GB | | 1.15 / 0.97 / 1.04 s |
| 8 threads, pattern on / off | 4.95 / 3.45 GB | | 0.94-1.01 s |

Shrinking and the system allocator are slow for the same reason: every run faults its 2 GB working set in again (about 0.25 s). An arena that grows only by what is asked for (`arena_extend_strategy` same-as-requested) is not reachable for the CPU arena through `ort` 2.0.0-rc.13's safe API (it needs `OrtArenaCfg` and an environment allocator), so it is not measured.

The app with live stems on (full model unless said; RSS above base):

| Case | While playing | Paused | Peak |
|---|---|---|---|
| Before: pattern on, offline session kept after one segment (it holds 4.9 GB after a whole track) | 7.67 GB | 7.67 GB | 7.68 GB |
| Pattern off, offline session kept | 6.16 GB | 6.16 GB | 6.17 GB |
| **New defaults: pattern off, offline session released** | **3.78 GB** | 3.78 GB; **0.29-0.36 GB asleep** | 3.79 GB |
| New defaults plus shrinkage (option) | median 2.24 GB, max 2.90 GB | 0.83 GB | 2.92 GB |
| Offline separating at the same time, pattern off / with shrinkage | 7.0 GB / median 4.1 GB | | 7.05 / 5.46 GB |
| Half segment, new defaults, offline released | 1.51 GB | 1.51 GB | 1.52 GB |
| Half segment, pattern on, offline released | 2.49 GB | 2.49 GB | 2.50 GB |

- **Shipped defaults:** `OrtOptions` (`om-stems/src/ort_options.rs`) with the memory pattern off, arena on, no shrinking, optimisation `layout`, threads unchanged; every option is settable and documented, and `OPENMIXER_STEMS_ORT` overrides them (the app honours it). The live service drops its session after `LiveStemConfig::sleep_after` (30 s) with nothing to separate (no deck registered, or every window full) and rebuilds it for the next segment a deck needs (`LiveServiceState::Asleep`; only for `start_on`). Waking costs about 0.5 s: a seek gave stems after 0.92-1.08 s awake and 1.40-1.59 s asleep. The offline stem service releases its session when its last submitted job is final (`StemSeparator::release`, `LazySeparator`); the next job loads it again (about 0.5 s per track).
- **Sharing:** the live service already serves every deck with one session. Offline and live sessions are separate: the offline one is built by the first offline job and was kept for the app's lifetime (now released when idle). Sharing one session would serialise offline and live runs on one lock (`Session::run` takes `&mut`), and the live watcher's stop flag would also stop offline runs, so it is not done; running both at once doubles memory and CPU, so Todo 58 holds offline jobs while a live deck is separating (`offline_hold.rs`).
- **Alternative exports (measured or counted, not shipped):** fp16 weights with fp32 compute halve the file (91 MB) but not memory (ONNX Runtime casts them back at load: +527 MB loaded, 3.57 GB between runs) and change the output by 8.5e-5. Dynamic int8 quantisation could shrink only the MatMul, Gemm and Conv weights (148 of 160 MiB), at most about 110 MiB or 3% of a running session, and changes the output; not measured (the runtime's quantisation tool is not installed here). Activations, not weights, are the cost.
- **Target not reached for the full tier:** with two live decks playing and offline idle the full model holds 3.8 GB, not the 2.5 GB aimed for. Under 2.5 GB between runs needs arena shrinkage (runs 20-25% slower, about 0.25 s more per seek), and a run's peak stays at 2.6-2.9 GB in every fp32 CPU configuration measured. The half-segment tier meets it (1.5 GB). Not heard; synthetic audio; WSL2 only.

### Automix respects the crossfader assignment (review item 9)

The snapshot carries each channel's crossfader assignment (`mixer.ch<N>.xfader`). Automix routes the pair from it instead of deck parity: opposite sides ramp as planned, a thru or same-side pair is reassigned for the transition and put back on finish and on cancel, and a pair that cannot be routed is refused before loading. With three or more decks the partner prefers the opposite side. Tests: `crates/om-automix/src/controller/tests.rs` (routing, restore, refusal, partner choice) and `snapshot_reads_each_channels_crossfader_assignment` in `crates/om-engine/src/dj_engine/tests.rs`.

### Soak xrun budget: one retry (review item 9)

`soak_short` and `soak_short_with_stems` (`crates/om-audio/tests/soak.rs`) allow the xrun budget (5 callbacks over the buffer's time budget) to be exceeded once: an over-budget run is repeated, and the test fails only when the repeat is over budget too. Shared runners stall for reasons the engine does not control, so one clean run out of two is the bar; two over-budget runs in a row still fail. Non-finite samples, overflow and steady-state underruns keep zero tolerance on both runs. Each run prints its xrun count and worst callback time, so a retry is visible in the log. The 10-minute soak keeps the single-run check.

### UI redesign: the Machined Faceplate (ADR 0008)

Plan: `docs/superpowers/plans/2026-11-05-ui-faceplate-redesign.md`; decisions and open owner questions: `docs/design/faceplate-decisions.md`; look: `docs/design-system/DESIGN.md`.

| Phase | Done | Tests | Missing |
|-------|------|-------|---------|
| 0 Decisions | ADR 0008; D1 to D8 answered | | |
| 1 Tokens | Warm neutrals, four deck hues, signal red; dark, daylight, harbour (harbour unsourced); Roomy and Compact metric sets; E1 keys still load with warnings | `theme_json`, `theme_registry`, contrast and colour-blind tests (daylight C/D below the floor, ignored and reported) | |
| 2 Fonts | Sansation Bold, Source Sans 3, Ubuntu Mono; type tiers; every number in mono | `type_lint`, font tests | Ubuntu Mono has no 500; no letter-spacing in GPUI |
| 3 Controls | Faces with the full state set, knobs, faders, meters with CLIP, deck tags, LOCK; controls gallery | gallery, knob hit-target and contrast tests | |
| 4 Waveform | Low-Band style default (`colour` selectable), signal-red playhead, deck-colour cues and loop, overview strip | `wave_budget`, `wave_flicker`, `wave_palette` | Frame times with real music |
| 5 Layout | Header, deck heads with the master tempo, stacked waveforms, deck A / mixer / deck B mirrored, library band; density preference | `main_layout` at every listed size, headless gpui tests, keyboard walk | D7 features (Full/Controller, Compatible with A, vs A, Delta BPM) not built |
| 6 Verification | Offscreen matrix (3 themes x 2 densities x 3 sizes and extra scenes) looked at; chrome no longer lit in deck A's amber; an explicit Roomy gives way where the library would lose its rows; library numeral baseline, sidebar bar, FX labels, sampler handle and empty-deck readout fixed (`docs/screenshots/REVIEW.md`) | `every_density_choice_keeps_the_library_rows_from_the_minimum_window_up`, `chrome_that_names_no_deck_lights_in_the_text_colour`, `a_lit_chip_is_neutral_never_a_deck_hue`, `an_fx_knob_makes_room_for_a_long_name_and_keeps_the_column_width_for_short_ones` | A live display, real music, `frame_stats` frame times, `tools/screenshots.sh` recapture, `/impeccable` document and critique |

### Platform refresh (issues #218 to #229, #241, #250)

Built and tested headless; nothing here has been confirmed on a display, GPU, MIDI device or audio session. The list for a person is `docs/testing/hardware-checklist.md`.

| Piece | Behaviour | Tests | Missing |
|-------|-----------|-------|---------|
| GPUI base (#218, #219) | `gpui-pre` 0.3.10 imported as `gpui`, `gpui-kit` 0.8.1 (features `component`, `assets`); Rust 1.95 | Headless gpui tests (`om-ui-gpui/src/headless_tests.rs`) | Visual parity with the older screenshots not compared |
| App chrome (#223) | `gpui-component` `Button`, `Input`, `DataTable`, `ListItem`, `TabBar`, `AlertDialog` and toasts, themed by `theme_bridge`; knobs, faders, meters, waveform, platter and pads stay custom | Headless tests: layout, state, events | Not seen on a real display |
| MIDI (#220) | `MidirBackend`; port ids `Client:Port` survive a replug | Port-id tests in `midir_backend.rs`, mapper tests on the mock backend | No real device |
| Resampling (#221, #241) | `rubato` for the sampler and stems (offline) and for deck varispeed (sinc 128, polynomial and linear selectable; linear for rate 0, steps outside 0.25..=2.0, unity, key-lock) | `assert_no_alloc` tests, residual and position tests, `divan` bench `varispeed` | Last ~130 source frames of a track not played; not heard |
| Loudness (#222) | `om-engine::loudness` (`ebur128`, histogram mode, off until enabled), `DjEngine::loudness()`, mixer LUFS panel (M, S, I, LRA, true peak) | Tests on synthesised EBU Tech 3341/3342 signals, `loudness_alloc` | Official EBU files (cases 6 to 8 and the programme cases) not run; panel not seen on a GPU |
| Utility crates (#224), bounds checks (#226) | `walkdir`, `bytemuck`; zip/iter loops with `divan` benches in `om-engine` and `om-analysis` | Existing tests, benches | None |
| Thread priority (#228) | cpal promotes the callback thread; on Linux the `realtime-dbus` feature (on by default in `openmixer`, needs `libdbus-1-dev`; #244) asks rtkit for it; the decoder is not promoted | Nothing automated | Not run on a real device |
| Desktop integration (#229) | `souvlaki` media keys (zbus), GPUI file pickers, clipboard and notifications | `media_keys` unit tests (no session needed) | Not run against a real MPRIS client or notification daemon |
| SQLite (#250) | `synchronous=NORMAL` in WAL for the library and analysis cache; faster tests | Existing tests | None |
| CLAP hosting (#225) | See Todo 10a | `om-plugins` tests with `examples/plugins/clap-gain-fixture`, `clap_leak` | First run, state, latency; no third-party plugin tried |

## Not yet covered by tests

Since 2026-11-21 the window is Tauri: the `web` CI job runs vitest and `svelte-check` on `crates/om-ui-tauri/web` and opens the window under Xvfb (`crates/openmixer/tests/tauri_window.rs`). The GPUI headless tests described below went with `om-ui-gpui`; the per-Todo list was written for GPUI and has not been rechecked against the web tests.

GPUI paint and layout tests still missing. Each is covered at model level only (the logic behind the widget is tested in `om-ui`). A line is removed when its test lands.

Headless GPUI tests worked (until the crate was removed): `crates/om-ui-gpui/src/headless_tests.rs` uses `#[gpui::test]` with gpui's `test-support` feature (a dev-dependency of `om-ui-gpui` only; `cargo deny` is unaffected) and runs with no display. It renders the real `Shell` over a two-deck engine at 1280x800 and 900x600, reads each cell's laid-out bounds back through a debug selector (`app::cell_view`, a no-op in release builds), and checks: every cell renders at the layout's bounds, the key cells (decks, stage, mixer, both channel strips) are present, inside the window and do not overlap, a resize relayouts, and the knob, fader and meter painters plan non-empty geometry inside each rendered channel strip. Pixels are not compared. The items below are the paint behaviours this first set does not cover.

- Todo 25 (LookAndFeel): the gpui controls' paint is not checked by eye; a theme switch repaints live components (the style layer is tested, the paint is not).
- Todo 27 (mixer widgets): the meter bar paints, and clicking the clip indicator clears it; the stereo meter feeds each side separately.
- Todo 28 (library browser): the search box text is vertically centred; the browser and table render in the glass theme; every toolbar button label fits and nothing overlaps.
- Todo 29 (settings overlay): one page at a time; reflects preferences changed elsewhere; close button, Escape and click-outside dismiss; the card fits the window and shrinks in small windows; every tab lays out without overlap and renders in both themes.

---

## Known out-of-scope / non-goals

- Spotify or other streaming-service integration (terms of service prohibit DJ mixing).
- Mobile and web apps.
- Webview-based UI was a non-goal until ADR 0009 (accepted 2026-11-16) made the Tauri window the interface; Electron stays out.

## How to help

1. Pick a ⬜ or 🟡 row, open an issue naming the Todo number.
2. Read `CONTRIBUTING.md` and `docs/adr/0001-clean-room-doctrine.md` before writing code.
3. Include tests; engine code must not allocate or lock in audio callbacks.

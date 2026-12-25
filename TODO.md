# OpenMixer TODO

OpenMixer is a free, open-source DJ application written in Rust. Its only window is Tauri v2 with a Svelte front end (ADR 0009; crate `om-ui-tauri`, front end in `crates/om-ui-tauri/web`); the GPUI window and the `om-ui-gpui` crate were removed on 2026-11-21. The statuses below describe the current code (rechecked against openmixer `94b62a11` on 2026-12-21). Todo numbers are stable identifiers. Open work is tracked as GitHub issues in massive-development/openmixer, linked as (#N) on each open item; the alpha gate is issue #128 and the plan to let issues replace this file is #141. Lines that name `om-ui-gpui` describe the removed window.

## Experience track

Runs alongside everything else; not gated on a wave (ADR 0005, `docs/PRODUCT.md`). Each item is done when it has been looked at on real music at 1280x800 and the minimum window, not when its tests pass. Size as below.

- **E1 Brand and visual design pass (L):** define the OpenMixer look (palette, type, depth, motion, an identity of our own that is not a copy of another program), then a type scale, depth and glow on active states, readable BPM, key and time, restrained colour for a dark room. Applies to both built-in themes. Tokens first, then controls.
  - Started 2026-10-23 (`docs/design/E1-brand.md`): brand, readout, glow, depth and motion tokens and a new deck-accent palette in both themes; lit-button glow and big BPM/key/time readouts in the deck header. Contrast-tested, seen in screenshots only. Done since: the Inter interface font is bundled, with tabular numerals (`resources/fonts/`, copied into the web window by `npm run fonts`). Superseded by the Machined Faceplate look (ADR 0008; B8 #150 closed 2026-11-17). Open: looking at it on a real display (#137).
- **E2 Waveform that shows phrases (M):** bar numbers on the beat grid, cue and loop regions on the strip, structure hints (intro, drop, breakdown) from analysis, zoom levels that match a phrase. The spectrum colour is in (E10); judge it on more real tracks. Done: bar numbers and the cue and loop regions on the strip (`om_ui::waveform::markers`, drawn by the Tauri lanes). Open (#151): structure hints (analysed, not drawn) and phrase zooms (zoom is fixed seconds, `waveform::ZOOM_SECONDS`).
- **E3 Library as a performance tool (L):** artwork column, BPM and key shown against the playing track (compatible tracks stand out), history, playlists beside the browser, instant search. Bigger than the current table. Done so far: key relation and BPM-distance scoring against the playing track (`om-ui` `mix_match`), with a stronger row tint when key and tempo both fit (the Tauri table's `compatible` rows). Left (#153): artwork column, history view (plays are recorded, nothing shows them), playlist side panel, instant search, track detail view. The cover art on the GPUI deck cards went with `om-ui-gpui`; the Tauri window draws no artwork (`om_ui::artwork_binding` is unused).
- **E4 Rotary EQ and channel strip (M):** rotary knobs with a centre detent and a level meter beside them, replacing the bar sliders.
  - Started: knobs (`web/src/lib/controls/Knob.svelte`, centre detent in `controls/snap.ts`) drive the strip's trim, EQ, filter and the other strip controls; a stereo meter sits in each channel strip between the knobs and the fader (`mixer/ChannelStrip.svelte`, `controls/Meter.svelte`); faders stay sliders. Open (#154): decide whether the strip meter meets "a meter beside each knob", and a look on a live display.
- **E5 Pads and sampler (M):** large, colour-coded, labelled by function; hotcues show their colour and name. Partial (#155): the Tauri hot cue pads are tinted per palette slot with the number, a cue flag and the time (`web/src/lib/deck/HotcuePads.svelte`); the cue's stored colour and label are not shown, and the other pad modes are not labelled by function.
- **E6 Real-music review loop (S):** a fixture set of real, licence-clean tracks (or a documented way to point the demo at the user's own) so screenshots show real waveforms. Partial (#139): `OPENMIXER_DEMO_TRACK` with `--demo-scene=track` points the demo at your own file; the licence-clean set is open.
- **E7 Reliability for performance (M):** run the 10-minute soaks on a schedule, report latency honestly in the UI, test a four-deck set with stems. Done: the weekly `soak` job is green on main (#133 closed). Open (#149): a four-deck soak with stems (the app composes two decks, `openmixer::composition::DECKS`); the latency readout in the header went with the GPUI window, so the Tauri window shows latency only in Settings, Audio.
- **E8 Second colour scheme (S):** a familiar, brand-aligned alternative scheme after E1, as theme JSON only.
  - Done (`resources/themes/openmixer-harbour.json`, "Harbour Night", id `openmixer.harbour`): a cool slate-teal ink with a lantern-amber brand colour, sky, periwinkle, rose and lime deck accents, and its own waveform hue curve, registered as a built-in theme and listed in Settings, Appearance. Same layout tokens as the dark theme. It passes the existing contrast, distinctness and live-switch tests (B21 #163 closed). Not yet looked at on a real display (#136), and no screenshot is taken yet.
- **E2a Progressive waveform (M):** play at once and let the waveform fill in while the file is read, like a buffering video: the analyser publishes partial `WaveformData` as it decodes, the strips draw what exists and show the rest as a dim placeholder, and BPM, key and the grid land when their analysis finishes. Today the waveform arrives all at once when the whole analysis is done (the deck itself already plays immediately). Not started (#152).
- **E9 Smoothness (M):** measure first: frame times on a release build with real music, four decks and stems, at the display refresh rate (a frame-time overlay and a headless frame-time test). Then fix what the numbers show: per-frame work in the waveform strips, redraw only what changed, smooth animation of faders and meters, no flicker on state changes. Done when no frame goes over the budget in `docs/PRODUCT.md` over a ten-minute set.
  - Now (#156, numbers from #137): the Tauri window skips unchanged frames, draws all waveform lanes in one shader and has a frame bench (`--ui-bench`, `tools/ui-bench.sh`); its targets are not measured on hardware. `OPENMIXER_FRAME_STATS` and the figures below belong to the removed GPUI window.
  - Measured 2026-10-21 (`OPENMIXER_FRAME_STATS=1`, WSLg, `--demo-automix`, decks playing): release 60 fps, no hitches after start-up; debug 12 fps (the unoptimised GPUI window). The view builds in about 0.5 ms, so the cost is in painting. Fixed: dev builds now optimise dependencies and the view crates (`.cargo/config.toml`), giving about 59 fps with an occasional 33 ms frame. Not measured yet: real tracks, four decks, stems, the scrolling zoomed waveform on a real GPU. Paints about 3,000 quads a frame even when nothing moves (one per waveform pixel column): cache the strips if the numbers on real hardware need it. Start-up and track loads show one to five hitches in the first window.
- **E10 Spectrum waveform (L):** design in `docs/superpowers/specs/2026-10-23-spectrum-waveform-design.md`. The Tauri window draws the Low-Band style only (`web/src/lib/waveform/shader.ts`, ink from `om_ui::waveform::StripInk`); the strips that drew the spectrum colour were GPUI. Open: the by-eye pass (#137). Built, awaiting the maintainer on real music and a real display: FFT analysis to loudness, centroid and spread per point (`om-analysis`, format version 2, old cache entries rebuild), the pure colour function and per-theme hue curve (`om-ui::waveform`, `waveform` theme section), the overview and zoomed strip on it, the palette tests (`cargo test -p om-ui --test wave_palette`), the flicker tests (`--test wave_flicker`), the cost tests (`--test wave_budget`; the strict-numbers variant is `#[ignore]`, run it with `--release -- --ignored --nocapture`), and the tuning tool (`cargo run --release -p om-ui --example wave_strips -- TRACK...`, or `--synthetic`). Open: run the tool on two or three more full reference tracks (heavy bass, vocal-led, sparse) and look at the PNGs, run the real-track flicker check (`TRACK=<audio file> cargo test -p om-ui --test wave_flicker adjacent_columns_and_height_reference_on_a_real_track -- --ignored --nocapture`), and tune the curve by eye. There is no hue-span guard or reference-folder test in the tree (the old `wave_colour` test, `OPENMIXER_REFERENCE_TRACKS` and `MIN_HUE_SPAN_DEGREES` no longer exist), so a hue-range check on real tracks would have to be written first. Bar numbers and structure hints stay with E2, progressive fill-in with E2a.

## Before Wave 7

Checked against the code on 2026-10-19 (not against the older docs); statuses and issue links rechecked on 2026-12-21. Size: S = up to a day, M = a few days, L = a week or more.

### (A) Blockers for Wave 7

- **Foundation (Phase F): done.** Typed control surface (`ParamId`, `Command`, typed engine targets, string façade), pulled `EngineSnapshot`, `WorkerPool`, typed error enums with `AppError`, and `Services`/`MidiHost`. It clears no item below by itself; the items build on it.
- **Todo 19:** stem separation is built but unproven on real audio. `om-stems` has `OrtInference` (ONNX Runtime, feature `onnx`, tensor names and shapes checked at load), `HtDemucsPipeline` (segmenting, resampling, overlap-add), `StemService` (worker, cache, library index) and the app side `StemsHost` (model install, service created on first submit). The real htdemucs export ran on 2026-10-28 (STFT-outside variant; `tools/export_htdemucs.py`) and the Rust pipeline reproduces Demucs' own output on a reference segment (`crates/om-stems/tests/htdemucs_reference.rs`, the model test is `#[ignore]`d). Nothing has been verified by ear, and no hosted manifest or model file ships. A2 #129 and A3 #130 are closed (export and a service-level run on a generated track, openmixer#207). Open: host the model (no issue), a real-track run (#128), then a listening check (#131). L
- **Todo 37:** done at engine level (Wave 7 S5): `StemMixer` and stem-mode decks, tested without audio. Stem transitions (39) are done and tested on the engine; not heard (#131, #132). L
- **Todo 30:** done at logic and view level (Wave 7 S6/S7): stem pads in the deck's Stems tab (`web/src/lib/deck/StemsPanel.svelte`), cached stems auto-load (`stems.autoLoad`), Load/Stems off, MIDI stem targets. Not checked by ear (#131); mock device only. Transitions are Todo 39. L
- **Todo 38:** done at logic and view level (Wave 7 A1-A6): the Automix settings page (Todo 29; `web/src/lib/settings/AutomixPage.svelte`), the top-bar strip (`web/src/lib/header/AutomixBar.svelte`), the `--demo-automix` scene and the A6 safety tests. Not verified by ear (#132; mock device only). A Skip button shows on the bar while a transition runs. Tracks the queue skips as not analysed are now submitted to the prep queue (once per track, up to 3 submissions, then `last_error`) and retried on later picks; not heard by ear. L
- **Todo 40:** 8-pad sampler: the engine (P1, P3: `om-engine::sampler`, `sampler.*` ids, snapshot, `SamplerAssign`), the sample bank (P2: `<data>/samples/sampler.json`, off-thread import, start-up apply), the pad view-model and sampler strip (P4: `om-ui::sampler_binding`, now drawn by `web/src/lib/sampler/SamplerStrip.svelte`) and the soak and UI gate scenarios (P5) are built, at logic and view level. Not heard. The staged screenshots were checked by eye (`docs/screenshots/REVIEW.md`, `tauri-sampler.png`); a live display has not been checked. Open (#147): the user's listening and by-eye check; a per-pad mode and gain on MIDI; learn for pad settings. M
- **Library (Phase L, L1-L4): done.** Play history (`play_history`, a play at 30 s of playing time), hotcue save-back and restore on load, cover art stored per track (`artwork`, front cover up to 512 KiB), and free-text search over an FTS5 index (`tracks_fts`, migration 7; LIKE only when FTS5 is missing). Cover art was shown in the GPUI deck card header; the Tauri window shows none yet (`om_ui::artwork_binding` is unused), there is no track detail view and the cache is not invalidated on rescan (#153). A library scan also enqueues new unanalysed tracks and changed tracks with a finished prep row for analysis.
- **Todo 25:** done for the code that remains (B15 #157 closed): the Tauri window takes every style from the `--om-*` variables built from the theme tokens (`web/src/lib/theme.ts`), and `om_ui::style::LookAndFeel` still serves the view-models. Only the by-eye check is open (#136). The rest of this entry describes the removed GPUI window. Was: LookAndFeel partial (the "old paths" below predate #223: buttons, inputs, the library table, sidebar rows, settings tabs, dialogs and toasts are now `gpui-component` widgets themed through `theme_bridge`, so recheck which items remain): `om_ui::style::LookAndFeel` derives the control styles from `ThemeTokens` and the gpui knobs, faders, buttons, meters, tooltips and drop tint draw from them. `ScrollBarStyle`, `TableStyle` and `ToggleStyle` exist; the library table, its display-only scroll thumb and the automix Off|On switch draw from them. The platter switch, transport toggle pills, settings chips (the MIDI toggles included), the settings card and the debug column now draw from `LookAndFeel` (`ToggleStyle`, `popup`, `popup_hint`); the grep test covers them. Still on the old paths: the settings mapping table and monitor, the Stems/Appearance text, the deck's Sync/Play/Cue colours, the debug column's scroll (no thumb), and menus. Nothing is checked on a live display. S
- **Todo 26a:** removed with the GPUI window (2026-11-21); `--debug-panel` now only shows the Tauri window's frame counter. Left (#159): decide whether its device figures and raw parameter list are wanted elsewhere, and drop the stale `docs/screenshots/debug-panel.png`. Was: partial: the debug column loads a typed path per deck (`TrackLoader::load_path`) and plays or pauses each deck through `DeckBinding` (tests: `track_loader`, `debug_panel::play_toggles_between_zero_and_one`). Faders, EQ and meters are not widgets on it (the raw parameter list shows their values as text). It is still removed once Wave 5 replaces it.

### (B) Quality and verification debt

- **Todos 25-29, 31:** the staged screenshots were checked by eye (`docs/screenshots/REVIEW.md`, rendered by WSLg software GL), but no live window on a real display has been checked, at 900x600 or otherwise. The Tauri window has staged offscreen captures only (`tauri-*.png`). M, needs a native display run (#136, after #138).
- **Todo 7:** cpal has never opened a real ALSA or PipeWire device (the device test skips on WSL). S, needs hardware (#135).
- **Todo 7 / 13:** headphone-cue second stream failed on WSLg ("Invalid argument"), cause not isolated. M, verify on native Linux with two devices (#135).
- **Todo 32:** no real MIDI device has been used; the `midir` backend is only smoke-tested (port enumeration). S, needs hardware (`docs/testing/hardware-checklist.md`; #146, #263).
- **Wave 1 CI:** the check matrix is Linux only (`ubuntu-24.04`); the macOS and Windows legs are not in `rust.yml` until the porting phase. S-M (#164)
- **Todos 13 and 31:** done: the weekly scheduled `soak` job runs both 10-minute soaks and is green on main (A6 #133 closed; #128 cites runs 42469616716 and 43704807929). The scheduled `rust.yml` runs of 2026-11-29, 12-06 and 12-13 failed in `cargo deny`, not in the soak; 2026-12-20 passed.
- **Todos 25-29:** the GPUI headless tests (B18 #160) went with `om-ui-gpui`. The Tauri window is covered by the `web` CI job: vitest and `svelte-check` on `web/`, and `crates/openmixer/tests/tauri_window.rs` opens the window under Xvfb. The list below was written for GPUI: GPUI paint and layout tests now run headlessly (`#[gpui::test]` in `crates/om-ui-gpui/src/headless_tests.rs`, gpui `test-support` as a dev-dependency, no display needed): the shell renders at 1280x800 and 900x600 and the cell bounds, overlap and knob/fader/meter plans are asserted. Still open: the per-todo items in "Not yet covered by tests" in `docs/PROGRESS.md` (settings overlay, library toolbar, clip-click, theme-switch repaint). M
- **Wave 1 CI:** done: the `lint` and `test` jobs build the whole workspace (the Tauri window included) and the `web` job builds and tests the front end, all on `ubuntu-24.04`; the weekly scheduled run exists and has run (see Todos 13 and 31). The GPUI crate it used to lint is gone.

### (C) Smaller gaps

- **Todo 10a:** plugin dynamic loading: built over a versioned C ABI (`libloading`, `PluginVTable`, `openmixer_plugin_entry`, `PluginLoader::load`; ADR in `docs/spikes/DECISIONS.md`). ABI version 2 adds `prepare(sample_rate, max_block)`, parameter enumerate/get/set and a status return from `process`; version 1 plugins still load (no prepare, no parameters). It is tried with a plugin built from `crates/om-plugins/include/openmixer_plugin.h` alone (`examples/plugins/param-plugin-cdylib`), not yet with a plugin from another language or a real third party (#161). Plugins must catch their own panics (a panic across `extern "C"` aborts) and report a fault; the host contains that and passes the audio through. M
- **Todo 35:** HID layer: nothing on main (no `om-hid` crate); #143 says the parked `wip/om-hid` branch holds a report map, trait and mock. Open: hidapi backend, hot-plug and output reports (#143), then the `om-controllers` merge (#144). L
- **Todo 34:** plug-and-play controller maps (#146 generic maps and a real MIDI device, #145 Kontrol S3 map). Built without hardware: the schema check (`check_map`), selection by port name (`select_map`), two original generic maps in `resources/controllers/` (8 knob 8 pad; 2 deck 4 channel mixer) and trace replay tests (`crates/om-midi/tests/controller_maps.rs`). Needs a real device (maintainer): confirm the maps against real class-compliant controllers (CC numbers, channels, pad notes, encoder modes, pitch bend centring), the real port-name strings the OS reports on Linux, macOS and Windows (extend `normalize_device_name` if they differ), and the engine ranges for `filter`, `trim` and `eq` (the maps send 0 to 1). No maps for named commercial controllers exist: each would be written clean-room from the MIDI spec plus a hardware trace the maintainer records. M
- **Todo 8b:** done (B20 #162 closed; real-ffmpeg coverage in CI is a #283 item). FFmpeg decode backend (optional): the `ffmpeg` cargo feature in `om-engine` (off by default) runs the `ffmpeg` binary (override `OPENMIXER_FFMPEG`) for files symphonia reports unsupported, wired into every decode path: `Sample::load` (sampler) and `SourceReader::open`, which decks, stems and analysis share (the file is decoded once to 48 kHz stereo in memory, capped at 256 MiB, about 11 minutes; failures are typed `SourceError::Ffmpeg`). `om-analysis` has a matching `ffmpeg` feature. Real-ffmpeg tests ran against ffmpeg 6.1.1 (opus, ALAC m4a and WMA fixtures encoded at test time; they skip where ffmpeg or the encoder is missing); CI runners may skip them. M
- **Todo 28:** playlist editing UI: new, rename, delete (second press), add by drop on a sidebar playlist and remove tracks are built (`LibraryBrowser`, sidebar buttons); not checked by eye. Also built: reorder (drag a track onto a row of an open playlist, only while unsorted and unsearched), New folder (top level) and nesting by dragging a playlist or folder onto a folder, with a cycle guard pinned by test. In the Tauri window these go through `om-ui-tauri/src/library_commands.rs` (`library_name`, `library_delete_playlist`, `library_drop_on_playlist`, `library_drop_playlist`, `library_drop_on_row`) and `web/src/lib/library/drag.ts` (unit-tested); not seen on a live display (#136). A track added twice to one playlist is handled per entry (`dragging_a_duplicate_row_moves_that_entry` in `crates/om-ui/tests/library_browser.rs`). S

Escape on the settings overlay is done (now `web/src/lib/settings/SettingsOverlay.svelte`; the GPUI `settings_view.rs` is gone); it is not a gap, only the by-eye check is open (#136).

### (D) Maintainer verification (cannot be checked from the sandbox)

- Export `htdemucs.onnx` with `tools/export_htdemucs.py` (done 2026-10-28: the in-graph STFT does not export with current PyTorch, so the script exports the STFT-outside variant, inputs `mix` and `z`, outputs `stems` and `zout`, and the Rust pipeline matches Demucs on a reference segment). Still yours: host the file and its manifest (no issue), and listen to the result (#131).
- Listening: stem seams and clicks, mute and solo, bass swap, key-lock with stems (#131); sampler latency, clicks, loop latch and gate (#147).
- An Automix transition on real decks: phase, EQ and bass swap, echo-out, and how cancel feels with real MIDI fader jitter. Decide whether Automix stays enabled across restarts (#132).
- The Tauri window by eye at the minimum size and larger, in each built-in theme (dark, daylight, harbour), on a real display (#136, #137; needs native Linux, #138). The GPUI window this line used to name is gone.
- Done: the `onnx` CI job is green on hosted runners (run 40398196325, 2026-10-26) and blocks merges (no `continue-on-error` in `rust.yml`; A7 #134 closed).
- The macOS and Windows porting phase (root causes in `docs/spikes/DECISIONS.md`; #164).
- Todo 34: plug a real class-compliant controller in, load the generic map from `resources/controllers/`, record its port name and a trace, and check every control moves the right parameter (see Todo 34 in section C; #146).

## Platform refresh (issues #218 to #229, #241, #250)

Tracking issue #227. Built and tested headless; none of it has been confirmed on a display, GPU, MIDI device or audio session (`docs/testing/hardware-checklist.md`).

- [x] **#218, #219:** `gpui-pre` 0.3.10 (imported as `gpui`) and `gpui-kit` 0.8.1 replace `gpui =0.2.2`; toolchain and MSRV Rust 1.95 (the toolchain stays; the GPUI tree left `Cargo.lock` with `om-ui-gpui`, openmixer 54a7e97b)
- [x] **#220:** `midir` backend in `om-midi` replaces the direct ALSA one
- [x] **#221, #241:** `rubato` for offline resampling (sampler load, stems) and for deck varispeed (sinc 128 by default, linear fallback)
- [x] **#222:** EBU R128 loudness metering with `ebur128` (`om-engine::loudness`, `DjEngine::loudness()`) and the mixer's LUFS panel (the panel was GPUI; the Tauri window has no loudness panel yet, no issue)
- [x] **#223:** app chrome on `gpui-component` (buttons, inputs, `DataTable`, `TabBar`, `AlertDialog`, toasts, `theme_bridge`); removed with the GPUI window, the Tauri window replaces it
- [x] **#224:** utility crates (`walkdir`, `bytemuck`)
- [x] **#226:** bounds-check work in the audio and analysis hot loops, with `divan` benches
- [x] **#228:** real-time priority for cpal's callback thread; on Linux it is the `realtime-dbus` feature of `om-audio`, forwarded and on by default in `openmixer` (the decoder promotion was dropped)
- [x] **#229:** `souvlaki` media keys, GPUI file pickers, clipboard and notifications (`rfd`, `arboard`, `tray-icon` rejected). Removed with the GPUI window: the code has no media keys (no `souvlaki`) and no system notifications now; file pickers go through `tauri-plugin-dialog` and track copy through `library_copy` (no issue for the missing parts)
- [x] **#250:** SQLite `synchronous=NORMAL` in WAL mode for the library and analysis cache, and faster tests
- [x] **#225 CLAP hosting** (ADR 0007, `clap` feature of `om-plugins`; #225 closed): host, generic parameter panel, the plugin's own window (`om-ui-tauri/src/plugin_window.rs`), the first-run scan prompt and first-load warning (Settings, Plugins), plugin state save and restore (`clap/persist.rs`, `clap/state.rs`) and the latency readout are built. Not built: plugin delay compensation (latency is shown only; #283). A real plugin has not been run (#263 section 5)
- [ ] **#244 real-time priority on Linux:** `realtime-dbus` is on by default in `openmixer`; confirm on a real device that rtkit grants it (#244 closed on hold; tracked in #283 and #263 section 2)
- [ ] **EBU Tech 3341 and 3342 reference files:** the loudness tests use synthesised signals; the official files (cases 6 to 8 and the programme cases) have not been run (#283)
- [ ] **Real hardware:** work through `docs/testing/hardware-checklist.md` (window and look, audio, MIDI, media keys, CLAP) and open an issue per failure (#263)

## Feature brief P1 (Todos 60 to 69)

From the clean-room feature brief, triaged on 2026-12-04 (`docs/TRIAGE-feature-brief.md`). The brief gives functional ideas only: each item is built from first principles under ADR 0001, with no other product's code, names, presets, thresholds, layouts or artwork, and importers use public or community format documentation only. Status comes from the triage's keyword probe; each worker checks what exists first. Verification debt (the triage's step 0) still comes first. P2 and P3 items have no Todo numbers yet. None of these is started; each has an issue in the openmixer `1.0` milestone (#312 to #321). Rechecked 2026-12-21: `om_engine::sync::SyncMode` already has `Beat` and `Bar`, unused outside `sync.rs` (Todo 60); no importer beyond iTunes and Rekordbox exists.

- [ ] **Todo 60 (Wave 2, brief §5):** sync decision layer and modes: tempo-only versus beat, bar or phrase lock, keep-sync settings, half or double target tempo, leader choice. Builds on Todo 12. Phrase lock needs Todo 63. (#312) M
- [ ] **Todo 61 (Wave 2, brief §5a):** continuous phase lock for followers, per-deck sync state and the auto-sync triggers. Needs Todo 60. Ableton Link is not part of it: it waits on a licence ADR. (#313) L
- [ ] **Todo 62 (Wave 2, brief §7):** FX beat-phase lock: LFO and gate phase follow the beat grid (the Todo 11 follow-up). (#314) S
- [ ] **Todo 63 (Wave 3, brief §3):** bar-aligned section boundaries, then a section classifier, on the Todo 18 segmenter. (#315) M
- [ ] **Todo 64 (Wave 3, brief §3):** vocal-activity detection as an analyser. Needs separated vocals (the Todo 19 model). (#316) M
- [ ] **Todo 65 (Wave 4, brief §9):** Traktor library importer on the `LibraryImporter` registry (Todo 22). Public or community format docs only. (#317) M
- [ ] **Todo 66 (Wave 4, brief §9):** Serato crates and tags importer. Same rules. (#318) M
- [ ] **Todo 67 (Wave 4, brief §9):** Engine library importer. Same rules. (#319) M
- [ ] **Todo 68 (Wave 4, brief §9):** VirtualDJ database importer. Same rules. (#320) M
- [ ] **Todo 69 (Wave 7, brief §2, §2a):** Automix gap list: compare the built planner, controller and queue (Todo 38) with the brief and split the gap into task briefs. Comes after the Automix by-ear check. (#321) M

## Spikes (done)

Spike A (GPUI window), spike B (cpal output callback), spike C (time-stretch) and the P0 spike for `gpui-kit` with `cpal` and `midir` (#218) and the decision record are in `docs/spikes/`. Decisions: `docs/spikes/DECISIONS.md`.

## Wave 1: Foundation (COMPLETE)

- [x] Repository initialization
- [x] Build system (Cargo workspace)
- [x] CI/CD pipeline (`rust.yml`: fmt, clippy, test, deny)
- [x] Governance documents
- [x] Legal framework
- [x] Test harness (`cargo test`)

## Wave 2: Audio Engine (vertical slice: make sound, control it, test it)

Reordered so audio can be heard and driven (mixer + MIDI + debug panel) before heavy dependencies.

- [x] **Todo 7:** Audio device layer + latency instrumentation + mock device (mock device and cpal code complete; the cpal device has never opened a real ALSA/PipeWire/WASAPI/CoreAudio device; the device tests are `#[ignore]`d; run `OPENMIXER_DEVICE_TESTS=1 cargo test -p om-audio --test cpal_device -- --ignored`)
  - Output via `cpal` (ALSA on Linux first; WASAPI and CoreAudio come with Windows and macOS support)
  - Mock device for CI testing
  - Open: the cpal device has not yet run on a real ALSA/PipeWire device (WSL has none; the device test skips there). See `docs/spikes/cpal.md` (#135)

- [x] **Todo 8:** Deck engine (streaming decode + transport)
  - Streaming decode via `symphonia`
  - Lock-free ring buffer
  - FFmpeg backend deferred (see Todo 8b)

- [x] **Todo 10:** Mixer (channels, EQ, filter, crossfader)
  - 3-band EQ
  - PFL cue bus

- [x] **Todo 10a:** Plugin API + registry (extension points)
  - `om-plugins` crate: versioned `Plugin` and `PluginHost` traits, registry with id, prefix and collision rules, unload order
  - Stage catalog over the engine insert chains (channel and master), MIDI maps, parameter targets and themes, all installed through the composition (`openmixer::plugins`)
  - Example plugin: `examples/plugins/gain-plugin`. Plugins are in-process; shared-library loading over a C ABI is built (see Todo 10a under (C) below, and `docs/spikes/DECISIONS.md`); CLAP hosting is in progress behind the `clap` feature (see Platform refresh)
  - No signing/allow-list gatekeeping (see CONTRIBUTING "Extensibility")

- [x] **Todo 32:** MIDI input + mapping engine (pulled forward from Wave 6)
  - MIDI input -> JSON map file -> mixer/deck parameters; controller feedback (LEDs) from engine state
  - Device layer: `MidirBackend` (`midir` 0.11: ALSA sequencer on Linux, CoreMIDI, WinMM; port ids are `Client:Port` without the sequencer address) and a mock backend for tests (#220; it replaced the earlier direct ALSA backend, see `docs/spikes/DECISIONS.md`)
  - Mapping editor UI stays in Wave 6 (Todo 36)
  - No test or CI job has exercised a real MIDI device. The backend is smoke-tested only for port enumeration (#146). macOS and Windows go through midir too and have not been built or run (#164).

- [x] **Todo 33:** Controller trace harness (pulled forward from Wave 6)
  - Replay recorded MIDI streams headlessly to test mappings

- [x] **Todo 26a:** Minimal debug panel (pulled forward from Wave 5); removed with the GPUI window on 2026-11-21, as planned once the Wave 5 UI replaced it
  - 2 decks: per-deck path load (refused on a playing deck unless forced) and play/pause, plus device figures and the raw parameter list
  - `--debug-panel` now only shows the Tauri window's frame counter. Left (#159): whether the device figures or raw parameter list are wanted elsewhere, and the stale `docs/screenshots/debug-panel.png`

- [x] **Todo 13a:** Short soak test in CI (30-60s headless mix)
  - Soak mix scenario in `crates/om-audio/tests/soak.rs`
  - Full 10-minute run remains the Wave 2 gate (Todo 13)

- [x] **Todo 9:** Key-lock time-stretch via Rubber Band
  - Realtime mode
  - Golden audio tests
  - Decided: Rubber Band R3 via FFI in `om-stretch`, behind a `Stretcher` trait; no pure-Rust candidate passed the stereo CPU bar (see `docs/spikes/DECISIONS.md`). The `GPL-2.0-or-later` entry in `deny.toml` is enabled for it

- [x] **Todo 12:** Beat-sync + quantized cue/loop/slip
  - Engine side done (grid, sync, quantize, slip, gapless loops, hotcues); analysed beat grids (Todo 15) drive sync and quantize through `DjEngine::set_grid` (test: `analysed_grid_drives_sync_and_quantize_through_the_engine`)
  - Beat phase alignment
  - Control ids: `deck.N.sync`, `sync.master`, `loop.quantized.<beats>`, `slip`
  - Gapless deck loop playback and hotcues
  - Hotcue edits are saved per track and restored on load (`CueSaver`, `TrackLoader`)

- [x] **Todo 11:** FX rack (8 essential effects)
  - Effects: echo, reverb, flanger, phaser, crush, gate, roll, tape stop
  - Per-unit enable, wet/dry mix and effect parameters; `fxN.*` parameter ids
  - Beat-synced to the tempo grid
  - Routed per mixer channel and on master (`fx.master.*`, `fx.ch<N>.*`)
  - No allocation on the audio thread; buffer clears amortised
  - Follow-up: beat-phase lock (now Todo 62), FX UI

- [x] **Todo 8b:** FFmpeg decode backend (optional, after the above): the `ffmpeg` feature of `om-engine` and `om-analysis`, off by default (see section C; B20 #162 closed)

- [x] **Todo 13:** Engine soak test (10-minute headless mix; the weekly scheduled `soak` job runs `soak_10min` and is green on main, A6 #133 closed)
  - Soak mix scenario in `crates/om-audio/tests/soak.rs`
  - Performance verification: zero xruns, no audio-thread allocation

**Gate:** All Wave 2 todos must pass before Wave 3

## Wave 3: Analysis Pipeline

- [x] **Todo 14:** Analysis service skeleton + SQLite cache
  - Background job runner with progress, cancel and wait
  - Analyzer registry (versioned extension point)
  - SQLite result cache keyed by file content hash, analyzer id and version

- [x] **Todo 15:** BPM + beat-grid detection
  - Tempo estimation, beat grid with downbeat detection
  - Manual tempo markers and correction

- [x] **Todo 16:** Musical key detection + Camelot mapping
  - Chroma-based key estimation
  - Camelot code mapping and harmonic compatibility

- [x] **Todo 17:** Waveform data model
  - Multi-resolution overview and zoom data
  - Low/mid/high band data for colouring

- [x] **Todo 18:** Onset/energy/structure features
  - Onset, energy and section detection (feeds Automix)
  - Mix-in and mix-out points

- [ ] **Todo 19:** Stems precompute (Demucs ONNX) (partial; #128, #131)
  - Done in `om-stems`: `StemSeparator` trait, `MockSeparator`, JSON model manifest, licence-gated download with size and SHA-256 checks, licence digest remembered
  - Downloads: `file://`, `http://` and `https://` (ureq with rustls; the webpki root bundle is CDLA-Permissive-2.0, allowed in `deny.toml` with a comment). Tests stay offline
  - Wave 7 S1 (partial): stereo `StemSet` and a streamed `StemSeparator` v2 (`separate_to`); the htdemucs pipeline (resample to 44.1 kHz, 7.8 s segments with 25% triangular overlap-add, per-segment normalisation, Rust STFT/iSTFT) over a `StemInference` trait, tested with fakes; `OrtInference` (`ort` 2.0.0-rc.13, feature `onnx`, off by default) passing a toy-ONNX integration test; `tools/export_htdemucs.py` and the licence text
  - Wave 7 S2 (done, mock-tested): `StemService` on `WorkerPool` (one worker, FIFO): cache hit re-records the row; the model gate checks on disk that the model is installed and its licence accepted (no download); decode, separate into the cache sink, commit, record `track_stems`, enforce the cap. `forget_track` and `reconcile` keep the index and the directories in step. Cancel leaves no partial directory; a panicking separator fails only its job. Composition: `Services.stems`, `AppComposition::attach_stems`, `--mock-stems` (or `OPENMIXER_MOCK_STEMS`); with `onnx` and an installed model (`htdemucs.manifest.json` beside the library) the htdemucs separator is used. Nothing submits a job yet: the "Prepare stems" action and `stems.auto_prepare` are wired in S7/S8 UI work.
  - Wave 7 S3 (done): stem cache at `<library folder>/stems/<hash>-<sep>-v<n>/` (16-bit stereo WAV at the track's rate, `meta.json`), atomic `.tmp-*` writes, LRU by `meta.json` mtime, `stems.max_cache_gb` (default 20, preferences version 2); migration 8 `track_stems` and `TrackStemsDao`.
  - Wave 7 S4 (done, mock-tested): the Library settings page has a stems section: model state (Not installed, Licence not accepted, Downloading n%, Installed vX, Error) with the manifest's licence text in a scrolling box (it carries the MUSDB18-HQ training-data caveat), "Accept licence and download" (the answer is recorded by the licence gate before any network I/O; a declined answer never reaches the downloader, tested with a counting downloader), cancel, cache usage against the cap, the cap as a text field (`stems.max_cache_gb`), auto-prepare (`stems.auto_prepare`, off by default; fires only for tracks analysed after the library opened, never on load), and Clear stem cache behind a confirm step. The browser has a Stems column (None, Preparing n%, Ready, Failed), Prepare stems (button and `p`) and Cancel stems. A stems action with no model opens the Library settings licence section with the reason. `--mock-stems` stands in for an installed model (MockSeparator, no download) so the whole flow runs without the real model
  - Open: the real htdemucs model has been exported and run (2026-10-28; A2 #129 and A3 #130 closed, openmixer#207) but not on a real track (#128) or listened to (#131); the hosted manifest (none is shipped: the app reads `models/htdemucs.manifest.json` beside the library; no issue); the stems page has only been checked on staged screenshots (`docs/screenshots/REVIEW.md`, `tauri-stems-settings.png`; #136)

## Wave 4: Library & Data

- [x] **Todo 20:** Library schema + DAO layer
  - SQLite schema with migrations and transactions (`rusqlite`)
  - DAOs for tracks, cues, playlists
  - Play history: `play_history` table; a play is recorded when a deck has played its track for 30 s

- [x] **Todo 21:** Metadata ingest + watch folders
  - Metadata reader registry; RIFF INFO tags and duration
  - Tags for MP3/FLAC/M4A via `lofty`; front cover stored in `artwork` (up to 512 KiB, no re-encoding)
  - Recursive ingest and watch folders
  - Open (#153): polling watch folders only; cover art is stored but not shown (the deck-card art went with the GPUI window). The Tauri sidebar lists watch folders, but no page adds or removes them (no issue)

- [x] **Todo 22:** Import (iTunes/Rekordbox XML)
  - Importer registry (extension point)
  - iTunes and Rekordbox XML importers
  - One transaction per import, merge by path; file URL decoding
  - The import button was on the GPUI Library settings page; the Tauri window has no Library page and no import control yet (no issue)

- [x] **Todo 23:** Search + filter engine
  - Field registry (extension point), query parser, parameterised SQL
  - Index migration; LIKE-based matching unless FTS5 is available
  - FTS5 (Phase L4): `tracks_fts` over title, artist, album, genre and comment, with sync triggers and a rebuild in migration 7. Free text is a substring match (LIKE, so 'ove' finds 'Love') OR-ed with the token-prefix match of the index, which folds diacritics ('emile' finds 'Émile'); a quoted phrase is one phrase; negation covers both. Field filters keep substring matching. A no-FTS5 build refuses to open a database with the FTS5 triggers.

- [x] **Todo 24:** Track prep queue
  - Persisted queue with order, priority and status
  - Bounded in-flight analysis; results written back to the library
  - A finished library scan queues every track with no BPM that was never queued (`PrepQueue::enqueue_unanalysed`), so new files are analysed without a click

## Wave 5: UI

- [x] **Todo 25a:** Theme/skin loader
  - JSON themes with built-in, user and plugin sources
  - Live theme switching; built-in themes embedded in the binary

- [x] **Todo 25:** Design tokens + LookAndFeel (B15 #157 closed; by-eye check open, #136)
  - Original visual identity (no copied layouts or artwork)
  - Now: the Tauri window takes every style from `--om-*` variables built from the theme tokens (`web/src/lib/theme.ts`); the two lines below describe the removed GPUI window
  - Partial: `om_ui::style` derives control styles from the tokens (buttons, knobs, faders, tabs, tooltips, text fields, meters, panels, separators); the gpui controls use them, and a grep test blocks raw colour literals in views. Contrast is checked headlessly in both built-in themes
  - Partly done: the library table, its scroll thumb and the automix switch are restyled (`ScrollBarStyle`, `TableStyle`, `ToggleStyle`). Also restyled: the platter switch, the transport toggle pills, settings chips (MIDI toggles included), the settings card and the debug column (`LookAndFeel::popup`, `popup_hint`); `style_lint` covers those files. Not yet: the settings mapping table and monitor, Stems and Appearance text, Sync/Play/Cue colours, the debug column scroll thumb, menus; nothing has been checked on a live display

- [ ] **Todo 26:** Main window + deck widgets
  - Waveforms, transport, hotcues, loops
  - Partial: deck headers, waveform lanes, transport, hot cues and loops drawn and wired in the Tauri window (`web/src/lib/deck/`, `web/src/lib/waveform/`); the waveforms are the analysed peaks the library loader holds (blank until the track is analysed); the header BPM and key come from the loaded track and its grid. Checked on staged screenshots (`docs/screenshots/REVIEW.md`), not on a live display (#136); the main cue point is missing (no `deck.<d>.cue` id; Cue stops and returns to the start; #158)

- [ ] **Todo 27:** Mixer widgets + metering
  - Knobs, faders, meters
  - Partial: channel strips, master and crossfader in the Tauri window (`web/src/lib/mixer/Mixer.svelte`, `ChannelStrip.svelte`); checked on staged screenshots (`docs/screenshots/REVIEW.md`), not on a live display (#136, #154). The GPUI FX page and LUFS panel have no Tauri counterpart yet (no issue)

- [x] **Todo 28:** Library browser + app wiring
  - Tree, track list, search
  - Verified headlessly (model and glue tests, `--smoke`); the browser is in the staged screenshots, checked by eye (`docs/screenshots/REVIEW.md`), not on a live display.
  - Done: the logic is in `om-ui::library`; the window draws the browser (sidebar tree, search box on the query syntax, paged sortable table with the Camelot tint, row selection, "Load to deck" buttons, double-click and Enter into the suggested deck, row drag onto a deck card, which loads it). The binary opens the library from the preferences and scans watch folders; analysis of loaded tracks runs on background workers and the table and deck refresh when results arrive. `--smoke` (gui) ingests three generated tracks, loads one into deck A and asserts the deck and the 3 table rows. The settings library page drives the library (Todo 29). Now drawn by the Tauri window (`web/src/lib/library/`); its settings overlay has no Library page, so watch folders, the rescan interval, scan-on-start and XML import have no control there (no issue); not seen on a live display (#136)

- [ ] **Todo 29:** Automix panel + settings (the Automix tab and the main-window bar are in; the rest of this Todo is open, #158)
  - Now (Tauri window, `web/src/lib/settings/SettingsOverlay.svelte`): Audio, Appearance, Automix, Recording, MIDI, Mapping, Plugins and Stems pages; there is no Library page. The lines below describe the GPUI overlay where they name its pages
  - Audio/MIDI settings, preferences
  - Verified headlessly (model and glue tests, `--smoke`); the settings pages are in the staged screenshots, checked by eye (`docs/screenshots/REVIEW.md`), not on a live display.
  - Done: versioned preferences, applier, `AppComposition`, audio/MIDI/library/plugins/appearance page models, `--smoke`, the settings overlay (Settings button in the header; Escape closes it; a text field at the foot of the card for paths), audio device state restore on start-up (`openmixer::audio_settings`). The MIDI page lists the inputs, toggles them, loads a map file by typed path, and starts and cancels MIDI learn with a status line. The library page adds and removes watch folders, sets the rescan interval and scan-on-start, rescans, and imports iTunes or Rekordbox XML. The Plugins page lists the loaded plugins, loads and unloads the built-ins (the gain example), and reloads the folder; plugin themes appear in Appearance. `--mock-device --smoke` prints the MIDI and plugin status lines. The overlay's Audio, MIDI, Library, Appearance and Recording pages were checked on screenshots; the Plugins tab was not captured
  - `--settings[=Tab]` start flag, live scan-interval change and the MIDI input list refreshing about once a second while the MIDI page shows are done
  - Dynamic plugin loading is decided and built (C ABI 2, Todo 10a; CLAP, ADR 0007); the Tauri window is built and tested by the `test` and `web` jobs in `.github/workflows/rust.yml`
  - Automix settings page and bar: done at logic and view level (Todo 38); the rest of the Todo 29 list stays open

- [x] **Todo 30:** Stem pads UI (logic and deck Stems tab done, not verified by ear, #131; the mock device plays nothing)
  - Per-stem mute/volume

- [x] **Todo 31:** UI verification gate (logic layer; window-driven pass open)
  - Scripted 10-minute mix driven through the UI
  - Done at the logic layer: `crates/openmixer/tests/ui_gate.rs` (8 s `#[test]`, 10-minute `#[ignore]`) drives the composition over a paced mock device with the om-ui transport and binding models. Not done: a window-driven pass (needs a display; #136, #263 gate 0)
  - `--headless --smoke` opens no window (checked by `crates/openmixer/tests/smoke.rs`, with and without the `gui-tauri` feature). The window-opening `--smoke` now runs in CI: the `web` job runs `xvfb-run -a cargo test -p openmixer`, which includes `tauri_window.rs` (`tauri_window_smoke`).

## Wave 6: Hardware I/O

- Todos 32/33 moved to Wave 2
- [ ] **Todo 34:** Plug-and-play controller maps (generic maps, schema check, port-name selection and replay tests done; real-device verification and named-controller maps open, see section C; #146, #145)
- [ ] **Todo 35:** HID layer (nothing on main; #143, then #144)
- [x] **Todo 36:** Mapping editor UI (logic and view level: edit, undo, conflicts, learn, save and import in the Mapping tab, `web/src/lib/settings/MappingPage.svelte`; not verified with hardware, #146)

## Wave 7: Intelligence

- [x] **Todo 37:** Stem-aware mixing DSP (engine level, Wave 7 S5: `om-dsp` `StemMixer`, stem-mode decks, `stem.*` ids and `Command::LoadStems`; pads UI is Todo 30, transitions Todo 39; not heard, #131)
- [x] **Todo 38:** Automix transition engine: planner, controller, queue, loader host, settings page and bar done and tested without audio (Wave 7 A1-A6); not verified by ear (#132)
- [x] **Todo 39:** Stem transitions: `om-automix` `stem_fade` (bass swap, vocals out, drums-only bridge, filter sweep), the `StemFadeRunner` driven by the controller, and the `BassSwap` and `StemBridge` styles in the planner (fall back to `Crossfade` without stems). The Automix settings page picks the style. Tested end to end on the real `DjEngine` with stem-mode decks on the mock device (`openmixer/tests/automix_stems.rs`: bass swap, stem bridge, fallback); not heard (#132)
- [x] **Todo 40:** 8-pad sampler: engine, ids, snapshot and command (P1/P3); sample bank (P2); pad view-model and strip (P4); soak and UI gate scenarios (P5). Done at logic and view level; not heard; checked by eye on staged screenshots only (`docs/screenshots/REVIEW.md`; #147)

### Live stems (Todos 52 to 59, 70, 71)

Real-time stem separation beside the offline path. Decided by the owner on 2026-12-04 (the old non-goal is reversed); ADR 0010 (accepted 2026-12-04 with Todo 58) in the code repo; design, tasks T1 to T8 and the owner's answers (section 7.3: fallback F1, on by default at track load, reverse kept possible but not built, CPU only first) in `docs/spikes/realtime-stems-design.md`. Offline precompute (Todo 19) stays the high-quality path. Only Todo 59 has run the real model (measurements); nothing has been heard. Merged in openmixer#310. Open, with no issue yet: a listening check of live stems, a GPU execution provider (the `ep-*` features are declared, none is registered, so every device falls back to CPU), and a laptop measurement.

- [x] **Todo 52 (T1):** shared segment core: `SegmentCore` and random-access segment input in `om-stems` (`segment.rs`), with `HtDemucsPipeline::run` rebuilt on it. Done at logic level (tested with fake networks); not run with the real model. M
- [x] **Todo 53 (T2):** `StemWindow` and `LiveStemReader` in `om-engine` (`deck/stem_window.rs`, `deck/live_stems.rs`): slot protocol, read-time overlap-add, fixed overlap regions, crossfades, residual last bus, fallback F1; `DESIGN_PATTERNS.md` entry "Position-indexed segment window". Done at logic level (unit tests); not wired into the decoder, not heard. L
- [x] **Todo 54 (T3):** decoder integration: a live stem source in the decoder, `Deck::load_live_stems`, lead cap, prefetch refresh, live status, the stem-set registry entry and the `DeckSnapshot` field. Done at logic level (`DeckSnapshot.stems_live`, `register_live_stem_set`); used by the app since Todo 58; not heard. M
- [x] **Todo 55 (T4):** live worker: `LiveStemService`, earliest-deadline-first scheduling across decks, predicted first segment, stale runs, `ControlledInference` mock; soak with live stems. Done at logic level (`om-stems/src/live/`, window hold and close in `om-engine`; `om-stems/tests/live.rs` M1, M2, M10 and `soak_short_with_live_stems` M6, all with `ControlledInference`); stale runs are stopped through `ort`'s `RunOptions::terminate`, unmeasured on a real session. Not run with the real model, not heard. L
- [x] **Todo 56 (T5):** start-up benchmark and model tiers (`live-bench.json`, tier choice, runtime downgrade). Done at logic level (`om-stems/src/live/` `bench.rs`, `tier.rs`, `catalog.rs` with `live-tiers.json`, `bench_cache.rs` with `live-bench.json`, `downgrade.rs`; `om-stems/tests/live_tiers.rs` with `ControlledInference` latencies). Only the htdemucs full tier can be hosted; `short-segment` and `light` are empty slots until a model is hosted. Policy values are placeholders until Todo 59; not wired into the app (Todo 58); not run with the real model. M
- [x] **Todo 57 (T6):** compute-device setting with a logged CPU fallback. CPU only first (owner); GPU execution providers wait for Todo 59's numbers. Done at logic level (`om-stems/src/device.rs`: `Device`, `DeviceOutcome`, `open_on_device`, `OPENMIXER_STEMS_DEVICE` override; `OrtInference::load(.., device)`; `LiveStemService::start_on` and `set_device` rebuild the network and keep the decks; `benchmark_on_device` and `bench_tiers_on_device` measure again on CPU after a device failure, keyed by the device used; M9 in unit tests and `om-stems/tests/live_device.rs`, all with fakes). The `ep-cuda`, `ep-rocm`, `ep-coreml` and `ep-directml` features are declared but no provider is registered, so every GPU device falls back to CPU. Not wired into the app (Todo 58); not run with the real model. M
- [x] **Todo 58 (T7):** app wiring and docs: `StemsHost` states and reasons, `StemsPrefs` data (live on by default, a setting to turn it off), the track-load order (cached, else live, else plain), `--mock-stems` live behaviour, ADR 0010 to Accepted, `docs/features/stems.md`, `PROGRESS.md`, `ROADMAP.md`. Done 2026-12-04 at logic level: `openmixer/src/live_stems.rs` (`LiveStems`: setup thread with gate, memory rule, benchmark cached in `live-bench.json`, tier choice, `LiveStemService::start_on`, runtime downgrade from the service stats; states Off, Starting, Ready, Unavailable with reasons, each logged), `live_setup.rs` (below 16 GB only tiers that fit, else "below minimum memory"; at most 8 live threads; preference mapping), `offline_hold.rs` (offline jobs wait while a deck separates live), `logging.rs` (a `tracing` subscriber on stderr, `OPENMIXER_LOG`); `StemsPrefs` version 5 (`live` on by default, `device`, `liveTier`) and `StemsSettingsPage` model fields; `TrackLoader` order with unregister on track change; `--headless --smoke --mock-stems`. The promise "loading a track never starts a separation on its own" now holds for offline separation only. Tests: `openmixer/tests/live_stems.rs`, `om-ui/tests/track_loader.rs`, preferences and settings unit tests, `tests/smoke.rs`. No UI (pending indicator, toggle, device and tier pickers need an owner UI decision); no GPU provider; not heard. M
- [x] **Todo 59 (T8):** real-model measurement: `--segment` export option, tier exports, the ignored benchmark and seek-gap runs on the 7900X, results in `PROGRESS.md`, policy defaults from data. Done 2026-12-04 with the owner's go-ahead: `--segment` in `tools/export_htdemucs.py`; full and half-segment (171,990) exports outside the repo; `om-stems/tests/live_bench.rs` (ignored: T per thread count, `bench_tiers`, M1 gaps with one and two decks, a 150 s soak, a render to listen to). Results in `docs/PROGRESS.md` (Wave 7: live stems) and the design's section 3.2: full model T 1.0-1.1 s at 6-12 threads (0.17-0.19 s per second of output), seek gap P95 1.3 s for one deck, 2.2 s when two seek together, about 4.9 GB resident per running session. Policy values proposed, code defaults unchanged (owner); synthetic audio only, not heard; no laptop or GPU measured. M
- [x] **Todo 70:** live stems memory (Todo 59 follow-up, before T7 makes live stems the default). Done 2026-12-04: `OrtOptions` (`om-stems/src/ort_options.rs`, `OrtInference::load_with`, `OPENMIXER_STEMS_ORT` override) with the memory pattern off by default (a running full-model session 4.9 to 3.5 GB, same run time and output); arena shrinkage, arena off, optimisation level, threads and the initializer allocator measured and left as options; `LiveStemConfig::sleep_after` (30 s) drops the live session with nothing to separate (`LiveServiceState::Asleep`, about 0.5 s to wake; `om-stems/tests/live_sleep.rs`); the offline stem service releases its session when its last job is final (`StemSeparator::release`, `LazySeparator`). Two live decks with offline idle: 7.7 GB before, 3.8 GB after (0.3 GB asleep); the 2.5 GB target is met by the half-segment tier (1.5 GB), not by the full one without slowing runs 20-25%. Breakdown and numbers in `docs/PROGRESS.md` (Memory). Left for Todo 58: hold offline jobs while a live deck separates, choose the tier by memory too. M
- [x] **Todo 71:** live stems UI in the Tauri window (owner-approved mockup, 2026-12-05). Deck Stems tab: status line per state (checking speed, `Splitting stems · ready in 1.2 s`, `Playing from live stems`, the reason in words), a `Live`/`Off` chip, a 3px strip, rows dashed when inert; pad changes made while a deck separates wait in `om_ui::stem_queue::PendingStemChanges` (latest value per control, applied on `Ready`, dropped on another track or live off). Settings: a Live stems section (state line, Split stems while playing, Processor, Quality, Memory in use, Test speed again with `StemHost::retest_live`). Checked only on offscreen WebKitGTK captures of the components with staged states; not seen on a live display, not heard. M

## Wave 8: Pro Surface

- [x] **Todo 41:** Mix recording: master-output tap, `rtrb` ring, writer thread, streaming WAV (16/24-bit, float32), crash-safe header, auto split, low-disk checks, `record.start|stop|toggle` ids, `record.*` state reads, Recording prefs and settings page logic, header button view-model. Done at logic and view level: the header Record button (now `web/src/lib/header/RecordButton.svelte` on `om_ui::record_bar`; the GPUI `record_button` is gone), the Recording settings tab and the `r` shortcut are drawn, and `--demo-record` has screenshots. Unverified by ear (mock device only; no real device or listening check yet; #148)
- [x] **Todo 42:** Broadcasting (#165): `om-broadcast` master-output tap (`rtrb` ring, drops counted), worker thread resampling to 48 kHz and encoding Ogg Opus (`opus-pure`), and a clean-room Icecast-compatible HTTP(S) source client (Basic auth, status/100-continue handling, rustls verification). `broadcast.start|stop|toggle` ids, `broadcast.*` state reads, `BroadcastSnapshot` on the engine snapshot, prefs version 6, `BroadcastService`, Settings > Broadcast and an On air header button. Tested with a loopback mock Icecast server, decode-back, ring-full drops and an `assert_no_alloc` engine run; not verified against a real Icecast server or a successful TLS connection; no reconnect and stop may wait on network timeouts
- [x] **Todo 43:** DVS (timecode vinyl) (#166): `om-dvs` clean-room OpenMixer timecode v1 (pilot/position tones with direction marker), streaming decoder (44.1-96 kHz, 0.1x-2.4x, swapped-channel detection), calibration diagnostics with fix-it hints for every brief issue, absolute/relative/internal/thru modes and controller, `om-audio` cpal input capture, engine thru mix, `DvsService` pipeline, `dvs.enable|mode` ids, `dvs.*` state reads, `DvsSnapshot`, prefs version 7 and a Turntables settings page with live diagnostics. Tested with synthetic signals; not tested with real vinyl or an input device; reverse is silent (deck cannot play backwards), thru bypasses the deck channel strip, and there is no timecode record export yet
- [x] **Todo 44:** Video mixing (#167): `om-video` RGBA frames, crossfade mixer, letterbox fit, PNG still/sequence source, external ffmpeg rawvideo source, deck-position clip sync, and a `VideoEngine` run on a dedicated worker in `openmixer` following decks A/B and the mixer crossfader. `video.enable|reload` ids, `video.*` state reads, `VideoSnapshot`, prefs version 8, Settings > Video with live PNG preview. Tested headlessly with generated PNGs and a fake ffmpeg binary; real ffmpeg was not run, there is no fullscreen/projector output window, and only decks A/B drive video

## Wave 9: Release

- [ ] **Todo 47:** Legal audit (#168)
- [ ] **Todo 48:** Trademark check (#168)
- [ ] **Todo 49:** Packaging (#169; installers come from `tools/package.sh` and `package.yml`, unreleased)
- [ ] **Todo 50:** Documentation (#169)
- [ ] **Todo 51:** v1.0.0 release (#170). Scope (owner decision): the brief P1 items (Todos 60 to 69) are in the `1.0` milestone; Wave 8 moves to the `1.x` milestone

---

**Next:** the alpha gate (#128): the native passes (#135, #136, #137 after #138), the stems and Automix listening checks (#131, #132), then the rest of the Before-Wave-7 list. Windows and macOS support comes after Linux (see `docs/spikes/DECISIONS.md`; #164).

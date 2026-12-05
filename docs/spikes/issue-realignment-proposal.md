# Issue realignment proposal (live stems and the feature brief)

Status: proposal, rewritten 2026-12-04 from the real issue list. **Nothing here has been run.** No
issue, label, PR or repo was created, edited, commented on, labelled or closed. The owner decides and
runs the commands.

Context: the owner reversed the non-goal "no real-time stem separation" on 2026-12-04 (ADR 0010,
Proposed; design in `docs/spikes/realtime-stems-design.md`, owner answers in its section 7.3) and
triaged the clean-room feature brief into `docs/TRIAGE-feature-brief.md`. Todo numbers: 52 to 59
for live stems T1 to T8, 60 to 69 for the brief's P1 items (`TODO.md`).

## 0. What was read (read-only `gh`, 2026-12-04)

- `gh repo list massive-development`: `openmixer` (public), `openmixer-workbench` (public, issues
  enabled, **0 issues open or closed**), plus `openmixer-web` (private) and two unrelated repos.
  All issue work therefore happens in `massive-development/openmixer`.
- `massive-development/openmixer`: **35 open issues**, none with comments; the last 50 closed issues
  (#171 to #206 Wave history, #218 to #229, #241, #244); one open PR (#288, alpha.2 release prep).
- Labels that exist (and are used below): `track:stems`, `track:engine`, `track:library`,
  `track:docs`, `track:release`, `size:S`, `size:M`, `size:L`, `status:not-started`,
  `status:partial`, `needs-hardware`, `needs-ears`, `question`. The roadmap issues (A*, B*, C*) use
  track, size and status labels and not `enhancement`; the new issues follow that convention.

Corrections to the earlier draft of this file: #133, #225, #227 and #244 are **closed**; #115 to
#117, #246, #260 and #262 are **pull requests**, not issues. They need no action.

### Precondition: push the plan before opening issues

The plan these issues describe is **not on GitHub yet**. Checked with `gh api` (GET contents on
`main`): `openmixer` `docs/adr/` has ADRs up to 0009 only (no 0010), and the workbench's
`docs/spikes/realtime-stems-design.md`, `docs/TRIAGE-feature-brief.md` and this file return 404.
The public `ROADMAP.md` and `TODO.md` are older than the 2026-12-04 edits (last pushes 2026-11-22
and 2026-11-18). Push ADR 0010, `ROADMAP.md`, `TODO.md`, the design spike and the triage file first;
otherwise the issue bodies below describe a plan that the public repos do not show, and their file
paths point nowhere. The bodies are written to make sense without the links.

## 1. Open issues: one row each

Action counts: **keep 25, comment 10, retitle 0, merge 0, close 0.**

| # | Title (short) | Action | Reason relative to the new plan |
|---|---|---|---|
| 128 | A1 Alpha gate | Keep | Its stems item (one run on a real htdemucs export) is the offline path and still stands. Live stems are not an alpha item. **Owner decision:** if T7 (on by default) lands before alpha, does the alpha build ship with live stems on or off? |
| 131 | A4 Stems listening check | Comment | Add the live-stems listening items (live vs prepared, seams after a seek, fallback crossfade) so one issue holds every stems listening check |
| 132 | A5 Automix by ear | Comment | Todo 69 (Automix gap list) waits on this check. With live stems on by default, Automix stem transitions may start before a live set is ready; worth checking by ear when T7 lands |
| 135 | A8 Native audio pass | Keep | Unaffected. The live-stems CPU risk (inference beside the audio thread) is covered by T4 and T8 |
| 136 | A9 Native display pass | Keep | Unaffected by stems or the brief. Stale: says "Live GPUI window" (see section 3) |
| 137 | A10 E1/E10 by eye, E9 frame times | Keep | Unaffected; frame times "with stems" still apply. Stale GPUI references (section 3) |
| 138 | A11 Set up native Linux | Keep | Prerequisite for the hardware passes; unaffected |
| 139 | A12 Real-music fixture set | Keep | Unaffected; the same licence-clean set would serve the live-stems listening check |
| 141 | A14 Tracker migration | Comment | Note that Todos 52 to 69 are proposed as issues here, a step toward this migration |
| 143 | B1 Unpark HID | Keep | Brief P3 HID is already covered here; no new issue |
| 144 | B2 Merge om-midi and om-hid | Keep | Unaffected |
| 145 | B3 Kontrol S3 map | Keep | Unaffected |
| 146 | B4 Numark MIDI maps | Keep | Unaffected; brief §10 binding layer is P2 and gets no issue now |
| 147 | B5 Sampler check | Keep | Unaffected; brief §8 pad modes are P3 |
| 148 | B6 Mix recording check | Keep | Unaffected |
| 149 | B7 Four-deck set with stems | Comment | Live stems change this soak's CPU profile: ADR 0010 estimates one live deck fine and two borderline on a desktop CPU. T4 adds a soak with live stems on the mock |
| 151 | B9 E2 Waveform shows phrases | Comment | Todo 63 (bar-aligned sections and a classifier) is the analysis side of its open "structure hints" and "phrase zoom" items; link, do not merge |
| 152 | B10 E2a Progressive waveform | Keep | Unaffected |
| 153 | B11 E3 Library as a performance tool | Keep | Brief P2/P3 library items (smart crates, history export) stay in the triage file; no overlap with Todos 65 to 68 |
| 154 | B12 E4 Level meter beside each knob | Keep | Unaffected. Stale GPUI references (section 3) |
| 155 | B13 E5 Pads | Keep | Brief P2 hot-cue banks relate but get no issue now. Stale GPUI item (section 3) |
| 156 | B14 E9 Smoothness | Keep | Unaffected. Stale GPUI items (section 3) |
| 158 | B16 Main cue point and Settings | Keep | Unaffected. Stale GPUI references (section 3) |
| 159 | B17 Remove the debug panel | Keep | Unaffected by this plan. Partly overtaken: `om-ui-gpui` is gone, but `--debug-panel` (web frame counter), `docs/screenshots/debug-panel.png` and README rows remain, so not closable yet (section 3) |
| 161 | B19 Third-party C-ABI plugin | Keep | Unaffected |
| 164 | C1 macOS and Windows port | Comment | Triage decision 4: Windows-only audio and ML items (exclusive-mode audio, MMCSS, DirectML and NPU execution providers) wait for this porting phase; the live-stems device setting is designed so they plug in |
| 165 | C2 Broadcasting | Keep | Unaffected; relation to #261 already noted in its body |
| 166 | C3 DVS | Keep | Brief P3 DVS diagnostics belong here; no new issue |
| 167 | C4 Video mixing | Keep | Unaffected |
| 168 | C5 Legal audit, trademark check | Comment | The audit gains three inputs: licences of the live-stem model tiers, the format-documentation sources for the four new importers, and the Ableton Link licence if it is considered |
| 169 | C6 Packaging, documentation | Comment | ADR 0010 leaves the ONNX Runtime packaging question open (download at build vs load at run time) and GPU providers bring large runtime libraries; models are never bundled |
| 170 | C7 v1.0.0 release | Keep | Unaffected |
| 261 | Connector for external bots | Comment | The brief's P3 local control API (JSON-RPC over WebSocket, OSC out) depends on this design; track it here instead of a new issue |
| 263 | Verify the platform refresh on hardware | Keep | Unaffected. Stale GPUI scope noted in its own "Since filing" section |
| 283 | Known gaps | Comment | Add the live-stems gaps (built at logic level, unmeasured, unheard, the changed load promise). A comment, not a body edit, so the existing list is not rewritten by hand |

## 2. Issues that contradict the new plan

**None of the 35 open issues states that real-time stems are out of scope**, restates the old
non-goal, or promises that loading a track never starts a separation (searched every body for
"real-time stem", "live stem", "non-goal", "out of scope", "precomput", "separat", "never start",
"auto-prepare"). Friction points, not contradictions:

- **#149** wants a soak with stems on four decks. With live stems on by default, four live decks are
  very likely beyond a desktop CPU (ADR 0010 estimate). The soak should say which stems (prepared or
  live) and how many live decks.
- **#128** alpha gate: silent on live stems; see the owner decision in its row.
- **#283** "Analysis and stems" section: silent on live stems; the comment below fills that.
- **#132**: Automix stem transitions were designed for prepared stems; live stems in fallback may
  change how a bass swap sounds early in a track.

## 3. Stale against ROADMAP (not part of this plan; owner pass suggested)

ROADMAP now says the GPUI window was removed on 2026-11-21 and the Tauri window is the only one
(`crates/om-ui-gpui` no longer exists locally). These open issues still describe GPUI as live or
shipping: #136, #137, #149, #151, #154, #155, #156, #158, #159, #164, #169, #263, #283. No commands
are proposed for them here because retargeting them is a UI-direction question (triage decision 3),
not a stems or brief question. #159 in particular may be nearly done.

Also odd, for the owner: ROADMAP key decision 7 says both "the GPUI window was removed on
2026-11-21 and the Tauri window is the only one" and "GPUI stays the default and shipping window
until the cut-over"; and `TODO.md` line 3 still says "written in Rust with GPUI".

## 4. New issues to open

De-duplicated against all 35 open issues and the last 50 closed ones: no existing issue covers
live stems T3 to T8 or Todos 60 to 69. Overlaps are handled by comments instead (#151 for Todo 63,
#132 for Todo 69, #261 for the control API, #143 for HID, #166 for DVS).

Every body is self-contained, uses functional terms only (ADR 0001: no other product's code,
names for presets or tiers, thresholds, layouts or artwork), and avoids anything not in the public
repos once the precondition above is met. Titles carry the Todo number.

| Title | Labels |
|---|---|
| Live stems: tracking (ADR 0010, Todos 52-59) | track:stems, size:L, status:partial |
| Live stems T3: decoder integration (Todo 54) | track:stems, track:engine, size:M, status:partial |
| Live stems T4: separation worker and scheduler (Todo 55) | track:stems, size:L, status:not-started |
| Live stems T5: start-up benchmark and model tiers (Todo 56) | track:stems, size:M, status:not-started |
| Live stems T6: compute-device setting with CPU fallback (Todo 57) | track:stems, size:M, status:not-started |
| Live stems T7: app wiring, on-by-default preference and promise change (Todo 58) | track:stems, size:M, status:not-started |
| Live stems T8: real-model measurement (Todo 59) | track:stems, size:M, status:not-started, needs-hardware |
| Sync modes and leader choice (Todo 60) | track:engine, size:M, status:not-started |
| Continuous phase lock and auto-sync triggers (Todo 61) | track:engine, size:L, status:not-started |
| FX beat-phase lock for LFO and gate effects (Todo 62) | track:engine, size:S, status:not-started |
| Bar-aligned section boundaries and a section classifier (Todo 63) | track:library, size:M, status:not-started |
| Vocal-activity detection analyser (Todo 64) | track:library, track:stems, size:M, status:not-started |
| Traktor library importer (Todo 65) | track:library, size:M, status:not-started |
| Serato crates and tags importer (Todo 66) | track:library, size:M, status:not-started |
| Engine library importer (Todo 67) | track:library, size:M, status:not-started |
| VirtualDJ database importer (Todo 68) | track:library, size:M, status:not-started |
| Automix: gap list against the feature-brief triage (Todo 69) | track:engine, size:M, status:not-started |
| Optional: ADR: Ableton Link licence check against AGPLv3 | track:docs, question, size:S, status:not-started |

Analysis work goes under `track:library` and Automix under `track:engine`, matching the closed
issues for Todos 15 to 18 (F14 to F17) and Todo 38 (F29).

Feature brief P2 items (auto-gain, fingerprint and relink, smart crates, loader guards, hot-cue
banks, suggestions, cue rule engine, limiter and FX bus, loop roll and beat jump, FX combos,
controller binding layer, crash restore and edit undo, view modes, stem controls, neural models)
get **no issues now**; they stay in the triage file until they have Todo numbers. P3 items: the
control API goes into #261, HID into #143, DVS into #166; the rest stay in the triage file.

## 5. Commands (for the owner to run)

Each command does one thing. New issues are referred to by title in comments, since their numbers
are not known until they exist; edit the comment text to `#NNN` links if you prefer.

### 5.1 Comments on existing issues

```bash
# ======================= NOT RUN: comments on existing issues =======================

gh issue comment 131 --repo massive-development/openmixer --body-file - <<'EOF'
Real-time ("live") stems are now planned beside the prepared ones (ADR 0010, Proposed; Todos 52 to 59; tracked in "Live stems: tracking (ADR 0010, Todos 52-59)"). When they are wired in (T7), this listening check should also cover:
- live stems against prepared stems on the same track (live stems are expected to sound slightly different; prepared stems stay the reference)
- the first seconds after a seek or load, while live stems are not ready (the fallback crossfade)
- seams between live segments
EOF

gh issue comment 132 --repo massive-development/openmixer --body-file - <<'EOF'
Two links from the 2026-12-04 plan:
- "Automix: gap list against the feature-brief triage (Todo 69)" comes after this by-ear check.
- With live stems on by default (ADR 0010, T7), a stem transition may start before a deck's live stems are ready. Worth hearing a bass swap early in a freshly loaded track once T7 lands, and deciding whether stem styles should wait for ready stems or fall back to a crossfade.
EOF

gh issue comment 141 --repo massive-development/openmixer --body-file - <<'EOF'
The 2026-12-04 planning added Todos 52 to 59 (live stems, ADR 0010) and 60 to 69 (feature-brief P1 items) to TODO.md. They are proposed as issues with the Todo number in each title, so they can move off TODO.md with the rest.
EOF

gh issue comment 149 --repo massive-development/openmixer --body-file - <<'EOF'
Live stems (ADR 0010, Proposed) change this soak. They are planned on by default at track load, and ADR 0010 estimates (unmeasured) that one live deck keeps up on a desktop CPU and two are borderline. The four-deck soak should say which stems it runs (prepared, live, or a mix) and how many live decks. Live stems T4 (Todo 55) adds a soak with live stems on the mock separator; T8 (Todo 59) measures the real model.
EOF

gh issue comment 151 --repo massive-development/openmixer --body-file - <<'EOF'
The analysis side of "structure hints" and "zoom levels that match a phrase" is now planned as "Bar-aligned section boundaries and a section classifier (Todo 63)". This issue stays the drawing side.
EOF

gh issue comment 164 --repo massive-development/openmixer --body-file - <<'EOF'
From the 2026-12-04 feature-brief triage (decision 4): Windows-only audio and ML items wait for this porting phase: WASAPI exclusive mode, ASIO, MMCSS, and DirectML or NPU execution providers for stem separation. The live-stems compute-device setting (Todo 57, CPU only first) is designed so such providers plug in later.
EOF

gh issue comment 168 --repo massive-development/openmixer --body-file - <<'EOF'
Inputs added by the 2026-12-04 planning:
- Live stems (ADR 0010): every model tier must be openly licensed and downloaded through the licence-gated installer, never bundled; the audit should list each tier's licence.
- Library importers (Todos 65 to 68): each PR records the public or community format documentation it used; the audit should check those sources (no decompiled code).
- Ableton Link, only if it is adopted: its licence against AGPLv3 and deny.toml (a separate ADR).
EOF

gh issue comment 169 --repo massive-development/openmixer --body-file - <<'EOF'
Packaging notes from ADR 0010 (live stems, Proposed): the ONNX Runtime packaging question (downloading binaries at build time versus loading the library at run time) is still open, GPU execution providers add large runtime libraries and are planned as off-by-default cargo features, and model weights are never bundled (downloaded through the licence-gated installer).
EOF

gh issue comment 261 --repo massive-development/openmixer --body-file - <<'EOF'
The 2026-12-04 feature-brief triage lists a local control API (JSON-RPC over WebSocket) and OSC output for lighting, visuals and streaming tools as P3, depending on this connector's design. Tracking it here instead of in a separate issue. Still unscheduled and opt-in.
EOF

gh issue comment 283 --repo massive-development/openmixer --body-file - <<'EOF'
Proposed additions under "Analysis and stems" (live stems, ADR 0010 Proposed, Todos 52 to 59):
- [ ] Shared segment core, stem window and live reader (T1, T2) are built and unit-tested only: not run with the real htdemucs model, not wired into the app, nothing heard.
- [ ] CPU cost of live separation is unmeasured (design estimate only, about plus or minus 2x). Needs T8 (Todo 59), which needs the owner's go-ahead to download torch and model weights.
- [ ] Live stems on by default at track load changes the documented promise that loading a track never starts a separation. It lands with T7 (Todo 58), after T8.
- [ ] Live stems against prepared stems not compared by ear (#131).
EOF
```

### 5.2 Retitles

```bash
# ======================= NOT RUN: retitles =======================
# None proposed. No open issue's title conflicts with the new plan.
```

### 5.3 New issues: live stems

```bash
# ======================= NOT RUN: new issues, live stems =======================
# Precondition: ADR 0010, ROADMAP.md, TODO.md and the workbench design and triage docs are pushed.

gh issue create --repo massive-development/openmixer --title "Live stems: tracking (ADR 0010, Todos 52-59)" --label "track:stems" --label "size:L" --label "status:partial" --body-file - <<'EOF'
Real-time ("live") stem separation beside the offline path. The owner reversed the non-goal "no real-time stem separation" on 2026-12-04; ADR 0010 (Proposed) records it. Design: openmixer-workbench docs/spikes/realtime-stems-design.md.

Decisions so far: while live stems are not ready each bus carries a quarter of the mix, crossfaded (fallback F1); live stems are on by default at track load with a setting to turn them off; reverse reads stay possible but are not built; CPU only first. Offline precompute stays the high-quality path and the cache. On load: cached stems if present, else live stems when ready, else plain playback with a status note.

- [x] T1 (Todo 52): shared segment core. Logic level only; not run with the real model
- [x] T2 (Todo 53): stem window and live reader. Logic level only; not wired, not heard
- [ ] T3 (Todo 54): decoder integration (in progress)
- [ ] T4 (Todo 55): separation worker and scheduler
- [ ] T5 (Todo 56): start-up benchmark and model tiers
- [ ] T6 (Todo 57): compute-device setting with CPU fallback
- [ ] T7 (Todo 58): app wiring, preference and promise change (after T8)
- [ ] T8 (Todo 59): real-model measurement (needs the owner's go-ahead)

Models: openly licensed only, downloaded through the licence-gated installer, never bundled. Any user interface for live stems needs an owner decision first.
EOF

gh issue create --repo massive-development/openmixer --title "Live stems T3: decoder integration (Todo 54)" --label "track:stems" --label "track:engine" --label "size:M" --label "status:partial" --body-file - <<'EOF'
Feed live stems through the deck's decoder: a live stem source beside file stems, Deck::load_live_stems (same contract as load_stems), the ring lead cap while in fallback, a prefetch refresh when the window fills a loop, a live stem status, the stem-set registry entry and the DeckSnapshot field. No audio-thread change. Part of the live-stems tracking issue (ADR 0010).

Verification: existing stem deck tests stay green; a new om-engine test shows live stems are transparent at unity gain through seeks and loops; no allocation on the audio thread with a live deck. Status: in progress.
EOF

gh issue create --repo massive-development/openmixer --title "Live stems T4: separation worker and scheduler (Todo 55)" --label "track:stems" --label "size:L" --label "status:not-started" --body-file - <<'EOF'
A live separation service in om-stems: one worker thread, earliest-deadline-first across live decks, a predicted first segment after a seek, stale runs dropped, and a controllable mock inference for deterministic tests. Part of the live-stems tracking issue (ADR 0010).

Verification on the mock: seek-to-stems gap, steady-state fallback count, and a short soak with live stems and zero underruns. Depends on T1 and T3.
EOF

gh issue create --repo massive-development/openmixer --title "Live stems T5: start-up benchmark and model tiers (Todo 56)" --label "track:stems" --label "size:M" --label "status:not-started" --body-file - <<'EOF'
Benchmark each installed model tier on the worker at start-up (warm-up, then the median of three timed runs), pick the best tier that keeps up, cache the result, and step down a tier at run time if the window falls behind. Tier metadata is optional in the model manifest. Thresholds and tier policy come from our own measurements (T8). Part of the live-stems tracking issue (ADR 0010).

Verification: injected latencies give the expected tier choice; the manifest round-trips.
EOF

gh issue create --repo massive-development/openmixer --title "Live stems T6: compute-device setting with CPU fallback (Todo 57)" --label "track:stems" --label "size:M" --label "status:not-started" --body-file - <<'EOF'
A stems compute-device setting (auto, CPU, GPU) and loading the inference session on a chosen device. CPU only first (owner decision): GPU execution providers come after T8 measures the CPU. Any device failure falls back to the CPU with one logged warning and a recorded reason. Part of the live-stems tracking issue (ADR 0010).

Verification: an injected failing session factory gives a CPU session, one warning and a recorded status.
EOF

gh issue create --repo massive-development/openmixer --title "Live stems T7: app wiring, on-by-default preference and promise change (Todo 58)" --label "track:stems" --label "size:M" --label "status:not-started" --body-file - <<'EOF'
Wire live stems into the app: host states and reasons, the track-load order (cached stems, else live when ready, else plain with a note), a stems preference with live stems on by default and a setting to turn them off, live behaviour behind the mock-stems flag, ADR 0010 to Accepted, and the docs (docs/features/stems.md, ROADMAP). Part of the live-stems tracking issue.

This changes the documented promise that loading a track never starts a separation on its own. It should land after T8. Any user interface (pending indicator, toggle, device picker) needs an owner decision and a screenshot review first.
EOF

gh issue create --repo massive-development/openmixer --title "Live stems T8: real-model measurement (Todo 59)" --label "track:stems" --label "size:M" --label "status:not-started" --label "needs-hardware" --body-file - <<'EOF'
Export the htdemucs model tiers (a segment-length option for tools/export_htdemucs.py), then run the ignored live benchmark and seek-gap tests on a desktop CPU, and a laptop or GPU if available. Record load time, median inference time, real-time factor and seek-gap P50 and P95, and set the policy defaults from the data. Part of the live-stems tracking issue (ADR 0010).

Needs the owner's go-ahead: it downloads torch and model weights. Should run before T7 turns live stems on by default.
EOF
```

### 5.4 New issues: feature brief P1 (Todos 60 to 69)

```bash
# ======================= NOT RUN: new issues, feature brief P1 =======================
# Precondition: openmixer-workbench docs/TRIAGE-feature-brief.md and TODO.md are pushed.

gh issue create --repo massive-development/openmixer --title "Sync modes and leader choice (Todo 60)" --label "track:engine" --label "size:M" --label "status:not-started" --body-file - <<'EOF'
A sync decision layer on top of the existing beat sync (Todo 12): one sync-mode setting (match tempo only, or also lock to the beat, the bar or the phrase), keep-sync settings (across pause and cue jumps, on track load), a half or double target tempo when that is the smaller change, and leader choice (explicit, the current leader, or another loaded deck; never a deck the user is handling). Phrase lock needs Todo 63.

From the 2026-12-04 feature-brief triage (openmixer-workbench docs/TRIAGE-feature-brief.md). Functional ideas only, built from first principles (ADR 0001).
EOF

gh issue create --repo massive-development/openmixer --title "Continuous phase lock and auto-sync triggers (Todo 61)" --label "track:engine" --label "size:L" --label "status:not-started" --body-file - <<'EOF'
Keep following decks aligned while they play, using a temporary speed correction that never overwrites the user's tempo fader; a per-deck sync state (armed, locked, tempo-matched); re-alignment after jumps and loops; and auto-sync triggers (beat grid ready on load, play pressed). Tolerances are ours, tuned by test. Ableton Link is not part of this; it waits on a licence check. Depends on Todo 60.

From the 2026-12-04 feature-brief triage. Functional ideas only (ADR 0001).
EOF

gh issue create --repo massive-development/openmixer --title "FX beat-phase lock for LFO and gate effects (Todo 62)" --label "track:engine" --label "size:S" --label "status:not-started" --body-file - <<'EOF'
The LFO and gate phase of the FX units follows the beat grid, not only the tempo (the follow-up to Todo 11). No allocation on the audio thread.

From the 2026-12-04 feature-brief triage. Functional ideas only (ADR 0001).
EOF

gh issue create --repo massive-development/openmixer --title "Bar-aligned section boundaries and a section classifier (Todo 63)" --label "track:library" --label "size:M" --label "status:not-started" --body-file - <<'EOF'
Snap the structure segmenter's boundaries (Todo 18) to bars and phrases, then label sections (for example intro, build, drop, breakdown, outro) for Automix, phrase sync (Todo 60) and the waveform's structure hints (#151). Methods from public structure-analysis literature only.

From the 2026-12-04 feature-brief triage. Functional ideas only (ADR 0001).
EOF

gh issue create --repo massive-development/openmixer --title "Vocal-activity detection analyser (Todo 64)" --label "track:library" --label "track:stems" --label "size:M" --label "status:not-started" --body-file - <<'EOF'
An analyser that marks where vocals are present, for automatic cues, Automix (avoid two vocals at once) and a waveform overlay. Needs separated vocals from the stem model (Todo 19).

From the 2026-12-04 feature-brief triage. Functional ideas only (ADR 0001).
EOF

gh issue create --repo massive-development/openmixer --title "Traktor library importer (Todo 65)" --label "track:library" --label "size:M" --label "status:not-started" --body-file - <<'EOF'
An importer on the existing library-importer registry (Todo 22, which has the iTunes and Rekordbox XML importers): tracks, playlists, cues, loops, beat grids, colours and ratings where the format carries them, merged by file path in one transaction.

Clean-room rule (ADR 0001): publicly documented or community-documented format descriptions only. No decompiled code and no copying of another program's code. Record the sources used in the PR.
EOF

gh issue create --repo massive-development/openmixer --title "Serato crates and tags importer (Todo 66)" --label "track:library" --label "size:M" --label "status:not-started" --body-file - <<'EOF'
An importer on the existing library-importer registry (Todo 22, which has the iTunes and Rekordbox XML importers): tracks, crates, cues, loops, beat grids, colours and ratings where the format carries them, merged by file path in one transaction.

Clean-room rule (ADR 0001): publicly documented or community-documented format descriptions only. No decompiled code and no copying of another program's code. Record the sources used in the PR.
EOF

gh issue create --repo massive-development/openmixer --title "Engine library importer (Todo 67)" --label "track:library" --label "size:M" --label "status:not-started" --body-file - <<'EOF'
An importer for the Engine DJ library on the existing library-importer registry (Todo 22, which has the iTunes and Rekordbox XML importers): tracks, playlists, cues, loops, beat grids, colours and ratings where the format carries them, merged by file path in one transaction.

Clean-room rule (ADR 0001): publicly documented or community-documented format descriptions only. No decompiled code and no copying of another program's code. Record the sources used in the PR.
EOF

gh issue create --repo massive-development/openmixer --title "VirtualDJ database importer (Todo 68)" --label "track:library" --label "size:M" --label "status:not-started" --body-file - <<'EOF'
An importer on the existing library-importer registry (Todo 22, which has the iTunes and Rekordbox XML importers): tracks, playlists, cues, loops, beat grids, colours and ratings where the format carries them, merged by file path in one transaction.

Clean-room rule (ADR 0001): publicly documented or community-documented format descriptions only. No decompiled code and no copying of another program's code. Record the sources used in the PR.
EOF

gh issue create --repo massive-development/openmixer --title "Automix: gap list against the feature-brief triage (Todo 69)" --label "track:engine" --label "size:M" --label "status:not-started" --body-file - <<'EOF'
Compare the built Automix planner, controller and queue (Todo 38) with the functional list in the 2026-12-04 feature-brief triage (a plan object, entry and exit windows, hand-over strategies, readiness gates, queue behaviour), and split the gap into task briefs. Selection rules and thresholds are ours, tuned by listening. Comes after the Automix by-ear check (#132).

Functional ideas only, built from first principles (ADR 0001).
EOF
```

### 5.5 Optional new issue: Ableton Link licence check (only if the owner wants Link considered)

```bash
# ======================= NOT RUN: optional, owner decision =======================

gh issue create --repo massive-development/openmixer --title "ADR: Ableton Link licence check against AGPLv3" --label "track:docs" --label "question" --label "size:S" --label "status:not-started" --body-file - <<'EOF'
Before any tempo-sharing work uses Ableton Link, check its licence against the project's AGPLv3 licence and deny.toml, and record the result as an ADR. Not code. Continuous phase lock (Todo 61) does not depend on it.
EOF
```

### 5.6 Closes and merges

```bash
# ======================= NOT RUN: closes and merges =======================
# None proposed. No open issue's body justifies closing it under the new plan.
# #159 may be close to done since om-ui-gpui was removed; check its remaining items first (section 3).
```

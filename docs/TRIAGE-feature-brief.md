# Triage: clean-room feature brief

Source: `CLEAN-ROOM-openmixer-feature-brief.md`. Checked against `docs/PROGRESS.md` (2026-11-07), `ROADMAP.md` and a keyword probe of `openmixer/crates` on 2026-12-04. The probe is rough: "0 hits" means nothing by that name exists, not that nothing similar does.

Tiers are savvy-flow worker tiers (Fable, Heavy, Careful, Medium, Light) for the main implementation work.

## Decisions needed before any work

1. **Real-time stems (§1, §1a).** **DECIDED 2026-12-04:** non-goal reversed by the owner. Real-time separation is a planned Wave 7 goal, behind the stem-reader seam the brief describes. Offline precompute stays the high-quality path and cache (keyed by content hash + separator version). The design spike is done (`docs/spikes/realtime-stems-design.md`; owner answers in 7.3: fallback F1, live stems on by default at track load, reverse kept possible but not built, CPU only first). ADR 0010 (Proposed) records it in the code repo. Tasks T1 to T8 are Todos 52 to 59: T1 and T2 built at logic level, T3 in progress, the rest not started. Verifying Todo 19 by ear is still open; the real-model measurement (T8, Todo 59) needs the owner's go-ahead and should come before on-by-default ships (T7, Todo 58).
2. **Ableton Link (§5).** Its licence has to be checked against AGPLv3 and `deny.toml` first. That check is an ADR, not code.
3. **UI direction.** ROADMAP now says the Tauri/web window is the only window and GPUI was removed. PROGRESS still describes GPUI work. Every UI item below (§13, pads, automix hooks) needs a decision on which front end it targets. Do the PROGRESS reconciliation first.
4. **Windows-only items.** WASAPI exclusive/ASIO/MMCSS, DirectML and NPU providers wait for the porting phase (ROADMAP: Linux first). Defer them, but design the stem execution-provider setting so they plug in (Todo 57, live stems T6; CPU only first, per the owner).

P1 rows below carry their Todo numbers (60 to 69 in `TODO.md`). P2 and P3 rows have none yet. Proposed GitHub issues for them: `docs/spikes/issue-realignment-proposal.md` (not opened).

## Triage table

| § | Item | Status in repo | Pri | Effort | Tier | Depends on |
|---|------|----------------|-----|--------|------|------------|
| 5 | Sync modes: tempo-only vs beat, bar, phrase; keep-sync settings; half/double target; leader choice | Basic sync and quantize done (Todo 12). No phrase sync or leader logic found. Todo 60. | P1 | M | Careful, then Medium | 3 (sections, bar-aligned) |
| 5a | Continuous phase lock, per-deck state, auto-sync triggers | Not found. Todo 61. | P1 | L | Fable for the lock, Careful for triggers | Sync decision layer |
| 7 | FX beat-phase lock (LFO and gate) | Listed as missing in PROGRESS. Todo 62. | P1 | S | Medium | None |
| 3 | Bar-aligned section boundaries, section classifier | Segmenter exists with intro/main/breakdown/outro. "Bar-aligned boundaries" listed missing. Todo 63. | P1 | M | Careful | None |
| 3 | Vocal-activity detection | Not found as an analyser. Needs stems. Todo 64. | P1 | M | Medium | Todo 19 model |
| 3 | Neural beat tracker, structure model, embeddings | DSP only | P2 | XL | Heavy to design, Fable for decoder | Model hosting |
| 3 | Loudness and auto-gain on load | Loudness meter exists (`ebur128`). No auto-gain. | P2 | S | Medium | None |
| 3 | Audio fingerprint, relink | 0 hits. Move detection by content hash is listed missing. | P2 | M | Medium | None |
| 9 | Importers: Traktor, Serato, Engine, VirtualDJ | iTunes and Rekordbox XML done. The rest are missing. Todos 65 (Traktor), 66 (Serato), 67 (Engine), 68 (VirtualDJ). | **P1** | M each | Careful per importer (shared model exists) | Public format docs only (ADR 0001) |
| 9 | Smart filters and crates, tag groups | Not found. Saved smart filters listed missing. | P2 | M | Medium | Query compiler exists |
| 9 | History export (CSV/M3U) | History recorded, no export found | P3 | S | Light | None |
| 9a | Track loader guards: "protect a playing deck", queued load, undoable | Partly there (refuses on playing deck unless forced) | P2 | S | Medium | None |
| 9a | Hot-cue banks, cue-held loops, auto-jump/arm on load, loop activation on entry | 8 hotcues exist. Brief wants 16 cues + 8 saved loops. | P2 | M | Careful | None |
| 9a | Suggestions and similarity sort | 0 hits | P2 | L | Heavy | 3 embeddings |
| 2, 2a | Automix: planner, controller, queue exist at logic level. Brief adds strategies, readiness gates, recipes, queue UX. | Partly done. Never heard on a real deck. Todo 69 (gap list). | P1 | L | Heavy to scope the gap, then Careful | Verification debt (below) |
| 4 | Cue rule engine | Not found | P2 | M | Medium | 3 sections, vocal |
| 6 | Master limiter, send/return bus, matrix mixer, headroom/mono | Master gain and inserts exist. Limiter and matrix not confirmed. | P2 | M | Careful | None |
| 6 | Loop roll, beat jump, slicer, brake time, auto-load next | 0 hits for loop roll, beat jump, slicer | P2 | S to M each | Medium | None |
| 7 | Filter+FX combos, macro FX, FX on stems | Not found. 8 effects exist. | P2 | M | Medium | Stem routing |
| 8 | Pitch-play pads, looper, step sequencer, XY pad | Sampler partial (8 pads) | P3 | L | Medium | Sampler verified |
| 10 | Binding layer, feedback priority queue, map versioning | Mapper with learn and LED feedback exists. Priority queue and versioning are not confirmed. | P2 | M | Careful | None |
| 10 | HID | Todo 35, not started | P3 | L | Heavy | Real devices |
| 11 | DVS and calibration diagnostics | Wave 8, not started | P3 | XL | Heavy | Hardware |
| 12 | JSON-RPC/WebSocket control API, OSC out | 0 hits for websocket. ROADMAP issue #261 sketches a connector. | P3 | M | Medium | #261 design |
| 12 | State restore after crash, undo for grid/cue/loop edits | Not found (undo exists only in the mapping editor) | P2 | M | Careful | None |
| 12 | Device-to-device transfer over WebRTC | Not found | P3 | XL | Heavy | None |
| 13 | View modes, 4-deck row, section hub, vertical waveform | 4-deck row listed missing. | P2 | L | Medium (design is mine) | UI direction decision |
| 1 | Stem UI: modes, mute-with-FX, stem crossfader, scheduled changes | Stem pads and `StemMixer` exist (4 stems, mute, volume, filter) | P2 | M | Medium | Todo 19 |
| 1 | Tiered models plus benchmark, GPU execution providers (CoreML, CUDA, ROCm) | One htdemucs path via `ort`. No tiers, no providers. Planned as live stems T5 and T6 (Todos 56, 57; CPU only first). Not started. | P2 | L | Heavy | Decision 1 |
| 1 | Real-time stem reader | Non-goal reversed 2026-12-04. Live stems T1 to T8 (Todos 52 to 59): T1 and T2 built at logic level, T3 in progress, the rest not started. Nothing measured or heard. | P2 | XL | Fable | Decision 1 |

## What to do first (suggested order)

0. **Close verification debt.** Wave 5, 6 and 7 are "built, not heard, not seen on a display". Stacking §2 and §5 on unverified automix and stems multiplies risk. Spend one session on the hardware checklist and a listen to the real htdemucs output.
1. **Cheap wins, parallelisable (Medium/Light):** FX phase lock, history export, auto-gain, loop roll and beat jump, loader guards.
2. **Analysis (§3):** bar-aligned boundaries, then section classifier, then vocal activity. This unblocks §4, §5 phrase sync and §2.
3. **Importers (§9):** Traktor and Serato first, since they drive adoption. Each one is an independent task on the existing `LibraryImporter` registry.
4. **Sync (§5/5a):** one Careful task for the decision layer, then one Fable task for the phase lock.
5. **Automix gap (§2a):** a Heavy task first. It writes a gap list of what the current planner lacks against the brief and splits it into briefs.
6. **Everything else** (similarity, rule engine, control API, controller binding) waits on 2 to 5.

## Parked, not now

- Windows audio and ML providers (porting phase).
- DVS, WebRTC transfer, video, HID (no hardware, Wave 8).
- Streaming-service integration (non-goal per the brief itself).

## Caveats

- Status comes from docs plus a keyword probe. Before dispatching any item, a worker should verify what exists. Four of the "not found" rows (leader choice, limiter, binding priority queue, 16 cues) are the likeliest to turn out partly built.
- No effort estimates were validated by a spike. S/M/L/XL are relative sizes.

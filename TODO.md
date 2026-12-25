# OpenMixer TODO

Tasks and their status live in [GitHub issues](https://github.com/massive-development/openmixer/issues), not in this file. This page maps the stable Todo and experience-track numbers, still used in code, ADRs and specs, to their issues. An issue's state (open or closed) is the source of truth; a closed issue does not mean the listening, hardware or display checks were done.

- Alpha gate: [#128](https://github.com/massive-development/openmixer/issues/128)
- By [milestone](https://github.com/massive-development/openmixer/milestones): alpha, beta, 1.0, 1.x, lighting
- Heatmap, drawn from the issues: ![issue heatmap](https://raw.githubusercontent.com/massive-development/openmixer/badges/issue-heatmap.svg)
- Real hardware checks: [#263](https://github.com/massive-development/openmixer/issues/263). macOS and Windows: [#164](https://github.com/massive-development/openmixer/issues/164)
- Plans and order of work: [ROADMAP.md](https://github.com/massive-development/openmixer/blob/main/ROADMAP.md)

The window is Tauri v2 with a Svelte front end (ADR 0009); GPUI was removed on 2026-11-21.

## Experience track

Runs alongside everything else (ADR 0005). Done means looked at on real music at 1280x800 and the minimum window.

| Item | Subject | Issues |
|---|---|---|
| E1 | Brand and visual design pass | [#205](https://github.com/massive-development/openmixer/issues/205), [#150](https://github.com/massive-development/openmixer/issues/150), [#137](https://github.com/massive-development/openmixer/issues/137) |
| E2 | Waveform that shows phrases | [#151](https://github.com/massive-development/openmixer/issues/151) |
| E2a | Progressive waveform | [#152](https://github.com/massive-development/openmixer/issues/152) |
| E3 | Library as a performance tool | [#206](https://github.com/massive-development/openmixer/issues/206), [#153](https://github.com/massive-development/openmixer/issues/153) |
| E4 | Rotary EQ and channel strip | [#154](https://github.com/massive-development/openmixer/issues/154) |
| E5 | Pads and sampler | [#155](https://github.com/massive-development/openmixer/issues/155) |
| E6 | Real-music review loop | [#139](https://github.com/massive-development/openmixer/issues/139) |
| E7 | Reliability for performance | [#133](https://github.com/massive-development/openmixer/issues/133), [#149](https://github.com/massive-development/openmixer/issues/149) |
| E8 | Second colour scheme | [#163](https://github.com/massive-development/openmixer/issues/163) |
| E9 | Smoothness | [#156](https://github.com/massive-development/openmixer/issues/156), [#137](https://github.com/massive-development/openmixer/issues/137) |
| E10 | Spectrum waveform | [#204](https://github.com/massive-development/openmixer/issues/204), [#137](https://github.com/massive-development/openmixer/issues/137) |

## Todos

| Todo | Subject | Issues |
|---|---|---|
| 1-6 | Repository, workspace, CI, governance, legal, test harness | [#171](https://github.com/massive-development/openmixer/issues/171) |
| 7 | Audio device layer | [#174](https://github.com/massive-development/openmixer/issues/174), [#135](https://github.com/massive-development/openmixer/issues/135) |
| 8 | Deck engine | [#175](https://github.com/massive-development/openmixer/issues/175) |
| 8b | FFmpeg decode fallback | [#162](https://github.com/massive-development/openmixer/issues/162), [#263](https://github.com/massive-development/openmixer/issues/263) |
| 9 | Key-lock time-stretch | [#176](https://github.com/massive-development/openmixer/issues/176) |
| 10 | Mixer | [#177](https://github.com/massive-development/openmixer/issues/177) |
| 10a | Plugin API and loading | [#178](https://github.com/massive-development/openmixer/issues/178), [#161](https://github.com/massive-development/openmixer/issues/161) |
| 11 | FX rack | [#179](https://github.com/massive-development/openmixer/issues/179) |
| 12 | Beat-sync, quantised cue and loop, slip | [#180](https://github.com/massive-development/openmixer/issues/180) |
| 13, 13a | Soak tests | [#133](https://github.com/massive-development/openmixer/issues/133), [#181](https://github.com/massive-development/openmixer/issues/181) |
| 14 | Analysis service and cache | [#183](https://github.com/massive-development/openmixer/issues/183) |
| 15 | BPM and beat grid | [#184](https://github.com/massive-development/openmixer/issues/184) |
| 16 | Key detection | [#185](https://github.com/massive-development/openmixer/issues/185) |
| 17 | Waveform data | [#186](https://github.com/massive-development/openmixer/issues/186) |
| 18 | Onset, energy, structure | [#187](https://github.com/massive-development/openmixer/issues/187) |
| 19 | Stem separation | [#203](https://github.com/massive-development/openmixer/issues/203), [#129](https://github.com/massive-development/openmixer/issues/129), [#130](https://github.com/massive-development/openmixer/issues/130), [#131](https://github.com/massive-development/openmixer/issues/131) |
| 20 | Library schema | [#188](https://github.com/massive-development/openmixer/issues/188) |
| 21 | Metadata ingest and watch folders | [#189](https://github.com/massive-development/openmixer/issues/189), [#153](https://github.com/massive-development/openmixer/issues/153) |
| 22 | iTunes and Rekordbox XML import | [#190](https://github.com/massive-development/openmixer/issues/190) |
| 23 | Search and filter | [#191](https://github.com/massive-development/openmixer/issues/191) |
| 24 | Track prep queue | [#192](https://github.com/massive-development/openmixer/issues/192) |
| 25 | Design tokens and LookAndFeel | [#157](https://github.com/massive-development/openmixer/issues/157), [#136](https://github.com/massive-development/openmixer/issues/136) |
| 25a | Theme loader | [#193](https://github.com/massive-development/openmixer/issues/193) |
| 26, 27 | Main window, deck and mixer widgets | [#136](https://github.com/massive-development/openmixer/issues/136), [#154](https://github.com/massive-development/openmixer/issues/154) |
| 26a | Debug panel (removed) | [#159](https://github.com/massive-development/openmixer/issues/159) |
| 28 | Library browser and app wiring | [#194](https://github.com/massive-development/openmixer/issues/194), [#136](https://github.com/massive-development/openmixer/issues/136) |
| 29 | Automix panel and settings | [#158](https://github.com/massive-development/openmixer/issues/158) |
| 30 | Stem pads | [#195](https://github.com/massive-development/openmixer/issues/195), [#131](https://github.com/massive-development/openmixer/issues/131) |
| 31 | UI verification gate | [#196](https://github.com/massive-development/openmixer/issues/196), [#136](https://github.com/massive-development/openmixer/issues/136) |
| 32, 33 | MIDI input, mapping engine, trace harness | [#182](https://github.com/massive-development/openmixer/issues/182), [#146](https://github.com/massive-development/openmixer/issues/146), [#263](https://github.com/massive-development/openmixer/issues/263) |
| 34 | Controller maps | [#145](https://github.com/massive-development/openmixer/issues/145), [#146](https://github.com/massive-development/openmixer/issues/146) |
| 35 | HID layer | [#143](https://github.com/massive-development/openmixer/issues/143), [#144](https://github.com/massive-development/openmixer/issues/144) |
| 36 | Mapping editor | [#197](https://github.com/massive-development/openmixer/issues/197), [#146](https://github.com/massive-development/openmixer/issues/146) |
| 37 | Stem-aware mixing DSP | [#198](https://github.com/massive-development/openmixer/issues/198), [#131](https://github.com/massive-development/openmixer/issues/131) |
| 38 | Automix transition engine | [#199](https://github.com/massive-development/openmixer/issues/199), [#132](https://github.com/massive-development/openmixer/issues/132) |
| 39 | Stem transitions | [#200](https://github.com/massive-development/openmixer/issues/200), [#132](https://github.com/massive-development/openmixer/issues/132) |
| 40 | 8-pad sampler | [#201](https://github.com/massive-development/openmixer/issues/201), [#147](https://github.com/massive-development/openmixer/issues/147) |
| 41 | Mix recording | [#202](https://github.com/massive-development/openmixer/issues/202), [#148](https://github.com/massive-development/openmixer/issues/148) |
| 42 | Broadcasting | [#165](https://github.com/massive-development/openmixer/issues/165), [#381](https://github.com/massive-development/openmixer/issues/381) |
| 43 | DVS (timecode vinyl) | [#166](https://github.com/massive-development/openmixer/issues/166), [#382](https://github.com/massive-development/openmixer/issues/382), [#383](https://github.com/massive-development/openmixer/issues/383) |
| 44 | Video mixing | [#167](https://github.com/massive-development/openmixer/issues/167), [#384](https://github.com/massive-development/openmixer/issues/384), [#385](https://github.com/massive-development/openmixer/issues/385) |
| 47, 48 | Legal audit, trademark check | [#168](https://github.com/massive-development/openmixer/issues/168) |
| 49, 50 | Packaging, documentation | [#169](https://github.com/massive-development/openmixer/issues/169) |
| 51 | v1.0.0 release | [#170](https://github.com/massive-development/openmixer/issues/170) |
| 52-59, 70, 71 | Live stems (ADR 0010) | [#397](https://github.com/massive-development/openmixer/issues/397), [#131](https://github.com/massive-development/openmixer/issues/131) |
| 60 | Sync modes and leader choice | [#312](https://github.com/massive-development/openmixer/issues/312) |
| 61 | Phase lock and auto-sync | [#313](https://github.com/massive-development/openmixer/issues/313) |
| 62 | FX beat-phase lock | [#314](https://github.com/massive-development/openmixer/issues/314) |
| 63 | Section boundaries and classifier | [#315](https://github.com/massive-development/openmixer/issues/315) |
| 64 | Vocal-activity analyser | [#316](https://github.com/massive-development/openmixer/issues/316) |
| 65 | Traktor importer | [#317](https://github.com/massive-development/openmixer/issues/317) |
| 66 | Serato importer | [#318](https://github.com/massive-development/openmixer/issues/318) |
| 67 | Engine library importer | [#319](https://github.com/massive-development/openmixer/issues/319) |
| 68 | VirtualDJ importer | [#320](https://github.com/massive-development/openmixer/issues/320) |
| 69 | Automix gap list | [#321](https://github.com/massive-development/openmixer/issues/321), [#387](https://github.com/massive-development/openmixer/issues/387), [#388](https://github.com/massive-development/openmixer/issues/388), [#389](https://github.com/massive-development/openmixer/issues/389), [#390](https://github.com/massive-development/openmixer/issues/390) |

## Not yet in an issue

- Todo 19 and live stems: host the model and its manifest (offline and live tiers) ([#130](https://github.com/massive-development/openmixer/issues/130) is closed with this noted as open).
- Live stems: a measurement on a laptop (GPU execution providers are [#391](https://github.com/massive-development/openmixer/issues/391)).

The full text of the former task list is in the history of this file.

# Real-time stem separation: design spike

Status: proposal, 2026-12-04. Read-only spike: no source file was changed. Code paths are relative
to the code repo `openmixer/`. Once accepted, this replaces the non-goal "Real-time stem separation"
in `openmixer-workbench/docs/PROGRESS.md` (Known out-of-scope) and is the "design spike first" that
`ROADMAP.md` (Key Decisions, item 3) asks for. It needs an ADR (new subsystem) and two
`docs/DESIGN_PATTERNS.md` entries (Task 2, Task 4).

Update, 2026-12-04: the owner answered the main questions (7.3) and decided to pursue the plan.
The non-goal is already gone from `PROGRESS.md`. ADR 0010 (`openmixer/docs/adr/0010-real-time-stems.md`,
Proposed) records the decision. The Task 2 pattern entry ("Position-indexed segment window") is in
`docs/DESIGN_PATTERNS.md`; the Task 4 entry is not written yet. Tasks T1 to T8 are Todos 52 to 59 in
`TODO.md`: T1 and T2 built at logic level, T3 in progress, T4 to T8 not started. Nothing below had
been measured until T8 (2026-12-04): section 3.2 now gives the measured values beside the estimates.
Later the same day T3 to T7 were built at logic level and T7 wired live stems into the app; ADR 0010
is Accepted. The UI (section 6, "Not listed") is still open, and nothing has been listened to.

**In one paragraph.** A separation worker in `om-stems` runs the existing htdemucs segment code on
fixed, overlapping segments ahead of the deck, on a grid anchored at frame 0. It writes the raw
segment outputs into a position-indexed `StemWindow`. On the deck's decoder thread, a
`LiveStemReader` wraps a normal `SourceReader`. It combines the window's segments (overlap-add,
fixed per overlap region) with the frames it decodes itself. "Other" is computed as the residual,
so the four buses always sum to the file. Until stems are ready it writes a defined fallback and
crossfades between the two. It produces the same 8-float frames that `load_stems` puts in the ring
today. So the audio thread, `StemMixer`, varispeed and key-lock stay exactly as they are, and rate
and key-lock still apply after separation. The htdemucs full-segment model only keeps up in real
time on a desktop CPU or a GPU (estimated, not measured), so model tiers chosen by a start-up
benchmark are essential.

## 1. The seam in the existing code

### 1.1 What this builds on (checked in the code)

- `crates/om-engine/src/deck.rs`: `Deck::load_stems` (l.168) validates on the control thread and
  hands over through `hand_over` (l.223: sources plus epoch under the `pending` lock). `set_rate`
  (l.335) clamps to `0.0..=MAX_RATE`, so **the engine has no reverse playback today**.
- `crates/om-engine/src/deck/decoder.rs`: `DecoderWorker` owns `reader: Option<SourceReader>` and
  `stems: Option<StemReaders>`. It writes `CHUNK_FRAMES = 2048` frames per pass into the rtrb ring at
  stride 2 or 8 (`can_produce` l.223, `produce_chunk` l.239) and fills loop prefetch slots (l.180).
- `crates/om-engine/src/deck/stems.rs`: `StemReaders::read_frames(from, &mut [[f32; 8]]) -> usize`
  reads by source frame (random access).
- `crates/om-engine/src/deck/playback.rs`: `pull_frame` (l.295) folds 8 floats to 2 with
  `om_dsp::StemMixer::mix_frame` *before* the interpolator, rubato varispeed and key-lock
  (`playback/keylock.rs::next_source_frame` calls `pull_frame`). So rate and key-lock already come
  after the stem stage.
- The ring is `DEFAULT_RING_FRAMES = 1 << 16` frames (1.49 s at 44.1 kHz), allocated at 8 floats.
- `om-stems` depends on `om-engine` (`FileStereoSource` wraps `om_engine::deck::SourceReader`), so
  anything the decoder reads must be defined in `om-engine`.
- `crates/om-stems/src/pipeline.rs` `HtDemucsPipeline::run` is one sequential pass from frame 0.
  The overlap-add state (`acc`, `wsum`) and the stateful `StreamResampler`s carry across segments,
  so it cannot start at segment c. Normalisation is already per segment, which suits streaming.
- `crates/om-stems/src/onnx.rs` `OrtInference`: CPU only (`ort` features `std, download-binaries,
  tls-rustls`), `default_threads()` = half the cores, and `Session::run` blocks.
- Gates: `ModelGate::check` (`om-stems/src/service.rs`) and `StemsHost::model_state`
  (`crates/openmixer/src/stems_host.rs` l.177) already tell "no onnx build", not installed, licence,
  downloading and failed apart.
- App path: `crates/om-ui/src/library/track_loader.rs` (`auto_load_stems`, `start_stems`) sends
  `Command::LoadStems`. The sink in `crates/om-engine/src/stem_control.rs` resolves a `StemSetRef`
  to a directory and calls `Deck::load_stems`.

### 1.2 Types to add or change

| Item | File | Change |
|---|---|---|
| `StemWindow` (pub) | new `om-engine/src/deck/stem_window.rs` | Separated segments keyed by segment index; K slots of `AtomicF32` cells (no `unsafe`, as in `LoopPrefetch`); per-slot tag (segment, generation) and pin count; writer API for `om-stems`; decoder-published `want_frame`, `want_seq`, `direction`, `rate`; `version` counter |
| `LiveStemReader` | new `om-engine/src/deck/live_stems.rs` | Wraps its own `SourceReader` on the track plus `Arc<StemWindow>`; `read_frames(from, &mut [[f32; 8]]) -> usize`, the same contract as `StemReaders`; exposes 4 buses (drums, bass, vocals, other = residual) |
| `StemSource` | `om-engine/src/deck/stems.rs` | `enum { Files(StemReaders), Live(LiveStemReader) }` with `read_frames`; replaces `Option<StemReaders>` in `decoder.rs`, `shared.rs` (`Pending.stems`) and `deck.rs` (`hand_over`) |
| `Deck::load_live_stems(path, Arc<StemWindow>)` | `om-engine/src/deck.rs` | Same contract as `load_stems`: control thread, checks rate and length, `DeckError` leaves the deck as it was, restarts at the current position |
| Lead cap, prefetch refresh | `om-engine/src/deck/decoder.rs` | `can_produce` limits ring depth in live mode (2.4); `service_prefetch` refills a slot that holds fallback frames when `StemWindow::version` moves |
| `LiveStemStatus` | `om-engine/src/deck/shared.rs` | Atomics: state (pending/ready), first fully separated frame after the last reposition, fallback frame count |
| Stem set registry | `om-engine/src/stem_control.rs`, `dj_engine.rs` | Entry becomes `enum { Dir(PathBuf), Live { path, window } }`; `DjEngine::register_live_stem_set`. `Command::LoadStems` itself is unchanged |
| Snapshot | `om-core` `DeckSnapshot` | `stems_live: LiveStemState` (Off, Pending, Ready, Unavailable), following the pull-snapshot pattern |
| `SegmentCore` | new `om-stems/src/segment.rs` | Lifted from `pipeline.rs` l.253-338: normalise, spectrum, infer, finite check, denormalise one segment into reused buffers; `HtDemucsPipeline::run` rebuilt on it |
| `live` module | new `om-stems/src/live/{mod,worker,scheduler,bench,tier,testing}.rs` | `LiveStemService` (one worker thread), scheduler, benchmark, tier choice, `ControlledInference` mock |
| Device | `om-stems/src/onnx.rs` | `OrtInference::load(model, contract, threads, Device)` with CPU fallback |
| Tier metadata | `om-stems/src/manifest.rs` | Optional `tier: { rank, label, stems }` in the manifest JSON; old manifests still parse |
| Preferences | `om-ui/src/preferences.rs` `StemsPrefs` | `live: bool`, `device: auto/cpu/gpu` (data only; any UI is a separate, owner-reviewed task) |
| Host | `openmixer/src/stems_host.rs` | Owns `LiveStemService`, the benchmark state and the reasons live stems are unavailable |

### 1.3 Living alongside `load_stems`

The order on track load in `TrackLoader`:

1. Offline cache hit: `load_stems(dir)` as today (best quality, no compute).
2. Otherwise, live ready: `load_live_stems`.
3. Otherwise: plain, with a status note.

Calling `load_stems` while a deck is in live mode swaps the source through the same `hand_over`
(one seek-sized gap, as today). `clear_stems` leaves either mode. `load` of another track drops the
live source and unregisters the deck from the worker. The ring stride is 8 in both stem modes, so
`Playback`, `StemMixer`, the 8-float prefetch slots and the existing `assert_no_alloc` path
(`om-engine/src/alloc_guard.rs` l.391) are untouched. **No audio-thread code changes.**

## 2. Data flow, threads, buffers, latency

```
file --SourceReader A--> [separation worker, om-stems, 1 per process, normal priority]
        decode segment c (+ resampler margin) -> to model rate -> SegmentCore
        (normalise, STFT, ORT run, iSTFT, denormalise) -> to file rate
        -> StemWindow slot: drums, bass, vocals (6 floats/frame)
file --SourceReader B--> [deck decoder thread, om-engine, existing] LiveStemReader
        mix frames + window -> segment overlap-add (fixed per region) | fallback, crossfades
        -> other = mix - drums - bass - vocals -> 8-float frames -> frame ring (rtrb SPSC)
[audio thread, unchanged] pull_frame -> StemMixer (gain, mute, filter) -> varispeed/key-lock -> out
```

**Threads.**

- **Audio thread:** no new reads.
- **Decoder thread:** reads the window through atomics. It never blocks and never locks. It
  publishes `want_frame`, `want_seq` (bumped on every reposition), `direction` and `rate` to the
  window, and wakes the worker with `Condvar::notify_one` (which takes no lock).
- **Worker:** waits with `wait_timeout(20 ms)`, so a lost wake-up costs at most 20 ms. It owns one
  ORT session per loaded tier and serves every live deck earliest-deadline-first.
- **Control thread:** registers decks and reads status from the snapshot.

**Rules.**

1. **Grid anchored at frame 0.** Segment c covers model frames `[cH, cH+N)`, with
   `H = N - round(N*overlap)`. For htdemucs that is N = 343,980, H = 257,985 (5.85 s) and overlap
   O = 85,995 (1.95 s). The grid maps to file frames by exact rational scaling. Anchoring lets
   back-jumps (hotcue juggling) reuse segments, and sequential output matches the offline pipeline.
2. **Raw segments, combined at read time.** Frame f uses segment `c = f/H` and, in the head
   region `f - cH < O`, also `c-1`. They are weighted by `pipeline.rs::triangular`, so when both are
   present the result equals the offline overlap-add.
3. **Fixed per overlap region.** The reader fixes which segments it combines when it first
   reads into an overlap region, from either side, so reverse reads work too. A segment that
   arrives mid-region never changes the output under the playhead.
4. **Every other change is a crossfade.** Fallback to stems, stems to fallback, one segment to a
   pair: each is a linear crossfade of X = 1,024 frames (23 ms), done by the reader in production
   order. Both sides sum to the same mix, so at unity gains the output cannot change.
5. **Residual at read.** `other = mix - (drums + bass + vocals)`, where `mix` is the frames this
   reader decoded. The buses sum to the played file within float rounding, whatever the model
   returned or how reader A decoded (MP3 seeks can prime differently in two readers). The model's
   own "other" output is dropped.
6. **Fallback (proposal F1, see 7.2).** Where no segment covers f, each bus carries `mix/4`. At
   unity gains the deck plays the original track. A muted stem lowers the level by its quarter
   instead of removing the instrument.
7. **Ring lead.** In fallback the decoder keeps at most `FALLBACK_LEAD = max(8192, 8192*rate)`
   frames in the ring (186 ms at 44.1 kHz), so ready stems reach the ear quickly. With stems it
   fills the normal depth, but never past (ready horizon - X), so it can always crossfade out
   before it runs off a segment.
8. **Loops.** `service_prefetch` refills a prefetch slot that was filled with fallback frames once
   the window covers the loop, so a loop set before the stems were ready gets separated audio.

**Window protocol** (the hazard pattern of `LoopPrefetch`, `deck/prefetch.rs`):

1. The worker picks the unpinned slot farthest from `want_frame`.
2. It stores tag = WRITING (SeqCst) and re-checks pin == 0; if a pin appeared, it picks another
   slot.
3. It writes the cells, then stores tag = (c, generation) with Release and bumps `version`.

The reader loads the tag; if it matches c, it pins the slot and re-loads the tag, and on a mismatch
it unpins and treats segment c as missing.

**Buffer sizes** (per deck, 44.1 kHz file, htdemucs tier):

| Buffer | Size | Memory |
|---|---|---|
| Frame ring (existing) | 65,536 frames x 8 floats | 2 MiB |
| Loop prefetch (existing) | 2 x 65,536 x 8 floats | 4 MiB |
| `StemWindow` | K = 6 slots x 343,980 x 6 floats (K = 4: 33 MB) | 49.5 MB |
| Worker scratch (per process) | segment input, planar mix, `z` 4x2048x336, `zout` 4x4x2048x336, stems | about 70 MB |
| ORT session (per tier) | weights about 170 MB fp32, plus activations | unmeasured |

Why K = 6: segments c-1 and c are being read, c+1 and c+2 are ahead, one slot is being written and
one stays behind for back-jumps and reverse reads.

**Seek latency budget** (gap = time from the seek to stems being audible; T = one inference):

| Step | Budget |
|---|---|
| Seek handshake, fallback audible | as a plain seek today (a few ms) |
| Decoder publishes `want_seq`, worker wakes | under 1 ms (20 ms worst case) |
| Stale in-flight inference | 0 if the run can be stopped (3.1, item 5), else up to T |
| Decode about 8 s and resample in | about 10-40 ms (estimated) |
| STFT + ORT + iSTFT | T |
| Resample out, write 8 MB slot | about 5-20 ms (estimated) |
| Decoder sees the new tag (3 ms idle sleep) | 3 ms or less |
| Fallback ring lead drains | 186 ms or less |
| Crossfade | 23 ms |
| **Total** | **about T + 0.25 s** (2T + 0.25 s without a stop) |

The first segment after a seek is the grid segment containing `p + rate*fs*(T_est + 0.1 s)`, the
playhead's predicted position when the inference ends. Frames before that point stay fallback.

**Throughput.** Each live deck needs one segment per `H/(rate*fs)` seconds of playback:
`D * rate * T <= U * 5.85 s`, with a duty target U = 0.6. For D = 2 decks at rate 1.08 that means
T <= 1.62 s.

## 3. What htdemucs needs for chunked streaming

### 3.1 Changes to the pipeline

1. **Extract `SegmentCore`** from `HtDemucsPipeline::run`, so offline and live share one segment
   path. Existing `tests/pipeline.rs` and the `htdemucs_reference` spectral test must stay green
   and bit-identical.
2. **Random-access input.** `segment_input(reader, c)` decodes the file frames for segment c plus a
   margin. When the file and model rates differ it uses a fresh `StreamResampler` per segment
   (`resample.rs` streams cannot jump); 44.1 kHz files skip resampling.
3. **Output.** Resample each segment back and crop the margins. Map the outputs to buses with
   `contract.stem_order` and drop the model's "other" (rule 5).
4. **Allocations.** `Spectral::forward/inverse` (`spectral.rs`) and `OrtInference::run` allocate a
   `Vec` per call. That is allowed off the audio thread, but it adds jitter, so reuse the buffers.
5. **Stopping a stale run.** ORT runs block. ONNX Runtime has a run-termination flag (`RunOptions`
   in `ort` 2.x). Whether rc.13 has it is not verified: the crate is not in the local cargo
   registry. Without it, a seek during a run costs up to one extra T.
6. **Shorter-segment tiers** need a new export. `tools/export_htdemucs.py` hard-codes
   `SEGMENT = 343980` (l.38). The contract already carries `segment_samples` and `check_io` checks
   it, so a tier is just a manifest.

### 3.2 Can it keep up? (estimated; measured 2026-12-04, see "Measured" below)

Nothing could be measured. This machine has no htdemucs ONNX file, no ONNX Runtime (the `onnx`
feature has never been built here, and `ort` is not in the cargo registry) and no torch to export
one. The machine for Task 8 is an AMD Ryzen 9 7900X (12 cores, 24 threads, AVX-512) with 32 GB.

**Estimate.** This is a hand count from the published architecture, ±2x: time and frequency U-Nets
with 4 layers and 48 base channels, a 5-layer cross-transformer at the bottleneck, about 42 M
parameters (about 170 MB fp32).

| Part | Cost per 7.8 s segment |
|---|---|
| Convolutional encoders and decoders | about 30 GMAC |
| Transformer projections and feed-forward (about 4,000 tokens: 2,688 frequency + 1,344 time) | about 35 GMAC |
| Transformer attention | about 30 GMAC |
| **Total** | **about 100 GMAC = 200 GFLOP** |

With 25% overlap that is about 34 GFLOP per second of output at rate 1.

| Case | Effective throughput needed |
|---|---|
| 1 deck, rate 1.0, U = 0.6 | about 57 GFLOP/s |
| 2 decks, rate 1.08 | about 123 GFLOP/s |
| 4 decks, rate 1.08 | about 250 GFLOP/s |
| Seek gap 2 s or less | 115 GFLOP/s or more (T <= 1.75 s) |
| Seek gap 1 s or less | 270 GFLOP/s or more (T <= 0.75 s) |

**Assumption:** fp32 ORT on CPU reaches 10-25% of peak FMA throughput on conv and attention
graphs. On that basis:

| Hardware | Effective | T per segment | Verdict |
|---|---|---|---|
| This 7900X, 6 threads | 85-210 GFLOP/s | about 1-2.4 s | 1 deck works; 2 decks borderline; seek gap 1.3-2.7 s |
| 4-core laptop (AVX2), 2 threads | 20-55 GFLOP/s | about 4-10 s | Not real time, even for one deck |
| Discrete GPU | 2 TFLOP/s or more | about 0.1 s | Fine for 4 decks; seek gap about 0.35 s |

**Measured (T8, 2026-12-04).** The estimates above are kept as written. Machine: the 7900X
(12 cores, 24 threads), 32 GB, under WSL2 (Linux 6.18); release build, ONNX Runtime 1.28.0 through
`ort` 2.0.0-rc.13, CPU, fp32. Model: htdemucs exported with `tools/export_htdemucs.py` (sha256
`ffef760f...`, the file `htdemucs_reference.rs` pins; that test passes against it). T is the median
of 5 runs of one segment of the benchmark signal after a warm-up
(`om-stems/tests/live_bench.rs::segment_time_per_thread_count`).

| Threads | T, 7.8 s segment | Cores busy | T per second of output (T/H) | Duty, 2 decks at 1.08 |
|---|---|---|---|---|
| 1 | 3.12 s | 1.0 | 0.53 | 1.15 |
| 4 | 1.27 s | 3.3 | 0.22 | 0.47 |
| 6 | 1.13 s | 4.3 | 0.19 | 0.42 |
| 8 | 1.03 s | 5.2 | 0.18 | 0.38 |
| 12 (default, half the threads) | 1.02 s | 6.7 | 0.17 | 0.37 |

- **Against the estimate:** at 6 threads, measured 1.13 s against the estimated 1-2.4 s: inside the
  band, at its fast end (0.66 of the band's middle, 1.7 s). If the hand count of 200 GFLOP per
  segment holds, that is about 177 GFLOP/s effective (estimate 85-210). Past 8 threads T hardly
  drops but the worker burns 1.5 more cores.
- **Throughput:** 2 decks at 1.08 need T <= 1.62 s (duty U = 0.6): met from 4 threads up. 4 decks
  at 1.08 are not (duty 0.74 at 12 threads).
- **Seek gap (M1, 12 threads, 20 seeks each, rate 1.0 and 1.08):** one deck P50 1.24 s, P95 1.30 s
  (estimate for 6 threads: 1.3-2.7 s). Two decks seeking at the same moment: P95 2.24 s, the
  second deck waiting one T, as section 7.1 expected. Stale runs were stopped (18 of 20 seeks
  stopped a run), so a seek costs about T + 0.2 s, not 2T.
- **Half segment** (export `--segment 171990`, 3.9 s, H = 2.92 s): T 0.47-0.56 s (4-12 threads), T/H
  0.16-0.19, so the same cost per second of output and half the gap: P50 0.70 s, P95 0.73 s; two
  decks seeking together P95 1.21 s. Its separation quality is not measured or heard.
- **Memory:** a running full-model session holds about 4.9 GB resident (0.24-0.46 GB after load,
  the rest on the first run), not the "hundreds of MB" guessed in 7.1. The half-segment session
  holds about 2.0-2.3 GB. Measured breakdown (Todo 70, `live-stems-measurements.md` "Memory"): weights 160 MiB
  (0.46 GB loaded); at most 0.55 GB of intermediate tensors alive at once in the graph's order
  (the peak is the frequency self-attention, 220 MiB for its scores and 220 MiB for their softmax
  at 2,688 tokens and 8 heads), about 0.95 GB as ONNX Runtime executes it; the rest is the CPU
  arena, which grows by doubling and keeps everything (2.2 GB), plus the memory pattern's own
  block from the second run (2.3 GB). With the memory pattern off (now the default, same T and
  output) a running session holds 3.5 GB (half segment 1.3 GB). Arena shrinkage after each run
  brings it to 0.6 GB between runs but makes every run about 0.25 s slower (the 2 GB working set is
  faulted in again), so it stays an option. The live service drops its session after 30 s with
  nothing to separate (about 0.5 s to wake) and the offline service drops its own when its queue
  is empty: two live decks playing with offline idle hold 3.8 GB (7.7 GB before), 0.3 GB asleep.
  fp16 weights or int8 quantisation would save at most about 0.1 GB: activations, not weights,
  are the cost.
- **Laptop:** not measured (no laptop or GPU here). One thread of this CPU takes 3.1 s per segment;
  the laptop verdict above stays an estimate.

Shorter segments cut the seek gap roughly in proportion to their length but not the cost per
second, so a lighter model is the laptop tier. They do cut memory (1.3 GB against 3.5 GB per
running session), so the half-segment tier is also the tier for machines with less than 16 GB. **Conclusion:** full-segment htdemucs is a
desktop-CPU or GPU tier. A cheaper tier and the benchmark gate are needed before live stems can
default to on.

## 4. Benchmark and tier selection

### Tiers

A tier is one manifest with `tier.rank` (higher is better quality). Candidates (owner, 7.2):

- Tier A: htdemucs at 7.8 s segments. Tier B: htdemucs exported at a shorter segment (quality loss
  unmeasured).
- Tier C: a light model, possibly 2-stem (vocals + residual into `other`, drums and bass silent),
  if a suitably licensed one exists.

Every tier is downloaded through the existing licence-gated `ModelInstaller`. Nothing is bundled.

### Benchmark (`om-stems/src/live/bench.rs`)

**Runs on:** the worker thread itself, with the live thread count and device. It starts after
start-up when live stems are on, a tier is installed and no deck is playing.

**Per tier, highest rank first:**

1. Build the session (record `load_ms`).
2. Run one warm-up inference, which also smoke-tests the device. Output must be finite.
3. Run 3 timed inferences of exactly the tier's `segment_samples` on the deterministic signal of
   `tests/htdemucs_reference.rs` (LCG plus sines). T = the median.

**Selection (pure `select_tier(&[BenchResult], &Policy)`):**

- A tier passes when `D * r_max * T <= U * H_seconds` **and** `T + 0.25 s <= G_max`. The first
  passing tier wins and lower tiers are skipped (bounded start-up cost; overall cap 30 s).
- If none passes both, take the fastest that passes throughput and report its expected gap;
  otherwise `Unavailable(TooSlow { best_ms })`.
- Proposed policy defaults: D = 2, r_max = 1.08, U = 0.6, G_max = 2.0 s (owner, 7.2).

**Cache:** `<model dir>/live-bench.json`, keyed by (model sha256, device, threads, ort version, app
version). It is re-run when the key changes or on an explicit re-test.

**Runtime check:** if the window lead goes negative for 3 segments in a row, the tier is marked
degraded for the session and a `warn!` is logged. The next track load takes the next tier.
Benchmarks taken at start-up are optimistic on laptops (thermal throttling, other apps).

### Compute device

- `StemsPrefs.device` takes `auto`, `cpu` or `gpu`.
- `gpu` registers the platform execution provider (CUDA on Linux and Windows, DirectML on Windows,
  CoreML on macOS) behind off-by-default cargo features `onnx-cuda`, `onnx-directml`,
  `onnx-coreml`. Registration fails loudly instead of silently.
- **Fallback to CPU:** any failure (feature not built, provider registration, session build, run
  error, non-finite warm-up output) rebuilds the session on CPU. It logs once:
  `tracing::warn!(requested = ?device, error = %e, "live stems: device unavailable, using CPU")`
  (at `info!` for `auto`). It records `DeviceFallback { requested, reason }` for `StemsHost`, and
  benchmarks again on CPU (different cache key).
- ORT may quietly place unsupported nodes on CPU; log the providers in use if `ort` exposes them.

### Degrading cleanly

`LiveStemsState` is `Off`, `Benchmarking`, `Ready { tier, device, t_ms }` or
`Unavailable(NoOnnxBuild | ModelNotInstalled | LicenceNotAccepted | TooSlow | LoadFailed)`.
In every state except `Ready` the deck loads plain or cached stems, and no live object is built.
Nothing downloads outside the installer. No path panics.

## 5. Acceptance metrics and test plan

| # | Metric | Target | How |
|---|---|---|---|
| M1 | **Seek-to-stems gap** (from the block where the seek takes effect to the first block at or after `LiveStemStatus.first_full_frame`, in device time) | Mock with latency L, 1 deck: P95 <= L + 300 ms. Real model: reported, target G_max | 20 scripted seeks at rates 1.0 and 1.08, L = 50, 500 and 1500 ms; P50 and P95 printed |
| M2 | Steady-state fallback frames | 0 after the first gap, for D decks at r_max, when `D*r*L <= U*H` | Count from `LiveStemStatus` |
| M3 | Sum back to the original | `max \|sum of buses - played mix\|` <= 1e-6 in every state | Reader test over seeks and crossfades |
| M4 | Transparent at unity | Live deck output = plain render within 1e-4, through seeks, loops, fallback and transitions | Same bar as the existing file-stem test |
| M5 | No hard switches | Composition weights change by at most 1/X per frame | Test-only trace hook in the reader |
| M6 | Real-time safety | `assert_no_alloc` over `DjEngine::process` with a live deck; `soak_short_with_live_stems` with 0 underruns, 0 non-finite samples and the existing xrun budget | `alloc_guard.rs`, `om-audio/tests/soak.rs` |
| M7 | Memory and duty | Window 50 MB or less per deck (K = 6, 44.1 kHz); worker duty 60% or less of its budget | Size assertion; worker counters |
| M8 | Degradation | Every `Unavailable` reason leads to plain playback and a reason; nothing downloads; no panic | `StemsHost` tests, as in `stems_host.rs` today |
| M9 | Device fallback | Forced failure leads to a CPU session, one `warn!`, and a recorded status | Injected failing session factory; captured tracing |
| M10 | Random access | Descending reads equal ascending reads in separated regions; the scheduler fills behind when direction < 0 | Window and scheduler unit tests |

**Mock separator.** `ControlledInference` (`om-stems/src/live/testing.rs`, behind
`cfg(any(test, feature = "test-support"))`) implements `StemInference`. Its output is a
deterministic split with fixed gains, like `GainFake` in `tests/pipeline.rs`, plus a tiny
per-segment marker on drums so tests can tell which segment fed a frame. It has two latency modes:

- `Gate`: each run waits until the test releases it. Deterministic; nothing sleeps to synchronise
  (CONTRIBUTING rule).
- `Delay(d)`: emulates compute for the gap and soak runs. The test still waits with
  `om_testing::wait::wait_until`.

**Test layers.** All headless on the mock device. The long timing runs are `#[ignore]`d and go to
the weekly job.

- **`om-engine` units (no threads):** window tag, pin and evict, with stale-tag rejection; reader
  overlap-add equals the offline overlap-add; fixed regions; crossfades; residual; fallback;
  reverse reads.
- **`om-stems` units:**
  - `SegmentCore` equivalence: each segment's input and output match the sequential run.
  - Scheduler: deadline order, predicted first segment, reverse direction.
  - `select_tier` tables.
  - Manifest tier JSON round trip.
- **Integration:** `om-engine/tests/live_stems.rs` (deck, window and an in-test worker) and
  `om-stems/tests/live.rs` (real `LiveStemService` with `ControlledInference`: M1, M2, M10).
- **Real model, ignored:** `om-stems/tests/live_bench.rs` (`--features onnx`,
  `OPENMIXER_HTDEMUCS_MODEL=...`) prints `load_ms`, median T, real-time factor, implied gap and the
  chosen tier.

## 6. Implementation tasks (in order)

| # | Task | Tier | Depends on | Verification |
|---|---|---|---|---|
| T1 | Extract `SegmentCore` and random-access segment input (`om-stems/src/pipeline.rs`, new `segment.rs`, per-segment helper in `resample.rs`) | Careful | none | `cargo test -p om-stems`: pipeline and `htdemucs_reference` tests unchanged and green, plus the new equivalence test; the `onnx` CI job |
| T2 | `StemWindow` and `LiveStemReader` logic: slot protocol, read-time overlap-add, fixed regions, crossfade state machine, residual, fallback F1; `DESIGN_PATTERNS.md` entry "position-indexed segment window" | Fable | none (parallel with T1) | `cargo test -p om-engine stem_window live_stems` (M3, M4, M5, M10 at unit level); 2-thread stress test of the protocol |
| T3 | Decoder integration: `StemSource`, `Pending`, `hand_over`, `Deck::load_live_stems`, lead cap, prefetch refresh, `LiveStemStatus`, registry enum and `register_live_stem_set`, `DeckSnapshot` field | Careful | T2 | Existing stem deck tests green; new `om-engine/tests/live_stems.rs` (M4 through seeks and loops); `alloc_guard` live variant (M6); `cargo test -p om-engine -p om-core` |
| T4 | Live worker: `LiveStemService`, deadline-first scheduler across decks, predicted first segment, stale runs (stopped where `ort` allows), `ControlledInference`; `DESIGN_PATTERNS.md` entry | Heavy | T1, T3 | `cargo test -p om-stems --test live` (M1, M2, M10); `soak_short_with_live_stems` (M6) |
| T5 | Benchmark, tier choice, manifest tiers: `bench.rs`, `tier.rs`, `live-bench.json`, runtime downgrade | Medium | T1 | `cargo test -p om-stems`: fake latencies give the expected picks; JSON round trip |
| T6 | Compute device: `Device`, `OrtInference::load(.., device)`, execution-provider features, logged CPU fallback | Careful | T5 | Injected failure test (M9); `cargo check -p om-stems --features onnx`, and each provider feature where its toolchain exists |
| T7 | App wiring and docs: `StemsHost` states and reasons, `StemsPrefs` data, `TrackLoader` order (1.3), live behaviour behind `--mock-stems` (Gate mode, short delay), ADR, `docs/features/stems.md`, `PROGRESS.md` (remove the non-goal), `ROADMAP.md` | Medium | T3-T6 | `cargo test --workspace`, fmt, clippy, deny (one cargo at a time, per the WSL rule); `cargo run -p openmixer -- --headless --smoke` (M8) |
| T8 | Real-model measurement: `--segment` option in `tools/export_htdemucs.py`, tier exports, ignored `live_bench` and gap runs on the 7900X (and a laptop or GPU if available), results in `PROGRESS.md`, policy defaults from data. **Needs the owner's go-ahead: downloads torch and weights** | Medium | T4-T6 | Printed T, real-time factor and gap P50/P95 recorded |

**Not listed: the UI** (stems-pending indicator, live toggle, device picker). It needs an owner UI
decision and a screenshot review.

## 7. Risks and open questions

### 7.1 Risks

- **CPU contention.** ORT on half the cores, next to the audio thread (memory bandwidth, SMT
  siblings), can cause xruns. Measure it in a soak with the real model on a device. A GPU is the
  comfortable path.
- **Unmeasured cost.** Every throughput figure in 3.2 is an estimate (±2x). The laptop verdict
  could be wrong in either direction until T8.
- **Stale inference.** `ort` rc.13 can stop a run: `RunOptions::terminate` (T4 checked it in the
  crate source). `OrtInference` runs every segment with one `RunOptions`, and the live worker's
  watcher thread terminates a run once its segment is stale; a run that finishes anyway is
  dropped. How soon ONNX Runtime honours the flag inside a long node (htdemucs attention) is
  unmeasured, and a terminated run's cost is not yet seen on a real session (the tests use
  `ControlledInference`, which stops at once). Until T8 measures it, assume a seek during
  inference can still cost part of one extra T.
- **Sound differs from prepared stems.** The first segment after a seek has no left neighbour, so
  its first 1.95 s differs from offline output. The residual "other" carries the other stems'
  artefacts. So live stems sound slightly different from prepared stems.
- **Memory.** About 50 MB per deck for the window, plus one session for every deck. Measured
  (T8 and Todo 70): the full model's session holds 3.5 GB while it is in use (4.9 GB before the
  memory pattern was turned off), the half-segment one 1.3 GB; attention at 2,688 tokens is
  0.44 GB of that, the rest is the CPU arena keeping a run's working set. A run peaks at
  2.6-2.9 GB in every fp32 CPU configuration measured. The session is dropped after 30 s with
  nothing to separate, and the offline session when its queue is empty, but an offline job
  running beside live decks still doubles memory and CPU: T7 should hold offline jobs while a
  live deck separates and pick the tier by memory as well as speed.
- **One session serialises decks.** Two decks seeking at once double the second deck's gap.
- **No reverse transport.** The engine has no reverse playback. The window and reader are random
  access and tested backwards, but end-to-end reverse waits for a reverse transport feature.
- **Product promise.** `StemsPrefs` documents "loading a track never starts a separation on its
  own". Live stems break that promise, so it is an owner decision.
- **Packaging.** GPU execution providers add large runtime libraries (CUDA). `ort` is a pinned
  release candidate, and `download-binaries` versus `load-dynamic` is still open ("Open Decision 3" in the `om-stems/Cargo.toml` comment).
- **Licences.** Every tier must be a permissively licensed, downloaded model. The training-data
  caveat in `HTDEMUCS_LICENSE_TEXT` applies to live output too.

### 7.2 Questions for the owner

1. **Fallback policy:** F1 (recommended) puts `mix/4` on each bus, with no audio-thread change.
   F2 puts the whole mix on the residual bus (muting "other" silences the deck while stems are
   pending). F3 bypasses at unity whatever the stem controls; it needs a ninth float per frame
   (+25% ring and prefetch memory) and a `StemMixer` change.
2. **Default and promise:** live stems on or off by default, and whether live separation may start
   on track load.
3. **Targets:** P95 seek gap per device class (proposed 2 s CPU, 0.5 s GPU), and the policy values
   D, r_max and U used to pick tiers.
4. **Tiers to host:** htdemucs full, an htdemucs short-segment export, a light or 2-stem model?
   Who hosts the manifests?
5. **GPU providers:** which to ship (CUDA, DirectML, CoreML), given the packaging size.
6. **Offline consistency:** should the offline pipeline also use residual-last (a cache version
   bump), so prepared and live stems match?
7. **Saving live results:** should a track separated end to end live be written to the offline
   cache?
8. **Memory:** the window budget per deck (K = 4 or 6), and the maximum number of live decks.
9. **Reverse playback:** in scope for the engine now, or only kept possible?
10. **Stem count:** keep 4 buses (2-stem models map to vocals + residual), or generalise
    `STEM_COUNT` for 6-stem models?

### 7.3 Owner decisions (2026-12-04)

- **Q1 fallback: F1** (quarter mix per bus, no audio-thread change).
- **Q2 default: on by default, starts at load.** This breaks the `StemsPrefs` promise that loading
  never starts a separation. T7 must change that promise in the docs and preferences, and keep a
  setting to turn live stems off. Offline auto-prepare stays as it is.
- **Q9 reverse: keep it possible, not built.**
- **Q5 GPU: CPU only first.** Keep the device setting and logged CPU fallback in the design;
  GPU providers come after T8 measures the CPU.
- **Q3, Q4, Q6, Q7, Q8, Q10: open.** Proposed defaults stand until answered (P95 gap 2 s CPU;
  htdemucs full and a short-segment export; offline pipeline unchanged; live results not saved;
  window K = 4 with at most 2 live decks; 4 buses).
- **Consequence of on-by-default:** the unmeasured CPU cost matters more. T8 (needs the owner's
  go-ahead to download torch and weights) should run before T7 makes live stems the default.

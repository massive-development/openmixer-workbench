# Live stems: measurements (Todos 59 and 70)

Moved from `docs/PROGRESS.md` when it became a pointer page. Measured 2026-12-04.

## Measured with the real model (Todo 59, 2026-12-04)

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

## Memory (Todo 70, 2026-12-04)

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


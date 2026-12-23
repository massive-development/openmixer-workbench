# Wave 8 Pro Surface Implementation Plan (2026-12-23)

**Goal:** implement the remaining Wave 8 items: Broadcasting (Todo 42 / #165), DVS timecode vinyl (Todo 43 / #166), and Video mixing (Todo 44 / #167), at the same logic + view + headless-test level as the existing recording implementation.

**Constraints:** clean-room (no other DJ product's code, names or assets); no unsafe in workspace crates; audio thread never allocates/locks/blocks; permissive or already-allowed licences; settings/persisted state validated; docs updated in the same PR; PR only (never push to main); work on `feat/wave8-pro-surface` cut from `main`; all builds via `~/.local/openmixer-dev/tools/om-dev` (one cargo process at a time, `CAP:none` on subagent dispatches, at most two subagents active).

## Architecture

- **`om-broadcast`**: final-master tap → preallocated `rtrb` ring → worker thread → streaming Ogg Opus encoder (`opus-pure`, pure Rust) with sample-rate conversion (`rubato`) → clean-room Icecast-compatible HTTP(S) source client (plain TCP / rustls, Basic auth, headers, status handling, redacted errors). Status atomics mirror `om-engine::recorder`. App namespace `broadcast.*`, prefs, settings page, header status/button.
- **`om-dvs`**: clean-room OpenMixer timecode v1 (left pilot + right position tone, frequency encodes absolute vinyl position; speed from pilot ratio), Hilbert/quadrature phase-frequency decoder, calibration analyser with the required diagnostics/hints, modes absolute/relative/internal/thru, remaining vinyl time, input ring + decoder/controller worker. App namespace `dvs.*`, prefs, settings page with live diagnostics, cpal input capture path + mockable service.
- **`om-video`**: RGBA frame mix engine synced to deck position, two video decks (A/B) blended by crossfader; sources: synthetic/test pattern, PNG still/image sequence (pure Rust `png`), and container video via external `ffmpeg` subprocess (rawvideo, same safety rules as `decode_ffmpeg.rs`); PNG preview encoder. App namespace `video.*`, prefs, settings page with live preview, service ticked from the control loop.

## Tasks (subagent-driven)

1. **Foundation:** workspace members + workspace deps + minimal crate skeletons; `cargo check`; commit.
2. **`om-broadcast` core:** tap/ring, resampling, Opus/Ogg encoding, HTTP(S) source client, status, comprehensive tests (`alloc_guard`, local mock Icecast server, decode-back, TLS config compile); commit.
3. **`om-dvs` core:** signal generator/decoder, calibration diagnostics/hints, modes/controller, input ring; tests for speeds/positions/swaps/noise/each diagnostic; commit.
4. **`om-video` core:** frame/mixer/sync math, PNG/sequence source, ffmpeg subprocess source with fake-binary tests, PNG preview; tests; commit.
5. **Integration — broadcast:** `om-core` ids/state/snapshot, engine tap, `openmixer` service/composition, prefs, settings page model/DTO/commands, web page + header status, docs, tests, screenshot check; commit.
6. **Integration — DVS:** `om-core` ids/state, `om-audio` input stream, app DVS service/worker + deck control mapping, prefs, settings page/live diagnostics DTO/web page, docs, tests, screenshot check; commit.
7. **Integration — video:** `om-core` ids/state, app video service/control-loop tick, prefs, settings page/live preview DTO/web page, docs, tests, screenshot check; commit.
8. **Verification + docs + PR:** workspace tests, fmt, clippy, deny, frontend tests/check, headless smoke; update `ROADMAP.md`, `TODO.md`/`PROGRESS.md`, GitHub issues; open PR with required sections; merge once green.

## Verification bar

- Each crate: unit/integration tests pass, including real-time/allocation guards where a tap exists.
- Integration: relevant crate tests + `om-ui-tauri` + `openmixer` tests, Vitest + svelte-check, headless smoke; screenshots inspected for UI changes.
- Final: `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo deny check`, workspace tests (or documented exceptions), PR opened/merged per repo rules.

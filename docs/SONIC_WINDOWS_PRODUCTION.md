# Sonic Switch 2 — Windows production plan

> Status: planning and initial repository audit. No Windows build, gameplay compatibility, or release has been verified for this fork yet.
>
> Working branch: `sonic-switch-2` (created from `nx2` at `42783bc7dcb82d8d2bbcd16e8d386d820858f23d` on 2026-12-11).
>
> Scope: **Windows x64 production**. Do not remove inherited cross-platform code merely to reduce the supported distribution targets.

## Project baseline

This fork currently inherits the **Lichii** emulator: an experimental C++ Nintendo Switch and Switch 2 emulator descended from Eglantine, Eden, yuzu, and Sudachi. The main Qt GUI is under `src/lichii`; the project is configured through CMake, with CPU, GPU, input, audio, and other emulation subsystems in `src/`. The current upstream executable and data-directory naming are still `lichii.exe` and `%APPDATA%\\lichii`. Renaming them requires a separate, carefully tested migration.

The default `nx2` branch is the reference baseline. Preserve its history and license notices. This branch is where Windows-specific work belongs.

### Code areas

| Area | Source paths | Initial focus |
| --- | --- | --- |
| App GUI | `src/lichii`, `src/qt_common` | startup, settings, file selection, responsiveness, diagnostics |
| CPU and guest memory | `src/core`, `src/dynarmic` | correctness, synchronization, crash reproducibility |
| Graphics | `src/video_core`, `src/shader_recompiler` | Vulkan capability validation, shader correctness, resource lifetime |
| Controllers | `src/hid_core`, `src/input_common` | SDL3 devices, hotplug, mappings, reconnect |
| Audio | `src/audio_core` | output device changes, underruns, synchronization |
| Build and packaging | `CMakeLists.txt`, `CMakeModules`, `.github/workflows`, `tools/windows` | repeatable builds, dependency pinning, distributable artifacts |
| Tests | `src/tests`, `tests`, `tools/nx2` | regression and synthetic test coverage |

## Phase 0 — establish a trustworthy Windows baseline

- [ ] Inspect and document the full Windows dependency/toolchain matrix and distinguish MSVC from clang-cl.
- [ ] Configure and compile **Windows x64 Release** from a clean checkout, using the existing Windows CI path as the initial reference.
- [ ] Run CTest and other relevant repository tests; record failures and environment details.
- [ ] Verify runtime dependencies and first GUI launch on clean Windows 11 hardware/VM.
- [ ] Confirm build artifacts include all required DLLs, Qt plugins, assets, license notices, and third-party acknowledgements.
- [ ] Compare existing Windows CI results with the actual produced artifacts; CI presence alone is not proof of success.
- [ ] Capture a baseline with commit SHA, toolchain versions, OS, CPU, GPU, driver, command line, log snippets (redacted), and reproducible test results.

**Gate:** reproducible Windows build + test results documented before invasive refactoring.

## Phase 1 — Windows reliability and release engineering

- [ ] Add a focused Windows x64 CI workflow scoped to this development branch, retaining existing tests and security checks.
- [ ] Identify and remove inherited build/docs inconsistencies that affect Windows (for example outdated Eglantine executable paths and contradictory Qt build instructions).
- [ ] Make distribution layout deterministic and verify startup without a developer PATH or SDK.
- [ ] Add reproducible staging and archive checks; consider installer only after portable archives work reliably.
- [ ] Establish crash handling, sensitive-data-safe diagnostics, build metadata, and clear support instructions.
- [ ] Test profile migration and existing saves/settings without altering source profiles by default.
- [ ] Add release provenance and hashes. Consider Windows signing when certificates and a safe signing workflow are available.

## Phase 2 — correctness and real-world compatibility

- [ ] Test emulator startup/shutdown, game discovery, application launch and stop, configuration reload, and save isolation.
- [ ] Build hardware coverage for AMD, NVIDIA, and Intel GPUs with documented Vulkan driver requirements.
- [ ] Verify controller mappings, hotplug/reconnect, audio output changes, fullscreen, DPI scaling, and multi-monitor behavior.
- [ ] Triage reproducible GPU/CPU synchronization crashes with tests before attempting optimization.
- [ ] Use only permitted, user-supplied test material. Never bundle proprietary firmware, keys, commercial game files, or downloads to circumvent protections.

## Phase 3 — measured optimization

- [ ] Record baseline CPU/GPU frame time, shader compilation, memory footprint, and relevant emulator counters.
- [ ] Review the existing NX2 GPU front/back split implementation and its synchronization assumptions before modifying it.
- [ ] Improve one verified bottleneck per change, with A/B tests and regression coverage.
- [ ] Keep correctness, reproducibility, and graceful failure ahead of frame-rate claims.

## Phase 4 — production release gates

- [ ] Automated Windows build and relevant unit/integration tests pass.
- [ ] Clean-machine smoke tests pass on a supported Windows x64 configuration.
- [ ] No known blocker-class crash, data-loss regression, leaked secret, or uncontrolled updater behavior.
- [ ] Licensing, third-party notices, source availability, release checksums, and attribution validated.
- [ ] Clearly documented compatibility limits and no unsupported performance/feature guarantees.

## Engineering rules

1. **Only commit Windows-targeted changes to `sonic-switch-2`.** Leave `nx2` untouched unless separately approved.
2. Keep changes scoped, reversible, and testable; prefer small diffs and explicit regression tests.
3. Do not delete Linux/macOS/Android source wholesale: much of the emulator core is shared and removing it may introduce subtle regressions.
4. Distinguish documentation/static review, CI checks, compile/link success, Windows GUI smoke tests, and game execution testing.
5. Avoid unsafe auto-downloads and never include copyrighted system files or decryption keys.
6. Preserve upstream GPL and per-file SPDX attribution. Any later rebrand must retain applicable attribution.
7. Do not publish a release or merge to the default branch without an explicit decision.

## Immediate next implementation step

Inspect the Windows clang-cl job in `.github/workflows/build-check.yml`, determine its exact configuration and artifact layout, and introduce an isolated, branch-scoped Windows verification workflow only after validating those requirements. Fix baseline build failures before undertaking large-scale changes.

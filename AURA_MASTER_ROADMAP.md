# AURA master roadmap

AURA is the Android AI assistant in this repository (application id
`com.aether.app`, version 3.0 / versionCode 42). The codebase is the mature
Aether 4.1 feature set, so the roadmap is ordered by verification and
reliability, not by greenfield feature work.

## Priority 1 — First verified APK

- [x] Provision a build toolchain: JDK 21, Android SDK platform 37.0,
      build-tools 37.0.0, NDK 27.2.12479018, CMake 3.22.1, glslc, Ninja.
- [x] Run `./gradlew :app:assembleDebug` and capture the complete log.
- [x] Fix the Kotlin compiler OOM (raise daemon heap for the 15 GB VM).
- [x] Fix the missing Ninja dependency for the nested Vulkan shader build.
- [x] Complete the arm64-v8a / x86_64 native build and package the APK.
- [x] Verify the APK with `aapt2 dump badging` / `apkanalyzer` and record its
      size, version and signature.

## Priority 2 — Stability and core correctness

- [x] Run `:app:testDebugUnitTest`; record pass/fail counts (2,598/2,598).
- [x] Fix the four known ambient-git-directory test failures called out in
      `.github/workflows/ci.yml` without changing app behaviour.
- [x] Triage any other unit-test failures (found and fixed one real
      workspace-walk bug).
- [x] Smoke-check the debug APK manifest (permissions, services, assistant
      role, backup rules). All components are declared and guarded.

## Priority 3 — Memory, providers, routing, offline models

- [x] Audit universal memory, memory folders/triggers and memory receipts
      against their test coverage (recorded in `AURA_FEATURE_AUDIT.md`).
- [x] Audit provider fallback and model routing policies for regressions
      (`AetherProvider`, `FallbackPolicy` and 40 `llm` test classes).
- [x] Audit local model download/import and GPU runtime packaging against
      the `local` test suite and the native libraries in the APK.

## Priority 4 — Autonomy, progress, resume, multi-agent

- [x] Audit goals, checkpoints, automation recovery and subagent lifecycle
      against `agent` and `automation` test coverage.
- [ ] Verify task resumption paths after process death on a device (blocked:
      no device or emulator in this environment).

## Priority 5 — Browser, files, skills/plugins, scheduling, assistant

- [x] Audit browser tools, file tools, skills/plugins/MCP, reminders,
      automations and the system-assistant integration; evidence is in
      `AURA_FEATURE_AUDIT.md`.
- [x] Verify approval gates around destructive actions by source review and
      the trust/permission tests.

## Priority 6 — Test, document, release readiness

- [x] Expand unit coverage for the highest-risk paths (workspace-walk
      regression test added).
- [x] Keep `AURA_PROGRESS.md`, `AURA_BUILD_STATUS.md`, `AURA_TEST_RESULTS.md`
      and `AURA_BLOCKERS.md` current.
- [x] Prepare a release build and document signing requirements
      (`app-release.apk`, R8, debug key for local alpha only).

## Remaining work

- Device or emulator verification of install, assistant role, wireless ADB
  pairing, update installation and process-death resumption.
- Triage the 2,510 Android lint errors recorded in `AURA_FEATURE_AUDIT.md`;
  most are a new Compose resource-read rule and `NewApi` false positives.
- ~~Publish the local commits.~~ Done: `origin/aura` is at `e9483430`.

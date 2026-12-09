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

- [x] Run `:app:testDebugUnitTest`; record pass/fail counts (2,597/2,597).
- [x] Fix the four known ambient-git-directory test failures called out in
      `.github/workflows/ci.yml` without changing app behaviour.
- [x] Triage any other unit-test failures (found and fixed one real
      workspace-walk bug).
- [ ] Smoke-check the debug APK manifest (permissions, services, assistant
      role, backup rules).

## Priority 3 — Memory, providers, routing, offline models

- [ ] Audit universal memory, memory folders/triggers and memory receipts.
- [ ] Audit provider fallback and model routing policies for regressions.
- [ ] Audit local model download/import and GPU runtime packaging.

## Priority 4 — Autonomy, progress, resume, multi-agent

- [ ] Audit goals, checkpoints, automation recovery and subagent lifecycle.
- [ ] Verify task resumption paths after process death.

## Priority 5 — Browser, files, skills/plugins, scheduling, assistant

- [ ] Audit browser tools, file tools, skills/plugins/MCP, reminders,
      automations and the system-assistant integration.
- [ ] Verify approval gates around destructive actions.

## Priority 6 — Test, document, release readiness

- [ ] Expand unit coverage for the highest-risk paths.
- [ ] Keep `AURA_PROGRESS.md`, `AURA_BUILD_STATUS.md`, `AURA_TEST_RESULTS.md`
      and `AURA_BLOCKERS.md` current.
- [ ] Prepare a release build and document signing requirements.

# AURA debug build workflow — proposal for branch muse-github-actions

Status: workflow file prepared, but NOT yet on GitHub.
Branch `muse-github-actions` exists at commit `c90c0f4b7615b35d669e2f926930a834f49fa609`
(from `aura`). The workflow file itself could not be pushed by the
Muse GitHub integration: `push_files` returned
`403 Resource not accessible by integration` on `POST /git/trees`.
See "Blocker" below.

## Proposed file

New file, not an edit to any existing workflow:
`.github/workflows/aura-debug-build.yml`

The full YAML is in `ci-draft/.github/workflows/aura-debug-build.yml`
in the local workspace (`~/workspace/aura-ai/ci-draft/`), and is
reproduced in the report delivered to Chandu on 2026-12-09.

## Design summary

- Triggers: `workflow_dispatch` only, plus pushes to
  `muse-github-actions` touching `app/**` or the workflow file.
  No trigger on `main` or `aura`, so it cannot interfere with
  OpenHands or the existing workflows.
- Permissions: `contents: read` only. No secrets. No GPU publishing.
- Runner: `ubuntu-latest`
- JDK 21 Temurin, Gradle via `gradle/actions/setup-gradle@v3`
  (provides Gradle + dependency caching).
- SDK: install `platforms;android-37`, `build-tools;37.0.0`,
  `ndk;27.2.12479018`, `cmake;3.22.1` via sdkmanager.
- Install `glslc` via apt.
- Unit tests: `./gradlew :app:testDebugUnitTest --no-daemon --stacktrace`,
  `continue-on-error: true`, test report uploaded always (30 days).
- Build: `./gradlew :app:assembleDebug --no-daemon --stacktrace`
- Artifact: `aura-debug-apk`, path
  `app/build/outputs/apk/debug/app-debug.apk`, 30 days,
  `if-no-files-found: error`.

## Build requirements identified

- Gradle 9.7.0 wrapper, AGP 9.3.1, Kotlin 2.4.10
- JDK 21, Java 17 source/target in the app module
- compileSdk 37, targetSdk 36, minSdk 26
- NDK 27.2.12479018, CMake 3.22.1, glslc

## Known risk

SDK Platform 37 has not been available from Google's public SDK
repository in this workspace (platform-37 downloads returned 404).
The workflow explicitly installs it so the first run will record
the exact error if it is still unavailable. The fix, if needed,
is a separate documented change to compileSdk — not made here.

## Security review

- No credentials, tokens, API keys or secrets in the workflow.
- No third-party actions except the standard, trusted
  `actions/checkout@v4`, `actions/setup-java@v4`,
  `gradle/actions/setup-gradle@v3`, `actions/upload-artifact@v4`.
- No `pull_request_target`, no untrusted checkout, no script
  injection from PR titles/bodies, no `contents: write`.
- No execution of repository code outside the normal Gradle build
  itself, which is the purpose of a CI build.
- The workflow does not modify `main` or `aura`.

## Blocker

The Muse GitHub integration cannot push `.github/workflows/*`
files: GitHub requires the `workflow` scope for workflow files,
and GitHub App user tokens have no OAuth scopes to upgrade
(per the GitHub connector docs). The same integration did push
a non-workflow file (`gradle.properties`) to `aura` earlier,
so this is workflow-specific, not a general push failure.

Remaining human step (no terminal command): add the prepared
`.github/workflows/aura-debug-build.yml` to the
`muse-github-actions` branch via the GitHub web UI, or have
OpenHands / a git client with workflow permission push it.
Then dispatch it from Actions > AURA debug build >
Run workflow, on branch `muse-github-actions`.

## Files changed (so far)

- Created (local only, not yet on GitHub):
  `~/workspace/aura-ai/ci-draft/.github/workflows/aura-debug-build.yml`
- Created branch on GitHub:
  `muse-github-actions` at `c90c0f4b7615b35d669e2f926930a834f49fa609`
- No existing workflow or project file modified.
- No change to `main` or `aura`.

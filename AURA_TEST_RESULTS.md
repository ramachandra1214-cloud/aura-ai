# AURA test results

## Unit tests — 2026-12-09

Command: `./gradlew :app:testDebugUnitTest --no-daemon --console=plain`

| Run | Tests | Failures | Errors | Skipped |
| --- | --- | --- | --- | --- |
| Before fixes | 2,597 | 5 | 0 | 0 |
| After fixes | 2,598 | 0 | 0 | 0 |

370 test classes plus the new workspace-walk regression test. Full report: `app/build/reports/tests/testDebugUnitTest`.

### Failures and fixes

1. **`UpdateInstallPolicyTest`** — the test still named `Sanuu7/Aether` as the
   trusted release repository, while `UpdateInstallPolicy` and
   `UpdateManager` use `aether-aiagent/aether`. Test updated to the current
   repository; the security rule itself was not loosened.
2. **`GitCommandTest` x2, `ProjectOverviewTest`** — test temp folders lived in
   `app/build/tmp`, inside this git checkout, so `git rev-parse` found the
   AURA repository and reported branch `aura-dev` instead of "no repository".
   The unit-test `java.io.tmpdir` now points at
   `<gradle user home>/aether-unit-tests`, outside the checkout.
3. **`UnboundedFileFsTest`** — this exposed a real bug. `FileFs.walk` and
   `UnboundedFileFs.walk` passed the workspace-relative `relPath` to
   `WorkspaceIgnore.shouldSkip`. For paths outside the workspace (Full access)
   `relPath` is absolute, so ignored names in ancestor folders (`.gradle`,
   `build`, `target`, ...) filtered out every file in the walked tree. The
   filter now relativizes against the walked directory, so ignore rules apply
   only below that directory.

## Build verification

Debug APK builds and is verified. See `AURA_BUILD_STATUS.md`.

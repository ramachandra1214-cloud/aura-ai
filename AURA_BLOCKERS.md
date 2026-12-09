# AURA blockers

## Resolved in this session

| Blocker | Resolution |
| --- | --- |
| No JDK, Android SDK or NDK in the VM | Installed JDK 21, SDK platform 37.0, build-tools 37.0.0, NDK 27.2.12479018, CMake 3.22.1 |
| Kotlin compiler OOM at 1.5 GB | Raised daemon heaps; low-memory profile kept in `gradle.properties.lowmem` |
| Nested Vulkan shader CMake could not find Ninja | Installed `ninja-build` 1.12.1 and added the SDK CMake bin to `PATH` |
| `glslc` missing | Installed `glslc` (shaderc 2025.2-1) |

## Open

| Blocker | Impact | Workaround |
| --- | --- | --- |
| No physical Android device or emulator attached | Cannot install or runtime-test the APK | Build and static verification only until a device is available |
| GitHub OAuth `GITHUB_CLIENT_ID` not configured | Device-flow sign-in is unavailable; token sign-in still works | Build without the client id; no secret is embedded |
| `GITHUB_TOKEN` has read-only access | `git push` to `aura-dev` returns 403; the GitHub API returns "Resource not accessible by integration" | Work is committed locally on `aura-dev`. Grant the token Contents: write (or push the branch from an authorized account) to publish. |

The only user action currently needed is granting the GitHub token write access
so the `aura-dev` branch can be pushed. All build and test work continues
locally without it.

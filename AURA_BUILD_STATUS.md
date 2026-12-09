# AURA build status

Last updated: 2026-12-09 (session 1)

## Environment

| Item | Value |
| --- | --- |
| OS | Debian 13 (trixie), 4 cores |
| RAM | 15 GiB |
| JDK | OpenJDK 21.0.13.1 |
| Gradle | 9.7.0 (wrapper) |
| AGP | 9.3.1 |
| Kotlin | 2.4.10 |
| compileSdk | 37 (`platforms;android-37.0`) |
| build-tools | 37.0.0 (AGP also installed 36.0.0) |
| NDK | 27.2.12479018 |
| CMake | 3.22.1 |
| Ninja | 1.12.1 (system) |
| glslc | shaderc 2025.2-1 |
| SDK path | `/opt/android-sdk` (`local.properties`, gitignored) |

## Build attempts

### Attempt 1 — 2026-12-09

Command:

```
./gradlew :app:assembleDebug --no-daemon --stacktrace --console=plain
```

Result: **FAILED** after 11m 5s at `:app:compileDebugKotlin`.

```
e: java.lang.OutOfMemoryError: GC overhead limit exceeded
   at org.jetbrains.kotlin.codegen.inline.InlineCodegenUtilsKt.getNodeText
...
> Not enough memory to run compilation. Try to increase it via 'gradle.properties':
    kotlin.daemon.jvmargs=-Xmx<size>
```

Cause: the checked-in `gradle.properties` carried 1.5 GB Gradle / 1.5 GB
Kotlin daemons, tuned for a 7.8 GB VM. This VM has 15 GB.

Fix: `gradle.properties` now uses `-Xmx3g` (Gradle) and `-Xmx6g` (Kotlin).
The old low-memory values are preserved in `gradle.properties.lowmem`.

### Attempt 2 — 2026-12-09

Result: Kotlin, Java, KSP and resource tasks **passed**. **FAILED** at
`:app:buildCMakeDebug[arm64-v8a]` after 4m 6s.

```
CMake Error: CMake was unable to find a build program corresponding to "Ninja".
CMAKE_MAKE_PROGRAM is not set.
```

Cause: llama.cpp's Vulkan shader generator runs a nested CMake configure on the
host. It finds Ninja through `PATH`; the Android SDK ships Ninja inside
`cmake/3.22.1/bin`, which was not on `PATH`.

Fix: installed `ninja-build` 1.12.1 (same as GitHub's ubuntu runners) and added
the SDK CMake bin directory to `PATH`. No application code changed.

### Attempt 3 — 2026-12-09 — SUCCESS

Command (same Gradle task, with the SDK CMake bin on `PATH`):

```
./gradlew :app:assembleDebug --no-daemon --stacktrace --console=plain
```

Result: **BUILD SUCCESSFUL in 15m 26s** (50 actionable tasks: 39 executed,
11 up-to-date). Full log: `/tmp/build3.log` in the build VM.

All four ABIs were built: arm64-v8a and x86_64 contain llama.cpp, ggml and
MTMD; armeabi-v7a and x86 use the unavailable stubs, as designed.

## Artifact

| Field | Value |
| --- | --- |
| Path | `app/build/outputs/apk/debug/app-debug.apk` |
| Size | 152,657,523 bytes (145.6 MiB) — final build after the unit-test fixes |
| SHA-256 | `ac3c47a0db902ad783af3d7bf23ca3904c08c8904f9e88103960b238d308db80` |
| Package | `com.aether.app.debug` |
| Version | 3.0 (versionCode 42) |
| minSdk / targetSdk | 26 / 36 |
| compileSdk | 37 |
| Signature | APK Signature Scheme v2, Android Debug certificate |

The first successful build (before the workspace-walk fix) was 152,139,903
bytes with SHA-256 `b1882f598ecb37156aa8eb101de0afb27021ce008a78cb42f390ccd687de1a9c`.
The current artifact above was rebuilt after the code change and re-verified.

Verification performed with `aapt2 dump badging`, `apkanalyzer apk summary`,
`apkanalyzer apk file-size`, `apksigner verify --print-certs --verbose` and
`unzip -l` (native libraries present for all four ABIs).


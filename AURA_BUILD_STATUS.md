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

## Published prerelease

- Release: https://github.com/ramachandra1214-cloud/aura-ai/releases/tag/v3.0
- Debug asset: https://github.com/ramachandra1214-cloud/aura-ai/releases/download/v3.0/AURA-3.0-debug.apk
- Release asset: https://github.com/ramachandra1214-cloud/aura-ai/releases/download/v3.0/AURA-3.0-release-testkey.apk
- Checksums: https://github.com/ramachandra1214-cloud/aura-ai/releases/download/v3.0/SHA256SUMS.txt

GitHub reports the same SHA-256 digests as the local files. The release is
marked as a prerelease and the release APK is signed with the debug key.

## Artifacts

### Debug APK (installable alongside a release build)

| Field | Value |
| --- | --- |
| Path | `app/build/outputs/apk/debug/app-debug.apk` |
| Size | 164,403,605 bytes (156.8 MiB) |
| SHA-256 | `43eedc94dbd8bf0b964fa336b6832268fad2c2dd5d496372013bdd5752db3d15` |
| Package | `com.aether.app.debug` |
| Version | 3.0 (versionCode 42) |
| minSdk / targetSdk | 26 / 36 |
| compileSdk | 37 |
| Signature | APK Signature Scheme v2, Android Debug certificate |
| Alignment | `zipalign -c 4` passes |

### Release APK (R8 minified, signed with the debug key for local alpha use)

| Field | Value |
| --- | --- |
| Path | `app/build/outputs/apk/release/app-release.apk` |
| Size | 113,021,358 bytes (107.8 MiB) |
| SHA-256 | `0a1cb436a48fbcc0b4760ea5d1aed3d60bcd5e8e7191f4908120637256f2426e` |
| Package | `com.aether.app` |
| Version | 3.0 (versionCode 42) |
| minSdk / targetSdk | 26 / 36 |
| compileSdk | 37 |
| Signature | APK Signature Scheme v2, Android Debug certificate |
| Alignment | `zipalign -c 4` passes |

`assembleRelease` completed in 20m 34s after building the RelWithDebInfo native
libraries for all four ABIs and running R8. The release APK is not Play-ready
because it uses the debug signing key; that is the checked-in local-alpha
configuration.

Earlier builds during this session were 152,139,903 bytes
(`b1882f59...`) and 152,657,523 bytes (`ac3c47a0...`). They were replaced after
the workspace-walk fix and the lint-driven string fixes.

Verification performed with `aapt2 dump badging`, `apkanalyzer apk summary`,
`apkanalyzer apk file-size`, `apksigner verify --print-certs`, `zipalign -c 4`
and `unzip -l` (44 native libraries, present for all four ABIs).


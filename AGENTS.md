# AURA / Aether build notes

Android app in `app/` (Kotlin, Compose, KSP, Room, native llama.cpp/ggml and
KleidiAI). Application id `com.aether.app`; debug builds use
`com.aether.app.debug`.

## Toolchain

JDK 21, Android SDK platform 37.0, build-tools 37.0.0, NDK 27.2.12479018,
CMake 3.22.1, `ninja-build` and `glslc`. `local.properties` must contain
`sdk.dir=/opt/android-sdk` on this VM.

```bash
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64
export ANDROID_HOME=/opt/android-sdk ANDROID_SDK_ROOT=/opt/android-sdk
export PATH=$JAVA_HOME/bin:/opt/android-sdk/cmdline-tools/latest/bin:/opt/android-sdk/platform-tools:/opt/android-sdk/cmake/3.22.1/bin:$PATH
```

## Build and test

```bash
./gradlew :app:testDebugUnitTest --no-daemon --console=plain
./gradlew :app:assembleDebug --no-daemon --console=plain
./gradlew :app:assembleRelease --no-daemon --console=plain
```

The debug APK is `app/build/outputs/apk/debug/app-debug.apk`. The release APK
is signed with the debug key by the checked-in local-alpha config. Native code
is built for arm64-v8a, armeabi-v7a, x86 and x86_64; the release build compiles
RelWithDebInfo and takes about 20 minutes on four cores.

`gradle.properties` raises the Gradle and Kotlin heaps for a 15 GB VM. The old
low-memory values are in `gradle.properties.lowmem`.

## Test gotchas

- Unit-test `java.io.tmpdir` is set to `<gradle user home>/aether-unit-tests`
  in `app/build.gradle.kts`. It must stay outside the checkout, or git-based
  tests discover this repository and fail.
- `WorkspaceIgnore.shouldSkip` must be given a path relative to the walked
  directory. Passing an absolute path filters files because ancestor folders
  such as `.gradle` or `build` look like ignored directories.
- `UpdateManager` and `UpdateInstallPolicy` trust `aether-aiagent/aether`
  release assets. Keep the test fixtures on that repository.

## Status documents

`AURA_MASTER_ROADMAP.md`, `AURA_BUILD_STATUS.md`, `AURA_PROGRESS.md`,
`AURA_TEST_RESULTS.md`, `AURA_FEATURE_AUDIT.md` and `AURA_BLOCKERS.md` record
verified build, test and audit results.

# AURA feature audit

Date: 2026-12-09

This audit maps the planned AURA capabilities to the code and tests that
implement them in this repository. It is based on source inspection, the
2,597-test unit suite, the built debug APK, and Android lint. It does not claim
device testing: no Android device or emulator is attached.

## Verdict

Every capability listed for AURA is present in the codebase. No planned feature
is missing. Two defects were found during verification and fixed:

1. Unit tests could not isolate themselves from this git checkout.
2. `FileFs.walk` / `UnboundedFileFs.walk` applied ignore rules to ancestor
   folders, so Full access walks under `build`, `.gradle` or similar returned no
   files.

## Capability matrix

| Planned capability | Implementation | Test evidence | Status |
| --- | --- | --- | --- |
| Chat and voice conversations | `ui/chat`, `agent`, `llm`, Live Mode and voice packages | `agent` 44 test classes, `llm` 40, `ui/chat` 23, `assistant` 2 | Implemented |
| Persistent long-term memory | Memory store, folders, triggers, `remember`/`recall` tools | `MemoryToolsTest`, `MemoryNotesTest`, `MemoryTopicsTest`, `ProjectMemoryTest` | Implemented |
| Free online AI providers | `AetherProvider` (Kilo catalog, Pollinations fallback), keyless mode | `AetherProviderTest`, `AetherCatalogTest`, `AetherFreeLimitTest` | Implemented |
| Offline and on-device models | `local` package, GGUF/safetensors import, llama.cpp JNI, KleidiAI | `local` 14 test classes, native `libllama.so` in all 4 ABIs | Implemented |
| Intelligent model/provider selection | Model catalog, fallback chains, reasoning levels, 9Router | `FallbackProviderTest`, `ModelCatalogTest`, `ModelReasoningTest`, `NineRouter*Test` | Implemented |
| Autonomous multi-step planning | Agent engine, goals, subagents, plan mode | `GoalJudgeTest`, `SubagentRunsTest`, `LiveCodeTest`, `AutoCompactionTest` | Implemented |
| Progress, checkpoints, resumption | `CheckpointStore`, run manager, task pill, retry policy | `TaskControlTest`, `StreamRetrierTest`, `RetryPolicyTest`, `RunFollowUpsTest` | Implemented |
| Browser research and interaction | `browser` package and `browser_*` tools | `BrowserToolsTest`, `BrowserToolActivityTest`, `PageLoadTrackerTest` | Implemented |
| Files and document management | `workspace`, `ui/files`, SAF, FTP/SFTP, editor | `workspace` 10 test classes, `ui/files` 10, `FileToolsTest`, `SafPathResolverTest` | Implemented |
| Skills, plugins and MCP | `skills`, `plugins`, `tools/mcp` | `SkillStoreTest`, `PluginManagerTest`, `McpTest`, `McpRemoteTest` | Implemented |
| Specialized agents and delegation | Subagent configuration, models and runs | `SubagentConfigurationTest`, `SubagentModelResolverTest`, `SubagentRunsTest` | Implemented |
| Scheduling, reminders, background work | `automation`, `reminders`, WorkManager jobs | `AutomationScheduleTest`, `AutomationRecoveryTest`, `ReminderTest` | Implemented |
| Android assistant integration | `assistant` voice-interaction services and overlay | `AssistantCheckTest`, `ScreenTextTest`; manifest services present | Implemented |
| User approval for sensitive actions | Permission modes, remembered grants, notification actions | `RememberedGrantsTest`, `ToolFailurePolicyTest`, `WorkspaceTrustTest` | Implemented |
| Backup and restore | `.aetherbackup` chat archive and settings backup | `ChatBackup` tests under `data`, `MemoryBackup` | Implemented |
| GitHub, SSH, terminal and device access | `github`, `workspace/SshFs`, terminal emulator, Shizuku/Wireless ADB/root | `github` 4 test classes, `GitCommandTest`, `TerminalEmulatorTest`, `ShizukuAgentStatusTest` | Implemented |

## Build and test evidence

- Debug APK: `app/build/outputs/apk/debug/app-debug.apk`
  - 164,403,605 bytes
  - SHA-256 `43eedc94dbd8bf0b964fa336b6832268fad2c2dd5d496372013bdd5752db3d15`
  - package `com.aether.app.debug`, versionCode 42, versionName 3.0
  - minSdk 26, targetSdk 36, compileSdk 37
  - v2 debug signature verified
  - 44 native libraries, including `libllama.so`, `libggml.so` and
    `libaether_local.so` for arm64-v8a, armeabi-v7a, x86 and x86_64
- Release APK: `app/build/outputs/apk/release/app-release.apk`
  - 113,021,358 bytes, R8 minified and resource-shrunk
  - SHA-256 `0a1cb436a48fbcc0b4760ea5d1aed3d60bcd5e8e7191f4908120637256f2426e`
  - package `com.aether.app`, versionCode 42, versionName 3.0
  - debug signing key (checked-in local-alpha configuration)
- Unit tests: 2,598 tests in 370 classes, 0 failures, 0 errors, 0 skipped.

## Android lint audit

`:app:lintDebug` completed the analysis and wrote
`app/build/reports/lint-results-debug.{html,txt,xml,sarif}`. It reports 2,510
errors, 1,546 warnings and 9 hints. The errors were triaged by category:

| Count | Check | Assessment |
| --- | --- | --- |
| 2,311 | `LocalContextGetResourceValueCall` | Compose code reads resources through `LocalContext.current`. This is a new lint rule; it affects 2,311 call sites and is a configuration-refresh concern, not a crash. Not changed in this pass. |
| 127 | `StringFormatMatches` | All are extra-argument or `%s`-with-int cases. None has fewer arguments than the format string, so none can throw `MissingFormatArgumentException`. |
| 41 | `NewApi` | Calls are behind `SDK_INT` checks, or are `@RequiresApi` classes used only on supported versions. One unguarded construction remains: `WirelessAdbManager` in `AetherApp`. It only reads preferences at construction and is never used for privileged work below Android 11, but the annotation is broader than the actual API use. |
| 10 | `WrongConstant` | The haptic primitive constants are local copies of the platform values (1, 2, 4, 5, 6, 7, 8) and are correct. Lint cannot see the platform `@IntDef` through the local constants. |
| 5 | `NonObservableLocale`, `StateFlowValueCalledInComposition`, `FlowOperatorInvokedInComposition` | Compose state/locale observations worth a follow-up, not build blockers. |
| 3 | `SuspiciousIndentation` | Formatting only; the Kotlin is valid and the branches are correct. |
| 3 | `StringFormatInvalid` | `auto_compact_detail` contains an unescaped `80%` in the Indonesian, Vietnamese and Malay translations. The string is displayed without formatting, so it does not crash today. |
| 1 each | `RestrictedApi`, `ByteOrderMark`, `LocalContextConfigurationRead` | `Shizuku.getServerPatchVersion` is intentionally used through the Shizuku integration; one source file contains a BOM; one resource read bypasses configuration awareness. |

Lint is not part of the successful build gate in this repository, and the build
does not fail because of it. The report is kept for follow-up work rather than
suppressed with a baseline.

## Recommended follow-ups

1. Guard `WirelessAdbManager` construction by `Build.VERSION.SDK_INT >= 30` or
   narrow its `@RequiresApi` annotation to the methods that need Android 11.
2. Replace `LocalContext.current` resource reads with `LocalResources.current`
   or `stringResource` in new Compose code, and migrate old call sites
   incrementally.
3. ~~Change the three `auto_compact_detail` translations from `80%` to a
   spelled form.~~ Done in this session (`80 persen`, `80 phần trăm`,
   `80 peratus`), along with the chart `%s` argument.
4. Add device or emulator tests for assistant role selection, wireless ADB
   pairing and APK installation. These cannot run in the current environment.

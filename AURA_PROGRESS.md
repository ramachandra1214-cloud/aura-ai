# AURA progress

## 2026-12-09 — session 1

### Repository state

- Branch: `aura`, one squashed commit (`c90c0f4`), working tree clean at start.
- The project is the complete Aether 4.1 Android app (~169k Kotlin lines,
  765 Kotlin files, native llama.cpp/Vulkan code).
- No previous build artifacts or audit files existed in the checkout.

### Completed

1. Provisioned the missing toolchain in a VM that had no JDK, SDK or NDK.
2. Reproduced the first real build failure: Kotlin daemon OOM.
3. Raised Gradle/Kotlin heap for the 15 GB VM and preserved the old
   low-memory profile in `gradle.properties.lowmem`.
4. Reproduced the second real failure: nested Vulkan shader CMake could not
   find Ninja. Installed Ninja and added the SDK CMake bin to `PATH`.
5. Completed the third build: **BUILD SUCCESSFUL in 15m 26s**, producing a
   152 MB debug APK for all four ABIs.
6. Verified the APK package/version/size and v2 debug signature.

### Feature audit (initial)

The required capabilities already have concrete implementations:

| Capability | Main code |
| --- | --- |
| Voice and text conversations | `assistant/`, `agent/LiveMode.kt`, voice provider code |
| Persistent memory | `data/Memory*.kt`, `agent/MemoryNotes.kt` |
| Free online providers | `llm/AetherProvider.kt`, provider catalogue |
| On-device models | `local/`, `cpp/local_model.cpp` |
| Model/provider routing | `llm/FallbackPolicy.kt`, `router/` |
| Autonomous planning | `agent/AgentEngine.kt`, goals/judge |
| Checkpoints and resume | `data/CheckpointStore.kt`, `automation/AutomationRecovery.kt` |
| Browser research | `browser/`, `tools/BrowserTools.kt` |
| Files and documents | `tools/FileTools.kt`, `workspace/` |
| Skills, plugins, MCP | `skills/`, `plugins/`, MCP tooling |
| Subagents | subagent tools and UI |
| Scheduling/reminders | `automation/`, `reminders/` |
| Android assistant role | `assistant/AetherAssistantService.kt` |
| Approval gates | permission modes, change review, trust dialog |
| Backup/restore | `data/ChatBackup*.kt`, `data/MemoryBackup.kt` |

The next audit step is to verify these paths with tests and builds rather than
reimplement them.

### Unit tests and fixes

- Ran `:app:testDebugUnitTest`: 2,597 tests, 5 failures, 0 errors.
- Fixed the stale update-repository assertion in `UpdateInstallPolicyTest`.
- Moved unit-test temp files out of the checkout (they made `git rev-parse`
  find the AURA repository), fixing three ambient-git tests.
- Fixed a real `walk` bug: ignore rules were applied to absolute ancestor
  paths in Full access, so a walked folder under `build` or `.gradle` returned
  no files. Both `FileFs.walk` and `UnboundedFileFs.walk` now relativize
  against the walked directory.
- Re-ran the full suite: **2,597 tests, 0 failures, 0 errors**.
- Rebuilt the debug APK: 152,657,523 bytes, SHA-256
  `ac3c47a0db902ad783af3d7bf23ca3904c08c8904f9e88103960b238d308db80`,
  v2 debug signature verified.

### Next actions

1. Continue the feature audit and fix verified defects.
2. Add regression coverage for the workspace-walk fix.

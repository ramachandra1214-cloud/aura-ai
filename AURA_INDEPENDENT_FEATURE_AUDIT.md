# AURA — Independent Feature Completeness Audit

**Date:** 2026-12-09
**Auditor:** Muse, independent, read-only
**Revision audited:** GitHub `aura` branch, head
`c90c0f4b7615b35d669e2f926930a834f49fa609`
(content = Aether 3.0 `1217dae` + one `gradle.properties`
low-memory change only)
**OpenHands changes:** NOT yet pushed to GitHub. The `aura`
head is unchanged since 12:46 EST today. This audit is based
on that older revision. If OpenHands has unpushed unit-test
fixes or a rebuild, they are not covered here.
**Method:** code-presence audit only. Nothing in this report
claims a feature works on a real phone. No APK exists yet,
no unit tests have been run successfully in this workspace,
and no CI run has completed. No source was modified.

Status key: **Implemented** = code present, not tested on a
phone · **Partial** = core present, a named capability missing
· **Placeholder** = UI / stub / declines by design
· **Missing** = no code found for the AURA requirement

## Summary

Aether 3.0 is a strong code base, not a finished AURA.
Most Milestone 3 agent machinery is present in code.
All six AURA-specific gaps are Missing. The first APK,
real-phone testing, and the rebrand are still ahead.

| Area | Status |
|---|---|
| Persistent memory | Partial |
| Offline AI / local models | Partial |
| Provider routing / fallback | Partial |
| Autonomous execution | Partial |
| Browser / web research | Partial |
| File management | Implemented |
| Voice | Partial |
| MCP / plugins | Partial |
| Scheduling / reminders | Implemented |
| Android integration / dedicated device | Partial |
| Home screen / launcher | Missing |
| Job workflow | Missing |
| Documents (.docx/.xlsx) | Missing |
| Voice activation / hotword | Missing |
| Launch on boot (AURA) | Missing |
| Rebrand to AURA AI | Missing |
| Signed release APK | Missing |

## 1. Persistent memory — Partial

Files: `data/db/Database.kt`, `data/MemoryRepository.kt`,
`data/MemoryGraph.kt`, `data/MemoryPolicy.kt`,
`data/MemoryOrganization.kt`, `data/MemoryBackup.kt`,
`agent/MemoryNotes.kt`, `agent/MemoryTopics.kt`,
`tools/UniversalMemoryTools.kt`, `data/ChatSearch.kt`

What exists: Room-backed memory folders, triggers, pin /
edit / delete / consolidate, memory tools for the agent,
chat search, backup/restore of memory.
Limitations: retrieval is keyword / structured, not
semantic — no embeddings or vector search found. No
deduplication or expiry policy was verified. Memory is
conflated in places with chat history; a fact's source
and user-approval state are not uniformly surfaced.
Tests: no per-feature test result available; CI treats
unit tests as informational (`continue-on-error`).
Priority: after first APK, add retrieval ranking tests,
deduplication, and a visible memory review / delete UI.

## 2. Offline AI / local models — Partial

Files: local GGUF native C++ (`libaether_local.so`),
`local/LocalModelManager.kt`, model import / routing code

What exists: local GGUF inference on-device, model
import, local-first routing in principle.
Limitations: local model is not bundled — it must be
downloaded / imported separately, and no model has been
verified in this workspace. If the NDK is absent the
build configures without native code (with a warning)
and local chat drops. No local/offline Whisper.
Tests: none run.
Priority: verify one small GGUF model end-to-end on a
real phone after the first APK; document import steps.

## 3. Provider routing / fallback — Partial

Files: `llm/Llm.kt`, `llm/FallbackPolicy.kt`,
`llm/FallbackProvider.kt`, `llm/AetherProvider.kt`,
`llm/KaminetProvider.kt`, `llm/OpenAiCompatProvider.kt`,
`llm/AnthropicProvider.kt`, `llm/GeminiProvider.kt`,
`llm/ModelCatalog.kt`, `llm/ModelCapabilities.kt`,
`router/NineRouterManager.kt`, `router/NineRouterControl.kt`,
`data/ProviderRepository.kt`,
`agent/SubagentModelResolver.kt`

What exists: multiple providers, a built-in free provider
(Kaminet, bundled key), OpenAI-compatible / Anthropic /
Gemini providers, fallback policy, model catalog and
capabilities, subagent model resolution.
Limitations: routing is rule / error based, not
latency-, cost- or capability-scored per task. No
verified health checks or per-task routing policy.
The built-in provider depends on a third-party pool.
Keys are user-supplied; no key is in the repo.
Tests: none run.
Priority: add a small routing decision test suite
(local first, then free, then paid only if configured),
and a provider health / offline check.

## 4. Autonomous execution — Partial

Files: `agent/AgentEngine.kt`, `agent/GoalJudge.kt`,
`agent/RunManager.kt`, `agent/TodoStore.kt`,
`agent/TaskControl.kt`, `agent/SubagentRuns.kt`,
`data/CheckpointStore.kt`, `agent/RunCompletionStore.kt`

What exists: `/goal` loop, PLAN execution, subagents,
task resume / checkpoints / undo, foreground
`AgentService`, persistent task storage, progress
reporting, approval workflow, error recovery hooks.
Limitations: a run ends on process death
(`RunManager`); resume is checkpoint-based, not
guaranteed. No real-phone verification of long
tasks, pause / stop / resume, or recovery.
Tests: none run.
Priority: first APK, then a real-phone long-task test:
start, background, kill, resume, and check the
completion summary and source links.

## 5. Browser / web research — Partial

Files: web research providers (10 API providers:
Brave, Tavily, Serper, Linkup, Exa, Jina, LangSearch,
SerpApi, Firecrawl, Marginalia), keyless
DuckDuckGo / Bing / Brave / Google scraping,
browser automation tools, `PdfTextExtractor`

What exists: multi-provider search with citations,
PDF reading, browser automation, multi-page research
in design.
Limitations: keyless scraping is sometimes blocked;
API providers need keys. No verified multi-source
research run with saved source links and evidence
in this workspace.
Tests: none run.
Priority: after first APK, run one multi-source
research task on the phone and check citations,
PDF handling, and fallback when a provider fails.

## 6. File management — Implemented (code present)

Files: file / workspace tools, editor / diff / undo,
`data/WorkspaceFileHistory.kt`, `data/ImageStore.kt`,
`data/storage/StorageManager.kt`

What exists: workspace file tools, edit with diff
and undo, file history, storage management.
Limitations: untested on a real phone; no AURA
file-organisation workflow (sort / rename / archive
by instruction) beyond the generic tools.
Tests: none run.
Priority: verify file edit / undo and a file
organisation task on the phone.

## 7. Voice — Partial

Files: `data/audio/VoiceGateway.kt`,
`data/audio/GroqWhisperClient.kt`,
`data/audio/EdgeTtsClient.kt`,
`data/audio/OpenAiAudioClient.kt`,
`data/audio/DeepgramVoiceClient.kt`,
`data/audio/ElevenLabsClient.kt`,
`ui/chat/VoiceInput.kt`

What exists: voice input via Android SpeechRecognizer,
TTS, Groq Whisper, Edge / OpenAI / ElevenLabs /
Deepgram clients, push-to-talk.
Limitations: no local / offline Whisper / whisper.cpp;
offline voice depends on the phone's system
recogniser / TTS. No hotword (see §14).
Tests: none run.
Priority: verify push-to-talk voice in and out on
the phone; decide local Whisper scope later.

## 8. MCP / plugins — Partial

Files: MCP stdio / HTTP / SSE clients, 23 bundled
skills, plugin loading

What exists: MCP support, bundled skills, plugins.
Limitations: MCP stdio spawns local processes —
trust / approval boundary needs care. MCP
Filesystem / Memory / Git / Fetch were vetted in
docs as ready after the APK, not tested. MCP
SQLite is archived — use Room instead.
Tests: none run.
Priority: test MCP Filesystem and Memory only,
read-only first, with approvals on.

## 9. Scheduling / reminders — Implemented (code present)

Files: scheduling / reminders / alarms,
`ReminderReceiver`, `data/BgProcessStore.kt`

What exists: scheduled tasks, reminders, alarms,
boot rescheduling of reminders.
Limitations: untested on a real phone; doze / battery
optimisation behaviour unknown.
Tests: none run.
Priority: verify a reminder survives reboot on the phone.

## 10. Android integration / dedicated device — Partial

Files: `ui/AppNav.kt`, `AssistantSetupSection.kt`
(`RoleManager.ROLE_ASSISTANT`), `AetherRecognitionService`,
`agent/NotificationActionReceiver.kt`, foreground service

What exists: default-assistant setup, assistant
invocation, foreground service for long tasks,
notifications with approval actions.
Limitations: assistant recognition declines every
request by design ("text first"). No home / launcher
role, no AURA boot receiver, no dedicated-device
home screen.
Tests: none run.
Priority: home screen first (see §11), then boot
and assistant behaviour on the target phone.

## 11. Home screen / launcher — Missing

No `CATEGORY_HOME` / `ROLE_HOME` code. The app
launches straight to chat via `AppNav.kt`.
Design (in `research/implementation-home-screen-rebrand-2026-12-09.md`):
first a `home` route reusing Chat, `TaskProgressCard`,
session history, `ArtifactCard` and approvals; then
a real launcher activity with a mandatory
Settings / "open system launcher" escape hatch.
Priority: Milestone 2, after the first APK and rebrand
decision (applicationId / name / icon).

## 12. Job workflow — Missing

No job-search code (only coroutine `Job` false
positives). Reusable pieces exist: search providers,
browser tools, PDF extractor, file tools, memory,
`/goal`, approvals.
Design: résumé facts with source spans only,
search → shortlist artifact with links → tailored
doc via diff → browser fill → explicit approval
before submission. Never invent qualifications,
never bypass CAPTCHA / login.
Priority: after home screen; it is an AURA
differentiator, not a first-APK blocker.

## 13. Documents (.docx/.xlsx) — Missing

No Apache POI, no .docx/.xlsx code. Today: HTML
export only via `ArtifactCard`. Design: Markdown /
HTML / CSV first; POI only if a recipient genuinely
requires it, after licence and APK-size check.
Priority: low; Markdown / HTML first.

## 14. Voice activation / hotword — Missing

`AetherRecognitionService` only returns
`listener.error(ERROR_CLIENT)`. No hotword library.
Design: Phase 1 system gesture + large mic;
Phase 2 hotword investigation only, opt-in,
local-only, visible mic, one-tap stop.
Priority: after voice in/out works.

## 15. Launch on boot (AURA) — Missing

`RECEIVE_BOOT_COMPLETED` is declared, but only
`ReminderReceiver` reschedules reminders and
`TelegramBootReceiver` restores Telegram.
Design: opt-in `AuraBootReceiver`, default off,
reschedule / restore state, post a notification
to open Home — no direct activity launch, no
auto-resume on boot.
Priority: with the dedicated-device milestone.

## 16. Rebrand to AURA AI — Missing

Still `com.aether.app`, `app_name=Aether`, vector
adaptive icon only. 5,385 lines contain
`com.aether`, 765 files contain `aether`.
`tools/rebrand.py` is a no-op (Aether→Aether).
Decision needed first: applicationId (proposal
`com.aura.app`, not decided), name, icon.
Then a minimal visible rebrand, then a reviewed
package rename — never a blind find/replace.
Priority: Milestone 2, after the first APK builds.

## 17. Testing, CI and release — Missing / Partial

- Unit tests exist in the repo, but CI treats them
  as informational and no test run has completed
  in this workspace or in GitHub Actions yet.
- GitHub Actions: existing workflow is `nightly.yml`
  (push to `main` only, `workflow_dispatch`, nightly).
  A clean `muse-github-actions` workflow was prepared
  on branch `muse-github-actions` (commit
  `e6ae7b51a5de1c34c0e2d1f6e3ef0bc1523c6b4a`),
  but its YAML could not be pushed by the GitHub
  integration (403, workflow scope) — see that
  branch's `WORKFLOW_PROPOSAL.md`.
- No debug APK, no signed release APK, no keystore,
  no real-device verification.
- Linux Gradle build is blocked in this workspace
  (Java loopback / `other_tcp`); GitHub Actions is
  the first APK route.

## Recommended next priorities

1. First debug APK via GitHub Actions, and record
   the exact build error if Platform 37 is unavailable.
2. Unit-test run in CI, with the test report as an artifact.
3. Rebrand decision, then minimal visible rebrand.
4. Home screen (Step 1, non-launcher), verified on a phone.
5. Long-task autonomous test: pause / resume / recovery.
6. Memory retrieval ranking + review / delete UI.
7. Provider routing tests (local first, health check).
8. Job workflow, then documents, then hotword / boot.

## What this audit does not cover

OpenHands' unpushed work, any local-only changes,
and anything that requires running the app — those
need a built APK and a real phone. This audit is
code-presence only, and must be re-run after the
first APK and after OpenHands' changes are pushed.

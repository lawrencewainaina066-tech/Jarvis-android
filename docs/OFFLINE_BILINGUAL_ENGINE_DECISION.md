# Offline bilingual engine: integration decision

Status: engineering decision; no runtime code or APK has been changed by this document.

## Device and product target

- Target device: Redmi 15, 4 GB RAM, ARM64.
- Runtime must work without a PC, ADB session, USB connection, or remote bridge.
- Preserve existing Store data, reminders, tasks, habits, schedules, money book, and chat history.
- Support English, Kiswahili, and common English/Kiswahili code-switching.
- Keep the current bridge as an optional online path; offline must not depend on it.

## Model assessment

Candidate: `qvac/TranslatePsy-AfriSLM-0.8B-Q4-GGUF`.

The published Q4_K_M GGUF is approximately 672 MB. Its model card identifies a Qwen3.5 0.8B base, GGUF format, Apache-2.0 model weights, English plus 19 Sub-Saharan African languages including Swahili, and evaluation at a 2,048-token context. The model is primarily a multilingual machine-translation model with multi-turn translation capabilities. Its published results do not establish that it is a reliable general-purpose personal assistant, planner, or action-selection model.

Therefore:
- It is a strong candidate for bilingual language understanding/translation experiments.
- It must not yet be treated as the complete Jarvis brain.
- Do not let its free-form output directly execute app actions.
- Test natural Kiswahili, English, and code-switching on-device before enabling it by default.
- Keep high-impact actions behind deterministic parsing, explicit confirmation where appropriate, and existing Store validation.

## Runtime path

Use the official llama.cpp Android binding/inference engine path, not a PC-hosted process and not an unverified third-party Android wrapper. The upstream Android example demonstrates reading GGUF metadata, loading a model from app-private storage, and streaming generated tokens through Kotlin Flow.

Before adding native build integration, pin a known llama.cpp revision and verify that it supports the model's `qwen35` GGUF architecture. The Android native build must target `arm64-v8a`; avoid shipping x86_64 in the phone release unless emulator testing needs it.

## Model storage and memory

- Do not package the 672 MB GGUF inside the APK.
- Download only after user consent, show size and progress, verify the downloaded file, and store it in app-private storage.
- Provide a clear model status and delete/re-download control without touching user data.
- Begin with a 1,024-token context and benchmark 2,048 only if memory and thermal tests pass.
- Load one model at a time; release native resources when the model is unloaded.
- Handle low-memory termination gracefully and fall back to deterministic local commands.

## Required architecture

1. A `LocalAiEngine` interface isolates the UI and Jarvis command layer from any specific model runtime.
2. A model manager owns download, integrity checks, private storage, load/unload, and status.
3. A bilingual language layer handles language detection and translation/code-switching tests.
4. A deterministic action parser maps only supported, validated intents to existing `Action` types.
5. `Store` remains the source of truth for personal data and actions.
6. `Bridge` remains optional; failure of the bridge must never block local inference.

## Acceptance gates before release

- Build and unit tests pass on the isolated feature branch.
- Model loads and unloads repeatedly without crashing.
- Airplane-mode tests pass after the model is downloaded.
- English, Kiswahili, and mixed-language test prompts are evaluated by a fluent Kiswahili speaker.
- Existing reminders, tasks, habits, schedules, money records, and chat history survive upgrade.
- No PC-connection warning is shown for a request handled locally.
- No model output can silently perform an unsupported or destructive action.
- Measure cold-start time, response latency, peak memory, battery use, and thermal behavior on the actual Redmi 15.
- APK is installed alongside the existing release only after package/signature compatibility and upgrade behavior are verified.

## Current limitation

GitHub source edits are not an APK build or a device test. Do not describe the offline model as integrated or working until the native runtime is built, the model is loaded on the Redmi 15, and the acceptance gates above pass.

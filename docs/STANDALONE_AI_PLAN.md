# Standalone AI implementation plan

## Product requirement
Jarvis must support English and Kiswahili offline, including common English/Kiswahili code-switching. It must keep the existing Android task, habit, plan, reminder, voice, and local chat-history features. The PC bridge must be optional, never required for ordinary offline chat.

## Device target
Initial target: Redmi 15, 4 GB RAM, approximately 50 GB free storage, Android 15 / HyperOS (user-reported). Runtime must be arm64-v8a. Do not bundle model weights inside the APK; download or import them into app-private storage after installation.

## Runtime direction
Use llama.cpp's Android integration/native runtime for GGUF inference. Keep context modest (initial target 1,024–2,048 tokens), limit generation length, and load only one model at a time. Enforce a memory budget and unload the model when the app is backgrounded or Android is under memory pressure.

Official Android build/integration reference:
https://github.com/ggml-org/llama.cpp/blob/master/docs/android.md

## Language-model evaluation
Do not select a model based only on parameter count or advertised multilingual support. Candidate evaluation must include:
- English question -> useful English answer.
- Kiswahili question -> useful Kiswahili answer.
- English question -> Kiswahili answer when requested.
- Kiswahili question -> English answer when requested.
- Natural mixed English/Kiswahili input -> response in the user's dominant language.
- Short local command extraction must not be delegated to the LLM without validation.

Candidate research:
- Qwen2.5-1.5B-Instruct GGUF is compact and Apache-2.0, but its published language list does not explicitly establish strong Kiswahili quality. Treat it as an English/general candidate, not as proven bilingual.
  https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct-GGUF
- Swahili Gemma 1B GGUF is explicitly tuned for Swahili conversation and English-to-Swahili use, but its model card says outputs are exclusively Swahili. It therefore does not alone satisfy bidirectional bilingual output.
  https://huggingface.co/CraneAILabs/swahili-gemma-1b-GGUF

A possible later design is a single bilingual model if evaluation finds one that meets both output requirements. Otherwise consider one-at-a-time model switching, only if device memory and latency tests pass. Do not ship two resident models on a 4 GB device.

## App integration plan
1. Introduce a LocalAiEngine interface with model availability, load/unload, generate, and cancellation operations.
2. Implement a llama.cpp-backed engine behind that interface. Keep native/JNI details isolated from Jarvis conversation logic.
3. Add a response router: try configured online provider when internet is available; if unavailable or timed out, use local inference. Never interpret an internet connection alone as proof that the remote AI service works.
4. Preserve the existing Jarvis context builder and Store-backed conversation history. Keep a bounded recent context and summarize older turns locally only after explicit tests.
5. Keep structured actions safe: local model output must not directly execute arbitrary actions. Parse a strict JSON action schema, validate every field, and require confirmation for destructive or financial actions.
6. Keep Android SpeechRecognizer and TextToSpeech as voice fallbacks; verify actual offline language packs on the target device. Android speech recognition may still require network depending on installed service.
7. Add a simple in-app AI status indicator later (Online / Offline model ready / Model missing) without changing the existing dashboard layout until tested.

## Acceptance tests
- App launches with no model downloaded and retains all existing features.
- User can download/import the model with progress, checksum verification, and enough free-space checks.
- Airplane-mode English and Kiswahili chat both work after model installation.
- Mixed-language input is handled reasonably.
- Online service failure falls back to local model without losing the turn or duplicating messages.
- Local history survives app restart and model unload.
- No PC bridge, ADB, Python process, or USB is needed at runtime.
- Sustained test on 4 GB RAM does not crash; record model load time, first-token latency, tokens/second, peak memory, battery and thermal behaviour.
- Existing task/reminder/habit actions continue to work and are validated before execution.

## Security and release constraints
- Never embed bridge tokens, API keys, or secrets in BuildConfig or the APK.
- Do not delete app data, change applicationId, or perform destructive database migrations.
- Keep all work on the standalone-ai branch until build and device acceptance tests pass.
- No claim of standalone completion until a release APK has been built and tested on the Redmi 15.

# Bilingual model candidate update (15 December 2026)

## Current best small-device candidate to benchmark
QVAC TranslatePsy-AfriSLM-0.8B-Q4-GGUF:
https://huggingface.co/qvac/TranslatePsy-AfriSLM-0.8B-Q4-GGUF

The model card describes a Q4_K_M GGUF quantization of an approximately 0.8B Qwen3.5 model trained for English and 19 Sub-Saharan African languages, including Swahili. This is a better initial benchmark candidate for a 4 GB RAM phone than the previously considered 1.5B general model because it is smaller and explicitly includes Swahili.

This is a candidate, not a validated device choice. Before adoption:
- Confirm the exact GGUF file size and model-card license.
- Confirm the model architecture is supported by the pinned llama.cpp revision.
- Verify chat-template compatibility.
- Test English, Kiswahili, and natural code-switching prompts.
- Measure actual peak RAM, load time, first-token latency, generation speed, thermal behaviour and stability on the Redmi 15.
- Check whether the model is a general instruction/chat model or primarily translation-oriented; do not assume broad assistant quality from its language list alone.

## Important alternatives / limitations
- Swahili Gemma 1B GGUF (https://huggingface.co/CraneAILabs/swahili-gemma-1b-GGUF) is explicitly Swahili-output-only according to its model card, so it does not meet the user's requirement for both English and Kiswahili responses by itself.
- Llama-NenoCore-8B (https://huggingface.co/quantile-labs/Llama-NenoCore-8B) is explicitly bilingual but is far too large to recommend for a 4 GB phone.
- Do not run two local models concurrently on this device.

## Decision
Benchmark TranslatePsy-AfriSLM-0.8B-Q4-GGUF first. Do not ship it or label the app standalone until the actual Android runtime, model load, bilingual behaviour, offline operation, and memory usage pass device tests.

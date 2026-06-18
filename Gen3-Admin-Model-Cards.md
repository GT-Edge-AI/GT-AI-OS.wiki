# Model Cards

## Start Here

1. Open **Model Cards** when you need **vendor-authored** specifications—pricing, context windows, modalities, rate limits, and deprecation notices before enabling models on [Models](gen3-admin/models).
2. Cross-check enabled registry rows and [Financial Controls → Model Pricing](gen3-admin/financial-controls/model-pricing) against the vendor card for each model id you import.
3. Follow links below to Groq and Google Gemini documentation. Links open the provider site in a new browser tab.

## Why this matters

Super admins use **model cards** to validate provider capabilities, preview-model status, and pricing semantics before tenants see models in [Model Catalog](gen3/model-catalog). Cards describe the **vendor catalog**, not your deployment inventory—[Models](gen3-admin/models) remains the source of truth for what is enabled.

For GT AI OS operator and tenant setup (TTS gates, Orpheus vocal directions, agent speech settings), see [Model Guides](gen3-admin/model-guides).

## Details

### Canonical provider indexes

| Provider | Master model list |
| --- | --- |
| **Groq** | [Supported models on GroqCloud](https://console.groq.com/docs/models) |
| **Google Gemini** | [Gemini API models](https://ai.google.dev/gemini-api/docs/models) |

Provider catalogs change frequently. When a model id is missing from the tables below, use the master list for your provider.

---

### Groq model cards

Individual cards use `https://console.groq.com/docs/model/{modelId}`.

#### Production chat and speech

| Model | Model ID | Card |
| --- | --- | --- |
| Llama 3.1 8B Instant | `llama-3.1-8b-instant` | [Open card](https://console.groq.com/docs/model/llama-3.1-8b-instant) |
| Llama 3.3 70B Versatile | `llama-3.3-70b-versatile` | [Open card](https://console.groq.com/docs/model/llama-3.3-70b-versatile) |
| GPT OSS 120B | `openai/gpt-oss-120b` | [Open card](https://console.groq.com/docs/model/openai/gpt-oss-120b) |
| GPT OSS 20B | `openai/gpt-oss-20b` | [Open card](https://console.groq.com/docs/model/openai/gpt-oss-20b) |
| Whisper Large v3 | `whisper-large-v3` | [Open card](https://console.groq.com/docs/model/whisper-large-v3) |
| Whisper Large v3 Turbo | `whisper-large-v3-turbo` | [Open card](https://console.groq.com/docs/model/whisper-large-v3-turbo) |

#### Production systems (agentic)

`groq/compound` and `groq/compound-mini` are listed on the [Groq supported models](https://console.groq.com/docs/models) page under **Production Systems**. They do not currently publish separate per-model card URLs.

| Model | Model ID | Card |
| --- | --- | --- |
| Groq Compound | `groq/compound` | [Models index](https://console.groq.com/docs/models) |
| Groq Compound Mini | `groq/compound-mini` | [Models index](https://console.groq.com/docs/models) |

#### Preview and specialty

| Model | Model ID | Card |
| --- | --- | --- |
| Orpheus v1 English | `canopylabs/orpheus-v1-english` | [Open card](https://console.groq.com/docs/model/canopylabs/orpheus-v1-english) |
| Orpheus Arabic Saudi | `canopylabs/orpheus-arabic-saudi` | [Open card](https://console.groq.com/docs/model/canopylabs/orpheus-arabic-saudi) |
| Llama 4 Scout 17B 16E | `meta-llama/llama-4-scout-17b-16e-instruct` | [Open card](https://console.groq.com/docs/model/meta-llama/llama-4-scout-17b-16e-instruct) |
| Llama Prompt Guard 2 22M | `meta-llama/llama-prompt-guard-2-22m` | [Open card](https://console.groq.com/docs/model/meta-llama/llama-prompt-guard-2-22m) |
| Llama Prompt Guard 2 86M | `meta-llama/llama-prompt-guard-2-86m` | [Open card](https://console.groq.com/docs/model/meta-llama/llama-prompt-guard-2-86m) |
| GPT OSS Safeguard 20B | `openai/gpt-oss-safeguard-20b` | [Open card](https://console.groq.com/docs/model/openai/gpt-oss-safeguard-20b) |
| Qwen3 32B | `qwen/qwen3-32b` | [Open card](https://console.groq.com/docs/model/qwen/qwen3-32b) |
| Qwen3.6 27B | `qwen/qwen3.6-27b` | [Open card](https://console.groq.com/docs/model/qwen/qwen3.6-27b) |

**GT AI OS note:** Universal baseline free-tier defaults commonly include `llama-3.1-8b-instant`, `openai/gpt-oss-120b`, `whisper-large-v3-turbo`, `canopylabs/orpheus-v1-english`, and `groq/compound` for web search. See [Orpheus v1 English — Vocal Directions](gen3-admin/model-guides/orpheus-v1-english) for operator and tenant TTS guidance.

---

### Google Gemini model cards

Individual cards use `https://ai.google.dev/gemini-api/docs/models/{modelId}`.

The table lists models linked from the current [Gemini API models](https://ai.google.dev/gemini-api/docs/models) index (April 2026). Preview and deprecated models may be removed or renamed on short notice—confirm on the master index before production use.

#### Gemini 3.x (frontier)

| Model | Model ID | Card |
| --- | --- | --- |
| Gemini 3.5 Flash | `gemini-3.5-flash` | [Open card](https://ai.google.dev/gemini-api/docs/models/gemini-3.5-flash) |
| Gemini 3.1 Pro Preview | `gemini-3.1-pro-preview` | [Open card](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-pro-preview) |
| Gemini 3.1 Flash-Lite | `gemini-3.1-flash-lite` | [Open card](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-flash-lite) |
| Gemini 3.1 Flash-Lite Preview | `gemini-3.1-flash-lite-preview` | [Open card](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-flash-lite-preview) |
| Gemini 3 Flash Preview | `gemini-3-flash-preview` | [Open card](https://ai.google.dev/gemini-api/docs/models/gemini-3-flash-preview) |
| Gemini 3 Pro Preview | `gemini-3-pro-preview` | [Open card](https://ai.google.dev/gemini-api/docs/models/gemini-3-pro-preview) |
| Gemini 3 Pro Image | `gemini-3-pro-image` | [Open card](https://ai.google.dev/gemini-api/docs/models/gemini-3-pro-image) |
| Gemini 3.1 Flash Image | `gemini-3.1-flash-image` | [Open card](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-flash-image) |
| Gemini 3.1 Flash Live Preview | `gemini-3.1-flash-live-preview` | [Open card](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-flash-live-preview) |
| Gemini 3.1 Flash TTS Preview | `gemini-3.1-flash-tts-preview` | [Open card](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-flash-tts-preview) |
| Gemini 3.5 Live Translate Preview | `gemini-3.5-live-translate-preview` | [Open card](https://ai.google.dev/gemini-api/docs/models/gemini-3.5-live-translate-preview) |

#### Gemini 2.5

| Model | Model ID | Card |
| --- | --- | --- |
| Gemini 2.5 Flash | `gemini-2.5-flash` | [Open card](https://ai.google.dev/gemini-api/docs/models/gemini-2.5-flash) |
| Gemini 2.5 Flash-Lite | `gemini-2.5-flash-lite` | [Open card](https://ai.google.dev/gemini-api/docs/models/gemini-2.5-flash-lite) |
| Gemini 2.5 Flash-Lite Preview (Sep 2025) | `gemini-2.5-flash-lite-preview-09-2025` | [Open card](https://ai.google.dev/gemini-api/docs/models/gemini-2.5-flash-lite-preview-09-2025) |
| Gemini 2.5 Flash Preview (Sep 2025) | `gemini-2.5-flash-preview-09-2025` | [Open card](https://ai.google.dev/gemini-api/docs/models/gemini-2.5-flash-preview-09-2025) |
| Gemini 2.5 Pro | `gemini-2.5-pro` | [Open card](https://ai.google.dev/gemini-api/docs/models/gemini-2.5-pro) |
| Gemini 2.5 Flash Image (Nano Banana) | `gemini-2.5-flash-image` | [Open card](https://ai.google.dev/gemini-api/docs/models/gemini-2.5-flash-image) |
| Gemini 2.5 Flash TTS Preview | `gemini-2.5-flash-preview-tts` | [Open card](https://ai.google.dev/gemini-api/docs/models/gemini-2.5-flash-preview-tts) |
| Gemini 2.5 Pro TTS Preview | `gemini-2.5-pro-preview-tts` | [Open card](https://ai.google.dev/gemini-api/docs/models/gemini-2.5-pro-preview-tts) |
| Gemini 2.5 Flash Native Audio Preview | `gemini-2.5-flash-native-audio-preview-12-2025` | [Open card](https://ai.google.dev/gemini-api/docs/models/gemini-2.5-flash-native-audio-preview-12-2025) |
| Gemini 2.5 Computer Use Preview | `gemini-2.5-computer-use-preview-10-2025` | [Open card](https://ai.google.dev/gemini-api/docs/models/gemini-2.5-computer-use-preview-10-2025) |

#### Gemini 2.0 (deprecated — migrate)

| Model | Model ID | Card |
| --- | --- | --- |
| Gemini 2.0 Flash | `gemini-2.0-flash` | [Open card](https://ai.google.dev/gemini-api/docs/models/gemini-2.0-flash) |
| Gemini 2.0 Flash-Lite | `gemini-2.0-flash-lite` | [Open card](https://ai.google.dev/gemini-api/docs/models/gemini-2.0-flash-lite) |

#### Embeddings, media, music, agents

| Model | Model ID | Card |
| --- | --- | --- |
| Gemini Embedding | `gemini-embedding-001` | [Open card](https://ai.google.dev/gemini-api/docs/models/gemini-embedding-001) |
| Gemini Embedding 2 | `gemini-embedding-2` | [Open card](https://ai.google.dev/gemini-api/docs/models/gemini-embedding-2) |
| Imagen (family hub) | `imagen` | [Open card](https://ai.google.dev/gemini-api/docs/models/imagen) |
| Veo 2.0 Generate | `veo-2.0-generate-001` | [Open card](https://ai.google.dev/gemini-api/docs/models/veo-2.0-generate-001) |
| Veo 3.1 Generate Preview | `veo-3.1-generate-preview` | [Open card](https://ai.google.dev/gemini-api/docs/models/veo-3.1-generate-preview) |
| Veo 3.1 Lite Generate Preview | `veo-3.1-lite-generate-preview` | [Open card](https://ai.google.dev/gemini-api/docs/models/veo-3.1-lite-generate-preview) |
| Lyria 3 Pro Preview | `lyria-3-pro-preview` | [Open card](https://ai.google.dev/gemini-api/docs/models/lyria-3-pro-preview) |
| Lyria 3 Clip Preview | `lyria-3-clip-preview` | [Open card](https://ai.google.dev/gemini-api/docs/models/lyria-3-clip-preview) |
| Lyria RealTime (experimental) | `lyria-realtime-exp` | [Open card](https://ai.google.dev/gemini-api/docs/models/lyria-realtime-exp) |
| Gemini Deep Research Preview | `deep-research-preview-04-2026` | [Open card](https://ai.google.dev/gemini-api/docs/models/deep-research-preview-04-2026) |
| Gemini Deep Research Pro Preview | `deep-research-pro-preview-12-2025` | [Open card](https://ai.google.dev/gemini-api/docs/models/deep-research-pro-preview-12-2025) |
| Gemini Deep Research Max Preview | `deep-research-max-preview-04-2026` | [Open card](https://ai.google.dev/gemini-api/docs/models/deep-research-max-preview-04-2026) |
| Antigravity Agent Preview | `antigravity-preview-05-2026` | [Open card](https://ai.google.dev/gemini-api/docs/models/antigravity-preview-05-2026) |
| Gemini Robotics-ER 1.5 Preview | `gemini-robotics-er-1.5-preview` | [Open card](https://ai.google.dev/gemini-api/docs/models/gemini-robotics-er-1.5-preview) |
| Gemini Robotics-ER 1.6 Preview | `gemini-robotics-er-1.6-preview` | [Open card](https://ai.google.dev/gemini-api/docs/models/gemini-robotics-er-1.6-preview) |

---

### Related pages

- [Models](gen3-admin/models)
- [Model Guides](gen3-admin/model-guides)
- [Financial Controls → Model Pricing](gen3-admin/financial-controls/model-pricing)
- Tenant browse: [Model Catalog](gen3/model-catalog)

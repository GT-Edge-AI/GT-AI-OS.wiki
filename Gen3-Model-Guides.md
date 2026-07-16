# Model Guides

## Start Here

1. Open **GT AI OS Instructions** and expand **Model Guides** in the sidebar.
2. Pick the guide for the model or capability you are configuring (for example [Orpheus v1 English — Vocal Directions](gen3/model-guides/orpheus-v1-english) for expressive text-to-speech in GT Chat).
3. Confirm the model appears in your tenant [Model Catalog](gen3/model-catalog) and that operators enabled the matching capability on Control Panel [Models](gen3-admin/models).
4. Apply agent-level settings on [Building Agents](gen3/agents/building) when the guide references Speech, Vision, or Image tabs.

## Why this matters

Model guides explain **how to use a specific inference model inside GT AI OS**—not just that the model exists in the catalog. They cover agent configuration, chat affordances (for example **Read aloud**), and provider-specific syntax (such as Orpheus vocal directions) so you get the behavior you expect without guessing.

Vendor pricing, rate limits, and raw API parameters live on provider **model cards**; see [Model Cards](gen3/model-cards) for official Groq and Google Gemini documentation links.

## Details

### Available guides

| Guide | Model | Use when |
| --- | --- | --- |
| [Orpheus v1 English — Vocal Directions](gen3/model-guides/orpheus-v1-english) | `canopylabs/orpheus-v1-english` (Groq) | You want expressive TTS in GT Chat with bracketed directions like `[cheerful]` or `[whisper]` |

### Related pages

- [Model Catalog](gen3/model-catalog) — browse enabled models in your tenant
- [Model Cards](gen3/model-cards) — official Groq and Gemini model documentation
- [Accessibility](gen3/accessibility) — STT/TTS prerequisites and **Read aloud** troubleshooting
- [GT Chat](gen3/chat) — message actions including **Read aloud**
- [Building Agents](gen3/agents/building) — **Speech Settings** tab

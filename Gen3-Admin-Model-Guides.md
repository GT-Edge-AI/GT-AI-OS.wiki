# Model Guides

## Start Here

1. Open **GT AI OS Instructions** → **Model Guides** (Control Panel operator corpus).
2. On [Models](gen3-admin/models), confirm providers, configured models, **Default Models**, and **Platform Multimodal Settings** match what tenants need before you point users at a guide.
3. Pick the guide for the capability you are enabling—for example [Orpheus v1 English — Vocal Directions](gen3-admin/model-guides/orpheus-v1-english) when deployment TTS uses Groq Orpheus.
4. Share tenant-facing steps with users via tenant Instructions ([Model Guides](gen3/model-guides)) when they configure agents or use **Read aloud** in GT Chat.

## Why this matters

**Model guides** document how a specific inference model behaves **inside GT AI OS**—platform gates on [Models](gen3-admin/models), deployment defaults, agent speech settings, and chat affordances such as **Read aloud**. They complement the registry UI: operators enable the model; guides explain syntax and workflows (for example Orpheus `[cheerful]` vocal directions).

Vendor pricing, context windows, and deprecation timelines live on [Model Cards](gen3-admin/model-cards).

## Details

### Operator prerequisites (all guides)

| Step | Where | What to verify |
| --- | --- | --- |
| Provider connectivity | [Models](gen3-admin/models) → **Inference Providers** | Groq (or other) API key and discovery succeed |
| Model in registry | **Configured Models** | Target model id enabled (for example `canopylabs/orpheus-v1-english`) |
| Deployment defaults | **Default Models** | Default STT/TTS/chat models set when tenants rely on defaults |
| Platform gates | **Platform Multimodal Settings** | STT/TTS/vision/image gates match tenant UX you expect |
| Pricing alignment | [Financial Controls → Model Pricing](gen3-admin/financial-controls/model-pricing) | Rate rows exist for billable models you enable |

### Available guides

| Guide | Model | Use when |
| --- | --- | --- |
| [Orpheus v1 English — Vocal Directions](gen3-admin/model-guides/orpheus-v1-english) | `canopylabs/orpheus-v1-english` (Groq) | Deployment TTS uses Orpheus; tenants need expressive **Read aloud** with bracketed directions |

### Tenant Instructions mirror

The same guides appear in tenant Instructions under **Model Guides** (`gen3/model-guides/*`) for end users and tenant admins. Operator and tenant articles stay aligned; operator copies emphasize [Models](gen3-admin/models) setup first.

### Related pages

- [Models](gen3-admin/models)
- [Model Cards](gen3-admin/model-cards)
- [Financial Controls → Model Pricing](gen3-admin/financial-controls/model-pricing)
- [QuickStart Setup Guide](gen3-admin/quickstart)

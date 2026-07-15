# Contextual Memory

## Start Here

1. Open **Contextual Memory** in the Control Panel sidebar (Super Admin only).
2. Enable the platform layer, select **embedding** and **summary** models, and set TTL and auto-inject options as needed.
3. Click **Save Contextual Memory settings** before expecting tenant chat or GT Helper to index or recall prior messages.
4. After changing the embedding model, use **Force re-embed all** to rebuild stored embeddings and summaries (review the cost estimate in the confirmation dialog).
5. Monitor pipeline jobs on this page and in tenant [Observability](gen3/observability) → **Contextual Memory**; configure per-agent defaults in [Building Agents](gen3/agents/building).

![Control Panel Contextual Memory configuration](gen3-admin/images/cp-contextual-memory.png)

## Why this matters

**Contextual Memory** is GT AI OS’s three-layer recall system for chat and helper threads. The Control Panel page controls the **platform layer** only: indexing, embedding, summarization, optional auto-inject into helper context, and deployment-wide pipeline operations.

When the platform layer is disabled or missing an embedding model, the brain control in GT Chat is hidden and memory tools are unavailable—even if an agent default would otherwise enable recall. Tenant operators still choose per-conversation scope in chat; agents set defaults for new conversations in [Building Agents](gen3/agents/building).

## Details

### Three layers of memory

| Layer | Where configured | What it controls |
| --- | --- | --- |
| **1. Platform** | Control Panel **Contextual Memory** (this page) | Indexing, embeddings, summaries, TTL, auto-inject, force re-embed |
| **2. Agent allow + default** | Tenant [Building Agents](gen3/agents/building) → **Contextual Memory** section | Whether this agent may use memory at all; default on/off for new chats; default recall scope |
| **3. Per-conversation** | GT Chat **brain** control in the composer | User toggles memory on/off and recall scope for that thread |

Platform layer must be enabled with a valid embedding model before agent and per-conversation controls affect runtime behavior. When **Enable Contextual Memory for this agent** is off, the brain control stays hidden regardless of platform settings.

### Configuration

| Setting | Purpose |
| --- | --- |
| **Enable Contextual Memory** | Master switch for tenant indexing and recall tooling |
| **Embedding model** | Model used to embed chat and helper messages (required when enabled) |
| **Summary model** | Chat-capable model for rolling conversation summaries |
| **Message embedding TTL (days)** | Retention for message-level embeddings |
| **Summary TTL (days)** | Retention for generated summaries |
| **Auto-inject into helper context** | Prepend relevant memory excerpts into GT Helper / CTP Helper inference |
| **Auto-inject max runes** | Upper bound on injected memory text per helper turn |

Deployment-wide **default chat and embedding models** for non-memory flows remain on [Models](gen3-admin/models) → **Default Models**. This page uses dedicated memory model IDs so you can tune recall without changing general chat defaults.

Saving is blocked when Contextual Memory is enabled but no embedding model is selected.

### Force re-embed all

Use **Force re-embed all** when you:

- Change the memory embedding model
- Need to recover from a bad backfill or widespread embedding failures
- Migrate after a major model catalog change

The workflow:

1. Click **Force re-embed all** (enabled only when the platform layer is on and embedding model is set).
2. Review the estimate: embeddable characters, estimated tokens, and estimated USD cost.
3. Confirm in the dialog to enqueue a full backfill.

The operation deletes existing message embeddings and summaries, then enqueues workers to rebuild tenant chat and helper threads. Expect elevated embedding traffic until the pipeline drains.

### Pipeline status (Control Panel)

When the platform layer is enabled or recent pipeline activity exists, the page shows **Contextual Memory pipeline status** for the Control Panel helper stream:

- Job counts: pending, running, succeeded, failed
- Message embeddings and summaries: active, expired, total
- Jobs by kind table
- Recent failures with error text

Use **Refresh status** after a re-embed or when investigating stuck jobs.

### Tenant observability

Tenant roles review memory pipeline metrics under **Management → Observability** → **Contextual Memory** tab in [Observability](gen3/observability):

- Scope follows tenant role (owner-wide, managed-group, or personal)
- Objective metrics: job counts, stored artifacts, usage signals, recent failures
- Complements billing breakdowns on the **Billing** tab when financial controls expose memory spend

Control Panel pipeline status focuses on the operator helper stream; tenant observability covers the deployment scope your role can see.

### Agent and chat behavior

In [Building Agents](gen3/agents/building), configure the **Contextual Memory** section:

1. **Enable Contextual Memory for this agent** — allow or block memory for this agent (hides the brain control when off).
2. **On by default for new chats** — start new threads with memory on or off.
3. **Default recall scope** (when on by default):
   - **This conversation only** — no cross-thread recall
   - **Just conversations with this agent** — agent-scoped memory search
   - **All my conversations** — user-wide recall when platform layer allows

In GT Chat, users override per conversation with the **brain** control when memory is allowed for the agent: toggle memory on/off and choose recall scope for that thread.

Agents may invoke memory search tools when scope and platform settings allow. Activity labels such as **Searching Contextual Memory** appear in the chat timeline during recall.

**Text Chat LLM requirement:** Contextual Memory search is a managed tool path. The agent’s **Text Chat LLM** must have Control Panel **Tool use** enabled. Models without tool use can power basic text chat only—memory tool calls will fail. See [Building Agents — Text Chat LLM and Tool use](gen3/agents/building#text-chat-llm-and-tool-use) and [Models — Tool use](gen3-admin/models#tool-use-required-for-most-gt-agents).

### Prerequisites

Before enabling Contextual Memory in production:

1. Configure a reachable **embedding provider** on [Models](gen3-admin/models) (for example Ollama with `embeddinggemma` per [Ollama host setup](gen3-admin/ollama-host-setup)).
2. Set deployment default embedding model if datasets also depend on embeddings.
3. Select memory-specific embedding and summary models on this page.
4. Plan a maintenance window before **Force re-embed all** on large tenants.

### Troubleshooting

| Symptom | What to check |
| --- | --- |
| Brain control missing in GT Chat | Platform layer disabled, embedding model unset, or agent **Enable Contextual Memory for this agent** is off |
| Memory tools fail in agent chat | Agent default mode, per-conversation scope, platform enablement, **and** Text Chat LLM **Tool use** on Control Panel Models |
| High failed job count | Recent failures table on this page or tenant **Contextual Memory** observability tab |
| Stale recall after model change | Run **Force re-embed all** and monitor pipeline until succeeded counts stabilize |
| Helper auto-inject too large | Lower **Auto-inject max runes** or disable auto-inject |

## Related pages

- [Models](gen3-admin/models)
- [Ollama host setup](gen3-admin/ollama-host-setup)
- [Observability](gen3/observability) (tenant **Contextual Memory** tab)
- [Building Agents](gen3/agents/building)
- [GT Helper Settings](gen3-admin/helper-settings)
- [Financial Controls](gen3-admin/financial-controls)

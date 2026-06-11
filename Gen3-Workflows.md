# How to Build Your AI Workflow

## Start Here

1. Read [Getting Started](gen3/getting-started) to see which workspaces your role can access.
2. Pick a workflow guide below that matches your goal.
3. Prepare [Datasets](gen3/datasets) and [Agents](gen3/agents) before opening [GT Chat](gen3/chat).
4. For external tools, plan a [GT API](gen3/gt-api/overview) rollout (requires **GT API enabled** on your account) instead of manual chat steps.
5. Use the **?** help shelf ([GT Helper](gen3/gt-helper/overview)) when you want conversational guidance inside the app.

![Tenant Help shelf for workflow guidance](gen3/images/instructions-help-shelf.png)

## Why this matters

GT AI OS is flexible; most failures come from skipping setup (no dataset, wrong agent, missing paperclip attachment). These workflow articles give **repeatable sequences** for the use cases operators ask about most—document review, diagram review, and mock assessments—using the same Gen 3 routes you already have in the tenant app.

They are **instructional patterns**, not a shipped multi-step automation product. Full workflow orchestration in the tenant `/workflows` route remains on the product roadmap when your deployment enables it.

## Details

### Product vs instructions (read this first)

| Surface | What it is today |
| --- | --- |
| **These wiki workflow articles** | Human-guided playbooks—prepare datasets/agents, then execute in GT Chat |
| **Tenant `/workflows` automation** | Roadmap product feature for repeatable orchestration definitions; may be absent or gated in your build |

Do not assume a wiki article implies a one-click automation tile exists in the tenant app.

### Workflow guides

| Goal | Article |
| --- | --- |
| Review text documents with retrieval | [Document Review](gen3/workflows/document-review) |
| Review diagrams and visual artifacts | [Diagram Review](gen3/workflows/diagram-review) |
| Run training or evaluation exercises | [Mock Assessments](gen3/workflows/mock-assessments) |

### Core building blocks

- **Agents** — behavior, model choice, default datasets ([Agents](gen3/agents), [Building Agents](gen3/agents/building)).
- **Datasets** — durable source material ([Datasets](gen3/datasets)).
- **GT Chat** — live execution with paperclip dataset attachment ([GT Chat](gen3/chat)).
- **GT API** — OpenAI-compatible automation ([GT API Overview](gen3/gt-api/overview)).

### Structured automation elsewhere

When workflow automation ships broadly, the tenant `/workflows` route will expose multi-step definitions separate from these instructional guides. Until then, treat chat plus the articles above as the supported path. Use chat for exploratory work; revisit this page when your release notes announce orchestration GA.

### Related pages

- [Using Datasets in Chat](gen3/chat/using-datasets)
- [Conversations](gen3/conversations) — review and export completed workflow threads

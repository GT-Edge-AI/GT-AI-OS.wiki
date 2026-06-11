# Control Panel Getting Started

## Start Here

- To get the GT AI OS Control Panel Quick Start Manual for your version of GT AI OS, [go here](https://drive.google.com/drive/folders/1LxpupHdrbs63OfGceQMo8rggnsluqFH6?usp=drive_link).
- Ensure you select the manual for your currently deployed version of GT AI OS.
- Feel free to browse any version manual as you wish.

1. Sign in to the **Control Panel** operator UI.
2. Super Admins on a new deployment: follow [QuickStart](gen3-admin/quickstart) (sidebar item or dashboard banner) before onboarding tenant users.
3. Open **Dashboard** for quick-view KPI widgets and drill-down panels.
4. Review [Models](gen3-admin/models) before tenants consume new providers.
5. Configure [Email Settings](gen3-admin/email-settings), [GT Helper Settings](gen3-admin/helper-settings), and [Instructions Settings](gen3-admin/instructions-settings) for tenant-facing behavior.
6. Use the **?** help shelf ([GT Helper](gen3-admin/instructions-helper)) on the Control Panel shell for operator instructions search and **Ask helper** chat.

![Control Panel Help shelf](gen3-admin/images/cp-help-shelf.png)

## Why this matters

Control Panel operators own deployment-wide integration, policy, and observability—distinct from tenant self-service workspaces.

## Details

The Gen 3 Control Panel is the operator workspace for deployment-wide administration. These pages are distinct from the tenant app and focus on runtime posture, identity, model integration, licensing, billing controls, and deployment configuration.

## Active Control Panel workspaces

| Workspace | What it currently controls |
| --- | --- |
| [Dashboard](gen3-admin/dashboard) | quick-view KPI widgets, drill-down panels, and default-models banner |
| [QuickStart](gen3-admin/quickstart) | Super Admin setup guide overlay coach, universal baseline apply, and completion tracking |
| [Users](gen3-admin/users) | operator and tenant-app account administration, bulk CSV import, and select-all-matching bulk actions |
| [SSO Providers](gen3-admin/sso) | upstream OIDC or SAML providers plus provisioning policy |
| [Models](gen3-admin/models) | inference providers, configured models, default model selections, and Platform Multimodal Settings |
| [Updates](gen3-admin/updates) | immutable release update requests, approval, rollback, and progress monitoring (**gated** — see note below) |
| [Backup & Restore](gen3-admin/backup-restore) | CNPG backup schedules, on-demand runs, and staged database restore workflows (**gated** — see note below) |
| [Financial Controls](gen3-admin/financial-controls) | billing enablement, Infra Credits posture, base fees, pricing, allocations, and budget policy |
| [Email Settings](gen3-admin/email-settings) | SMTP transport, support policy, welcome-email controls, and broadcast send/review |
| [Email Templates & Modules](gen3-admin/email-templates) | welcome, password-reset, broadcast template authoring and reusable header/footer modules |
| [License](gen3-admin/licenses) | license status, deployment identifier, and activation |
| [Access Logs](gen3-admin/access-logs) | sign-in and session-event review |
| [CTP Helper Usage](gen3-admin/helper-usage) | Control Panel ? help-shelf thread and token observability |
| [GT Helper Settings](gen3-admin/helper-settings) | GT Helper enablement, internet search, model overrides, and system-prompt source layers |
| [Contextual Memory](gen3-admin/contextual-memory) | platform-layer memory indexing, embedding/summary models, TTL, and re-embed operations |
| [Compliance Mode](gen3-admin/compliance-mode) | deployment-wide compliance copy and notice posture |
| [Instructions Settings](gen3-admin/instructions-settings) | optional external instructions link exposed in both apps |
| [GT Helper](gen3-admin/instructions-helper) | Control Panel **?** help shelf — wiki search, page suggestions, and **Ask helper** chat |
| [Settings](gen3-admin/settings) | deployment branding, tenant appearance, default chat preferences, chat media retention, operator security, session policy, and object storage targets |
| [Advanced Management](gen3-admin/advanced-management) | day-two `gt-ai-os-admin` validate/update/bootstrap commands after install |

### Gated workspaces (honest availability)

**Updates** and **Backup & Restore** remain in the sidebar for navigation continuity, but the full operator UX may be behind a feature gate in your build. When gated, the route shows an **under development** placeholder instead of live orchestration or CNPG automation. Treat CLI/runbook paths documented in [Advanced Management](gen3-admin/advanced-management) and release notes as the source of truth until the gated UI is enabled in your deployment. **Object storage** configuration inside [Settings](gen3-admin/settings) follows the same pattern when object-storage UX is gated.

## Recommended first operator walkthrough

1. Super Admins: complete [QuickStart](gen3-admin/quickstart) (or confirm it is already finished) so default models, pricing, SMTP, and helper settings are not blocking tenant chat.
2. Open [Dashboard](gen3-admin/dashboard) to confirm license, user, and default-model posture from the quick-view widgets.
3. Review [Users](gen3-admin/users) to confirm the account mix and MFA state.
4. Check [Models](gen3-admin/models) if the deployment depends on external inference providers or local LAN hosts (Ollama, vLLM, SGLang, llama.cpp).
5. Confirm [Email Settings](gen3-admin/email-settings), [GT Helper Settings](gen3-admin/helper-settings), and [License](gen3-admin/licenses) before onboarding users.
6. Use [Settings](gen3-admin/settings) for deployment-wide posture such as tenant appearance, default chat preferences, branding, and session timeout.
7. When your build enables the full routes, use [Backup & Restore](gen3-admin/backup-restore) for CNPG schedules and restore drills; otherwise follow [Advanced Management](gen3-admin/advanced-management) runbooks.

## Important route boundaries

- `Models` now absorbs the provider and API-key workflows; the legacy `providers` and `api-keys` URLs are redirect shims into the models page.
- `Financial Controls` is for pricing and billing policy, not the place to activate a license.
- `Settings` is for deployment-level configuration, while tenant policy lives in the tenant app `Account Settings` page.

## Migration note

Gen 2 operator docs remain live in parallel. Gen 3 Control Panel pages are namespaced under `gen3-admin/...` so the active Gen 3 operator shell can be documented without disturbing the still-supported Gen 2 corpus.

# Backup & Restore

## Start Here

1. Open **Backup & Restore** in the Control Panel sidebar.
2. On the **Object storage** tab, configure your operator-provided S3-compatible bucket. Follow the setup runbook for your provider:
   - [Backblaze B2 Portable Backup Setup](gen3-admin/backblaze-b2-backup-setup)
   - [Amazon S3 Portable Backup Setup](gen3-admin/aws-s3-backup-setup)
   - [Local MinIO Portable Backup Setup](gen3-admin/local-minio-backup-setup)
3. On the **Backup** tab, enable **Enable scheduled portable backups (admin + tenant)**, save your schedule, and click **Test bucket** to verify connectivity.
4. Run **Run backup now** (or wait for the schedule) and confirm a new row appears in the **Backup catalog**. Optionally use **Download portable backup** for an off-site workstation copy.
5. For disaster recovery or GT3→GT3 migration, open the **Restore** tab, validate an archive (workstation upload or **Restore from S3**), acknowledge the destructive confirmation, and apply.
6. After any restore, complete the post-restore checklist shown on the Restore tab—or the guided **Post-Restore Setup** flow for cross-deployment restores.

## Why this matters

Control Panel backup and restore is **portable-format only**: logical PostgreSQL dumps plus optional configuration sidecars packaged in one tar archive (`gt3-portable-backup-v1`). This is the **only** operator-facing disaster recovery and migration path in the Control Panel.

Object storage targets are configured on **Object storage** (or [Settings](gen3-admin/settings)); schedule, on-demand export, S3 catalog, workstation download, and restore all live on **Backup & Restore** — three tabs, one artifact. CNPG/Barman physical backup and in-cluster cutover are **not** Control Panel operator UX; they remain infrastructure/GitOps substrate managed outside this workspace.

## Prerequisites and access

| Requirement | Details |
| --- | --- |
| **Role** | **Super Admin** is required for portable backup download, restore validation, destructive apply, and object-storage credential save. Other Control Panel roles can view backup settings but cannot run restore or download archives. |
| **Database health** | Both admin and tenant database clusters must report **healthy** before export or restore jobs start. If either cluster is unhealthy, backup and restore actions are blocked. |
| **Maintenance window** | Restore replaces live application data and causes downtime while workloads scale down and databases are replaced. Plan a maintenance window before applying restore. |
| **Archive sensitivity** | Portable archives contain full tenant application data (users, conversations, datasets, agents, models) minus excluded secrets. Store downloaded archives according to your data-handling policy. |
| **One job at a time** | Only one portable export or restore job runs at a time. Wait for the current job to finish before starting another. |
| **Upload size limit** | Workstation upload restore is limited to approximately **2 GiB**. For larger archives, configure object storage on the target deployment and use **Restore from S3** instead of browser upload. |

## Portable archive (`gt3-portable-backup-v1`)

Every backup—scheduled, on-demand, or manual download—produces the same portable tar format.

### Archive contents

| File | Purpose |
| --- | --- |
| `manifest.json` | Format version (`gt3-portable-backup-v1`), source deployment identity, excluded tables, component flags |
| `checksums.sha256` | Integrity verification for all archive members |
| `databases/gt3_admin.dump` | Custom-format PostgreSQL dump of the admin database |
| `databases/gt3_tenant.dump` | Custom-format PostgreSQL dump of the tenant database |
| `config/control-panel-config.json` | Optional sidecar — branding icons, tenant color palette, compliance mode, SMTP/billing/instructions/update orchestration, setup progress |
| `config/tenant-gt-api-config.json` | Optional sidecar — GT API key metadata, scopes, bindings, aliases, agent exposures, and audit history (without bearer secrets) |

Legacy archives created before config sidecars were added may omit the `config/` files. Preflight shows a **warning** (not a block) when sidecars are missing; restore proceeds but some settings must be reconfigured manually afterward.

### Filename and S3 layout

Download filenames follow this pattern:

```
gt3-portable-backup-{namespace}-{gt-ai-os-version}-{datetime}.tar.gz
```

In object storage, archives live under your configured path prefix:

```
{pathPrefix}/portable/{backupSetId}/gt3-portable-backup-{version}-{timestamp}.tar.gz
{pathPrefix}/portable/{backupSetId}/gt3-portable-backup-{version}-{timestamp}.manifest.json
```

The manifest sidecar enables catalog listing; the tar alone is sufficient for restore.

### Two ways to obtain an archive

| Method | When to use |
| --- | --- |
| **S3 catalog** | After scheduled or on-demand backup — refresh the catalog and click **Download portable backup archive** |
| **Workstation download** | **Download portable backup** on the Backup tab — creates an archive for local save without requiring object storage upload |

Both produce identical bytes.

### Two restore ingest paths

| Path | Control Panel action | When to use |
| --- | --- | --- |
| **A — Workstation upload** | **Portable backup upload** → select `.tar.gz` → **Validate portable backup** | Archive saved locally (browser download, air-gapped handoff, or provider console download) |
| **B — S3 fetch** | **Restore from object storage** catalog → **Restore from S3** | Target deployment can reach the configured bucket; avoids browser upload size limits |

Both paths run the same validation, compatibility checks, and destructive apply.

## Workspace tabs

| Tab | Route | Purpose |
| --- | --- | --- |
| Backup | `/dashboard/backup-restore` | Scheduled portable backups, run-now export, workstation download, portable S3 catalog |
| Restore | `/dashboard/backup-restore?tab=restore` | Workstation upload or S3 fetch → preflight → destructive apply → post-restore checklist |
| Object storage | `/dashboard/backup-restore?tab=object-storage` | S3-compatible bucket connection, credentials, and **Backups** enablement |

Legacy deep links `?tab=portable` and `?tab=cnpg-restore` redirect to **Backup**.

![Control Panel Backup and Restore workspace tabs](gen3-admin/images/cp-backup-restore.png)

## Object storage tab

Configure an operator-provided S3-compatible bucket for portable backup upload, catalog listing, and S3-based restore.

### Verified providers

| Provider | Setup runbook |
| --- | --- |
| Backblaze B2 | [Backblaze B2 Portable Backup Setup](gen3-admin/backblaze-b2-backup-setup) |
| Amazon S3 | [Amazon S3 Portable Backup Setup](gen3-admin/aws-s3-backup-setup) |
| MinIO | [Local MinIO Portable Backup Setup](gen3-admin/local-minio-backup-setup) |

If your deployment uses a legacy provider label not in this list, select one of the verified providers above and follow its setup checklist before running backups.

### Five-step setup flow

1. **Step 1 — Choose provider** — Select Backblaze B2, Amazon S3, or MinIO.
2. **Step 2 — Connection settings** — Enter endpoint (when required), bucket name, region, and path prefix.
3. **Step 4 — Save credentials to the cluster** — Paste provider access keys and click **Save credentials to cluster**. Keys are stored in the cluster for backup jobs, not in Settings JSON.
4. **Step 5 — Enable usage and save** — Check **Backups**, then click **Save Object Storage**.
5. On the **Backup** tab, click **Test bucket** to verify connectivity.

For private MinIO TLS, set **Endpoint CA secret** on the Backup tab (Advanced backup settings) before testing — see the MinIO setup runbook. Leave **Endpoint CA secret** empty for public Backblaze B2 and commercial Amazon S3.

## Backup tab

The Backup tab has three sections: scheduled automation, workstation download, and the S3 catalog.

### Scheduled portable backups

When **Enable scheduled portable backups (admin + tenant)** is checked, the Control Panel runs scheduled portable exports on the cron schedule you configure (UTC).

| Control | Purpose |
| --- | --- |
| **Portable backup schedule** | Preset (Daily, Weekly, Hourly, etc.) or custom six-field cron |
| **Hour / Minute / Weekday (UTC)** | Visible when using preset schedules |
| **Keep backups for** | Retention period (quick buttons: 30d, 90d, 365d) |
| **Run first backup immediately when enabled** | Triggers an export as soon as automation is saved |
| **Suspend schedule (keep settings)** | Pauses scheduled runs without losing configuration |

Status badges show reconcile state, bucket preflight result, last run timestamp, and error text when present.

#### Advanced backup settings

Expand **Advanced backup settings** for:

| Field | When to use |
| --- | --- |
| **Portable backup cron schedule (six fields)** | Override the preset with a custom UTC cron expression |
| **Endpoint CA secret (private S3 only)** | Name of a cluster TLS CA secret for private MinIO endpoints. **Leave empty** for Backblaze B2 and commercial AWS — setting this incorrectly breaks public cloud buckets. |

Scheduled backups do **not** reconcile legacy CNPG Barman `ScheduledBackup` resources. Upgrading from older releases removes those on save.

### Backup actions

| Action | Purpose |
| --- | --- |
| **Save** | Persists schedule, retention, and advanced settings |
| **Run backup now** | Enqueues a portable export immediately (uploads to S3 when object storage is configured) |
| **Test bucket** | Verifies object-storage credentials and S3 reachability (PutObject, List, Get probes) |

Export job progress phases: preflight → dump admin database → dump tenant database → archive → completed.

### Portable backup download

**Download portable backup** creates a portable archive and downloads it to your workstation. This download does **not** upload to object storage.

- Filenames include the namespace name, GT AI OS version, and UTC datetime.
- License entitlements and API key secrets are **not** included in the archive.
- GT API key setup metadata is included when present, but bearer tokens must be rotated after restore.

Super Admin only.

### Backup catalog

**Backup catalog** lists portable archives already stored in your configured bucket.

| Action | Purpose |
| --- | --- |
| **Refresh catalog** | Re-fetch the object list from S3 |
| **Download portable backup archive** | Download a catalog row to your workstation |

Each row shows platform version, timestamp, and size. Legacy Barman `base/` prefix rows may appear as informational entries only — they are **not** restorable through the Control Panel Restore tab.

## Restore tab

The Restore tab is a two-column workspace: upload and S3 catalog on the left, validation and apply on the right.

### Before you apply — prerequisites

For **cross-deployment restore** (restoring onto a different deployment or namespace than the backup source), the Control Panel shows a **Before you apply — new instance prerequisites** checklist:

- Deploy the target instance at the **same or newer** GT AI OS version than the backup source.
- Confirm admin and tenant database clusters report healthy before starting restore.
- Apply a valid license for this deployment before restore (or plan to apply immediately after).
- Sign in as a Super Admin on the target Control Panel before starting restore.

For **same-deployment restore**, a shorter pre-apply checklist covers post-restore re-configuration expectations.

### Workstation upload (Path A)

1. Under **Portable backup upload**, select a `.tar.gz` archive from your workstation.
2. Click **Validate portable backup**.
3. Review results in the **Restore validation** panel on the right.

Use archives downloaded from another GT3 instance, from the Backup tab catalog, or from your S3 provider console.

### Restore from object storage (Path B)

1. Under **Restore from object storage**, click **Refresh catalog** if needed.
2. Select a row and click **Restore from S3**.
3. The server fetches and validates the archive without a browser upload.

Requires object storage configured on this deployment with access to the source bucket.

### Restore validation panel

After validation, the right column shows:

| Section | What it tells you |
| --- | --- |
| **Manifest preview** | Backup format, source deployment ID, archive size, database dump presence |
| **Restored from backup** | Application data that will be replaced (users, agents, conversations, datasets, models, etc.) |
| **Kept on this deployment** | License/seat rows and existing Control Panel provider API keys preserved on the target |
| **Not restored** | Secrets never in the archive (provider API keys, GT API bearer tokens) |
| **After restore** | Actions you must take post-restore (re-enter keys, rotate GT API tokens) |
| **Compatibility warnings** | Non-blocking notices (version mismatch, cross-deployment identity, missing config sidecar, CP_DATA_KEY mismatch) |
| **Restore blocked** | Hard errors that prevent apply (for example backup migration version newer than target) |

Restore is blocked until all compatibility **errors** are resolved. **Warnings** do not block apply but require operator attention afterward.

### Destructive confirmation and apply

Before **Start restore**:

1. Read the warning: restore replaces application data in the live admin and tenant databases. Expect Control Panel and tenant downtime. License entitlements and provider API keys already on this deployment are not overwritten.
2. Check **I understand restore replaces application data on this instance and may interrupt access until databases are healthy again.**
3. Type **`PORTABLE RESTORE`** exactly in the confirmation field.
4. Click **Start restore**.

Apply progress phases: scale down workloads → restore admin database → post-restore admin reconcile → restore tenant database → post-restore tenant reconcile → post-restore finalization → scale up workloads → run migrations → completed.

When restore completes, Control Panel and tenant workloads may restart. **Sign in again** — all sessions are cleared automatically.

Super Admin only.

## What is restored, kept, and excluded

### Restored from backup

- Users, roles, agents, conversations, datasets, models, and other application data from the backup.
- Control Panel settings from `config/control-panel-config.json` when the archive includes that sidecar (branding, compliance mode, SMTP/billing configuration, and related setup).
- Tenant GT API setup from `config/tenant-gt-api-config.json` when present: key names, scopes, bindings, aliases, agent exposures, and audit history.

### Kept on this deployment

- **License and seat entitlements** already on this deployment (`licenses` and `license_seats` tables are never replaced from the archive).
- **Control Panel provider API keys** already on this instance (`api_keys` table is excluded from the archive).

### Not restored (secrets never in archive)

- Control Panel provider API key secrets — re-enter under [Models](gen3-admin/models) after restore.
- GT API bearer tokens — rotate restored keys in the tenant app **Management → GT API** workspace to issue new tokens.
- Kubernetes cluster secrets (`CP_DATA_KEY`, tunnel tokens, backup credentials).
- Upstream IdP app registrations — update redirect URIs and ACS URLs in your identity provider console.

### After restore — operator actions

- Re-enter Control Panel provider API keys under [Models](gen3-admin/models).
- Rotate every restored GT API key in the tenant app, then reconfigure each external API client with the new bearer secret.
- Verify [SSO Providers](gen3-admin/sso) redirect URIs and SAML ACS URLs match this deployment's public hostnames.
- Configure [Email Settings](gen3-admin/email-settings) (SMTP) before relying on password-reset email for restored operator accounts.

## CP_DATA_KEY and encrypted settings

Each deployment has its own encryption key for sensitive Control Panel values at rest, including:

- Upstream identity-provider client secrets
- SMTP transport password
- SCIM bearer tokens
- Two-factor authentication secrets and recovery codes

Portable backup **does not** export or migrate this key. The target deployment always keeps its own key.

| Scenario | What to expect |
| --- | --- |
| **Same deployment rebuild** (same encryption key) | Encrypted fields restored from the archive decrypt normally on the target. |
| **Different deployment** (different encryption key) | Restored encrypted fields will not decrypt. Re-enter OIDC client secrets, SMTP password, and SCIM tokens; reset operator 2FA where decryption errors appear. |

Provider API keys are excluded from the archive regardless of encryption key — always re-enter them after restore.

## Enterprise license after restore

Portable manifests record the source deployment UUID. After restore:

| Condition | License behavior |
| --- | --- |
| Source and target deployment UUIDs **match** | Activated enterprise license is **kept** when the license file still validates for that UUID. |
| Source and target deployment UUIDs **differ** | Entitlement is **suspended** until you apply a new license minted for the target deployment ID. |

Verify license and seat counts under [Licenses](gen3-admin/licenses) and billing surfaces after every restore.

## Post-restore obligations

Database restore success does **not** restore Kubernetes secrets or upstream IdP registrations. Complete every item below before returning users to the deployment.

### Sign-in and sessions

- Sign in again to the Control Panel — sessions are cleared automatically after restore completes.
- Restored operator accounts keep their **source passwords** until changed.
- For **cross-deployment restore**, sign in with the bootstrap super-admin email and the **target** deployment namespace secret password (not the source deployment password). Retrieve the bootstrap password with `gt-ai-os-admin bootstrap-creds` for your namespace — it is never shown in the browser.
- Configure [Email Settings](gen3-admin/email-settings) before relying on password reset for restored operator accounts.

### License and billing

- Verify license and seat counts under [Licenses](gen3-admin/licenses).
- When deployment UUIDs differ from the backup source, apply a new enterprise license for this deployment.

### API keys and external integrations

- Re-enter Control Panel provider API keys under [Models](gen3-admin/models) — secrets are never included in portable backups.
- Rotate every restored tenant GT API key in the tenant app **Management → GT API**, then update each external API client with the new bearer secret.

### Identity and encrypted configuration

- Restore finalization re-syncs OIDC redirect URIs and restarts auth workloads — verify Google/OIDC redirect URIs in your IdP still match [SSO Providers](gen3-admin/sso) settings.
- Register **both** Control Panel and tenant upstream OIDC redirect URIs and SAML ACS URLs when SSO is used on both login surfaces.
- If this cluster uses a different encryption key than the backup source, re-enter OIDC client secrets, SMTP password, and SCIM tokens; reset 2FA if decryption errors appear.

### Smoke checks

- Send a tenant chat message and confirm default models resolve.
- Run a dataset search.
- Spot-check [Settings](gen3-admin/settings) branding, compliance mode, and tenant color palette when the archive included a control-panel config sidecar.

## Cross-deployment Post-Restore Setup

When the backup source namespace or deployment UUID differs from the restore target, the Control Panel launches a guided **Post-Restore Setup** flow in the sidebar after restore completes.

Open **Post-Restore Setup** (or follow the **Start post-restore setup** link on the Restore tab) to walk through:

1. Cross-deployment restore welcome
2. Bootstrap sign-in confirmation
3. Apply enterprise license
4. Control Panel provider API keys
5. Rotate tenant GT API keys
6. Auth redirect URI verification
7. SSO client secrets (when encryption keys differ)
8. Two-factor reset (cross-deployment only)
9. SMTP password (cross-deployment only)
10. Settings spot-check
11. Inference smoke checks
12. Complete

**Same-deployment restores** use the static checklist on the Restore tab only — no guided Post-Restore Setup flow.

## Partial failure recovery

Portable restore apply is **destructive** and **not transactional** across admin and tenant databases. If apply fails after the admin database is restored but before the tenant restore completes, the deployment is in an **inconsistent** state. The Control Panel does **not** roll back the admin database.

**Recovery:**

1. Treat the deployment as inconsistent until a full restore succeeds.
2. Identify and fix the underlying error if possible (disk space, database memory limits, corrupt archive).
3. **Re-run a full destructive portable restore** from the same known-good archive — new validation, new destructive confirmation, new apply. Do not attempt to resume only the tenant phase.
4. Complete the post-restore checklist after successful apply.

There is no supported way to undo a partial admin restore without replacing both databases from a portable archive.

## CNPG/Barman vs portable backup

| Concern | CNPG/Barman (infrastructure) | Portable backup (Control Panel) |
| --- | --- | --- |
| Mechanism | Physical base backups + WAL archiving to S3 | Logical PostgreSQL dumps in one tar archive |
| Primary use | Operator infrastructure drills, GitOps-managed retention | Disaster recovery, GT3→GT3 migration, fresh-instance restore |
| Operator artifact | Legacy Barman `base/<id>/` trees (informational in catalog only) | `gt3-portable-backup-v1` under `{prefix}/portable/` |
| Restore UX | GitOps/infrastructure only — not the shipped Restore tab | **Restore** tab — workstation upload or S3 fetch |

Use **portable tar** for application data recovery and migration. CNPG physical backup remains infrastructure substrate managed outside the Control Panel.

## Recommended workflows

### Routine backup posture

1. Configure object storage on the **Object storage** tab (or [Settings](gen3-admin/settings)).
2. Enable scheduled portable backups for admin + tenant.
3. Save automation settings and confirm reconcile status is ok.
4. Run **Test bucket** before the first scheduled or on-demand backup.
5. Periodically run **Run backup now** and confirm new rows appear in the portable catalog.

### Off-site artifact copy

1. Refresh the catalog after a successful backup.
2. Download the `.tar.gz` archive and store it per your retention policy.

### GT3→GT3 migration to a new deployment

**Option A — S3 handoff (no workstation copy):**

1. Confirm a portable tar exists in the source bucket catalog.
2. Install GT AI OS on the target deployment (same or newer version).
3. Configure the same bucket on the target **Object storage** tab.
4. On the target **Restore** tab, use **Restore from S3** on the catalog row.

**Option B — Workstation handoff:**

1. Download the tar from the source catalog or S3 provider console.
2. Install GT AI OS on the target deployment.
3. On the target **Restore** tab, upload the archive and validate.

Both options require the full post-restore checklist and guided Post-Restore Setup for cross-deployment restores.

## Troubleshooting

### Test bucket failures

| Problem | What to check |
| --- | --- |
| Access denied (403) | Provider credentials have read/write on the correct bucket; **Save credentials to cluster** completed before **Save Object Storage** |
| Wrong endpoint | Endpoint URL matches your provider's S3 API URL for that bucket/region |
| Region mismatch | Region field matches the region embedded in the endpoint URL |
| Timeout | Cluster pods can reach the S3 endpoint (network, firewall, DNS from inside the cluster) |
| TLS / certificate error (MinIO) | Use a cluster-trusted certificate, or set **Endpoint CA secret** on the Backup tab per your installation guide |
| Public bucket broken after MinIO setup | Clear **Endpoint CA secret** under Advanced backup settings — it breaks public cloud buckets |

### Export / Run backup now failures

| Problem | What to check |
| --- | --- |
| Job blocked at start | Admin and tenant database clusters must be healthy |
| Dump fails / connection errors | Database pods may need more memory for large tenant databases — contact your platform operator if dumps fail with connection or OOM errors |
| Upload fails after archive created | Object storage credentials and bucket settings; run **Test bucket** first |
| Job already running | Wait for the current portable job to finish — only one runs at a time |

### Restore validation and apply failures

| Problem | What to check |
| --- | --- |
| Restore blocked | Compatibility errors — backup migration version may be newer than target; upgrade target GT AI OS version first |
| Upload too large | Use **Restore from S3** for archives over ~2 GiB |
| Apply failed mid-way | Deployment may be inconsistent — re-run **full** destructive restore from the same archive (see Partial failure recovery) |
| Cannot sign in after restore | Use bootstrap credentials for cross-deployment restore; other restored accounts use source passwords |
| Decryption errors on SSO/SMTP | Different encryption key on target — re-enter secrets under [SSO Providers](gen3-admin/sso) and [Email Settings](gen3-admin/email-settings) |

## Related pages

- [Backblaze B2 Portable Backup Setup](gen3-admin/backblaze-b2-backup-setup)
- [Amazon S3 Portable Backup Setup](gen3-admin/aws-s3-backup-setup)
- [Local MinIO Portable Backup Setup](gen3-admin/local-minio-backup-setup)
- [Settings](gen3-admin/settings)
- [Licenses](gen3-admin/licenses)
- [Models](gen3-admin/models)
- [SSO Providers](gen3-admin/sso)
- [Email Settings](gen3-admin/email-settings)
- [Updates](gen3-admin/updates)
- [Dashboard](gen3-admin/dashboard)

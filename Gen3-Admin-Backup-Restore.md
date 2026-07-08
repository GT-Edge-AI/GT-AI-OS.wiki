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

Configure an operator-provided S3-compatible bucket for portable backup upload, catalog listing, and S3-based restore. All settings on this tab are saved when you click **Save Object Storage** (connection fields and **Backups** toggle). Credentials are saved separately with **Save credentials to cluster**.

**Access:** Super Admins and environment admins can edit object storage settings. Other roles see a read-only notice.

### Verified providers

| Provider | Setup runbook |
| --- | --- |
| Backblaze B2 | [Backblaze B2 Portable Backup Setup](gen3-admin/backblaze-b2-backup-setup) |
| Amazon S3 | [Amazon S3 Portable Backup Setup](gen3-admin/aws-s3-backup-setup) |
| MinIO | [Local MinIO Portable Backup Setup](gen3-admin/local-minio-backup-setup) |

If your deployment uses a legacy provider label not in this list, a callout appears naming that provider as **(not verified)**. Select Backblaze B2, Amazon S3, or MinIO and follow the setup checklist before running backups.

### Step 1 — Choose provider

| Field | What it does |
| --- | --- |
| **Provider dropdown** | Selects which S3-compatible API GT AI OS uses for backup jobs. Changing provider applies provider-specific defaults (endpoint style, region key names). |
| **Intro text below dropdown** | Short summary of what to create in the provider console before filling connection fields. |
| **View instructions link** | Opens the provider setup runbook in Instructions (B2, AWS, or MinIO). |

### Step 2 — Connection settings (field reference)

Connection fields change labels and hints based on the selected provider.

#### Backblaze B2

| Field | Label in UI | What to enter | What it controls |
| --- | --- | --- | --- |
| Endpoint | **B2 S3 endpoint URL** | `https://s3.<region>.backblazeb2.com` (example: `https://s3.us-west-004.backblazeb2.com`) | S3 API base URL for backup upload, catalog list, and restore fetch. Copy from Backblaze → Buckets → your bucket → **S3 Endpoint**. Must match the region field. When you change the endpoint, the Control Panel may auto-fill **B2 region** from the hostname. |
| Bucket | **B2 bucket name** | Exact bucket name from Backblaze (case-sensitive) | Target bucket for portable archives under `{pathPrefix}/portable/`. Not the bucket ID. |
| Region | **B2 region** | Region segment from the endpoint (example: `us-west-004`) | Sent with credential save and used for SigV4 signing. Must match the region embedded in the endpoint URL. |
| Path prefix | **Path prefix in bucket** | Logical folder name (example: `production`) — no leading or trailing `/` | Groups this deployment’s archives. Portable tars land at `{pathPrefix}/portable/{backupSetId}/…`. Test bucket writes a probe file under `{pathPrefix}/gt-ai-os-preflight-….txt`. |

#### Amazon S3

| Field | Label in UI | What to enter | What it controls |
| --- | --- | --- | --- |
| Endpoint | **S3 endpoint URL (optional for AWS)** | Leave **empty** on commercial AWS, or `https://s3.<region>.amazonaws.com` for GovCloud/custom endpoints | Empty uses standard AWS virtual-hosted bucket signing. Required for AWS GovCloud partitions. |
| Bucket | **S3 bucket name** | Exact bucket name (case-sensitive) | Dedicated bucket for GT portable backups. |
| Region | **AWS region** | Must match bucket region (example: `us-east-1`) | Required. Used for signing and credential storage. Defaults to `us-east-1` when empty on first AWS selection. |
| Path prefix | **Path prefix in bucket** | Logical folder (example: `production`) | Portable files go under `{pathPrefix}/portable/`. |

#### MinIO

| Field | Label in UI | What to enter | What it controls |
| --- | --- | --- | --- |
| Endpoint | **MinIO S3 API URL** | `https://host:9000` (API port, not console `9001`) | Must be reachable from **Control Panel pods inside the cluster**, not only from your browser. |
| Bucket | **MinIO bucket name** | Bucket with read/write for your access key | Target bucket for portable archives. |
| Region | **Signing region (informational)** | Usually `us-east-1` | MinIO SigV4 signing label; often left at default. |
| Path prefix | **Path prefix in bucket** | Logical folder for this deployment | Same layout as B2/AWS under `{pathPrefix}/portable/`. |

### Advanced (optional) — object storage

Expand **Advanced (optional)** on the Object storage tab for cluster secret wiring. Leave all defaults unless your installation guide says otherwise.

| Field | Default | What it does |
| --- | --- | --- |
| **Credentials secret name** | `cnpg-backup-creds` | Kubernetes Secret name where **Save credentials to cluster** writes access keys. Must not contain `/`. GT AI OS backup jobs read credentials from this secret — they are never stored in Settings JSON. |
| **Session token secret key** | `ACCESS_SESSION_TOKEN` (placeholder) | Key name inside the credentials secret for temporary STS-style session tokens. Leave empty for Backblaze B2 and MinIO static access keys. Only use when your provider supplies short-lived session credentials. |
| **Region key inside the Secret** | `B2_REGION` (B2), `AWS_REGION` (AWS/MinIO) | Which key in the credentials secret holds the region string written when you save credentials. Advanced operators only. |

### Step 4 — Save credentials to the cluster

Credentials are **not** saved by **Save Object Storage**. Use **Save credentials to cluster** after entering keys below.

#### Backblaze B2 credential fields

| Field | What to enter |
| --- | --- |
| **Application Key ID** | Backblaze key ID from Application Keys (starts with `003…`). |
| **Application Key secret** | Full application key secret (often `K005…`; may include `/`). Password field — not the key ID. |
| **Or paste combined Application Key (optional)** | When Backblaze shows key ID and secret together as one string (`003…/secret` or `003…:secret`). Slashes in the secret are allowed. Use this **or** the two fields above. |

You must provide either (Key ID + secret), (Key ID + combined field), or (combined field alone). After save, the form clears for security.

#### Amazon S3 credential fields

| Field | What to enter |
| --- | --- |
| **Access key ID** | IAM access key ID (often starts with `AKIA`). |
| **Secret access key** | IAM secret access key paired with the access key above. Both required. |

#### MinIO credential fields

| Field | What to enter |
| --- | --- |
| **Access key ID** | MinIO access key (`MINIO_ROOT_USER` or service account key). |
| **Secret access key** | MinIO secret key paired with the access key above. Both required. |

**Save credentials to cluster** writes keys into the cluster secret named in **Credentials secret name**. Success shows **Backup credentials saved.**

### Step 5 — Enable usage and save

| Field / action | What it does |
| --- | --- |
| **Backups** checkbox | When checked, this bucket is used for scheduled portable backups, **Run backup now** uploads, and S3 catalog listing/restore. When unchecked, connection settings are saved but backup jobs do not upload to S3. |
| **Save Object Storage** | Persists provider, endpoint, bucket, region, path prefix, advanced secret names, and **Backups** toggle to Control Panel settings. Does **not** save credential values — use Step 4 for keys. After save, open the **Backup** tab and run **Test bucket**. |

For MinIO with private TLS, set **Endpoint CA secret** on the Backup tab before **Test bucket** (see MinIO setup runbook). Leave **Endpoint CA secret** empty for public Backblaze B2 and commercial Amazon S3.

## Backup tab

The Backup tab has three cards: **Scheduled backups**, **Portable backup download**, and **Backup catalog**.

**Access:** Schedule settings are editable by Super Admins and environment admins. **Download portable backup**, catalog download, and restore actions require **Super Admin**.

### Scheduled backups — status badges

Badges appear above the schedule form after settings reconcile or bucket checks run.

| Badge | Meaning |
| --- | --- |
| **Reconcile ok** | Backup automation settings were applied successfully in the cluster. |
| **Reconcile error** | Settings could not be reconciled — expand **Advanced backup settings** for preflight error text; fix schedule or bucket configuration and **Save** again. |
| **Not reconciled yet** | Automation has not been saved or reconciled since last change. |
| **Bucket ok** | Last **Test bucket** (preflight) succeeded — credentials, endpoint, and S3 probes passed. |
| **Bucket failed** | Last preflight failed — check object storage settings and credentials before scheduled or on-demand backups. |

If **Endpoint CA secret** is set while using Backblaze B2, a red alert appears: **Clear Endpoint CA secret under Advanced — it breaks public cloud buckets.**

### Scheduled backups — schedule fields

| Field | What it does |
| --- | --- |
| **Enable scheduled portable backups (admin + tenant)** | Master switch. When on, the Control Panel runs portable exports on the cron schedule below. Always backs up **both** admin and tenant databases together — there is no per-database toggle in the UI. When off, the schedule is retained but no automatic exports run (unless you use **Run backup now**). |
| **Portable backup schedule** | Preset dropdown for common cadences. Changing preset rebuilds the six-field UTC cron. Options shown: **Daily**, **Weekly**, **Every 4 hours**, **Every 8 hours**, **Every 12 hours**. (Additional presets such as Hourly exist in the cron interpreter but are not in the simplified dropdown — use **Advanced backup settings** raw cron for those.) |
| **Hour (UTC)** | Shown for **Daily** and **Weekly** presets. Hour of day (0–23) when the backup runs. All times are **UTC**, not local timezone. |
| **Minute (UTC)** | Shown for **Daily** and **Weekly** presets. Minute (0–59) within the chosen hour. |
| **Weekday** | Shown for **Weekly** preset only. Day of week (Sunday–Saturday) when the weekly backup runs. |
| **Schedule summary line** | Human-readable description below the controls (example: `Daily at 02:00 UTC`, `Every 4 hours from midnight UTC (:00)`). Updates as you change presets or wall-clock fields. If the raw cron does not match a preset, shows **Advanced: …** or **Custom schedule (verify six-field cron)**. |
| **Keep backups for** | Retention policy string for backups stored in object storage (Barman-style duration, example `30d`, `90d`, `365d`). Quick buttons **30d**, **90d**, **365d** fill the text field; you can type any supported retention string manually. Controls how long old portable objects remain in the bucket before expiration logic applies. |
| **Save** | Writes schedule, retention, enable flag, and advanced options to settings and triggers reconcile. Disabled if the six-field cron is invalid. |
| **Run backup now** | Starts an immediate portable export job (same tar as scheduled backup). Uploads to S3 when object storage is configured and **Backups** is enabled. Disabled while scheduled backups are disabled or a run is already in progress. Shows job ID and backup set ID in the success notice when returned. |
| **Test bucket** | Runs S3 preflight without creating a backup: verifies credentials secret, endpoint reachability, PutObject, List, and Get against `{pathPrefix}/`. Use after first object storage setup or credential rotation. Updates **Bucket ok/failed** badge. |

**Export job phases** (for **Run backup now** and scheduled runs): `preflight` → `dump-admin` → `dump-tenant` → `archive` → `completed`.

Scheduled backups do **not** reconcile legacy CNPG Barman `ScheduledBackup` resources. Upgrading from older releases removes those on save.

#### Portable backup schedule presets (reference)

| Preset | Cron behavior (UTC) |
| --- | --- |
| Daily | Once per day at chosen hour:minute |
| Weekly | Once per week on chosen weekday at hour:minute |
| Every 12 hours | Runs at 00:00 and 12:00 UTC |
| Every 8 hours | Three runs per day from midnight UTC |
| Every 4 hours | Six runs per day from midnight UTC |

### Advanced backup settings — field reference

Expand **Advanced backup settings** on the Scheduled backups card. These fields are saved with **Save** on the main form (not a separate button).

| Field | What it does |
| --- | --- |
| **Portable backup cron schedule (six fields)** | Raw cron expression: `second minute hour day-of-month month day-of-week` (seconds first). Example daily at 02:30 UTC: `0 30 2 * * *`. Invalid cron disables **Save**. Use when presets do not match your required cadence (for example hourly or every 2/6 hours). |
| **Endpoint CA secret (private S3 only)** | Name of a Kubernetes TLS CA secret mounted for private MinIO (or other private S3) certificate trust. **Leave empty** for Backblaze B2 and commercial Amazon S3 — a non-empty value here breaks public cloud bucket connectivity. Set on Backup tab, save with **Save**, then **Test bucket**. |
| **Run first backup immediately when enabled** | When checked, turning on scheduled backups or saving with automation enabled triggers an export right away instead of waiting for the next cron slot. |
| **Suspend schedule (keep settings)** | Pauses scheduled runs while keeping cron, retention, and enable checkbox state. Use during maintenance without losing configuration. **Run backup now** may still be available depending on enable state. |
| **Preflight error text** | When bucket preflight fails, error detail appears at the bottom of Advanced settings. |

### Portable backup download — field reference

| Element | What it does |
| --- | --- |
| Section description | Explains that this path creates a workstation copy only — no S3 upload. Same archive format as scheduled/on-demand backups. Filename example: `gt3-portable-backup-{namespace}-{version}-{datetime}.tar.gz`. |
| **Download portable backup** | Starts an export job (`preflight` → dumps → `archive` → `completed`). Super Admin only. Disabled while another portable job is active. |
| **Export job** panel | Shows job status badge, current **Phase** (`preflight`, `dump-admin`, `dump-tenant`, `archive`, `completed`, or `failed`), optional progress message and percent, archive size when known, job ID, and start/complete timestamps. Polls automatically until complete or failed. |
| **Download portable backup archive** link | Appears when export status is `completed` and download is ready. Browser download of the tar. Shows filename beside the link when available. |

License entitlements and API key secrets are **not** included. GT API key metadata may be included when present; rotate bearer tokens after restore.

### Backup catalog — field reference

| Element | What it does |
| --- | --- |
| **Refresh catalog** | Re-lists portable archives from object storage under your configured prefix. Shows **Catalog fetched** timestamp and archive count. |
| **Platform version** column | GT AI OS version from archive metadata (`aiOsVersion`). Also shows **backup set ID** (`backupSetId`) when present and the archive filename. |
| **When** column | Timestamp of the backup (from catalog metadata). |
| **Size** column | Compressed tar size in human-readable units. |
| **Download portable backup archive** (per row) | Super Admin download of that S3 object — same bytes as provider console download. |
| Empty state | **No portable backup archives found…** — enable backups, run **Run backup now**, then refresh. |
| Legacy rows | Old Barman `base/` prefix entries may appear for information only — **not** restorable via Restore tab. |

Filename pattern: `gt3-portable-backup-{namespace}-{gt-ai-os-version}-{datetime}.tar.gz`

## Restore tab

Two-column layout: **Portable backup upload** and **Restore from object storage** on the left; **Restore validation** (sticky) on the right. **Restore progress** appears below after apply starts.

**Access:** Super Admin only for upload, validate, S3 restore, and apply.

### Portable backup upload — field reference

| Field / action | What it does |
| --- | --- |
| **Portable backup archive (.tar.gz)** | File picker accepting `.tar.gz`, `.tgz`, and gzip MIME types. Maximum upload size approximately **2 GiB** — use S3 restore for larger archives. Selecting a new file clears any prior validation results. |
| **Validate portable backup** | Uploads the file to the Control Panel for preflight: manifest parse, checksum verification, excluded-table policy, compatibility vs target version and deployment identity. Does **not** modify databases. Results appear in **Restore validation** on the right. Disabled until a file is selected or while validating. |

### Restore from object storage — field reference

Same catalog table as Backup tab with an additional per-row action:

| Field / action | What it does |
| --- | --- |
| **Refresh catalog** | Same as Backup tab — lists `{pathPrefix}/portable/` objects. |
| **Restore from S3** (per row) | Server-side fetch and preflight of that object key — no browser upload. Shows **Validating…** while running. Requires object storage configured with access to the bucket containing the archive. |

### Restore validation panel — field reference

Title is **Restore validation** for workstation upload or **S3 restore validation** after S3 fetch.

#### Idle state

Before validation: *Validate a portable backup upload or select an archive from object storage. Results appear here before you start restore.*

#### Manifest preview (after successful preflight)

| Line / section | Meaning |
| --- | --- |
| **Backup:** timestamp · AI OS version · namespace | When and where the archive was created. **Unexpected format** badge if not `gt3-portable-backup-v1`. |
| **Restoring onto:** | Target deployment GT AI OS version. |
| **Source deployment ID:** | UUID from backup manifest (`sourceDeploymentUUID`) — compare to target for license and cross-deployment detection. |
| **Archive size (uncompressed):** | Sum of dump and sidecar sizes before compression. |
| **Database dumps:** | Lists `gt3_admin.dump` and/or `gt3_tenant.dump` with uncompressed sizes. |
| **Restored from backup** | Bullet list of application data that will replace live DB contents (users, agents, conversations, datasets, models; plus config sidecars when present). |
| **Kept on this deployment** | License/seats and existing Control Panel provider API keys on target are preserved. |
| **Not restored** | Secrets never in archive (provider API keys, GT API bearer tokens, cluster secrets). |
| **After restore** | Required operator follow-ups (re-enter keys, rotate GT API, SSO URLs). |

#### Compatibility warnings and errors

| Section | Behavior |
| --- | --- |
| **Compatibility warnings** | Non-blocking notices: version mismatch, cross-deployment namespace/UUID, missing config sidecar, Postgres major difference, likely encryption key mismatch. Review before apply; restore can proceed. |
| **Restore blocked** | Hard **errors** — apply disabled until resolved. Common block: backup database migration version newer than target (upgrade target GT AI OS first). |

#### Before you apply checklist

Shown inside validation panel before destructive confirm:

| Mode | Heading | Content |
| --- | --- | --- |
| Cross-deployment | **Before you apply — new instance prerequisites** | Target version ≥ source; DB clusters healthy; valid license plan; Super Admin signed in. |
| Same deployment | **Before you apply — post-restore re-configuration** | Expectations for secrets, keys, and SSO after restore. |

#### Destructive restore confirmation

| Field / action | What it does |
| --- | --- |
| **Warning** text | Restore replaces live admin and tenant application data; downtime expected; target license and existing provider keys not overwritten. |
| **I understand restore replaces application data…** checkbox | Required acknowledgment before apply. |
| **Type `PORTABLE RESTORE` to confirm** | Must match exactly (case-sensitive). Prevents accidental apply. |
| **Start restore** | Submits destructive apply using preflight `jobId`. Disabled when compatibility errors exist, checkbox unchecked, or confirmation phrase wrong. Consumes preflight job — failed apply requires new validation to retry. |

### Restore progress — field reference

Appears after **Start restore** succeeds.

| Element | What it does |
| --- | --- |
| **Restore job** panel | Status badge (`scale-down`, `restore-admin`, `post-restore-admin`, `restore-tenant`, `post-restore-tenant`, `post-restore`, `scale-up`, `migrations`, `completed`, `failed`), phase message, optional percent, job ID, timestamps, error text on failure. |
| **After restore — operator checklist** | Static checklist when status is `completed`. |
| **Start post-restore setup** button | Shown for cross-deployment restores only — opens guided Post-Restore Setup (`/dashboard/post-restore-quickstart`). |

When restore completes, **sign in again** — all Control Panel sessions are cleared automatically.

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

# Amazon S3 Portable Backup Setup

Connect GT AI OS **portable backups** (`gt3-portable-backup-v1`) to **Amazon S3**.

Use a **dedicated bucket** used only for GT backups. Keep **Backup & Restore → Object storage** open while you work.

---

## Quick checklist

1. Create an S3 bucket in your chosen **AWS region**.
2. Create an IAM **policy** scoped to that bucket only, attach it to an IAM **user**, create **access keys**.
3. On **Object storage**: provider **Amazon S3** → fill fields → **Save credentials to cluster** → enable **Backups** → **Save Object Storage**.
4. On the **Backup** tab: **Test bucket** (leave **Endpoint CA secret** empty on commercial AWS).

---

## Before you start

| You need | Example |
| --- | --- |
| S3 bucket name | `gt3-backup-prod` |
| AWS region | `us-east-1` (must match the bucket) |
| Path prefix | `gt-ai-os-dev` (often your Kubernetes namespace; no `/` at start or end) |

---

## Part 1 — Create the S3 bucket

1. AWS console → **S3** → **Create bucket**.
2. Enter **Bucket name** and **AWS Region**.
3. Leave other defaults → **Create bucket**.

---

## Part 2 — IAM policy (one bucket only)

AWS does not offer a managed policy for a single bucket. Create a custom policy once:

1. **IAM** → **Policies** → **Create policy**.
2. Open the **Visual** tab → choose service **S3**.
3. Turn **on** only:
   - **ListBucket** (under List)
   - **GetObject**, **PutObject**, **DeleteObject** (under Read / Write)
4. **Resources** → **Specific**:
   - **bucket** → **Add ARN** → type your **bucket name only** → **Add**
   - **object** → **Add ARN** → same bucket name, object name **`*`** → **Add**
5. **Next** → name the policy (e.g. `GT3-backup-one-bucket`) → **Create policy**.

This allows Test bucket probes and portable archives anywhere under the bucket (including `{pathPrefix}/portable/`).

---

## Part 3 — IAM user and access keys

1. **IAM** → **Users** → **Create user** → user name e.g. `gt3-backup` → **Next**.
2. **Attach policies directly** → select **GT3-backup-one-bucket** → **Next** → **Create user**.
3. Open the user → **Security credentials** tab.
4. **Access keys** → **Create access key**.
5. Use case: **Application running outside AWS** → **Next** → **Create access key**.
6. Copy **Access key ID** and **Secret access key** (secret shown once).

---

## Part 4 — Control Panel Object storage

Go to **Backup & Restore → Object storage**.

### Step 1 — Provider

Select **Amazon S3**.

### Step 2 — Connection settings

| Form field | Example | Notes |
| --- | --- | --- |
| **S3 endpoint URL (optional for AWS)** | *(leave empty)* | Commercial AWS — leave blank for virtual-hosted S3 |
| **S3 bucket name** | `gt3-backup-prod` | Case-sensitive |
| **AWS region** | `us-east-1` | Must match bucket region; stored as `AWS_REGION` in the Secret |
| **Path prefix in bucket** | `gt-ai-os-dev` | Portable files go under `{pathPrefix}/portable/` |

**GovCloud:** set endpoint e.g. `https://s3.us-gov-west-1.amazonaws.com` and the matching **AWS region**; use GovCloud IAM credentials.

Leave **Credentials secret name** as `cnpg-backup-creds` unless your cluster uses another name.

### Step 4 — Save AWS IAM credentials to the cluster

Paste **Access key ID** and **Secret access key** → **Save credentials to cluster**.

### Step 5 — Enable usage and save

1. Check **Backups**.
2. Click **Save Object Storage**.

---

## Part 5 — Test on the Backup tab

1. Open the **Backup** tab.
2. Leave **Endpoint CA secret** **empty** for public AWS (`*.amazonaws.com`).
3. Click **Test bucket** — should report success.

**Optional:** **Run backup now** → confirm portable tar under `{pathPrefix}/portable/` in S3 and in the catalog.

---

## If Test bucket fails

| Problem | What to check |
| --- | --- |
| Wrong region | **AWS region** in Control Panel = bucket region |
| Access denied | IAM policy attached to user; **Save credentials to cluster** completed |
| Local RKE2 dev | From `gt-ai-os/`: `export GT_AI_OS_EXTERNAL_S3_BACKUP_BRIDGE_HOSTNAME=s3.<region>.amazonaws.com` then `./scripts/ensure-local-rke2-external-s3-backup-bridge.sh` |

**Optional — load credentials from your laptop instead of the form:**

```bash
export GT_AI_OS_NAMESPACE=gt-ai-os-dev
export GT_AI_OS_AWS_ACCESS_KEY_ID='AKIA…'
export GT_AI_OS_AWS_SECRET_ACCESS_KEY='…'
export GT_AI_OS_CONTROL_PANEL_BACKUP_REGION=us-east-1
./scripts/bootstrap-aws-backup-credentials.sh
```

You still must **Save Object Storage** in the Control Panel with bucket, region, and path prefix.

---

## Where files land in S3

```
{pathPrefix}/portable/{backupSetId}/gt3-portable-backup-….tar.gz
{pathPrefix}/portable/{backupSetId}/….manifest.json
```

---

## Related pages

- [Backup & Restore](gen3-admin/backup-restore)
- [Backblaze B2 Portable Backup Setup](gen3-admin/backblaze-b2-backup-setup)
- [Local MinIO Portable Backup Setup](gen3-admin/local-minio-backup-setup)

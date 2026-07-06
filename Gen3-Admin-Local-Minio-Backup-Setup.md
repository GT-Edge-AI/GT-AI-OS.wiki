# Local MinIO Portable Backup Setup

Connect GT AI OS **portable backups** (`gt3-portable-backup-v1`) to **MinIO** (local RKE2 lab, on-prem, or any S3-compatible MinIO endpoint).

Keep **Backup & Restore → Object storage** open while you work.

---

## Quick checklist

1. Have a MinIO **S3 API URL** reachable from **inside the cluster** (not `localhost` from your laptop).
2. Have a **bucket** and **access key** / **secret key**.
3. On **Object storage**: provider **MinIO** → fill connection fields → **Save credentials to cluster** → enable **Backups** → **Save Object Storage**.
4. On the **Backup** tab: set **Endpoint CA secret** if MinIO uses a private CA → **Test bucket**.

**Important:** Use the MinIO **API** port (often `9000` or `19000`), **not** the web console port (`9001` / `19001`).

---

## Before you start

| You need | Example (local fixture) |
| --- | --- |
| MinIO S3 API URL | `https://192.168.64.1:19000` |
| Bucket name | `gt-ai-os-backups` |
| Access key / secret key | From MinIO or the local fixture script |
| Path prefix | `gt-ai-os-dev` (often your namespace) |

---

## Option A — Local RKE2 fixture (recommended for dev)

On your **workstation** (with Docker, `kubectl`, and the `gt-ai-os/` repo):

```bash
cd gt-ai-os
export KUBECONFIG="$PWD/kubeconfig-rke2.yaml"
export GT_AI_OS_NAMESPACE=gt-ai-os-dev

eval "$(GT_AI_OS_NAMESPACE="$GT_AI_OS_NAMESPACE" ./scripts/setup-local-minio-backup-target.sh)"
```

The script:

- Starts Docker MinIO (**API port 19000**, console **19001**)
- Creates bucket **`gt-ai-os-backups`** (override with `GT_AI_OS_LOCAL_MINIO_BUCKET`)
- Applies Secrets **`cnpg-backup-creds`** and **`cnpg-backup-ca`** in your namespace
- Prints `export …` lines — **copy the endpoint URL, bucket, and path prefix from that output**

Credential files (if you need to paste into the form): `~/.gt-ai-os/local-minio-backup/access-key` and `secret-key`.

**Note:** The script already loads credentials into the cluster. You may still paste the same keys in Step 4 to confirm, or skip Step 4 if the Secret is already correct.

---

## Option B — Your own MinIO server

1. Run MinIO with **HTTPS** on a host reachable from cluster pods.
2. Create a bucket and access key with read/write on that bucket.
3. If MinIO uses a private or self-signed CA, create Kubernetes Secret **`cnpg-backup-ca`** with key **`ca.crt`** (PEM).

---

## Control Panel Object storage

Go to **Backup & Restore → Object storage**.

### Step 1 — Provider

Select **MinIO**.

### Step 2 — Connection settings

| Form field | Example (local fixture) | Notes |
| --- | --- | --- |
| **MinIO S3 API URL** | `https://192.168.64.1:19000` | From script output — host gateway IP, **not** `127.0.0.1` |
| **MinIO bucket name** | `gt-ai-os-backups` | |
| **Signing region (informational)** | `us-east-1` | MinIO SigV4 default |
| **Path prefix in bucket** | `gt-ai-os-dev` | Match `GT_AI_OS_NAMESPACE` / script `PATH_PREFIX` |

Leave **Credentials secret name** as `cnpg-backup-creds` unless your cluster uses another name.

### Step 4 — Save MinIO credentials to the cluster

Paste **Access key ID** and **Secret access key** → **Save credentials to cluster**.

(Skip if Option A already applied `cnpg-backup-creds` and you have not rotated keys.)

### Step 5 — Enable usage and save

1. Check **Backups**.
2. Click **Save Object Storage**.

---

## Backup tab — private TLS (required for local fixture)

1. Open the **Backup** tab.
2. Expand **Advanced backup settings**.
3. **Endpoint CA secret (private S3 only)** → `cnpg-backup-ca` (key **`ca.crt`** is the default).
4. Click **Save** on the backup automation form (top of the tab).

Do this **before** **Test bucket** when MinIO uses the fixture CA or any private TLS.

---

## Test on the Backup tab

1. Click **Test bucket** — should report success.
2. **Optional:** **Run backup now** → portable tar under `{pathPrefix}/portable/` in MinIO.

---

## If Test bucket fails

| Problem | What to check |
| --- | --- |
| Timeout | **MinIO S3 API URL** must work from a **pod**, not only from your browser — use host gateway IP |
| TLS / certificate error | Set **Endpoint CA secret** to `cnpg-backup-ca` on the **Backup** tab |
| Wrong port | API port **19000** or **9000**, not console **19001** / **9001** |
| Credentials | **Save credentials to cluster** or confirm `cnpg-backup-creds` exists in the namespace |

---

## Cleanup (local fixture only)

```bash
docker rm -f gt-ai-os-backup-minio
```

This does not remove Kubernetes Secrets `cnpg-backup-creds` / `cnpg-backup-ca`.

---

## Related pages

- [Backup & Restore](gen3-admin/backup-restore)
- [Backblaze B2 Portable Backup Setup](gen3-admin/backblaze-b2-backup-setup)
- [Amazon S3 Portable Backup Setup](gen3-admin/aws-s3-backup-setup)

# Local MinIO Portable Backup Setup

Connect GT AI OS **portable backups** (`gt3-portable-backup-v1`) to **MinIO** (on-prem or any S3-compatible MinIO endpoint).

Keep **Backup & Restore → Object storage** open while you work.

---

## Quick checklist

1. Have a MinIO **S3 API URL** reachable from **inside the cluster** (not `localhost` from your laptop).
2. Have a **bucket** and **access key** / **secret key**.
3. On **Object storage**: provider **MinIO** → fill connection fields → **Save credentials to cluster** → enable **Backups** → **Save Object Storage**.
4. On the **Backup** tab: set **Endpoint CA secret** if MinIO uses a private CA → **Test bucket**.

**Important:** Use the MinIO **API** port (often `9000`), **not** the web console port (`9001`).

---

## Before you start

| You need | Example |
| --- | --- |
| MinIO S3 API URL | `https://minio.example.com:9000` |
| Bucket name | `gt-ai-os-backups` |
| Access key / secret key | From your MinIO admin |
| Path prefix | `production` (logical folder under the bucket) |

---

## MinIO server setup

1. Run MinIO with **HTTPS** on a host reachable from cluster pods.
2. Create a bucket and access key with read/write on that bucket.
3. If MinIO uses a private or self-signed CA, create Kubernetes Secret **`cnpg-backup-ca`** with key **`ca.crt`** (PEM).

---

## Control Panel Object storage

Go to **Backup & Restore → Object storage**.

### Step 1 — Provider

Select **MinIO**.

### Step 2 — Connection settings

| Form field | Example | Notes |
| --- | --- | --- |
| **MinIO S3 API URL** | `https://minio.example.com:9000` | Must resolve and connect from **inside the cluster** |
| **MinIO bucket name** | `gt-ai-os-backups` | |
| **Signing region (informational)** | `us-east-1` | MinIO SigV4 default |
| **Path prefix in bucket** | `production` | Logical prefix for this deployment's portable archives |

Leave **Credentials secret name** as `cnpg-backup-creds` unless your cluster uses another name.

### Step 4 — Save MinIO credentials to the cluster

Paste **Access key ID** and **Secret access key** → **Save credentials to cluster**.

### Step 5 — Enable usage and save

1. Check **Backups**.
2. Click **Save Object Storage**.

---

## Backup tab — private TLS

If MinIO uses a private or self-signed CA:

1. Open the **Backup** tab.
2. Expand **Advanced backup settings**.
3. **Endpoint CA secret (private S3 only)** → `cnpg-backup-ca` (key **`ca.crt`** is the default).
4. Click **Save** on the backup automation form (top of the tab).

Do this **before** **Test bucket** when MinIO uses private TLS.

---

## Test on the Backup tab

1. Click **Test bucket** — should report success.
2. **Optional:** **Run backup now** → portable tar under `{pathPrefix}/portable/` in MinIO.

---

## If Test bucket fails

| Problem | What to check |
| --- | --- |
| Timeout | **MinIO S3 API URL** must work from a **pod**, not only from your browser |
| TLS / certificate error | Set **Endpoint CA secret** to `cnpg-backup-ca` on the **Backup** tab |
| Wrong port | API port **9000**, not console **9001** |
| Credentials | **Save credentials to cluster** or confirm `cnpg-backup-creds` exists in the namespace |

---

## Related pages

- [Backup & Restore](gen3-admin/backup-restore)
- [Backblaze B2 Portable Backup Setup](gen3-admin/backblaze-b2-backup-setup)
- [Amazon S3 Portable Backup Setup](gen3-admin/aws-s3-backup-setup)

# Install — Local NAT and DNS

Install GT AI OS on a single host so **internet** users open Control Panel and the tenant app on **public DNS names** (HTTPS port 443). **LAN** users can still use `https://<lan-ip>:3001` and `:3002`.

[← Back to installation hub](Gen3-Self-Hosted-Installation)

---

## Prerequisites

- Static **LAN IP** for the node
- Two **public DNS names** (for example `admin.example.com` and `tenant.example.com`)
- **DNS A records** for those names pointing at your edge IP
- Firewall **NAT**: public **TCP 443** → node **:3001** (Control Panel) and **:3002** (tenant app)
- Outbound HTTPS to [GitHub Releases](https://github.com/GT-Edge-AI/GT-AI-OS/releases) and **`ghcr.io/gt-edge-ai`**
- [Shared prerequisites](Gen3-Self-Hosted-Installation#shared-prerequisites)

---

## 1. Install the Quick Installer

To pin a release, set `TAG` before download (for example `TAG=v3.0.3`). The `.deb` filename uses semver **without** the `v` prefix (`3.0.3` for tag `v3.0.3`).

```bash
TAG="$(curl -fsSL https://api.github.com/repos/GT-Edge-AI/GT-AI-OS/releases/latest | grep '"tag_name"' | head -1 | cut -d'"' -f4)"
VER="${TAG#v}"
curl -fsSL -o /tmp/gt-ai-os.deb \
  "https://github.com/GT-Edge-AI/GT-AI-OS/releases/download/${TAG}/GT-AI-OS-Quick-Installer_${VER}_all.deb"
sudo apt install -y /tmp/gt-ai-os.deb
sudo -E gt-ai-os-operator
```

---

## 2. Operator menu

When the operator menu appears, choose the following:

| When you see | Choose |
|--------------|--------|
| **What do you want to do?** | **1** (Install) |
| **Install — choose style** | **1** (Interactive) |

---

## 3. Install wizard

When the install wizard prompts you, choose or enter the following:

| When you see | Choose or enter |
|--------------|-----------------|
| **Detected host** — use this? | **Y** |
| **Detected architecture** — use this package? | **Y** |
| **Kubernetes namespace** | Your namespace (for example `gt-ai-os-prod`) or **Enter** for the default |
| **GitHub authentication** (if shown) | Skip on public releases when the wizard continues without a token |
| **Choose a release** | Your release tag (for example **v3.0.3**) |
| **Deployment edge / access mode** | **2** |
| **Node IP for LAN browser URLs** | Node LAN IP (no `https://`, no port) |
| **Use the same node IP for Tenant App LAN URLs?** | **Y** or enter a second LAN IP |
| **Tenant public hostname** | FQDN only (for example `tenant.example.com`) |
| **Control Panel public hostname** | FQDN only (for example `admin.example.com`) |
| **How should GT AI OS use Kubernetes?** | **1** (Auto-detect) on a clean host |
| **Fresh install vs Resume** (if RKE2 is already running) | **1** Fresh; **2** Resume |
| **Wipe vs Abort** (if RKE2 artifacts exist but the API is down) | **1** Wipe |
| **Ready to install?** | **y** |

Save the **bootstrap Control Panel email** and **password** printed when the install finishes.

---

## 4. Log in to Control Panel

**Internet**

1. Open `https://<control-panel-fqdn>/login` (the Control Panel public hostname from the wizard).
2. Sign in with the bootstrap **email** and **password** from step 3.

**LAN**

- Control Panel: `https://<lan-ip>:3001/login`
- Tenant app: `https://<lan-ip>:3002/login`

To print bootstrap credentials again:

```bash
sudo env GT_AI_OS_ADMIN_CONFIG_DIR=/var/lib/gt-ai-os/admin \
  PATH="/var/lib/rancher/rke2/bin:/usr/local/bin:$PATH" \
  gt-ai-os-admin bootstrap-creds --namespace <your-namespace>
```

---

## Next step

[Self-Hosted Control Panel setup](Gen3-Self-Hosted-Control-Panel)

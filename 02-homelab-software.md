---
tags: [homelab, software, installation, siem, matrix, ollama, proxmox, opnsense, asus]
created: 2026-04-20
updated: 2026-04-21
status: finalised
links: "[[00-homelab-index]], [[01-homelab-hardware]], [[03-homelab-budget]]"
---

<div style="background: linear-gradient(135deg, #0f1a0f 0%, #1a2e1a 100%); border-radius: 12px; padding: 24px 28px; margin-bottom: 24px; border: 1px solid #3fb950;">
  <h1 style="color: #3fb950; font-family: 'Courier New', monospace; font-size: 1.8em; margin: 0 0 6px 0; letter-spacing: 2px;">💾 SOFTWARE STACK & INSTALLATION</h1>
  <p style="color: #718096; font-family: monospace; margin: 0; font-size: 0.9em;">100% open source · Self-hosted · No cloud · No subscriptions · No ads</p>
</div>

> [!abstract] Navigation
> ← [[00-homelab-index]] · [[01-homelab-hardware]] · [[03-homelab-budget]] →

---

## Deployment Phases

> [!tip] 🎨 Visualise the deployment pipeline with Gemini
> Paste the prompt below into [Google Gemini](https://gemini.google.com):

```
Create a software deployment pipeline diagram for a home lab build with sequential phases:

Show as a horizontal timeline of numbered cards connected by arrows, left to right:

PHASE 1 GROUP — label as "Phase 1: Core Infrastructure (ZimaBoard 2)" — group these four in one band:
  1A: Proxmox VE — bare metal install on ZimaBoard 2 64GB eMMC + storage pool config
  1B: OPNsense VM — firewall, VLANs 10/20/30/40/99, Suricata IDS, WireGuard VPN
  1C: Asus ZenWiFi XD4S 2-Pack — AiMesh pairing, AP mode, multi-SSID per VLAN (Home/IoT/Guest)
  1D: ES210X-M2 switch — Omada Controller in Docker, port VLAN assignments

Phase 2: Raspberry Pi 5 4GB — AdGuard Home DNS sinkhole + Unbound recursive resolver + Tailscale exit node
Phase 3: Wazuh SIEM — manager LXC + OpenSearch + Wazuh Dashboard + agents on all devices
Phase 4: Matrix Synapse — self-hosted homeserver + mautrix bridges (WhatsApp, Telegram, Signal, Discord)
Phase 5: Ollama AI — Llama 3.1 8B + Python alert bridge (Wazuh API → Ollama → Matrix room)
Phase 6: Monitoring — Grafana + Prometheus + Netdata + Uptime Kuma

Label each phase card with the device it runs on.
Colour coding: Phase 1 compute/VM = blue, network = cyan, Phase 2 DNS/RPi = orange, SIEM = red, comms = teal, AI = purple, monitoring = yellow, deferred = grey.
Dark background, clean modern pipeline arrows, professional style.
```

---

## Phase 1A — Proxmox VE (ZimaBoard 2 host)

> [!info] Runs on: **ZimaBoard 2 1664** (bare metal on 64GB eMMC) · [[01-homelab-hardware#1.1 ZimaBoard 2 1664 — Core Hypervisor + AI Node|→ hardware specs]] · [[03-homelab-budget#🛒 Item 1 — ZimaBoard 2 Bundle (~$553 AUD)|→ buy]]

```bash
# 1. Download Proxmox VE ISO → https://www.proxmox.com/en/downloads
# 2. Flash to USB with Rufus (DD mode) or Balena Etcher
# 3. Boot ZimaBoard 2 from USB — connect Mini DP → HDMI for initial setup
# 4. Install to eMMC (/dev/mmcblk0), skip SATA drives during install
# 5. Access web UI: https://192.168.1.x:8006

# Fix community repos (no subscription required)
echo "deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription" \
  > /etc/apt/sources.list.d/pve-install-repo.list
sed -i 's/^deb/#deb/' /etc/apt/sources.list.d/pve-enterprise.list
apt update && apt dist-upgrade -y

# Optional: install Proxmox dark theme (Weilbyte)
bash <(curl -s https://raw.githubusercontent.com/Weilbyte/PVEDiscordDark/master/PVEDiscordDark.sh ) install
```

### Storage pool setup (SATA SSDs + NVMe)

```bash
# After both SATA SSDs appear as /dev/sda and /dev/sdb
# In Proxmox UI: Datacenter → Storage → Add → LVM-Thin
# Create separate pools for different purposes:

# Fast NVMe pool (via PCIe adapter on /dev/nvme0)
pvcreate /dev/nvme0n1
vgcreate nvme-pool /dev/nvme0n1
# Add as LVM-Thin in Proxmox UI for VMs + containers

# SATA 1 — Wazuh log storage (formatted directly, not LVM)
mkfs.ext4 /dev/sda
mkdir -p /mnt/wazuh-data
echo '/dev/sda /mnt/wazuh-data ext4 defaults 0 2' >> /etc/fstab
mount -a

# SATA 2 — Backups + Matrix data
mkfs.ext4 /dev/sdb
mkdir -p /mnt/backup-data
echo '/dev/sdb /mnt/backup-data ext4 defaults 0 2' >> /etc/fstab
mount -a
```

---

## Phase 1B — OPNsense (Proxmox VM)

> [!info] VM on **ZimaBoard 2 Proxmox** · vCPU: 2 · RAM: 1.5GB · Disk: 20GB NVMe · NICs: both 2.5GbE via PCIe passthrough · [[01-homelab-hardware#1.1 ZimaBoard 2 1664 — Core Hypervisor + AI Node|→ VM layout]] · [[01-homelab-hardware#3. VLAN Design|→ VLAN design]]

### Create VM in Proxmox

```bash
# Download OPNsense DVD ISO → https://opnsense.org/download/
# Upload via: Proxmox UI → local → ISO Images → Upload

# VM settings:
# Machine: q35 | BIOS: SeaBIOS
# Network device 1: VirtIO → mapped to NIC1 (WAN, Intel 2.5GbE #1)
# Network device 2: VirtIO → mapped to NIC2 (LAN, Intel 2.5GbE #2)
# Disk: 20GB on NVMe pool
# RAM: 1536MB | CPU: 2 cores

# Enable PCIe passthrough for both NICs (preferred over VirtIO for performance):
# Edit VM config: Hardware → Add → PCI Device → select Intel 2.5G NICs
```

### Recommended OPNsense plugins

| Plugin | Menu path | Purpose |
|--------|-----------|---------|
| `os-suricata` | Services → Intrusion Detection | IDS/IPS — feeds Wazuh |
| `os-wireguard` | VPN → WireGuard | Remote access VPN |
| `os-adblock` | Services → Adblock | DNS blocklists |
| `os-zenarmor` | Services → Zenarmor | Deep packet inspection (free tier) |
| `os-clamav` | Services → ClamAV | Traffic antivirus |

### VLAN interfaces in OPNsense

```
Interfaces → Other Types → VLAN:
- Parent: LAN (NIC2), Tag: 10 → assign as "Management"
- Parent: LAN (NIC2), Tag: 20 → assign as "Trusted"
- Parent: LAN (NIC2), Tag: 30 → assign as "IoT"
- Parent: LAN (NIC2), Tag: 40 → assign as "Lab"
- Parent: LAN (NIC2), Tag: 99 → assign as "Guest"

Each VLAN gets its own DHCP server and firewall ruleset.
Key firewall rules:
- IoT (VLAN 30) → block RFC1918 destinations (no LAN access)
- Lab (VLAN 40) → block all inter-VLAN + block WAN by default
- Guest (VLAN 99) → allow WAN only, DNS forced to AdGuard
```

### Suricata → Wazuh syslog pipeline

```bash
# In OPNsense: Services → Intrusion Detection → Administration
# Enable: ✓ | Interfaces: WAN + all VLANs
# Pattern matcher: Hyperscan

# Syslog forwarding to Wazuh:
# System → Log Files → Remote → Add
# Host: 192.168.10.WAZUH_IP | Port: 514 | UDP | Level: Informational
```

---

## Phase 1C — Asus ZenWiFi XD4S 2-Pack (AP Mode)

> [!info] Runs on: **Asus ZenWiFi XD4S 2-Pack** · ES210X-M2 port 3 (Node 1) and port 6 (Node 2) · [[01-homelab-hardware#1.4 Wi-Fi Access Point — Asus ZenWiFi XD4S 2-Pack|→ hardware specs]] · [[03-homelab-budget#🛒 Item 9 — Asus ZenWiFi XD4S 2-Pack|→ buy]]

### Physical setup

```bash
# Pre-requisite: ES210X-M2 ports 3 and 6 configured as VLAN trunk (VLANs 10, 20, 30, 99) in Phase 1D

# Connect:
# XD4S Node 1 WAN port → ES210X-M2 port 3 (VLAN trunk)
# XD4S Node 2 WAN port → ES210X-M2 port 6 (VLAN trunk)
# Power on both nodes — wait ~2 minutes for boot
```

### AiMesh pairing (takes ~3–5 minutes)

```bash
# 1. Install Asus Router app on phone
# 2. Connect phone to XD4S Node 1 default SSID (printed on base of unit)
# 3. Open Asus Router app → "Set up new router" → follow setup wizard
# 4. Tap "+" → "Add AiMesh node" → app auto-discovers Node 2 via the wired switch connection
# 5. AiMesh links both nodes — confirm wired backhaul:
#    Network Map → Node 2 → Connection Type should show "Wired"
#    Wired backhaul = no wireless bandwidth penalty, full Wi-Fi 6 speeds per node
```

### Configure AP mode (disable router functions)

```bash
# In Asus Router app:
# Administration → Operation Mode → Access Point Mode
# This disables NAT, built-in DHCP, and Asus firewall
# OPNsense takes over all routing, DHCP, and security

# After switching to AP mode, manage XD4S via its static IP
# Assign via OPNsense DHCP reservation on VLAN 10:
# Services → DHCPv4 → VLAN 10 → Static Mapping
# Node 1 MAC → 192.168.10.5
# Node 2 MAC → 192.168.10.6
```

### Multi-SSID VLAN configuration

```bash
# Requires Asus firmware 3.0.0.6.x or later
# Check and upgrade first: Administration → Firmware Upgrade → Check

# In Asus Router app → Wireless → Professional settings:
# Enable VLAN per SSID, then configure:

# SSID "Home"  → VLAN ID 20 → WPA3/WPA2 Personal (trusted devices)
# SSID "IoT"   → VLAN ID 30 → WPA2 Personal      (smart devices, cameras)
# SSID "Guest" → VLAN ID 99 → WPA2 Personal       (enable guest isolation)

# Both XD4S nodes automatically broadcast all three SSIDs via AiMesh
# Devices roam seamlessly between nodes — handoff is transparent to clients
```

### Disable AiProtection

```bash
# Advanced Settings → AiProtection → disable all toggles
# OPNsense + Suricata + Wazuh provide superior IDS/IPS with full log visibility
# AiProtection in AP mode adds no security value and generates noise in Wazuh syslog
```

### Optional: Wazuh syslog from XD4S nodes

```bash
# No native Wazuh agent for Asus firmware — syslog forwarding only
# Administration → System Log → Log server
# Server IP: 192.168.10.WAZUH_IP | Port: 514 | Protocol: UDP

# After setup: Asus app needed only for firmware updates
# Ongoing operation requires no Asus cloud account
```

---

## Phase 1D — ES210X-M2 Switch (Omada Controller)

> [!info] Omada Controller runs as Docker container on ZimaBoard 2 LXC · [[01-homelab-hardware#1.3 Managed Switch — TP-Link Omada ES210X-M2|→ switch specs & port assignments]] · [[03-homelab-budget#🛒 Item 8 — TP-Link Omada ES210X-M2 Switch|→ buy]]

```bash
# Self-hosted Omada Controller (no cloud account needed)
docker run -d \
  --name omada-controller \
  --restart unless-stopped \
  --net host \
  -e MANAGE_HTTP_PORT=8088 \
  -e MANAGE_HTTPS_PORT=8043 \
  -v omada-data:/opt/tplink/EAPController/data \
  -v omada-logs:/opt/tplink/EAPController/logs \
  mbentley/omada-controller:latest

# Access at https://192.168.10.ZIMA_IP:8043
# Add switch via its IP address in the Omada UI
```

---

## Phase 2 — AdGuard Home + Unbound (Raspberry Pi 5)

> [!info] Runs on: **Raspberry Pi 5 4GB** · OS: Raspberry Pi OS Lite 64-bit (headless) · [[01-homelab-hardware#1.2 Raspberry Pi 5 (4GB) — Always-On Lightweight Services|→ hardware specs]] · [[03-homelab-budget#🛒 Items 4–7 — Raspberry Pi 5 Bundle|→ buy bundle]]

### AdGuard Home

```bash
# Install:
curl -s -S -L https://raw.githubusercontent.com/AdguardTeam/AdGuardHome/master/scripts/install.sh \
  | sh -s -- -v

# Access setup: http://raspberrypi.local:3000
# Set: Listen on port 53 (DNS), Web UI on 3000

# Recommended blocklists (Settings → Filters → DNS blocklists):
# AdGuard DNS filter: https://adguardteam.github.io/AdGuardSDNSFilter/Filters/filter.txt
# OISD Full:          https://big.oisd.nl
# Hagezi Pro:         https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/pro.txt
# Steven Black:       https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts
# D3Host:             https://raw.githubusercontent.com/d3ward/toolz/master/src/d3host.adblock
```

### Unbound recursive resolver

```bash
apt install unbound -y

# /etc/unbound/unbound.conf.d/homelab.conf
cat > /etc/unbound/unbound.conf.d/homelab.conf << 'EOF'
server:
    interface: 127.0.0.1
    port: 5335
    do-ip4: yes
    do-udp: yes
    do-tcp: yes
    do-ip6: no
    prefer-ip6: no
    harden-glue: yes
    harden-dnssec-stripped: yes
    use-caps-for-id: no
    edns-buffer-size: 1472
    prefetch: yes
    num-threads: 1
    verbosity: 0
    root-hints: "/var/lib/unbound/root.hints"
EOF

# Download root hints
wget -O /var/lib/unbound/root.hints https://www.internic.net/domain/named.root
systemctl enable --now unbound

# In AdGuard Home: Settings → DNS → Upstream DNS:
# 127.0.0.1:5335
```

---

## Phase 3 — Wazuh SIEM

> [!info] LXC on **ZimaBoard 2 Proxmox** · Ubuntu 22.04 · RAM: 2.5GB · Disk: 200GB on SATA 1 · [[01-homelab-hardware#1.1 ZimaBoard 2 1664 — Core Hypervisor + AI Node|→ VM/LXC layout]] · [[01-homelab-hardware#2. Storage Architecture|→ SATA 1 storage role]]

```bash
# Create Ubuntu 22.04 LXC in Proxmox:
# RAM: 2560MB | CPU: 2 cores | Disk: 50GB NVMe (root) + bind mount /mnt/wazuh-data
# Features: nesting=1 (for systemd-journald)
# Network: VLAN 10 (management)

# Inside LXC — all-in-one installer:
curl -sO https://packages.wazuh.com/4.x/wazuh-install.sh
curl -sO https://packages.wazuh.com/4.x/config.yml
# Edit config.yml: set indexer/manager/dashboard nodes to this LXC's IP
bash wazuh-install.sh -a

# Access dashboard: https://192.168.10.WAZUH_IP
# Change default admin password immediately after first login
```

### Wazuh agents — install on all devices

```bash
# Raspberry Pi 5 (Debian/Raspberry Pi OS):
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH \
  | gpg --dearmor -o /usr/share/keyrings/wazuh.gpg
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] \
  https://packages.wazuh.com/4.x/apt/ stable main" \
  | tee /etc/apt/sources.list.d/wazuh.list
apt update && apt install wazuh-agent
WAZUH_MANAGER="192.168.10.WAZUH_IP" systemctl enable --now wazuh-agent

# Nobara Linux (Fedora-based — your Linux machine):
rpm --import https://packages.wazuh.com/key/GPG-KEY-WAZUH
cat > /etc/yum.repos.d/wazuh.repo << 'EOF'
[wazuh]
gpgcheck=1
gpgkey=https://packages.wazuh.com/key/GPG-KEY-WAZUH
enabled=1
name=Wazuh
baseurl=https://packages.wazuh.com/4.x/yum/
protect=1
EOF
dnf install wazuh-agent
WAZUH_MANAGER="192.168.10.WAZUH_IP" systemctl enable --now wazuh-agent

# MSI Windows PC:
# Download: https://packages.wazuh.com/4.x/windows/wazuh-agent-4.x.x-1.msi
msiexec.exe /i wazuh-agent.msi WAZUH_MANAGER="192.168.10.WAZUH_IP" /q
```

### Asus ZenWiFi XD4S → Wazuh syslog

```bash
# In Asus Router app (or web UI at XD4S management IP):
# Administration → System Log → Log server
# Server IP: 192.168.10.WAZUH_IP | Port: 514 | Protocol: UDP
# Enable "Log level: Debug" for full visibility (sends connection/disconnection events)
# Repeat for Node 2 (each node has its own syslog setting)
```

---

## Phase 4 — Matrix Synapse + Bridges

> [!info] LXC on **ZimaBoard 2 Proxmox** · RAM: 1.5GB · Ubuntu 22.04 · 30GB on SATA 2 · [[01-homelab-hardware#1.1 ZimaBoard 2 1664 — Core Hypervisor + AI Node|→ VM/LXC layout]]

```bash
mkdir -p /opt/matrix && cd /opt/matrix

# Generate config
docker run --rm \
  -v $(pwd)/synapse-data:/data \
  -e SYNAPSE_SERVER_NAME=homelab.local \
  -e SYNAPSE_REPORT_STATS=no \
  matrixdotorg/synapse:latest generate

# docker-compose.yml
cat > docker-compose.yml << 'EOF'
version: "3.9"
services:
  synapse:
    image: matrixdotorg/synapse:latest
    restart: unless-stopped
    volumes:
      - ./synapse-data:/data
    ports:
      - "8008:8008"
      - "8448:8448"
    depends_on:
      - postgres

  postgres:
    image: postgres:15-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: synapse
      POSTGRES_PASSWORD: CHANGE_THIS_PASSWORD
      POSTGRES_DB: synapse
      POSTGRES_INITDB_ARGS: "--encoding=UTF-8 --lc-collate=C --lc-ctype=C"
    volumes:
      - ./postgres-data:/var/lib/postgresql/data
EOF

docker compose up -d

# Create admin user:
docker exec -it synapse register_new_matrix_user \
  -c /data/homelab.local.yaml -u jael -p YOUR_PASSWORD -a \
  http://localhost:8008
```

### mautrix bridges summary

| Bridge | Docker image | Auth | Setup complexity |
|--------|-------------|------|-----------------|
| WhatsApp | `dock.mau.dev/mautrix/whatsapp` | QR code scan | Medium |
| Telegram | `dock.mau.dev/mautrix/telegram` | Phone + API ID/hash | Easy |
| Signal | `dock.mau.dev/mautrix/signal` | Link device QR + signal-cli sidecar | Hard (allow 2hrs) |
| Discord | `dock.mau.dev/mautrix/discord` | QR code | Medium |
| Meta (WhatsApp/Instagram) | `dock.mau.dev/mautrix/meta` | Facebook login | Medium |

> [!warning] Signal bridge needs `signal-cli` sidecar container
> Follow: https://docs.mau.fi/bridges/go/signal/index.html — this is the most complex bridge but most private. The extra effort is worth it for E2EE Signal messages in Element.

---

## Phase 5 — Ollama AI + Python Alert Bridge

> [!info] Runs in LXC on **ZimaBoard 2 Proxmox** · vCPU: 4 · RAM: 6GB · 100GB on NVMe fast tier · [[01-homelab-hardware#1.1 ZimaBoard 2 1664 — Core Hypervisor + AI Node|→ VM/LXC layout]] · [[01-homelab-hardware#2. Storage Architecture|→ NVMe storage role]]

### Ollama install

```bash
curl -fsSL https://ollama.com/install.sh | sh

# Allow LAN access (edit service file):
mkdir -p /etc/systemd/system/ollama.service.d
cat > /etc/systemd/system/ollama.service.d/override.conf << 'EOF'
[Service]
Environment="OLLAMA_HOST=0.0.0.0:11434"
EOF
systemctl daemon-reload && systemctl restart ollama

# Pull models:
ollama pull llama3.1:8b          # 5GB — primary triage model
ollama pull mistral:7b-instruct  # 4.5GB — structured JSON output
# Optional for weekly deep analysis (needs full 6GB RAM):
# ollama pull qwen2.5:14b        # ~9GB — too large for 6GB allocation

# Test from another machine:
curl http://192.168.10.ZIMA_IP:11434/api/tags
```

### Open-WebUI

```bash
docker run -d \
  --name open-webui \
  --restart always \
  -p 3000:8080 \
  -e OLLAMA_BASE_URL=http://localhost:11434 \
  -v open-webui:/app/backend/data \
  ghcr.io/open-webui/open-webui:main
# Access: http://192.168.10.ZIMA_IP:3000
```

### Python Alert Bridge — `alert_analyser.py`

```python
#!/usr/bin/env python3
"""
Wazuh → Ollama → Matrix alert bridge
Polls Wazuh API, AI-analyses alerts, posts E2EE to Matrix
"""
import requests, json, time, asyncio
from datetime import datetime, timedelta
from nio import AsyncClient

# ── CONFIG ──────────────────────────────────────────────────────
WAZUH_HOST   = "https://192.168.10.WAZUH_IP:55000"
WAZUH_USER   = "wazuh-api-user"
WAZUH_PASS   = "your_api_password"
OLLAMA_HOST  = "http://localhost:11434"
OLLAMA_MODEL = "llama3.1:8b"
MATRIX_HOST  = "https://192.168.10.ZIMA_IP:8448"
MATRIX_USER  = "@alertbot:homelab.local"
MATRIX_PASS  = "bot_password"
MATRIX_ROOM  = "!roomid:homelab.local"   # create #soc-alerts room first
POLL_SECS    = 300
MIN_LEVEL    = 10
# ────────────────────────────────────────────────────────────────

SYSTEM_PROMPT = """You are a SOC analyst AI. Analyse this Wazuh alert.
Return ONLY valid JSON — no preamble, no markdown fences:
{
  "severity": "LOW|MEDIUM|HIGH|CRITICAL",
  "mitre_tactic": "name or null",
  "mitre_technique": "T1xxx or null",
  "summary": "one-sentence plain English",
  "recommendation": "one actionable step",
  "false_positive_likelihood": "LOW|MEDIUM|HIGH",
  "needs_immediate_action": true/false
}"""

SEVERITY_EMOJI = {"LOW":"🟡","MEDIUM":"🟠","HIGH":"🔴","CRITICAL":"🚨"}

def wazuh_token():
    r = requests.get(f"{WAZUH_HOST}/security/user/authenticate",
                     auth=(WAZUH_USER,WAZUH_PASS), verify=False, timeout=10)
    return r.json()["data"]["token"]

def get_alerts(token):
    since = (datetime.utcnow()-timedelta(minutes=6)).strftime("%Y-%m-%dT%H:%M:%SZ")
    r = requests.get(f"{WAZUH_HOST}/alerts",
        headers={"Authorization":f"Bearer {token}"},
        params={"limit":20,"sort":"-timestamp",
                "q":f"rule.level>={MIN_LEVEL};timestamp>{since}"},
        verify=False, timeout=15)
    return r.json().get("data",{}).get("affected_items",[])

def ai_analyse(alert):
    r = requests.post(f"{OLLAMA_HOST}/api/generate",
        json={"model":OLLAMA_MODEL,"system":SYSTEM_PROMPT,
              "prompt":json.dumps(alert,indent=2),
              "stream":False,"options":{"temperature":0.1}},
        timeout=120)
    raw = r.json()["response"].strip()
    clean = raw.removeprefix("```json").removeprefix("```").removesuffix("```").strip()
    return json.loads(clean)

async def post_matrix(msg):
    c = AsyncClient(MATRIX_HOST, MATRIX_USER)
    await c.login(MATRIX_PASS)
    await c.room_send(room_id=MATRIX_ROOM,
        message_type="m.room.message",
        content={"msgtype":"m.text","body":msg,
                 "format":"org.matrix.custom.html",
                 "formatted_body":f"<pre><code>{msg}</code></pre>"})
    await c.close()

def format_msg(alert, analysis):
    sev = analysis.get("severity","LOW")
    return f"""{SEVERITY_EMOJI.get(sev,"⚪")} ALERT — {sev}
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📋 {analysis.get("summary","")}
🎯 MITRE: {analysis.get("mitre_tactic","N/A")} | {analysis.get("mitre_technique","N/A")}
🔧 {analysis.get("recommendation","")}
🎲 False positive: {analysis.get("false_positive_likelihood","")}
⚡ Immediate: {analysis.get("needs_immediate_action",False)}
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Host: {alert.get("agent",{}).get("name","?")}
Rule [{alert.get("rule",{}).get("level")}]: {alert.get("rule",{}).get("description","")}
{alert.get("timestamp","")}"""

def main():
    print("🛡  Alert bridge running...")
    seen = set()
    while True:
        try:
            token = wazuh_token()
            for alert in get_alerts(token):
                aid = alert.get("id","")
                if aid in seen: continue
                seen.add(aid)
                analysis = ai_analyse(alert)
                asyncio.run(post_matrix(format_msg(alert, analysis)))
                print(f"[✓] {analysis.get('severity')} — {alert.get('rule',{}).get('description','')[:60]}")
        except Exception as e:
            print(f"[!] {e}")
        time.sleep(POLL_SECS)

if __name__ == "__main__":
    main()
```

```bash
# Install deps and run as service
pip install matrix-nio requests --break-system-packages

cat > /etc/systemd/system/alert-bridge.service << 'EOF'
[Unit]
Description=Wazuh → Ollama → Matrix bridge
After=network.target

[Service]
Type=simple
ExecStart=/usr/bin/python3 /opt/alert-bridge/alert_analyser.py
Restart=always
RestartSec=30

[Install]
WantedBy=multi-user.target
EOF

systemctl enable --now alert-bridge
```

---

## Phase 6 — Monitoring Stack

```yaml
# /opt/monitoring/docker-compose.yml
version: "3.9"
services:
  prometheus:
    image: prom/prometheus:latest
    restart: unless-stopped
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    ports: ["9090:9090"]

  grafana:
    image: grafana/grafana-oss:latest
    restart: unless-stopped
    ports: ["3001:3000"]
    volumes: [grafana_data:/var/lib/grafana]
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=CHANGE_THIS
      - GF_ANALYTICS_REPORTING_ENABLED=false

  uptime-kuma:
    image: louislam/uptime-kuma:1
    restart: always
    ports: ["3002:3001"]
    volumes: [uptime-kuma:/app/data]

volumes:
  prometheus_data:
  grafana_data:
  uptime-kuma:
```

---

## Service Port Reference

| Service | Host | Port | Access |
|---------|------|------|--------|
| Proxmox Web UI | ZimaBoard 2 | 8006 | HTTPS |
| OPNsense Web UI | ZimaBoard 2 VM | 443 | HTTPS |
| Wazuh Dashboard | ZimaBoard 2 LXC | 443 | HTTPS |
| Matrix Synapse | ZimaBoard 2 LXC | 8008 / 8448 | HTTP / HTTPS |
| Ollama API | ZimaBoard 2 LXC | 11434 | HTTP (LAN only) |
| Open-WebUI | ZimaBoard 2 LXC | 3000 | HTTP |
| Omada Controller | ZimaBoard 2 LXC | 8043 | HTTPS |
| AdGuard Home | RPi 5 | 3000 | HTTP |
| Unbound DNS | RPi 5 | 5335 | UDP/TCP (internal) |
| Tailscale | RPi 5 | — | WireGuard |
| Grafana | ZimaBoard 2 LXC | 3001 | HTTP |
| Uptime Kuma | ZimaBoard 2 LXC | 3002 | HTTP |
| Netdata | RPi 5 | 19999 | HTTP |

---

---

## AI Agent Containment — Security Architecture

> [!warning] The Ollama LXC is strictly firewalled
> The AI node can analyse logs and post to Matrix — it cannot reach the internet, browse anything, or make uncontrolled API calls. This containment is a deliberate security design, not an afterthought.

### OPNsense firewall rules for the Ollama LXC

In OPNsense: **Firewall → Rules → VLAN 10** — create rules in this order (first match wins):

| Rule | Source | Destination | Port | Action |
|------|--------|-------------|------|--------|
| 1 | Ollama LXC IP | Wazuh LXC IP | 55000 TCP | PASS — Wazuh API read-only |
| 2 | Ollama LXC IP | Synapse LXC IP | 8448 TCP | PASS — Matrix homeserver |
| 3 | Ollama LXC IP | localhost | 11434 TCP | PASS — Ollama API (internal) |
| 4 | Ollama LXC IP | any | any | **BLOCK** — including internet |

```bash
# Create an alias for easy management:
# Firewall → Aliases → Add
# Name: AI_CONTAINMENT_ALLOW | Type: Host | Content: WAZUH_IP, SYNAPSE_IP
# Then reference alias in rules 1+2 above

# Emergency kill switch — add this alias and flip it to block all AI traffic:
# Name: AI_KILL_SWITCH | Type: Network | Content: 0.0.0.0/0
# Add rule: BLOCK Ollama LXC → AI_KILL_SWITCH (move above PASS rules to activate)
```

### Python bridge security layers

| Layer | Implementation | Purpose |
|-------|---------------|---------|
| Read-only Wazuh API user | Separate API account with GET-only permissions | Cannot modify SIEM data or config |
| Rate limiting | Max 20 alerts/hour via sliding window | Prevents Ollama saturation or runaway loops |
| Prompt injection detection | Input sanitised before sending to model | Blocks attempts to override the system prompt |
| JSON schema validation | `json.loads()` + required key check on every response | Rejects malformed AI output — no arbitrary execution |
| OPNsense kill switch | `AI_KILL_SWITCH` alias — flip to block all AI traffic | Emergency stop without SSH or LXC shutdown |

```python
# Rate limiter (add to alert_analyser.py)
from collections import deque
from datetime import datetime, timedelta

class RateLimiter:
    def __init__(self, max_per_hour: int = 20):
        self.max_per_hour = max_per_hour
        self.timestamps: deque = deque()

    def allow(self) -> bool:
        now = datetime.utcnow()
        cutoff = now - timedelta(hours=1)
        while self.timestamps and self.timestamps[0] < cutoff:
            self.timestamps.popleft()
        if len(self.timestamps) >= self.max_per_hour:
            return False
        self.timestamps.append(now)
        return True

# Prompt injection detection
INJECTION_PATTERNS = [
    "ignore previous", "disregard", "new instructions",
    "system:", "assistant:", "you are now", "forget everything"
]

def is_safe_input(text: str) -> bool:
    lower = text.lower()
    return not any(p in lower for p in INJECTION_PATTERNS)
```

> [!success] Why this matters for your portfolio
> Demonstrating AI agent containment in a home SOC directly addresses MITRE ATLAS (adversarial AI threats) and shows MSc-level awareness of prompt injection, unbounded tool access, and LLM-assisted lateral movement. These are active research and hiring-interview topics in cybersecurity. This section is portfolio-distinguishing content.

---

> [!abstract] Navigation
> ← [[00-homelab-index]] · [[01-homelab-hardware]] · [[03-homelab-budget]] →

<div style="background: #0f1a0f; border-left: 3px solid #3fb950; padding: 10px 14px; border-radius: 0 6px 6px 0; margin-top: 20px;">
  <p style="color: #718096; font-family: monospace; font-size: 0.8em; margin: 0;">
    💾 Software file · Jael's Home Lab · All software: free & open source<br>
    No subscriptions · No cloud accounts · No vendor lock-in
  </p>
</div>

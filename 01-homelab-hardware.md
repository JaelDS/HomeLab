---
tags: [homelab, hardware, networking, compute, zimaboard, raspberrypi, asus]
created: 2026-04-20
updated: 2026-04-24
status: finalised
links: "[[00-homelab-index]], [[02-homelab-software]], [[03-homelab-budget]]"
---

<div style="background: linear-gradient(135deg, #0f1923 0%, #1a2a3a 100%); border-radius: 12px; padding: 24px 28px; margin-bottom: 24px; border: 1px solid #00b4d8;">
  <h1 style="color: #00b4d8; font-family: 'Courier New', monospace; font-size: 1.8em; margin: 0 0 6px 0; letter-spacing: 2px;">⚙️ HARDWARE REFERENCE</h1>
  <p style="color: #718096; font-family: monospace; margin: 0; font-size: 0.9em;">Physical devices · Roles · VLAN design · Wiring · Mesh expansion path</p>
  <div style="margin-top: 12px; display: flex; gap: 8px; flex-wrap: wrap;">
    <span style="background:#00b4d822; color:#00b4d8; border:1px solid #00b4d855; padding:3px 10px; border-radius:20px; font-size:0.78em; font-family:monospace;">PHASE 1: ~$1,360 AUD</span>
    <span style="background:#bc8cff22; color:#bc8cff; border:1px solid #bc8cff55; padding:3px 10px; border-radius:20px; font-size:0.78em; font-family:monospace;">STACK: 100% OPEN SOURCE</span>
  </div>
</div>

> [!abstract] Navigation
> ← [[00-homelab-index]] · [[02-homelab-software]] · [[03-homelab-budget]] →

---

## 1. Device Roster

### 1.1 ZimaBoard 2 1664 — Core Hypervisor + AI Node

<div style="background: #0d1117; border: 1px solid #21262d; border-radius: 10px; padding: 18px 22px; margin: 12px 0;">
  <div style="display: flex; justify-content: space-between; align-items: flex-start; flex-wrap: wrap; gap: 12px;">
    <div>
      <h3 style="color: #58a6ff; margin: 0 0 10px 0; font-family: monospace;">ZimaBoard 2 — Model 1664</h3>
      <table style="border-collapse: collapse; font-size: 0.88em; color: #c9d1d9;">
        <tr><td style="color: #8b949e; padding: 3px 16px 3px 0;">CPU</td><td>Intel N150 Quad-core · up to 3.6GHz · 10W TDP</td></tr>
        <tr><td style="color: #8b949e; padding: 3px 16px 3px 0;">RAM</td><td>16GB LPDDR5x DDR5 (soldered)</td></tr>
        <tr><td style="color: #8b949e; padding: 3px 16px 3px 0;">Storage</td><td>64GB eMMC + 2x SATA III + 1x PCIe 3.0 x4</td></tr>
        <tr><td style="color: #8b949e; padding: 3px 16px 3px 0;">Network</td><td><strong>2x Intel 2.5GbE NICs</strong> ← KEY FEATURE</td></tr>
        <tr><td style="color: #8b949e; padding: 3px 16px 3px 0;">USB</td><td>2x USB 3.1</td></tr>
        <tr><td style="color: #8b949e; padding: 3px 16px 3px 0;">Video</td><td>Mini DisplayPort 1.4 (4K@60Hz)</td></tr>
        <tr><td style="color: #8b949e; padding: 3px 16px 3px 0;">Power</td><td>~10W idle · Fanless · DC barrel jack</td></tr>
        <tr><td style="color: #8b949e; padding: 3px 16px 3px 0;">Performance</td><td>~3x faster than original ZimaBoard 832</td></tr>
      </table>
    </div>
    <div style="background: #161b22; border-radius: 8px; padding: 12px 16px; min-width: 210px;">
      <p style="color: #3fb950; font-family: monospace; font-size: 0.85em; margin: 0 0 8px 0;">ASSIGNED ROLE</p>
      <ul style="color: #c9d1d9; font-size: 0.85em; margin: 0; padding-left: 16px;">
        <li>Proxmox VE hypervisor host</li>
        <li>NIC 1 WAN (from modem)</li>
        <li>NIC 2 LAN trunk to ES210X-M2</li>
        <li>PCIe NVMe VM disks + Ollama models</li>
        <li>SATA 1+2 Log storage + backups</li>
      </ul>
    </div>
  </div>
</div>

**ZimaBoard 2 cart (~$553 AUD) — [ZimaSpace Official Store](https://shop.zimaspace.com/products/zimaboard2-single-board-server?variant=50683134312740)** · → [[03-homelab-budget#🛒 Item 1 — ZimaBoard 2 Bundle (~$553 AUD)|full price comparison]]

| Item | USD | Purpose |
|------|-----|---------|
| ZimaBoard 2 1664 | $349 | Core device |
| 2-Bay HDD Rack Tray | $29.90 | Holds 2x SATA SSDs alongside board |
| Mini DP to HDMI 4K cable | $12.90 | Initial setup / console access |
| PCIe to NVMe adapter | $9.90 | Unlocks fast NVMe via PCIe 3.0 x4 slot |
| Cat7 2m Ethernet cable | $4.90 | WAN cable to modem |

**Additional ZimaBoard storage (buy separately)** · → [[03-homelab-budget#🛒 Items 2–3 — ZimaBoard 2 Storage|best AU prices & links]]

| Item | Est. AUD | Purchase Link |
|------|----------|--------------|
| 500GB NVMe M.2 SSD (PCIe fast tier) | ~$65 | [Amazon AU — WD SN580](https://www.amazon.com.au/s?k=500gb+nvme+m2+wd+sn580) · [Centrecom](https://www.centrecom.com.au/storage/nvme-ssd) |
| 1TB 2.5" SATA SSD x 2 — Crucial BX500 | ~$58 each | [Amazon AU — Crucial BX500](https://www.amazon.com.au/s?k=crucial+bx500+1tb+sata) · [Mwave](https://www.mwave.com.au/category/components/solid-state-drives) |

**VM/LXC layout with 16GB DDR5:**

| Container | Type | vCPU | RAM | Storage | Purpose |
|-----------|------|------|-----|---------|---------|
| OPNsense | VM | 2 | 1.5GB | 20GB eMMC | Firewall · IDS · VPN · DNS |
| Wazuh Manager | LXC | 2 | 2.5GB | 200GB SATA 1 | SIEM · OpenSearch · Dashboard |
| Synapse + Bridges | LXC | 1 | 1.5GB | 30GB SATA 2 | Matrix + mautrix bridges |
| Ollama AI engine | LXC | 4 | 6GB | 100GB NVMe | Llama 3.1 8B inference |
| Services | LXC | 1 | 512MB | 10GB NVMe | Portainer · Uptime Kuma · Grafana |
| **Total** | | **10** | **12GB** | | **4GB headroom** |

> [!success] 16GB enables the full stack on one device
> No dedicated AI mini PC needed. The ZimaBoard 2 handles OPNsense, Wazuh, Matrix, AND Ollama with comfortable headroom.

---

### 1.2 Raspberry Pi 5 (4GB) — Always-On Lightweight Services

> [!note] Why 4GB not 8GB?
> Total RAM usage across all services (AdGuard + Unbound + Tailscale + Netdata + Wazuh agent + OS) is ~460MB. The 4GB board runs at ~12% memory utilisation. The 8GB costs ~$85–130 more for RAM that never gets used.

<div style="background: #0d1117; border: 1px solid #21262d; border-radius: 10px; padding: 18px 22px; margin: 12px 0;">
  <div style="display: flex; justify-content: space-between; flex-wrap: wrap; gap: 12px;">
    <div>
      <h3 style="color: #f0883e; margin: 0 0 10px 0; font-family: monospace;">Raspberry Pi 5 — 4GB</h3>
      <table style="border-collapse: collapse; font-size: 0.88em; color: #c9d1d9;">
        <tr><td style="color: #8b949e; padding: 3px 16px 3px 0;">CPU</td><td>Cortex-A76 · 4-core 2.4GHz (identical to 8GB model)</td></tr>
        <tr><td style="color: #8b949e; padding: 3px 16px 3px 0;">RAM</td><td>4GB LPDDR4X (soldered) · ~460MB actual usage</td></tr>
        <tr><td style="color: #8b949e; padding: 3px 16px 3px 0;">Storage</td><td>256GB NVMe via Argon NEO 5 BRED case M.2 slot</td></tr>
        <tr><td style="color: #8b949e; padding: 3px 16px 3px 0;">Network</td><td>1x GbE (connects to VLAN 10 on switch)</td></tr>
        <tr><td style="color: #8b949e; padding: 3px 16px 3px 0;">Power</td><td>~4W idle · Official 27W USB-C PD adapter required</td></tr>
      </table>
    </div>
    <div style="background: #161b22; border-radius: 8px; padding: 12px 16px; min-width: 200px;">
      <p style="color: #3fb950; font-family: monospace; font-size: 0.85em; margin: 0 0 8px 0;">ASSIGNED ROLE</p>
      <ul style="color: #c9d1d9; font-size: 0.85em; margin: 0; padding-left: 16px;">
        <li>AdGuard Home (DNS sinkhole)</li>
        <li>Unbound (recursive resolver)</li>
        <li>Tailscale exit node + subnet router</li>
        <li>Netdata agent</li>
        <li>Wazuh agent (monitoring itself)</li>
      </ul>
    </div>
  </div>
</div>

> [!tip] Why keep the RPi 5 if ZimaBoard 2 handles everything?
> The RPi 5 draws only ~4W and never needs to reboot for maintenance. When you update Proxmox or OPNsense on the ZimaBoard, DNS keeps working for the whole house. It's your always-on heartbeat.

**Purchase links:** · → [[03-homelab-budget#🛒 Items 4–7 — Raspberry Pi 5 Bundle|full bundle pricing & store comparison]]

| Item | Est. AUD | Link |
|------|----------|------|
| Raspberry Pi 5 4GB | ~$174 | [Pi Australia](https://piaustralia.com.au/products/raspberry-pi-5?variant=44207825617120) · [Amazon AU](https://www.amazon.com.au/Raspberry-Pi-SC1111-5-4GB/dp/B0CK3L9WD3) |
| Argon NEO 5 BRED case (built-in M.2 slot) | ~$40 | [Core Electronics AU](https://core-electronics.com.au/argon-neo-5-raspberry-pi-5-case.html) |
| Official 27W USB-C PSU | ~$25 | [Core Electronics AU](https://core-electronics.com.au/raspberry-pi-27w-usb-c-power-supply-white-au.html) |
| 256GB NVMe SSD (for Argon case) | ~$38 | [Amazon AU — WD SN580 256GB](https://www.amazon.com.au/s?k=256gb+nvme+m2+wd+sn580) |

> [!warning] Do NOT skip the official 27W PSU
> The RPi 5 throttles noticeably with underpowered supplies. Third-party adapters at the same wattage often cannot deliver stable power delivery. The $25 official PSU is not optional.

---

### 1.3 Managed Switch — TP-Link Omada ES210X-M2

<div style="background: #0d1117; border: 1px solid #21262d; border-radius: 10px; padding: 18px 22px; margin: 12px 0;">
  <h3 style="color: #e94560; margin: 0 0 12px 0; font-family: monospace;">TP-Link Omada ES210X-M2</h3>
  <table style="border-collapse: collapse; font-size: 0.88em; color: #c9d1d9; width: 100%;">
    <tr><td style="color: #8b949e; padding: 3px 16px 3px 0; width: 160px;">Ports</td><td>8x 2.5GbE RJ45 + 2x 10G SFP+</td></tr>
    <tr><td style="color: #8b949e; padding: 3px 16px 3px 0;">Management</td><td>Omada Web GUI · Omada Controller (self-hostable) · CLI via SSH</td></tr>
    <tr><td style="color: #8b949e; padding: 3px 16px 3px 0;">VLAN</td><td>802.1Q tagged VLANs · Port-based VLAN · MTU VLAN</td></tr>
    <tr><td style="color: #8b949e; padding: 3px 16px 3px 0;">Features</td><td>IGMP snooping · Loop prevention · QoS · Port mirroring</td></tr>
    <tr><td style="color: #8b949e; padding: 3px 16px 3px 0;">Uplinks</td><td>2x 10G SFP+ for future spine switch or NAS</td></tr>
    <tr><td style="color: #8b949e; padding: 3px 16px 3px 0;">Warranty</td><td>5 years</td></tr>
    <tr><td style="color: #8b949e; padding: 3px 16px 3px 0;">Power</td><td>Fanless · ~8W</td></tr>
  </table>
</div>

> [!warning] Do NOT confuse with TL-SG108-M2
> The TL-SG108-M2 is UNMANAGED — passes 802.1Q tags through but cannot assign ports to VLANs, has no web GUI, no port mirroring, and teaches you nothing about switch management. The ES210X-M2 is ~$50 more and is a completely different product. Always verify the model number: ES210X-M2 (8 ports, 2x SFP+) not ES206X-M2 (5 ports) and not SG108-M2 (unmanaged).

**Purchase links — ES210X-M2 only:** · → [[03-homelab-budget#🛒 Item 8 — TP-Link Omada ES210X-M2 Switch|all AU stores compared]]

| Store | Link | Est. AUD |
|-------|------|----------|
| Buzy Networks AU (cheapest) | [ES210X-M2](https://buzy.com.au/product/es210x-m2-tp-link-es210x-m2-omada-8-port-2-5g-easy-managed-switch-with-2-10ge-sfp-slots/) | $135 |
| eBay AU — PCLive store | [ES210X-M2](https://www.ebay.com.au/itm/257297841762) | ~$140 |
| Umart | [ES210X-M2](https://www.umart.com.au/product/tp-link-omada-8-port-2-5g-base-t-easy-managed-switch-with-2-10ge-sfp-slots-es210x-m2-92415) | ~$150 |
| PB Tech AU | [ES210X-M2](https://www.pbtech.com/au/product/SWHTPL2111/TP-Link-Omada-ES210X-M2-8-Port-Gigabit-Easy-Manage) | ~$155 |

---

### 1.4 Wi-Fi Access Point — Asus ZenWiFi XD4S 2-Pack

**Why XD4S 2-Pack instead of individual AP + separate mesh:**

| Option | Cost | Coverage | Setup |
|--------|------|----------|-------|
| GL.iNet Flint 2 × 1 | ~$200 | Single room | Simple |
| GL.iNet Flint 2 × 2 (manual mesh) | ~$400 | Whole home | Hours of SSH config |
| **Asus ZenWiFi XD4S 2-Pack** | **~$165–190** | **~450sqm whole home** | **Auto, ~3 min, phone app** |

The XD4S 2-pack covers the whole house at lower cost than any comparable setup. The security layer is OPNsense + Wazuh + Suricata — not the mesh nodes. The nodes are pure wireless radios in AP mode; AiMesh handles seamless roaming automatically. If more coverage is needed later, additional XD4S nodes can join the AiMesh with zero reconfiguration.

<div style="background: #0d1117; border: 1px solid #21262d; border-radius: 10px; padding: 18px 22px; margin: 12px 0;">
  <h3 style="color: #bc8cff; margin: 0 0 12px 0; font-family: monospace;">Asus ZenWiFi XD4S — AX1800 WiFi 6 (2-Pack)</h3>
  <table style="border-collapse: collapse; font-size: 0.88em; color: #c9d1d9; width: 100%;">
    <tr><td style="color: #8b949e; padding: 3px 16px 3px 0; width: 160px;">Wi-Fi</td><td>Wi-Fi 6 AX1800 · Dual-band 2.4GHz + 5GHz</td></tr>
    <tr><td style="color: #8b949e; padding: 3px 16px 3px 0;">Mesh</td><td>Asus AiMesh — auto-discovery, phone app setup, ~3 minutes</td></tr>
    <tr><td style="color: #8b949e; padding: 3px 16px 3px 0;">Backhaul</td><td>Wired Ethernet via ES210X-M2 switch (preferred — no wireless bandwidth penalty)</td></tr>
    <tr><td style="color: #8b949e; padding: 3px 16px 3px 0;">Ports per node</td><td>1× GbE WAN + 1× GbE LAN</td></tr>
    <tr><td style="color: #8b949e; padding: 3px 16px 3px 0;">Coverage</td><td>~450sqm total (2-pack) — whole home with seamless roaming</td></tr>
    <tr><td style="color: #8b949e; padding: 3px 16px 3px 0;">Mode in this setup</td><td>AP mode — OPNsense handles all routing, DHCP, and security</td></tr>
    <tr><td style="color: #8b949e; padding: 3px 16px 3px 0;">VLAN per SSID</td><td>Supported in firmware 3.0.0.6.x+ via Wireless Professional settings</td></tr>
    <tr><td style="color: #8b949e; padding: 3px 16px 3px 0;">AiProtection</td><td>Disabled — OPNsense + Suricata + Wazuh provide superior IDS/IPS</td></tr>
  </table>
</div>

**Purchase links:** · → [[03-homelab-budget#🛒 Item 9 — Asus ZenWiFi XD4S 2-Pack|Phase 1 budget & store comparison]]

| Store | Link | Est. AUD |
|-------|------|----------|
| OzBargain tracker ✅ watch first | [XD4S price history + deals](https://www.ozbargain.com.au/product/asus-zenwifi-xd4s) | ATL ~$109 |
| Amazon AU | [XD4S 2-pack](https://www.amazon.com.au/ASUS-XD4S-Coverage-Subscription-Free-Security/dp/B0CPLMH7KD) | ~$165–190 |

> [!tip] XD4S all-time low was $109 on Amazon AU (Jan 2026)
> Check OzBargain before buying. At $109–$165 this is exceptional value for whole-home Wi-Fi 6 mesh with wired backhaul. Set a price alert — it cycles regularly.

**Phase 1 — AP mode with wired backhaul (OPNsense does all routing):**

```
OPNsense (ZimaBoard 2) → ES210X-M2 switch → XD4S Node 1 (AP mode, GbE, port 3)
                                           → XD4S Node 2 (AP mode, GbE, port 6)
                                                  |
                                        Wi-Fi 6 AiMesh — seamless roaming:
                                        - "Home"  → VLAN 20 (Trusted)
                                        - "IoT"   → VLAN 30 (IoT isolated)
                                        - "Guest" → VLAN 99 (Guest isolated)
```

---

### 1.6 Cabling

| Item | Est. AUD | Link |
|------|----------|------|
| Cat6 patch cables 5-pack (0.5m / 1m / 2m assorted) | ~$20 | [Amazon AU — Cat6 assorted pack](https://www.amazon.com.au/s?k=cat6+patch+cable+pack+0.5m+1m+2m) |

---

## 2. Storage Architecture

![[storage-architecture.excalidraw]]

| Tier          | Device    | Purpose                  | Write pattern       |
| ------------- | --------- | ------------------------ | ------------------- |
| **Fast NVMe** | PCIe slot | VM disks, Ollama models  | Random I/O heavy    |
| **SATA 1**    | 1TB SSD   | Wazuh/OpenSearch logs    | Sequential writes   |
| **SATA 2**    | 1TB SSD   | Backups, Matrix, archive | Low write frequency |
| **RPi NVMe**  | 256GB     | OS + lightweight DBs     | Very low            |

> [!note] UGreen NAS — deferred
> Add when SATA 1 (Wazuh logs) approaches 80% usage. Configure Wazuh index rotation to 90 days first. Estimated time to 80%: 18–24 months at home lab scale.

---

## 3. VLAN Design

![[opnsense-firewall.excalidraw]]

**ES210X-M2 port assignments:**

|    Port   |          Device         |     VLAN    |            Mode          |
|-----------|-------------------------|-------------|--------------------------|
|     1     |    ZimaBoard 2 (LAN)    |     All     |       Tagged trunk       |
|     2     |   Raspberry Pi 5 (4GB)  |      10     |     Untagged access      |
|     3     |  XD4S Node 1 (primary)  | 10,20,30,99 |       Tagged trunk       |
|     4     |      MSI Windows PC     |      20     |     Untagged access      |
|     5     |       Nobara Linux      |      20     |     Untagged access      |
|     6     |        XD4S Node 2      | 10,20,30,99 |       Tagged trunk       |
|     7     |          Spare          |      -—     | Untagged VLAN 20 default |
|     8     |          Spare          |      -—     | Untagged VLAN 20 default |
|  SFP+ 1–2 | Future NAS / 10G uplink |      -—     |            TBD           |

---

## 4. Physical Wiring Diagram

![[network-diagram.excalidraw]]

![[network_diagram.png]]

---

## 5. Power Consumption

| Device               | Idle          | Load                  | Monthly ~$0.30/kWh |
| -------------------- | ------------- | --------------------- | ------------------ |
| ZimaBoard 2          | ~10W          | ~25W (Ollama running) | ~$2.16 idle        |
| Raspberry Pi 5 (4GB) | ~4W           | ~7W                   | ~$0.86             |
| ES210X-M2 switch     | ~8W           | ~8W                   | ~$1.73             |
| XD4S Node 1          | ~6W           | ~8W                   | ~$1.30             |
| XD4S Node 2          | ~6W           | ~8W                   | ~$1.30             |
| **Total Phase 1**    | **~34W idle** |                       | **~$7.35/month**   |

---

## 6. Gemini Diagram Prompts

Use these in [Google Gemini](https://gemini.google.com) to generate visual architecture diagrams.

### Prompt A — Full Network Topology

```
Create a professional home lab network topology diagram with the following:

1. NBN Modem (bridge mode) to ZimaBoard 2 (Intel N150, 16GB DDR5, running Proxmox VE hypervisor with OPNsense VM)
2. ZimaBoard 2 connects via 2.5GbE LAN to a TP-Link Omada ES210X-M2 (8-port 2.5GbE managed switch with 2x 10G SFP+ uplinks)
3. From the switch: Raspberry Pi 5 4GB (VLAN 10), Asus ZenWiFi XD4S Node 1 (port 3, VLAN trunk, AiMesh AP), Asus ZenWiFi XD4S Node 2 (port 6, VLAN trunk, AiMesh AP), MSI Windows PC (VLAN 20), Nobara Linux laptop (VLAN 20)
4. Both XD4S nodes use wired backhaul via the switch — AiMesh wired link shown between the two nodes through the switch
5. Both nodes broadcast same SSIDs: Home (VLAN 20), IoT (VLAN 30), Guest (VLAN 99) — seamless roaming via AiMesh
6. VLANs: VLAN 10 Management purple, VLAN 20 Trusted LAN green, VLAN 30 IoT orange, VLAN 40 Lab red, VLAN 99 Guest grey

Dark theme, colour-coded VLAN zones, labelled subnets 192.168.10-99.0/24, icons per device type, clean modern style.
```

### Prompt B — Proxmox VM + Storage Layout

```
Create a server infrastructure diagram for a ZimaBoard 2 single-board server (Intel N150, 16GB DDR5) running Proxmox VE:

HOST: ZimaBoard 2 (Intel N150 Quad-core, 16GB DDR5, 2x 2.5GbE NICs)

STORAGE POOLS:
- PCIe 3.0 x4 NVMe SSD 500GB fast tier: Proxmox VM disks + Ollama AI model files
- SATA 1 SSD 1TB: Wazuh SIEM log storage + OpenSearch indices 90-day retention
- SATA 2 SSD 1TB: Matrix homeserver data + system backups + overflow

VMs and LXC Containers:
- VM: OPNsense (1.5GB RAM, 20GB on NVMe) firewall, Suricata IDS, WireGuard, Unbound DNS
- LXC: Wazuh Manager (2.5GB RAM, 200GB on SATA 1) SIEM, OpenSearch, Wazuh Dashboard
- LXC: Matrix Synapse + Bridges (1.5GB RAM, 30GB on SATA 2) WhatsApp, Telegram, Signal, Discord bridges
- LXC: Ollama AI (6GB RAM, 100GB on NVMe) Llama 3.1 8B inference engine + Open-WebUI
- LXC: Services (512MB RAM) Portainer, Uptime Kuma, Grafana

Show as nested box diagram: host with storage pools at bottom and VMs/LXCs as coloured blocks inside. Label all RAM and storage. Dark blue/teal theme on dark background.
```

### Prompt C — SIEM Alert Pipeline

```
Create a data flow diagram showing the AI-augmented SIEM alert pipeline for a home SOC:

DATA SOURCES left side:
- OPNsense VM: Suricata IDS alerts + firewall logs to Wazuh
- Raspberry Pi 5: syslog to Wazuh
- MSI Windows PC: Wazuh agent to Wazuh
- Nobara Linux: Wazuh agent to Wazuh
- XD4S Node 1 + Node 2: syslog to Wazuh

PROCESSING centre:
- Wazuh Manager on ZimaBoard 2 LXC ingests all sources
- OpenSearch indexes and stores logs
- Wazuh Dashboard visualises

AI ANALYSIS right:
- Python bridge script polls Wazuh API every 5 minutes
- For alerts level 10 or above: sends JSON to Ollama Llama 3.1 8B on same ZimaBoard
- Ollama returns severity, MITRE tactic, recommendation, false_positive_likelihood
- Python bridge posts formatted alert to Matrix Synapse self-hosted
- Matrix delivers E2EE push notification to Element app on phone

Style: left-to-right flow, cyberpunk SOC aesthetic, green and cyan on dark background, icons for each component.
```

### Prompt D — Mesh Architecture

```
Create a Wi-Fi mesh network diagram showing the Asus ZenWiFi XD4S 2-Pack AiMesh setup for a home lab:

PHYSICAL CONNECTIONS (solid lines):
- Asus ZenWiFi XD4S Node 1 (AX1800 Wi-Fi 6) connected via GbE wired backhaul to TP-Link ES210X-M2 switch port 3 (VLAN trunk)
- Asus ZenWiFi XD4S Node 2 (AX1800 Wi-Fi 6) connected via GbE wired backhaul to TP-Link ES210X-M2 switch port 6 (VLAN trunk)
- Both nodes running in AP mode — OPNsense on ZimaBoard 2 handles all routing, DHCP, and firewall

AIMESH:
- Show AiMesh wired backhaul link between nodes via switch (highlight path through switch)
- Both nodes auto-discovered and linked via app in ~3 minutes
- Both nodes broadcast same SSIDs — devices roam seamlessly between coverage zones

SSIDs (show as signal arcs from both nodes):
- "Home" VLAN 20 green
- "IoT" VLAN 30 orange
- "Guest" VLAN 99 grey

Show laptop roaming between Node 1 and Node 2, phone on Node 2, IoT device on IoT SSID. Label wired backhaul paths and VLAN IDs clearly. Clean flat design, dark theme, blue/purple accent for Asus nodes.
```

### Prompt E — Matrix Encrypted Comms Hub

```
Create a messaging architecture diagram for a self-hosted Matrix homeserver acting as a unified encrypted communications hub and security alerting system:

CENTRE: Matrix Synapse homeserver self-hosted on ZimaBoard 2 LXC, E2EE lock icons on all message paths

BRIDGES connecting to external services:
- mautrix-whatsapp to WhatsApp
- mautrix-telegram to Telegram
- mautrix-signal to Signal most private
- mautrix-discord to Discord

CLIENT ACCESS:
- Element app on Android phone
- Element Desktop on Nobara Linux
- Element Desktop on MSI Windows PC

SOC ALERT PIPELINE in separate colour:
- Wazuh SIEM to Python alert bridge to Ollama AI analysis to Matrix room soc-alerts
- Alert appears as formatted E2EE message with severity level, MITRE ATT&CK tactic, recommended action
- Push notification to Element on phone

Show as hub-and-spoke: Matrix at centre, bridges on one side, clients on other, alert pipeline from below. Colour blue for Matrix, green for bridges, orange/red for SOC alerts. Include E2EE lock icons throughout.
```

---

> [!abstract] Navigation
> ← [[00-homelab-index]] · [[02-homelab-software]] · [[03-homelab-budget]] →

<div style="background: #0d1117; border-left: 3px solid #00b4d8; padding: 10px 14px; border-radius: 0 6px 6px 0; margin-top: 20px;">
  <p style="color: #718096; font-family: monospace; font-size: 0.8em; margin: 0;">
    Hardware file · Jael Home Lab · Final hardware decisions locked<br>
    Phase 1: ~$1,360 AUD (includes Asus ZenWiFi XD4S 2-Pack) · All software: free & open source
  </p>
</div>

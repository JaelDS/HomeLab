---
tags: [homelab, index, security, siem, networking]
created: 2026-04-20
updated: 2026-04-21
status: planning
author: Jael
links: "[[01-homelab-hardware]], [[02-homelab-software]], [[03-homelab-budget]]"
---

<div style="background: linear-gradient(135deg, #0f0f1a 0%, #1a1a2e 50%, #16213e 100%); border-radius: 12px; padding: 28px 32px; margin-bottom: 24px; border: 1px solid #0f3460;">
  <h1 style="color: #e94560; font-family: 'Courier New', monospace; font-size: 2em; margin: 0 0 8px 0; letter-spacing: 2px;">🛡️ HOMELAB MASTER INDEX</h1>
  <p style="color: #a0aec0; font-family: monospace; margin: 0; font-size: 0.95em;">Self-hosted SOC · SIEM · AI-Augmented Security · Encrypted Comms · Network Lab</p>
  <div style="margin-top: 16px; display: flex; gap: 10px; flex-wrap: wrap;">
    <span style="background: #e9456022; color: #e94560; border: 1px solid #e9456055; padding: 3px 10px; border-radius: 20px; font-size: 0.78em; font-family: monospace;">STATUS: PLANNING</span>
    <span style="background: #00b4d822; color: #00b4d8; border: 1px solid #00b4d855; padding: 3px 10px; border-radius: 20px; font-size: 0.78em; font-family: monospace;">BUDGET: Phase 1 ~$1,360 AUD</span>
    <span style="background: #06d6a022; color: #06d6a0; border: 1px solid #06d6a055; padding: 3px 10px; border-radius: 20px; font-size: 0.78em; font-family: monospace;">STACK: 100% OPEN SOURCE</span>
  </div>
</div>

## 🗺️ Project Map

This vault documents a complete home lab build: a self-hosted security operations center (SOC), AI-augmented SIEM, encrypted communications backbone via Matrix, and a full networking stack for hands-on learning.

---

## 📂 Vault Files

| File | Description |
|------|-------------|
| [[01-homelab-hardware]] | Physical devices · Roles · VLAN design · Wiring · Gemini diagram prompts |
| [[02-homelab-software]] | Full software stack · Installation commands · Configs · AI agent containment |
| [[03-homelab-budget]] | Itemised budget · Best AU purchase links · Phase totals · Quick-buy checklist |

---

## 🏗️ Architecture at a Glance

> [!tip] 🎨 Visualise this with Gemini
> Paste the prompt below into [Google Gemini](https://gemini.google.com). For five additional detailed diagrams (network topology, storage layout, SIEM pipeline, mesh, Matrix comms), see [[01-homelab-hardware#6. Gemini Diagram Prompts]].

```
Create a home SOC infrastructure overview diagram with three physical zones:

ZONE 1 — CORE SERVER: ZimaBoard 2 (Intel N150 Quad-core, 16GB DDR5, fanless, running Proxmox VE hypervisor)
Show as a central server block containing virtualised services in nested boxes:
- OPNsense VM: firewall · Suricata IDS · WireGuard VPN · Unbound DNS
- Wazuh Manager LXC: SIEM · OpenSearch · Wazuh Dashboard
- Matrix Synapse LXC: self-hosted homeserver · mautrix bridges (WhatsApp, Telegram, Signal, Discord)
- Ollama AI LXC: Llama 3.1 8B inference · Python alert bridge · Open-WebUI
- Services LXC: Portainer · Grafana · Uptime Kuma · Omada Controller

ZONE 2 — NETWORK LAYER:
- NBN Modem (bridge mode) → ZimaBoard 2 NIC1 WAN
- ZimaBoard 2 NIC2 LAN → TP-Link Omada ES210X-M2 (8-port 2.5GbE managed switch + 2× 10G SFP+)
- ES210X-M2 → Asus ZenWiFi XD4S 2-Pack (Node 1 port 3 + Node 2 port 6, AiMesh wired backhaul, AP mode) broadcasting SSIDs: Home, IoT, Guest

ZONE 3 — ALWAYS-ON SERVICES: Raspberry Pi 5 4GB (connected to switch, always on)
- AdGuard Home (DNS sinkhole) · Unbound (recursive resolver)
- Tailscale (remote access exit node) · Netdata · Wazuh agent

ALERT PIPELINE — show as a data flow arrow across the bottom:
Wazuh SIEM → Python bridge → Ollama Llama 3.1 8B → Matrix Synapse → Element app (push notification on phone)

Style: dark cyberpunk SOC aesthetic · cyan/teal for ZimaBoard 2 · orange for RPi 5 · red for OPNsense firewall · teal for Matrix · purple for Ollama AI · label all services · professional SOC theme.
```

---

## 🎯 Project Goals

> [!tip] Primary Objectives
> - Build a functional **home SOC** with real SIEM tooling (Wazuh + OpenSearch)
> - Deploy **AI-augmented log analysis** using a local open-source model (Ollama Llama 3.1 8B)
> - Unify all messaging through a **self-hosted Matrix server** with E2EE bridges
> - Create a **modern firewall** with ad-blocking, IDS/IPS, and DNS filtering via OPNsense + Suricata
> - Learn hands-on **enterprise networking** via VLANs, managed switches, and segmentation
> - Generate **portfolio-worthy documentation** and demonstrable skills for ICT Security roles

> [!info] Scope Note — Wi-Fi
> The **Asus ZenWiFi XD4S 2-Pack** is the Phase 1 Wi-Fi solution — AiMesh auto-discovery, ~3-minute app setup, wired backhaul via ES210X-M2 ports 3 and 6. Two nodes provide ~450sqm whole-home coverage at lower cost than any alternative. OPNsense handles all routing and VLAN firewall rules; the XD4S nodes are pure wireless radios in AP mode. See [[01-homelab-hardware#1.4 Wi-Fi Access Point — Asus ZenWiFi XD4S 2-Pack]] and [[03-homelab-budget#🛒 Item 9 — Asus ZenWiFi XD4S 2-Pack]].

---

## 🔄 Deployment Phases

| Phase | Focus | Reference |
|-------|-------|-----------|
| **Phase 1A** | Proxmox VE — bare metal on ZimaBoard 2 64GB eMMC | [[01-homelab-hardware#1.1 ZimaBoard 2 1664 — Core Hypervisor + AI Node]] · [[02-homelab-software#Phase 1A — Proxmox VE (ZimaBoard 2 host)]] |
| **Phase 1B** | OPNsense VM — VLANs · Suricata IDS · WireGuard VPN | [[01-homelab-hardware#3. VLAN Design]] · [[02-homelab-software#Phase 1B — OPNsense (Proxmox VM)]] |
| **Phase 1C** | Asus ZenWiFi XD4S 2-Pack — AP mode · AiMesh · VLAN SSIDs | [[01-homelab-hardware#1.4 Wi-Fi Access Point — Asus ZenWiFi XD4S 2-Pack]] · [[02-homelab-software#Phase 1C — Asus ZenWiFi XD4S 2-Pack (AP Mode)]] |
| **Phase 1D** | ES210X-M2 switch — Omada Controller · port VLANs | [[01-homelab-hardware#1.3 Managed Switch — TP-Link Omada ES210X-M2]] · [[02-homelab-software#Phase 1D — ES210X-M2 Switch (Omada Controller)]] |
| **Phase 2** | RPi 5 4GB — AdGuard Home · Unbound · Tailscale | [[01-homelab-hardware#1.2 Raspberry Pi 5 (4GB) — Always-On Lightweight Services]] · [[02-homelab-software#Phase 2 — AdGuard Home + Unbound (Raspberry Pi 5)]] |
| **Phase 3** | Wazuh SIEM + Suricata pipeline + agents on all devices | [[02-homelab-software#Phase 3 — Wazuh SIEM]] |
| **Phase 4** | Matrix Synapse + mautrix bridges | [[02-homelab-software#Phase 4 — Matrix Synapse + Bridges]] |
| **Phase 5** | Ollama AI node + Python alert bridge | [[02-homelab-software#Phase 5 — Ollama AI + Python Alert Bridge]] |
| **Phase 6** | Grafana · Netdata · Uptime Kuma | [[02-homelab-software#Phase 6 — Monitoring Stack]] |

---

## 📎 External References

- [Wazuh Documentation](https://documentation.wazuh.com)
- [OPNsense Documentation](https://docs.opnsense.org)
- [Proxmox VE Docs](https://pve.proxmox.com/pve-docs/)
- [Matrix.org Bridge List](https://matrix.org/ecosystem/bridges/)
- [Ollama Model Library](https://ollama.com/library)
- [AdGuard Home GitHub](https://github.com/AdguardTeam/AdGuardHome)
- [Asus ZenWiFi XD4S Support](https://www.asus.com/au/networking-iot-servers/whole-home-mesh-wifi-system/zenwifi-wifi-systems/asus-zenwifi-xd4s/helpdesk/)
- [TP-Link Omada SDN](https://www.tp-link.com/au/omada-sdn/)

---

<div style="background: #0f0f1a; border-left: 3px solid #e94560; padding: 12px 16px; border-radius: 0 8px 8px 0; margin-top: 24px;">
  <p style="color: #718096; font-family: monospace; font-size: 0.82em; margin: 0;">
    🔐 All services self-hosted · No cloud dependencies · All software free & open source<br>
    Built for: MSc Cybersecurity portfolio · ICT Security career pathway · Adelaide home lab
  </p>
</div>

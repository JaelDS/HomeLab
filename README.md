# Jael Home Lab — Self-Hosted SOC & AI-Augmented SIEM

> A fully documented home security operations centre built on open-source software, enterprise networking principles, and a local AI inference stack. Designed as a hands-on learning platform and portfolio demonstration for ICT Security roles.

---

## Overview

This project documents the design, configuration, and deployment of a complete home lab SOC. The build combines a compact hypervisor, managed network switching, Wi-Fi mesh, and an always-on Raspberry Pi to deliver:

- **Real SIEM tooling** — Wazuh + OpenSearch for log aggregation, alerting, and dashboards
- **AI-augmented alert analysis** — local Ollama (Llama 3.1 8B) summarises Wazuh alerts and pushes them to Matrix
- **Unified encrypted messaging** — self-hosted Matrix Synapse with mautrix bridges (WhatsApp, Telegram, Signal, Discord)
- **Modern firewall with IDS/IPS** — OPNsense + Suricata on a ZimaBoard 2, replacing a consumer router
- **Network micro-segmentation** — five VLANs enforcing trust boundaries across wired and wireless clients
- **DNS filtering and privacy** — AdGuard Home sinkhole + Unbound recursive resolver on a Raspberry Pi 5
- **Remote access** — WireGuard VPN on OPNsense + Tailscale exit node on the RPi

All software is **free and open source**. No cloud dependencies. No subscriptions.

---

## Hardware

| Device | Role | Est. Cost (AUD) |
|--------|------|-----------------|
| ZimaBoard 2 1664 (Intel N150, 16GB DDR5, 2x 2.5GbE) | Proxmox VE hypervisor — runs all VMs and LXC containers | ~$553 |
| Raspberry Pi 5 4GB | Always-on lightweight services (DNS, Tailscale, monitoring) | ~$130 |
| TP-Link Omada ES210X-M2 (8x 2.5GbE + 2x 10G SFP+) | Managed L2 switch — VLAN trunk, port segmentation | ~$249 |
| Asus ZenWiFi XD4S 2-Pack | Wi-Fi 6 APs in AiMesh mode — 3 SSIDs mapped to VLANs | ~$299 |
| 500GB NVMe SSD + 1TB SATA SSDs x2 | VM storage, log retention, backups | ~$181 |

**Phase 1 total: ~$1,360 AUD. All software: $0.**

---

## Software Stack

| Component | Platform | Purpose |
|-----------|----------|---------|
| Proxmox VE | ZimaBoard 2 (bare metal) | Type-1 hypervisor — hosts all VMs and containers |
| OPNsense | Proxmox VM | Firewall, router-on-a-stick, Suricata IDS, WireGuard VPN, DHCPv4 |
| Wazuh Manager + OpenSearch | Proxmox LXC | SIEM — log ingestion, correlation rules, alerting, dashboard |
| Matrix Synapse + mautrix bridges | Proxmox LXC | Self-hosted E2EE messaging with bridges to WhatsApp/Telegram/Signal/Discord |
| Ollama (Llama 3.1 8B) + Open-WebUI | Proxmox LXC | Local LLM inference — AI-powered alert summaries |
| Python alert bridge | Proxmox LXC | Wazuh API → Ollama → Matrix push notification pipeline |
| AdGuard Home + Unbound | Raspberry Pi 5 | DNS sinkhole, recursive resolver, query logging |
| Tailscale | Raspberry Pi 5 | Remote access exit node |
| Grafana + Prometheus + Netdata + Uptime Kuma | Proxmox LXC | Metrics, dashboards, service monitoring |
| Portainer | Proxmox LXC | Docker container management UI |

---

## Network Design — VLAN Segmentation

Five VLANs implement defence-in-depth across all physical and wireless interfaces. Each VLAN is a distinct trust zone; OPNsense firewall rules enforce strict boundaries between zones.

| VLAN | Name | Subnet | DNS | Purpose | Internet |
|------|------|--------|-----|---------|---------|
| 10 | Management | 192.168.10.0/24 | AdGuard (192.168.10.2) | Firewall, switch, APs, RPi — infrastructure only | Yes |
| 20 | Home-Trusted | 192.168.20.0/24 | AdGuard (192.168.10.2) | Personal laptops, phones, wired PCs | Yes |
| 30 | IoT | 192.168.30.0/24 | 8.8.8.8 | Smart devices, cameras — isolated from all internal VLANs | Yes |
| 40 | Lab | 192.168.40.0/24 | 8.8.8.8 | Sandboxed VMs, penetration testing, malware analysis | **No** |
| 99 | Guest | 192.168.99.0/24 | 8.8.8.8 | Visitors — internet-only, separate SSID and passphrase | Yes |

**Why this segmentation:** IoT devices with unpatched firmware are isolated so a compromised camera cannot reach a laptop. The Lab VLAN has no internet access (excluded from NAT) so a compromised test VM cannot exfiltrate data. Guests get a separate passphrase and are blocked from all internal resources. The Management VLAN limits who can reach the firewall UI and switch admin interface.

---

## Alert Pipeline

```
Network event / log source
        ↓
  Wazuh Agent (on each device)
        ↓
  Wazuh Manager (SIEM) + OpenSearch
        ↓
  Python bridge (Wazuh API → Ollama API)
        ↓
  Ollama Llama 3.1 8B (local inference — summarises the alert)
        ↓
  Matrix Synapse (self-hosted homeserver)
        ↓
  Element app (push notification to phone)
```

All processing is local. No alert data leaves the home network.

---

## Deployment Phases

| Phase | Focus                                                      | Status   |
| ----- | ---------------------------------------------------------- | -------- |
| 1A    | Proxmox VE — bare metal on ZimaBoard 2 64GB eMMC           | Planning |
| 1B    | OPNsense VM — VLANs, Suricata IDS, WireGuard VPN           | Planning |
| 1C    | Asus ZenWiFi XD4S — AP mode, AiMesh, VLAN-per-SSID         | Planning |
| 1D    | ES210X-M2 switch — Omada Controller, port VLAN assignments | Planning |
| 2     | Raspberry Pi 5 — AdGuard Home, Unbound, Tailscale          | Planning |
| 3     | Wazuh SIEM + Suricata pipeline + agents on all devices     | Planning |
| 4     | Matrix Synapse + mautrix bridges                           | Planning |
| 5     | Ollama AI node + Python alert bridge                       | Planning |
| 6     | Grafana, Netdata, Uptime Kuma monitoring stack             | Planning |

---

## Cisco Packet Tracer Simulation

Before purchasing any hardware, the full network design was validated in Cisco Packet Tracer. The simulation implements the identical routing, VLAN, DHCP, NAT, and firewall ACL logic as the real OPNsense + ES210X-M2 setup — using Cisco IOS equivalents.

This serves as:
- A **proof of design** — the network logic was verified working before spending money
- A **learning artefact** — demonstrates Cisco IOS configuration skills alongside open-source equivalents
- A **direct mapping reference** — every IOS command maps 1:1 to an OPNsense or Omada SDN setting

See [`04-cisco-pt-network-config.md`](04-cisco-pt-network-config.md) for the full simulation with configuration mapping table.

---

## Documentation

| File | Contents |
|------|----------|
| [`00-homelab-index.md`](00-homelab-index.md) | Master index — project goals, phases, architecture overview |
| [`01-homelab-hardware.md`](01-homelab-hardware.md) | Hardware reference — specs, VM/LXC layout, wiring, VLAN design, diagrams |
| [`02-homelab-software.md`](02-homelab-software.md) | Software stack — installation commands, configs, deployment phases |
| [`03-homelab-budget.md`](03-homelab-budget.md) | Itemised budget — best AU purchase links, phase totals, quick-buy checklist |
| [`04-cisco-pt-network-config.md`](04-cisco-pt-network-config.md) | Cisco Packet Tracer simulation — full IOS configs, ACLs, VLAN rationale, IOS→OPNsense mapping |

> The documentation vault is written for Obsidian (`[[wikilinks]]` navigation) but all files are standard Markdown and render correctly on GitHub.

---

## Skills Demonstrated

- Enterprise network design: VLANs, 802.1Q trunking, router-on-a-stick, managed switching
- Firewall configuration: stateful rules, ACLs, NAT/PAT, IDS/IPS with Suricata
- SIEM deployment and tuning: Wazuh, OpenSearch, alert correlation
- LLM integration: local Ollama inference, API bridging, prompt engineering for security alerts
- Self-hosted communications: Matrix Synapse federation, E2EE bridge configuration
- Hypervisor administration: Proxmox VE, VM/LXC resource allocation, storage pools
- Cisco IOS: router-on-a-stick, extended ACLs, DHCP pools, NAT overload, RSTP, trunk/access ports
- DNS security: AdGuard Home sinkhole, Unbound recursive resolver, per-VLAN DNS enforcement
- Remote access: WireGuard VPN, Tailscale exit node, split-tunnel routing

---

*Jael Home Lab · Adelaide, Australia · April 2026*
*Built for: MSc Cybersecurity portfolio · ICT Security career pathway*
*All software free and open source · No cloud dependencies*

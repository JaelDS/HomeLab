---
tags:
  - homelab
  - budget
  - shopping
  - hardware
  - australia
created: 2026-04-20
updated: 2026-04-21
status: finalized
links: "[[00-homelab-index]], [[01-homelab-hardware]], [[02-homelab-software]]"
---

<div style="background: linear-gradient(135deg, #1a150f 0%, #2e1f0f 100%); border-radius: 12px; padding: 24px 28px; margin-bottom: 24px; border: 1px solid #d4a017;">
  <h1 style="color: #d4a017; font-family: 'Courier New', monospace; font-size: 1.8em; margin: 0 0 6px 0; letter-spacing: 2px;">💰 BUDGET & PURCHASE GUIDE</h1>
  <p style="color: #718096; font-family: monospace; margin: 0; font-size: 0.9em;">Itemised costs · Best AU purchase links · Phase 1 ~$1,360 AUD · All software $0</p>
  <div style="margin-top: 12px; display: flex; gap: 8px; flex-wrap: wrap;">
    <span style="background:#3fb95022; color:#3fb950; border:1px solid #3fb95055; padding:3px 10px; border-radius:20px; font-size:0.78em; font-family:monospace;">PHASE 1: ~$1,360 AUD (min ~$1,270 with trims)</span>
    <span style="background:#58a6ff22; color:#58a6ff; border:1px solid #58a6ff55; padding:3px 10px; border-radius:20px; font-size:0.78em; font-family:monospace;">SOFTWARE: $0</span>
  </div>
</div>

> [!abstract] Navigation
> ← [[00-homelab-index]] · [[01-homelab-hardware]] · [[02-homelab-software]] →

---

## 🧾 Phase 1 Budget — Complete Hardware List

<div style="background: #0d1117; border-radius: 10px; padding: 20px 24px; margin: 16px 0; border: 1px solid #21262d;">

| # | Item | Est. AUD | Category |
|---|------|----------|----------|
| 1 | ZimaBoard 2 1664 + 2-Bay Tray + Mini DP cable + PCIe-NVMe adapter + Cat7 cable | ~$553 | Core compute |
| 2 | 500GB NVMe M.2 SSD (PCIe fast tier) | ~$65 | ZimaBoard storage |
| 3 | 2× 1TB 2.5" SATA SSD (Crucial BX500) | ~$115 | ZimaBoard storage |
| 4 | **Raspberry Pi 5 4GB** | ~$174 | Always-on services |
| 5 | Argon NEO 5 BRED case (built-in NVMe slot) | ~$40 | RPi 5 case |
| 6 | Official Raspberry Pi 27W USB-C PSU | ~$25 | RPi 5 power |
| 7 | 256GB NVMe SSD (RPi 5 via Argon case) | ~$38 | RPi 5 storage |
| 8 | **TP-Link Omada ES210X-M2** (8× 2.5GbE managed switch) | ~$150 | Networking |
| 9 | **Asus ZenWiFi XD4S 2-Pack** (Wi-Fi 6 AX1800, AiMesh, AP mode) | ~$180 | Networking / Wi-Fi |
| 10 | Cat6 patch cables ×5 assorted (0.5m–2m) | ~$20 | Cabling |
| | **PHASE 1 TOTAL** | **~$1,360** | |
| | **Minimum (all trims applied)** | **~$1,270** | See trim note below |

</div>

> [!tip] How to trim to ~$1,270
> - **Switch**: Buy from Buzy Networks at $135 instead of $150 → saves $15
> - **XD4S 2-Pack**: Wait for OzBargain deal at ~$165 instead of $180 → saves $15 (ATL $109 saves $71)
> - **Start with 1× SATA SSD**: Add the second drive when Wazuh log volume grows → saves $58
> Switch + OzBargain + single SSD: $88 saved → **~$1,272 AUD**. You lose nothing functionally on day one.

> [!success] Software cost: $0
> Proxmox VE, OPNsense, Wazuh, Ollama, Matrix Synapse, all mautrix bridges, AdGuard Home, Grafana, Uptime Kuma, Portainer, Omada Controller, OpenWrt — all free and open source.

---

## 🛒 Item 1 — ZimaBoard 2 Bundle (~$553 AUD)

> → [[01-homelab-hardware#1.1 ZimaBoard 2 1664 — Core Hypervisor + AI Node]] for full specs, VM layout, and storage roles

<div style="background: #0d1117; border: 1px solid #21262d; border-radius: 10px; padding: 16px 20px; margin: 10px 0;">
  <p style="color: #58a6ff; font-family: monospace; margin: 0 0 10px 0;">ZimaBoard 2 1664 + accessories — buy as one cart from ZimaSpace</p>
  <table style="font-size:0.85em; color:#c9d1d9; border-collapse:collapse; width:100%;">
    <tr><td style="color:#8b949e;padding:3px 16px 3px 0;">ZimaBoard 2 1664</td><td>$349 USD</td><td style="color:#3fb950;">✅ Core device — Intel N150, 16GB DDR5</td></tr>
    <tr><td style="color:#8b949e;padding:3px 16px 3px 0;">2-Bay HDD Rack Tray</td><td>$29.90 USD</td><td style="color:#3fb950;">✅ Holds 2× SATA SSDs alongside board</td></tr>
    <tr><td style="color:#8b949e;padding:3px 16px 3px 0;">Mini DP → HDMI 4K cable</td><td>$12.90 USD</td><td style="color:#3fb950;">✅ Initial setup / console access</td></tr>
    <tr><td style="color:#8b949e;padding:3px 16px 3px 0;">PCIe → NVMe adapter</td><td>$9.90 USD</td><td style="color:#3fb950;">✅ Unlocks fast NVMe via PCIe 3.0 x4 slot</td></tr>
    <tr><td style="color:#8b949e;padding:3px 16px 3px 0;">Cat7 Ethernet 2m</td><td>$4.90 USD</td><td style="color:#3fb950;">✅ WAN cable to modem</td></tr>
  </table>
  <div style="margin-top: 12px; display: flex; flex-wrap: wrap; gap: 8px;">
    <a href="https://shop.zimaspace.com/products/zimaboard2-single-board-server" style="background:#1f6feb22; color:#58a6ff; border:1px solid #1f6feb55; padding:5px 12px; border-radius:6px; text-decoration:none; font-size:0.82em; font-family:monospace;">🌐 ZimaSpace Official Store</a>
    <a href="https://www.amazon.com.au/ZimaBoard-Quad-Core-N150-Expansion-Low-Power/dp/B0FYPBZQ3Z" style="background:#f0883e22; color:#f0883e; border:1px solid #f0883e55; padding:5px 12px; border-radius:6px; text-decoration:none; font-size:0.82em; font-family:monospace;">📦 Amazon AU</a>
  </div>
</div>

---

## 🛒 Items 2–3 — ZimaBoard 2 Storage

> → [[01-homelab-hardware#2. Storage Architecture]] for tier roles and write patterns

<div style="background: #0d1117; border: 1px solid #21262d; border-radius: 10px; padding: 16px 20px; margin: 10px 0;">

**500GB NVMe M.2 2280 SSD — PCIe 3.0 x4 slot (fast tier: VM disks + Ollama models)**

| Store | Product | Est. AUD |
|-------|---------|----------|
| [Centrecom](https://www.centrecom.com.au/storage/nvme-ssd) | WD Blue SN580 500GB | ~$62 ✅ Best price |
| [PC Case Gear](https://www.pccasegear.com/category/210_968/solid-state-drives/nvme-ssd) | WD SN580 / Samsung 980 | ~$60–70 |
| [Amazon AU](https://www.amazon.com.au/s?k=500gb+nvme+m2+wd+sn580) | WD SN580 500GB | ~$65 |
| [Mwave](https://www.mwave.com.au/category/components/solid-state-drives) | Varied | ~$60–68 |

**2× 1TB 2.5" SATA SSD — Crucial BX500 (SATA 1: Wazuh logs · SATA 2: Matrix + backups)**

| Store | Link | Est. AUD each |
|-------|------|---------------|
| [Mwave](https://www.mwave.com.au/category/components/solid-state-drives) | Crucial BX500 1TB | ~$55 ✅ Best price |
| [Amazon AU](https://www.amazon.com.au/s?k=crucial+bx500+1tb+sata) | Crucial BX500 1TB | ~$58 |
| [PC Case Gear](https://www.pccasegear.com/category/210_958/solid-state-drives/sata-ssd) | Crucial / Kingston | ~$55–65 |
| [Centrecom](https://www.centrecom.com.au/storage/sata-ssd) | Varied | ~$56–62 |

</div>

---

## 🛒 Items 4–7 — Raspberry Pi 5 Bundle

> → [[01-homelab-hardware#1.2 Raspberry Pi 5 (4GB) — Always-On Lightweight Services]] for specs, role, and why 4GB is enough

<div style="background: #0d1117; border: 1px solid #21262d; border-radius: 10px; padding: 16px 20px; margin: 10px 0;">

| Component | Best AU Source | Est. AUD |
|-----------|---------------|----------|
| **RPi 5 4GB** | [Pi Australia](https://piaustralia.com.au/products/raspberry-pi-5?variant=44207825617120) · [Amazon AU](https://www.amazon.com.au/Raspberry-Pi-SC1111-5-4GB/dp/B0CK3L9WD3) | ~$174 |
| **Argon NEO 5 BRED case** | [Core Electronics AU](https://core-electronics.com.au/argon-neo-5-raspberry-pi-5-case.html) · [PiShop AU](https://www.pishop.com.au/) | ~$40 |
| **Official 27W USB-C PSU** | [Core Electronics AU](https://core-electronics.com.au/raspberry-pi-27w-usb-c-power-supply-white-au.html) | ~$25 |
| **256GB NVMe SSD (Argon M.2 slot)** | [Amazon AU — WD SN580 256GB](https://www.amazon.com.au/s?k=256gb+nvme+m2+wd+sn580) · [Centrecom](https://www.centrecom.com.au/storage/nvme-ssd) | ~$38 |

> [!tip] Why Argon NEO 5 BRED over a separate NVMe HAT
> The BRED case has a built-in M.2 slot connected directly to the Pi 5's PCIe lane. Slide the NVMe in, done — no HAT stacking, no ribbon cables, no extra height. Passive thermal fins plus a small fan that only spins under load. Cleaner and ~$15 cheaper than case + HAT separately.

> [!warning] Do NOT skip the official 27W PSU
> The RPi 5 throttles with underpowered supplies. Third-party adapters often cannot deliver stable power delivery even at the same rated wattage. The $25 official PSU is not optional.

</div>

---

## 🛒 Item 8 — TP-Link Omada ES210X-M2 Switch

> → [[01-homelab-hardware#1.3 Managed Switch — TP-Link Omada ES210X-M2]] for specs, VLAN port assignments, and why not the unmanaged SG108-M2

<div style="background: #0d1117; border: 1px solid #21262d; border-radius: 10px; padding: 16px 20px; margin: 10px 0;">
  <p style="color: #e94560; font-family: monospace; margin: 0 0 8px 0;">TP-Link Omada ES210X-M2 — 8× 2.5GbE managed + 2× 10G SFP+</p>
  <table style="font-size:0.85em; color:#c9d1d9; border-collapse:collapse; width:100%;">
    <tr>
      <th style="color:#8b949e;text-align:left;padding:4px 16px 4px 0;border-bottom:1px solid #21262d;">Store</th>
      <th style="color:#8b949e;text-align:left;padding:4px 0;border-bottom:1px solid #21262d;">Link</th>
      <th style="color:#8b949e;text-align:right;padding:4px 0 4px 16px;border-bottom:1px solid #21262d;">AUD</th>
    </tr>
    <tr><td style="padding:4px 16px 4px 0;">Buzy Networks ✅ cheapest</td><td><a href="https://buzy.com.au/product/es210x-m2-tp-link-es210x-m2-omada-8-port-2-5g-easy-managed-switch-with-2-10ge-sfp-slots/" style="color:#58a6ff;font-size:0.85em;">ES210X-M2</a></td><td style="text-align:right;padding:4px 0 4px 16px;">$135</td></tr>
    <tr><td style="padding:4px 16px 4px 0;">eBay AU — PCLive</td><td><a href="https://www.ebay.com.au/itm/257297841762" style="color:#58a6ff;font-size:0.85em;">ES210X-M2</a></td><td style="text-align:right;padding:4px 0 4px 16px;">~$140</td></tr>
    <tr><td style="padding:4px 16px 4px 0;">Umart</td><td><a href="https://www.umart.com.au/product/tp-link-omada-8-port-2-5g-base-t-easy-managed-switch-with-2-10ge-sfp-slots-es210x-m2-92415" style="color:#58a6ff;font-size:0.85em;">ES210X-M2</a></td><td style="text-align:right;padding:4px 0 4px 16px;">~$150</td></tr>
    <tr><td style="padding:4px 16px 4px 0;">PB Tech AU</td><td><a href="https://www.pbtech.com/au/product/SWHTPL2111/TP-Link-Omada-ES210X-M2-8-Port-Gigabit-Easy-Manage" style="color:#58a6ff;font-size:0.85em;">ES210X-M2</a></td><td style="text-align:right;padding:4px 0 4px 16px;">~$155</td></tr>
    <tr><td style="padding:4px 16px 4px 0;">Scorptec</td><td><a href="https://www.scorptec.com.au/product/networking/switches/122905-es210x-m2" style="color:#58a6ff;font-size:0.85em;">ES210X-M2</a></td><td style="text-align:right;padding:4px 0 4px 16px;">$169</td></tr>
  </table>
</div>

> [!warning] Don't confuse with TL-SG108-M2
> The **TL-SG108-M2** is UNMANAGED — it cannot assign VLANs per port, has no web GUI, no port mirroring, no traffic monitoring. It just forwards packets. For $50–60 more, the **ES210X-M2** is fully managed with a web GUI and self-hosted Omada Controller. For learning networking and proper VLAN segmentation, this is not optional.

---

## 🛒 Item 9 — Asus ZenWiFi XD4S 2-Pack

> → [[01-homelab-hardware#1.4 Wi-Fi Access Point — Asus ZenWiFi XD4S 2-Pack]] for specs, rationale, and AP mode setup

<div style="background: #0d1117; border: 1px solid #21262d; border-radius: 10px; padding: 16px 20px; margin: 10px 0;">
  <p style="color: #bc8cff; font-family: monospace; margin: 0 0 8px 0;">Asus ZenWiFi XD4S — Wi-Fi 6 AX1800 · AiMesh 2-Pack · Wired backhaul · AP mode</p>
  <table style="font-size:0.85em; color:#c9d1d9; border-collapse:collapse; width:100%;">
    <tr>
      <th style="color:#8b949e;text-align:left;padding:4px 16px 4px 0;border-bottom:1px solid #21262d;">Store</th>
      <th style="color:#8b949e;text-align:left;padding:4px 0;border-bottom:1px solid #21262d;">Link</th>
      <th style="color:#8b949e;text-align:right;padding:4px 0 4px 16px;border-bottom:1px solid #21262d;">AUD</th>
    </tr>
    <tr><td style="padding:4px 16px 4px 0;">OzBargain tracker ✅ watch for deal</td><td><a href="https://www.ozbargain.com.au/product/asus-zenwifi-xd4s" style="color:#58a6ff;font-size:0.85em;">XD4S price history + deal alerts</a></td><td style="text-align:right;padding:4px 0 4px 16px;">ATL ~$109</td></tr>
    <tr><td style="padding:4px 16px 4px 0;">Amazon AU ✅ most stocked</td><td><a href="https://www.amazon.com.au/ASUS-XD4S-Coverage-Subscription-Free-Security/dp/B0CPLMH7KD" style="color:#58a6ff;font-size:0.85em;">XD4S 2-pack</a></td><td style="text-align:right;padding:4px 0 4px 16px;">~$165–190</td></tr>
  </table>
</div>

> [!tip] OzBargain tip — all-time low was $109 AUD (Jan 2026)
> The XD4S 2-pack regularly hits sales on Amazon AU. Set an OzBargain price alert at $150 — at that price it's exceptional value for whole-home Wi-Fi 6 mesh with wired backhaul. At ATL $109 it's a no-brainer.

---

## 🛒 Item 10 — Cabling

<div style="background: #0d1117; border: 1px solid #21262d; border-radius: 10px; padding: 14px 18px; margin: 10px 0;">

| Item | Link | AUD |
|------|------|-----|
| Cat6 patch cables 5-pack (0.5m + 1m + 2m assorted) | [Amazon AU — Cat6 assorted pack](https://www.amazon.com.au/s?k=cat6+patch+cable+pack+0.5m+1m+2m) | ~$20 |

> Cat6 is sufficient — Cat7 and Cat8 offer no real-world benefit at 2.5GbE speeds over short patch cable distances.

</div>

---

## 📊 Budget Breakdown

> [!tip] 🎨 Visualise this as a pie chart with Gemini
> Paste the prompt below into [Google Gemini](https://gemini.google.com):

```
Create a budget breakdown pie chart for a home lab build:

Title: "Phase 1 Home Lab Budget — ~$1,360 AUD"

Segments with dollar amount AND percentage label on each slice:
- ZimaBoard 2 Bundle (board + tray + Mini DP cable + PCIe-NVMe adapter + Cat7): $553 AUD — cyan/blue
- ZimaBoard Storage (500GB NVMe PCIe + 2× 1TB Crucial BX500 SATA SSD): $180 AUD — teal
- Raspberry Pi 5 Bundle (4GB board + Argon NEO 5 BRED case + 27W PSU + 256GB NVMe): $277 AUD — orange
- TP-Link Omada ES210X-M2 managed switch (8× 2.5GbE + 2× 10G SFP+): $150 AUD — red/pink
- Asus ZenWiFi XD4S 2-Pack (Wi-Fi 6 AX1800 AiMesh, AP mode, whole-home coverage): $180 AUD — purple
- Cat6 cabling assorted 5-pack: $20 AUD — grey

Include a legend. Dark background, modern flat design, clean typography. Professional look suitable for a project portfolio.
```

---

## 🔄 Wi-Fi Expansion — Adding More XD4S Nodes

> The Asus ZenWiFi XD4S 2-Pack is included in Phase 1. If you move to a larger home or want denser coverage, additional XD4S nodes join the AiMesh with zero reconfiguration — they auto-discover via the switch and inherit all SSID and VLAN settings automatically.

| Item | Store | AUD | Notes |
|------|-------|-----|-------|
| **Asus ZenWiFi XD4S (additional node)** | [Amazon AU](https://www.amazon.com.au/ASUS-XD4S-Coverage-Subscription-Free-Security/dp/B0CPLMH7KD) · [OzBargain](https://www.ozbargain.com.au/product/asus-zenwifi-xd4s) | ~$90–110 per node | AiMesh auto-joins · plug into any switch port |
| Extra Cat6 cable (5m–10m run) | [Amazon AU](https://www.amazon.com.au/s?k=cat6+cable+5m+10m) | ~$15 | Run to additional AP location |

> [!tip] AiMesh scales without reconfiguration
> Any additional XD4S node plugs into the ES210X-M2 switch, powers on, and is absorbed into the AiMesh automatically. All VLANs, SSIDs, and OPNsense rules extend to the new node with no changes.

---

## 🔭 Post-Phase-2 Expansion

| Item | AUD est. | When |
|------|----------|------|
| UGreen NASync NAS (4-bay) | ~$450 | When Wazuh SATA 1 hits 80% capacity (~18–24 months) |
| Cisco Catalyst 2960 (eBay used) | ~$40 | For CLI practice alongside Omada |
| Additional 1TB SATA SSD | ~$60 | Log archive expansion |

---

## 🛒 Quick-Buy Checklist

```
□ ZimaBoard 2 bundle          → shop.zimaspace.com (build cart: board + tray + MiniDP + PCIe-NVMe + Cat7)
□ 500GB NVMe SSD              → centrecom.com.au or amazon.com.au (WD SN580)
□ 2× 1TB Crucial BX500 SATA   → mwave.com.au or amazon.com.au
□ Raspberry Pi 5 4GB          → piaustralia.com.au or amazon.com.au
□ Argon NEO 5 BRED case       → core-electronics.com.au
□ Official 27W USB-C PSU      → core-electronics.com.au
□ 256GB NVMe for RPi          → amazon.com.au (WD SN580 256GB)
□ ES210X-M2 switch            → buzy.com.au ($135 cheapest) — verify model number ES210X-M2
□ Asus ZenWiFi XD4S 2-pack    → watch ozbargain.com.au/product/asus-zenwifi-xd4s (ATL $109, typical ~$165–190)
□ Cat6 patch cables ×5        → amazon.com.au (assorted 0.5m/1m/2m pack)
```

---

> [!abstract] Navigation
> ← [[00-homelab-index]] · [[01-homelab-hardware]] · [[02-homelab-software]] →

<div style="background: #1a150f; border-left: 3px solid #d4a017; padding: 10px 14px; border-radius: 0 6px 6px 0; margin-top: 20px;">
  <p style="color: #718096; font-family: monospace; font-size: 0.8em; margin: 0;">
    💰 Budget file · Jael's Home Lab · Final figures<br>
    Phase 1: ~$1,360 AUD (min ~$1,270 with trims) · Includes Asus ZenWiFi XD4S 2-Pack · Software: $0
  </p>
</div>

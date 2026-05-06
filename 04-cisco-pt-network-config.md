---
tags:
  - homelab
  - networking
  - cisco
  - packet-tracer
  - vlan
  - acl
  - routing
  - nat
  - simulation
  - security
  - opnsense
  - firewall
created: 2026-04-25
updated: 2026-04-25
status: complete
author: Jael
---

<div style="background: linear-gradient(135deg, #0a1628 0%, #0f1e38 50%, #0a1628 100%); border-radius: 12px; padding: 28px 32px; margin-bottom: 24px; border: 1px solid #1565c0;">
  <h1 style="color: #448aff; font-family: 'Courier New', monospace; font-size: 1.8em; margin: 0 0 8px 0; letter-spacing: 2px;">🖧 CISCO PACKET TRACER SIMULATION</h1>
  <p style="color: #718096; font-family: monospace; margin: 0; font-size: 0.9em;">Theoretical network proof · Cisco IOS equivalents of OPNsense + ES210X-M2 · Verified before hardware purchase</p>
  <div style="margin-top: 14px; display: flex; gap: 8px; flex-wrap: wrap;">
    <span style="background: #448aff22; color: #448aff; border: 1px solid #448aff55; padding: 3px 10px; border-radius: 20px; font-size: 0.78em; font-family: monospace;">STATUS: VERIFIED IN PT</span>
    <span style="background: #f08c1f22; color: #f08c1f; border: 1px solid #f08c1f55; padding: 3px 10px; border-radius: 20px; font-size: 0.78em; font-family: monospace;">IOS → OPNSENSE MAPPED</span>
    <span style="background: #06d6a022; color: #06d6a0; border: 1px solid #06d6a055; padding: 3px 10px; border-radius: 20px; font-size: 0.78em; font-family: monospace;">5 VLANs · ROUTER-ON-A-STICK · ACL · NAT</span>
  </div>
</div>

> [!abstract] Navigation
> ← [[00-homelab-index]] · [[01-homelab-hardware]] · [[02-homelab-software]] · [[03-homelab-budget]] →

---

## 1. Purpose

This document captures the Cisco Packet Tracer simulation built to demonstrate the theoretical foundation of the home lab network design. Every routing decision, VLAN assignment, and ACL rule in this simulation maps directly to the real implementation on OPNsense (ZimaBoard 2) and the TP-Link ES210X-M2 switch.

The Cisco simulation demonstrates:
- Layer 2 VLAN segmentation across a managed switch
- Layer 3 router-on-a-stick inter-VLAN routing
- DHCP per VLAN with DNS differentiation by trust level
- ACL-based firewall rules enforcing lateral movement restrictions
- NAT overload (PAT) for internet access
- Wireless SSID-to-VLAN mapping via autonomous APs

---

## 2. Topology Overview

```
Cloud-PT (Internet)
     |
  [2901 Router — ISP-NBN-Modem]
  Gi0/0 → Cloud    Gi0/1 → ZimaBoard WAN
     |
  [Router-PT — ZimaBoard-GW]
  Fa0/0 = WAN      Fa1/0 = LAN trunk (802.1Q)
     |
  [Switch-PT — ES210X-HomeSwitch]
     |
     ├── Fa0/1  → Router-PT (trunk: VLANs 10,20,30,40,99)
     ├── Fa1/1  → WLC-PT / AccessPoint0 (trunk: VLANs 20,30,99)
     ├── Fa2/1  → SBC0(1) Raspberry Pi (access: VLAN 10)
     ├── Gig6/1 → AccessPoint0 (trunk: VLANs 20,30,99)
     └── Gig9/1 → AccessPoint1 (trunk: VLANs 20,30,99)
```

---

## 3. Device Roles

| PT Device | Real Device | Role |
|---|---|---|
| Cloud-PT | NBN ISP | Internet gateway |
| 2901 Router1 | NBN Modem (bridge) | ISP handoff simulation |
| Router-PT Router0 | ZimaBoard 2 (OPNsense) | Firewall, router, DHCP, NAT |
| Switch-PT Switch0 | TP-Link ES210X-M2 | Managed L2 switch, VLAN trunk |
| SBC-PT SBC0(1) | Raspberry Pi 5 | DNS (AdGuard), monitoring |
| AccessPoint-PT x2 | Asus ZenWiFi XD4S x2 | Wi-Fi APs, AP mode |

---

## 4. VLAN Design

| VLAN | Name | Subnet | Gateway | DNS | Purpose |
|---|---|---|---|---|---|
| 10 | MANAGEMENT | 192.168.10.0/24 | 192.168.10.1 | 192.168.10.2 (AdGuard) | Infrastructure devices |
| 20 | HOME-TRUSTED | 192.168.20.0/24 | 192.168.20.1 | 192.168.10.2 (AdGuard) | Trusted clients, wired PCs |
| 30 | IOT | 192.168.30.0/24 | 192.168.30.1 | 8.8.8.8 | Smart devices, cameras |
| 40 | LAB | 192.168.40.0/24 | 192.168.40.1 | 8.8.8.8 | Isolated lab environment |
| 99 | GUEST | 192.168.99.0/24 | 192.168.99.1 | 8.8.8.8 | Visitors, untrusted |

### Static IP Reservations

| Device | VLAN | IP Address |
|---|---|---|
| ZimaBoard-GW (VLAN 10 sub-int) | 10 | 192.168.10.1 |
| Raspberry Pi 5 (AdGuard) | 10 | 192.168.10.2 |
| ES210X Switch SVI | 10 | 192.168.10.3 |
| WLC management | 10 | 192.168.10.4 |
| AP Node 1 | 10 | 192.168.10.5 |
| AP Node 2 | 10 | 192.168.10.6 |

### 4.1 Segmentation Rationale

The five VLAN design implements **defence-in-depth** through network-level micro-segmentation. Each VLAN represents a distinct trust zone where devices are placed in the zone that matches their risk profile, not just their function. The ACLs on the router enforce zone boundaries; the switch controls which physical ports and SSIDs belong to each zone.

**VLAN 10 ---> Management (highest privilege, smallest attack surface)**
Separates the management plane from all user and IoT traffic. The only members are infrastructure devices: the firewall sub-interface, switch management SVI, AP management IPs, and the RPi DNS server. A guest or IoT device that gains LAN access cannot reach the switch admin UI, OPNsense dashboard, or AP settings those IPs simply don't exist from their VLAN. This implements *management plane isolation*, a standard enterprise practice. AdGuard DNS is assigned here so all DNS queries from infrastructure are auditable through the local resolver.

**VLAN 20 ---> Home-Trusted**
Personal devices (laptops, phones, tablets) under the owner's control and kept reasonably patched. These get AdGuard Home DNS (`192.168.10.2`) for ad-blocking and Unbound recursive resolution for privacy. Devices here can reach the internet freely but are blocked from initiating connections into the IoT, Lab, or Guest zones even trusted devices are not granted unnecessary lateral reach. The principle of *least privilege* still applies within a trusted zone.

**VLAN 30 ---> IoT (high risk, internet-allowed)**
IoT devices smart plugs, cameras, bulbs, and sensors are notoriously under-maintained: CVE-laden firmware, hardcoded credentials, no automatic patching, and frequent vendor abandonment. Placing them on an isolated VLAN ensures that a compromised camera cannot probe the home laptop, reach the switch management interface, or pivot to the lab environment. Internet access is retained because most IoT devices depend on manufacturer cloud backends. Public DNS (`8.8.8.8`) is used rather than AdGuard because IoT devices frequently use hardcoded DNS servers or rely on manufacturer domains that an aggressive DNS sinkhole might incorrectly block, causing device failures.

**VLAN 40 ---> Lab (fully isolated, no internet)**
A sandbox environment with zero external connectivity. VLAN 40 is explicitly excluded from the NAT ACL, meaning no traffic from `192.168.40.0/24` will ever be translated and forwarded to the internet. The `ACL-LAB-BLOCK` rule goes further it drops *all* outbound traffic from the lab, including inter-VLAN routing. This VLAN exists for safely running vulnerable VMs, testing attack tooling, analyzing malware samples, and testing offensive and defensive techniques. The hard internet cutoff ensures that even a fully compromised lab VM cannot exfiltrate data, participate in a botnet, or reach internal services.

**VLAN 99 --> Guest (internet-only, untrusted)**
Visitors receive internet access through a dedicated SSID with a separate passphrase, the home network password is never shared. All four internal VLANs (`10`, `20`, `30`, `40`) are explicitly blocked by `ACL-GUEST-BLOCK`. The Guest VLAN is included in the NAT ACL so visitors can browse normally. No internal resource not even the router's own sub-interface on another VLAN is reachable from here.

> **DNS as a trust boundary signal:** VLANs 10 and 20 use the internal AdGuard resolver (`192.168.10.2`) for filtering, blocking, and query logging. VLANs 30, 40, and 99 use public DNS  these zones have no legitimate reason to query an internal resolver, and keeping them off it prevents any potential DNS-based information leakage about the internal network.

---

## 5. ISP Router — 2901 (ISP-NBN-Modem)

**Role:** Simulates NBN modem in bridge mode. Passes internet connectivity to ZimaBoard WAN.

**Ports confirmed via `show ip interface brief`:**
- `GigabitEthernet0/0` → ZimaBoard-GW WAN (`Fa0/0`)
- `GigabitEthernet0/1` → Cloud-PT (internet)

```cisco
hostname ISP-NBN-Modem

interface GigabitEthernet0/0
 description To-Router0-ZimaBoard-WAN
 ip address 203.0.113.1 255.255.255.252
 no shutdown

interface GigabitEthernet0/1
 description To-Cloud0-Internet
 ip address 203.0.113.5 255.255.255.252
 no shutdown

ip route 0.0.0.0 0.0.0.0 GigabitEthernet0/1
```

**WAN addressing:**
- 2901 handoff IP: `203.0.113.1/30`
- ZimaBoard WAN IP: `203.0.113.2/30`

---

## 6. Router — Router-PT (ZimaBoard-GW)

**Role:** Core firewall and router. Implements router-on-a-stick — a single physical LAN port (`Fa1/0`) carries all VLANs as 802.1Q tagged sub-interfaces. This is the direct Cisco equivalent of OPNsense VLAN interfaces on NIC2.

**Ports confirmed via `show cdp neighbors`:**
- `Fa0/0` → ISP-NBN-Modem `Gi0/0` (WAN)
- `Fa1/0` → Switch0 `Fa0/1` (LAN trunk)

### 6.1 Interface Configuration

```cisco
hostname ZimaBoard-GW

! WAN
interface FastEthernet0/0
 description WAN-To-ISP
 ip address 203.0.113.2 255.255.255.252
 ip nat outside
 no shutdown

! LAN trunk parent — no IP, sub-interfaces carry VLANs
interface FastEthernet1/0
 no ip address
 no shutdown

! VLAN 10 — Management
interface FastEthernet1/0.10
 encapsulation dot1Q 10
 description VLAN10-Management
 ip address 192.168.10.1 255.255.255.0
 ip nat inside

! VLAN 20 — Home Trusted
interface FastEthernet1/0.20
 encapsulation dot1Q 20
 description VLAN20-Home-Trusted
 ip address 192.168.20.1 255.255.255.0
 ip nat inside

! VLAN 30 — IoT
interface FastEthernet1/0.30
 encapsulation dot1Q 30
 description VLAN30-IoT
 ip address 192.168.30.1 255.255.255.0
 ip nat inside
 ip access-group ACL-IOT-BLOCK in

! VLAN 40 — Lab (no NAT, no internet)
interface FastEthernet1/0.40
 encapsulation dot1Q 40
 description VLAN40-Lab
 ip address 192.168.40.1 255.255.255.0
 ip access-group ACL-LAB-BLOCK in

! VLAN 99 — Guest
interface FastEthernet1/0.99
 encapsulation dot1Q 99
 description VLAN99-Guest
 ip address 192.168.99.1 255.255.255.0
 ip nat inside
 ip access-group ACL-GUEST-BLOCK in
```

### 6.2 DHCP Pools

> Note: `lease` command is not supported in Packet Tracer. PT uses default lease duration automatically.

```cisco
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp excluded-address 192.168.20.1 192.168.20.10
ip dhcp excluded-address 192.168.30.1 192.168.30.10
ip dhcp excluded-address 192.168.40.1 192.168.40.10
ip dhcp excluded-address 192.168.99.1 192.168.99.10

ip dhcp pool VLAN10-MGMT
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.10.2

ip dhcp pool VLAN20-HOME
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
 dns-server 192.168.10.2

ip dhcp pool VLAN30-IOT
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1
 dns-server 8.8.8.8

ip dhcp pool VLAN40-LAB
 network 192.168.40.0 255.255.255.0
 default-router 192.168.40.1
 dns-server 8.8.8.8

ip dhcp pool VLAN99-GUEST
 network 192.168.99.0 255.255.255.0
 default-router 192.168.99.1
 dns-server 8.8.8.8
```

### 6.3 NAT (PAT)

```cisco
! VLAN 40 (Lab) intentionally excluded no internet access
ip nat inside source list NAT-ACL interface FastEthernet0/0 overload

ip access-list standard NAT-ACL
 permit 192.168.10.0 0.0.0.255
 permit 192.168.20.0 0.0.0.255
 permit 192.168.30.0 0.0.0.255
 permit 192.168.99.0 0.0.0.255
```

### 6.4 ACLs (Firewall Rules)

```cisco
! IoT — block all RFC1918 destinations, WAN only
ip access-list extended ACL-IOT-BLOCK
 deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255
 deny ip 192.168.30.0 0.0.0.255 192.168.40.0 0.0.0.255
 permit ip any any

! Lab — block everything including WAN
ip access-list extended ACL-LAB-BLOCK
 deny ip 192.168.40.0 0.0.0.255 any

! Guest — WAN only, no lateral movement
ip access-list extended ACL-GUEST-BLOCK
 deny ip 192.168.99.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny ip 192.168.99.0 0.0.0.255 192.168.20.0 0.0.0.255
 deny ip 192.168.99.0 0.0.0.255 192.168.30.0 0.0.0.255
 deny ip 192.168.99.0 0.0.0.255 192.168.40.0 0.0.0.255
 permit ip any any

! Default route to ISP
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

---

## 7. Switch — Switch-PT (ES210X-HomeSwitch)

**Role:** Layer 2 managed switch. Assigns physical ports to VLANs, controls which ports carry single (access) vs multiple (trunk) VLANs. Does not make routing decisions.

**Ports confirmed via `show interfaces status` and `show cdp neighbors`:**

| Port | Device | Config type |
|---|---|---|
| `Fa0/1` | Router-PT ZimaBoard-GW | Trunk |
| `Fa1/1` | AccessPoint0 | Trunk |
| `Fa2/1` | SBC0(1) Raspberry Pi | Access VLAN 10 |
| `Gig6/1` | AccessPoint0 | Trunk |
| `Gig9/1` | AccessPoint1 | Trunk |

### Full Switch Configuration

```cisco
hostname ES210X-HomeSwitch

! VLAN database
vlan 10
 name MANAGEMENT
vlan 20
 name HOME-TRUSTED
vlan 30
 name IOT
vlan 40
 name LAB
vlan 99
 name GUEST

spanning-tree mode rapid-pvst

! Fa0/1 — trunk uplink to ZimaBoard router
interface FastEthernet0/1
 description UPLINK-ZimaBoard-Trunk
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,99
 switchport trunk native vlan 10
 no shutdown

! Fa2/1 — Raspberry Pi 5 management access
interface FastEthernet2/1
 description RPi5-MGMT-VLAN10
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 no shutdown

! Fa1/1 — AccessPoint0 trunk (Home/IoT/Guest SSIDs)
interface FastEthernet1/1
 description AP0-XD4S-Node1-Trunk
 switchport mode trunk
 switchport trunk allowed vlan 20,30,99
 switchport trunk native vlan 20
 no shutdown

! Gig6/1 — AccessPoint0 (Gigabit port)
interface GigabitEthernet6/1
 description AP0-XD4S-Node1
 switchport mode trunk
 switchport trunk allowed vlan 20,30,99
 switchport trunk native vlan 20
 no shutdown

! Gig9/1 — AccessPoint1 (Gigabit port)
interface GigabitEthernet9/1
 description AP1-XD4S-Node2
 switchport mode trunk
 switchport trunk allowed vlan 20,30,99
 switchport trunk native vlan 20
 no shutdown

! Management SVI — SSH access to switch over VLAN 10
interface Vlan10
 description MGMT-SVI
 ip address 192.168.10.3 255.255.255.0
 no shutdown

ip default-gateway 192.168.10.1
```

---

## 8. Access Points

**Role:** Wireless connectivity extension. In autonomous AP mode (PT), each AP broadcasts one SSID mapped to VLAN 20 (Home). The IoT and Guest SSIDs are theoretically mapped via the switch trunk configuration the ACLs on the router enforce the actual isolation regardless.

**PT GUI configuration (Config tab → Wireless):**

| Setting | Value |
|---|---|
| SSID | Home |
| Authentication | WPA2-PSK |
| Passphrase | HomeLab2026! |

**Real lab difference:** The Asus ZenWiFi XD4S nodes in AP mode with AiMesh broadcast three SSIDs (Home/IoT/Guest) each mapped to their respective VLAN via firmware VLAN-per-SSID support. PT autonomous APs simulate one SSID only.

---

## 9. Raspberry Pi 5 — SBC0(1)

**PT configuration (Config tab → FastEthernet0):**

| Field | Value |
|---|---|
| IP Address | 192.168.10.2 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.10.1 |
| DNS Server | 192.168.10.2 |

**Real lab role:** AdGuard Home DNS sinkhole + Unbound recursive resolver + Tailscale exit node. All VLAN 10 and VLAN 20 devices use `192.168.10.2` as their DNS server this is enforced in the DHCP pool configuration on the router.

---

## 10. PT Limitations vs Real Lab

| Feature | Cisco PT (theoretical) | Real Lab (actual) |
|---|---|---|
| Routing engine | Cisco IOS ACLs (stateless) | OPNsense stateful firewall |
| DHCP | IOS DHCP pools | OPNsense DHCPv4 per VLAN |
| DNS | Hard-coded in DHCP pool | AdGuard Home on RPi5 |
| Wireless control | Autonomous APs, 1 SSID | AiMesh firmware, 3 SSIDs |
| VLAN-per-SSID | Not simulated (no WLC) | Native in XD4S firmware |
| IDS/IPS | Not available | Suricata on OPNsense |
| SIEM | Not available | Wazuh on ZimaBoard LXC |
| VPN | Not configured | WireGuard on OPNsense |
| Inter-VLAN routing | Router-on-a-stick (Fa1/0) | OPNsense NIC2 trunk (identical logic) |
| NAT | PAT overload on Fa0/0 | OPNsense PAT on WAN NIC |
| AI alerting | Not available | Ollama + Python bridge → Matrix |

> The core network logic is identical between Cisco IOS and OPNsense. Sub-interfaces with dot1Q encapsulation in IOS = VLAN interfaces on NIC2 in OPNsense. ACLs in IOS = firewall rules in OPNsense. The implementation differs, the design does not.

### 10.1 Why the Cisco Simulation Was Built First

The Packet Tracer simulation was built *before* purchasing any hardware it serves as a **theoretical proof of the network design**. By building and verifying the full routing, VLAN, DHCP, NAT, and ACL logic in a zero-cost simulator, the design was validated before committing ~$1,360 AUD to physical equipment.

Every Cisco IOS construct in this simulation has a deliberate 1:1 equivalent in the real lab. This was intentional: the goal was not just to simulate a generic network, but to simulate *this specific network* in a way that directly maps to OPNsense, Omada SDN, and the ES210X-M2 switch. The table below shows how each Cisco concept translates.

### 10.2 Cisco IOS → Real Lab Configuration Mapping

<div style="background: #0d1117; border-radius: 12px; margin: 16px 0; border: 1px solid #21262d; overflow-x: auto;">
  <div style="background: #0f1923; border-radius: 12px 12px 0 0; padding: 10px 20px; border-bottom: 1px solid #21262d; display: flex; gap: 20px; align-items: center;">
    <span style="color: #f08c1f; font-family: monospace; font-size: 0.85em; font-weight: bold;">&#9776; Cisco IOS</span>
    <span style="color: #448aff; font-family: monospace; font-size: 1em;">⇄</span>
    <span style="color: #00b4d8; font-family: monospace; font-size: 0.85em; font-weight: bold;">&#11041; OPNsense / Omada SDN</span>
  </div>
  <table style="width: 100%; border-collapse: collapse; font-size: 0.85em;">
    <thead>
      <tr style="background: #111827;">
        <th style="padding: 8px 16px; text-align: left; font-family: 'Courier New', monospace; color: #f08c1f; border-bottom: 2px solid #21262d; white-space: nowrap; width: 32%;">Cisco IOS Command</th>
        <th style="padding: 8px 16px; text-align: left; font-family: monospace; color: #00b4d8; border-bottom: 2px solid #21262d; white-space: nowrap; width: 35%;">Real Lab Equivalent</th>
        <th style="padding: 8px 16px; text-align: left; color: #6e7681; border-bottom: 2px solid #21262d; width: 33%;">Notes</th>
      </tr>
    </thead>
    <tbody>
      <tr style="background: #0a0d14;">
        <td colspan="3" style="padding: 4px 16px; font-family: monospace; font-size: 0.75em; color: #448aff; letter-spacing: 0.1em; text-transform: uppercase; border-bottom: 1px solid #161d2a;">Router &amp; Sub-Interfaces (802.1Q Trunk)</td>
      </tr>
      <tr style="border-bottom: 1px solid #161d2a;">
        <td style="padding: 9px 16px; font-family: 'Courier New', monospace; color: #e6ad35; font-size: 0.87em; vertical-align: top;">interface Fa1/0<br><span style="color: #6e7681; font-size: 0.85em;">(no IP, trunk parent)</span></td>
        <td style="padding: 9px 16px; font-family: monospace; font-size: 0.87em; color: #c9d1d9; vertical-align: top;"><span style="color: #00b4d8;">OPNsense NIC2</span> (<code>igb1</code>)<br><span style="color: #6e7681; font-size: 0.85em;">no IP — carries all tagged VLANs</span></td>
        <td style="padding: 9px 16px; color: #8b949e; font-size: 0.85em; vertical-align: top;">Physical NIC is the trunk parent in both</td>
      </tr>
      <tr style="border-bottom: 1px solid #161d2a;">
        <td style="padding: 9px 16px; font-family: 'Courier New', monospace; color: #e6ad35; font-size: 0.87em; vertical-align: top;">interface Fa1/0.10<br>encapsulation dot1Q 10</td>
        <td style="padding: 9px 16px; font-family: monospace; font-size: 0.87em; color: #c9d1d9; vertical-align: top;"><span style="color: #00b4d8;">Interfaces → Add VLAN</span><br><span style="color: #6e7681; font-size: 0.85em;">tag 10, assigned to NIC2</span></td>
        <td style="padding: 9px 16px; color: #8b949e; font-size: 0.85em; vertical-align: top;">Sub-interface = VLAN interface — identical 802.1Q logic</td>
      </tr>
      <tr style="border-bottom: 1px solid #161d2a;">
        <td style="padding: 9px 16px; font-family: 'Courier New', monospace; color: #e6ad35; font-size: 0.87em; vertical-align: top;">ip address 192.168.10.1 255.255.255.0<br><span style="color: #6e7681; font-size: 0.85em;">(on sub-interface)</span></td>
        <td style="padding: 9px 16px; font-family: monospace; font-size: 0.87em; color: #c9d1d9; vertical-align: top;"><span style="color: #00b4d8;">VLAN interface IPv4</span><br><span style="color: #6e7681; font-size: 0.85em;">192.168.10.1/24 on VLAN10 interface</span></td>
        <td style="padding: 9px 16px; color: #8b949e; font-size: 0.85em; vertical-align: top;">Gateway IP set on the logical interface in both platforms</td>
      </tr>
      <tr style="background: #0a0d14;">
        <td colspan="3" style="padding: 4px 16px; font-family: monospace; font-size: 0.75em; color: #448aff; letter-spacing: 0.1em; text-transform: uppercase; border-bottom: 1px solid #161d2a; border-top: 1px solid #161d2a;">NAT / PAT</td>
      </tr>
      <tr style="border-bottom: 1px solid #161d2a;">
        <td style="padding: 9px 16px; font-family: 'Courier New', monospace; color: #e6ad35; font-size: 0.87em; vertical-align: top;">ip nat inside<br>ip nat outside</td>
        <td style="padding: 9px 16px; font-family: monospace; font-size: 0.87em; color: #c9d1d9; vertical-align: top;"><span style="color: #00b4d8;">Interface type: WAN / LAN</span><br><span style="color: #6e7681; font-size: 0.85em;">assigned in Interfaces menu</span></td>
        <td style="padding: 9px 16px; color: #8b949e; font-size: 0.85em; vertical-align: top;">OPNsense uses interface roles; IOS uses NAT direction flags</td>
      </tr>
      <tr style="border-bottom: 1px solid #161d2a;">
        <td style="padding: 9px 16px; font-family: 'Courier New', monospace; color: #e6ad35; font-size: 0.87em; vertical-align: top;">ip nat inside source list<br>NAT-ACL interface Fa0/0 overload</td>
        <td style="padding: 9px 16px; font-family: monospace; font-size: 0.87em; color: #c9d1d9; vertical-align: top;"><span style="color: #00b4d8;">Firewall → NAT → Outbound</span><br><span style="color: #6e7681; font-size: 0.85em;">Hybrid/Manual mode, PAT on WAN</span></td>
        <td style="padding: 9px 16px; color: #8b949e; font-size: 0.85em; vertical-align: top;">Both implement PAT — many-to-one NAT on the WAN interface</td>
      </tr>
      <tr style="background: #0a0d14;">
        <td colspan="3" style="padding: 4px 16px; font-family: monospace; font-size: 0.75em; color: #448aff; letter-spacing: 0.1em; text-transform: uppercase; border-bottom: 1px solid #161d2a; border-top: 1px solid #161d2a;">Firewall / ACL</td>
      </tr>
      <tr style="border-bottom: 1px solid #161d2a;">
        <td style="padding: 9px 16px; font-family: 'Courier New', monospace; color: #e6ad35; font-size: 0.87em; vertical-align: top;">ip access-list extended ACL-IOT-BLOCK<br><span style="color: #6e7681; font-size: 0.85em;">applied in (inbound on VLAN interface)</span></td>
        <td style="padding: 9px 16px; font-family: monospace; font-size: 0.87em; color: #c9d1d9; vertical-align: top;"><span style="color: #00b4d8;">Firewall → Rules → IOT interface</span><br><span style="color: #6e7681; font-size: 0.85em;">deny rules on the VLAN interface</span></td>
        <td style="padding: 9px 16px; color: #8b949e; font-size: 0.85em; vertical-align: top;">Stateless IOS ACL vs stateful OPNsense — same logical outcome</td>
      </tr>
      <tr style="background: #0a0d14;">
        <td colspan="3" style="padding: 4px 16px; font-family: monospace; font-size: 0.75em; color: #448aff; letter-spacing: 0.1em; text-transform: uppercase; border-bottom: 1px solid #161d2a; border-top: 1px solid #161d2a;">DHCP</td>
      </tr>
      <tr style="border-bottom: 1px solid #161d2a;">
        <td style="padding: 9px 16px; font-family: 'Courier New', monospace; color: #e6ad35; font-size: 0.87em; vertical-align: top;">ip dhcp pool VLAN10-MGMT<br><span style="color: #6e7681; font-size: 0.85em;">dns-server 192.168.10.2</span></td>
        <td style="padding: 9px 16px; font-family: monospace; font-size: 0.87em; color: #c9d1d9; vertical-align: top;"><span style="color: #00b4d8;">Services → DHCPv4 → VLAN10</span><br><span style="color: #6e7681; font-size: 0.85em;">DNS server field per VLAN interface</span></td>
        <td style="padding: 9px 16px; color: #8b949e; font-size: 0.85em; vertical-align: top;">Per-VLAN DHCP with DNS override is identical in both</td>
      </tr>
      <tr style="border-bottom: 1px solid #161d2a;">
        <td style="padding: 9px 16px; font-family: 'Courier New', monospace; color: #e6ad35; font-size: 0.87em; vertical-align: top;">ip dhcp excluded-address<br><span style="color: #6e7681; font-size: 0.85em;">192.168.x.1 192.168.x.10</span></td>
        <td style="padding: 9px 16px; font-family: monospace; font-size: 0.87em; color: #c9d1d9; vertical-align: top;"><span style="color: #00b4d8;">DHCP range start</span><br><span style="color: #6e7681; font-size: 0.85em;">set above .10 to reserve static IPs</span></td>
        <td style="padding: 9px 16px; color: #8b949e; font-size: 0.85em; vertical-align: top;">Both reserve the lower address range for static assignments</td>
      </tr>
      <tr style="background: #0a0d14;">
        <td colspan="3" style="padding: 4px 16px; font-family: monospace; font-size: 0.75em; color: #448aff; letter-spacing: 0.1em; text-transform: uppercase; border-bottom: 1px solid #161d2a; border-top: 1px solid #161d2a;">Routing</td>
      </tr>
      <tr style="border-bottom: 1px solid #161d2a;">
        <td style="padding: 9px 16px; font-family: 'Courier New', monospace; color: #e6ad35; font-size: 0.87em; vertical-align: top;">ip route 0.0.0.0 0.0.0.0 203.0.113.1</td>
        <td style="padding: 9px 16px; font-family: monospace; font-size: 0.87em; color: #c9d1d9; vertical-align: top;"><span style="color: #00b4d8;">System → Routes</span><br><span style="color: #6e7681; font-size: 0.85em;">default gateway = WAN interface</span></td>
        <td style="padding: 9px 16px; color: #8b949e; font-size: 0.85em; vertical-align: top;">Default route pointing to ISP — identical in both</td>
      </tr>
      <tr style="background: #0a0d14;">
        <td colspan="3" style="padding: 4px 16px; font-family: monospace; font-size: 0.75em; color: #448aff; letter-spacing: 0.1em; text-transform: uppercase; border-bottom: 1px solid #161d2a; border-top: 1px solid #161d2a;">Switch — ES210X-M2 / Omada SDN</td>
      </tr>
      <tr style="border-bottom: 1px solid #161d2a;">
        <td style="padding: 9px 16px; font-family: 'Courier New', monospace; color: #e6ad35; font-size: 0.87em; vertical-align: top;">switchport mode trunk<br><span style="color: #6e7681; font-size: 0.85em;">allowed vlan 10,20,30,40,99</span></td>
        <td style="padding: 9px 16px; font-family: monospace; font-size: 0.87em; color: #c9d1d9; vertical-align: top;"><span style="color: #00b4d8;">Omada port profile: Trunk</span><br><span style="color: #6e7681; font-size: 0.85em;">tagged VLANs listed per port</span></td>
        <td style="padding: 9px 16px; color: #8b949e; font-size: 0.85em; vertical-align: top;">802.1Q trunk — same IEEE standard, same behaviour</td>
      </tr>
      <tr style="border-bottom: 1px solid #161d2a;">
        <td style="padding: 9px 16px; font-family: 'Courier New', monospace; color: #e6ad35; font-size: 0.87em; vertical-align: top;">switchport access vlan 10</td>
        <td style="padding: 9px 16px; font-family: monospace; font-size: 0.87em; color: #c9d1d9; vertical-align: top;"><span style="color: #00b4d8;">Omada port profile: Access</span><br><span style="color: #6e7681; font-size: 0.85em;">PVID = 10, untagged only</span></td>
        <td style="padding: 9px 16px; color: #8b949e; font-size: 0.85em; vertical-align: top;">Access port strips the tag — same in hardware and IOS</td>
      </tr>
      <tr style="border-bottom: 1px solid #161d2a;">
        <td style="padding: 9px 16px; font-family: 'Courier New', monospace; color: #e6ad35; font-size: 0.87em; vertical-align: top;">switchport trunk native vlan 20</td>
        <td style="padding: 9px 16px; font-family: monospace; font-size: 0.87em; color: #c9d1d9; vertical-align: top;"><span style="color: #00b4d8;">Omada trunk profile: PVID = 20</span><br><span style="color: #6e7681; font-size: 0.85em;">untagged VLAN on trunk port</span></td>
        <td style="padding: 9px 16px; color: #8b949e; font-size: 0.85em; vertical-align: top;">Native / untagged VLAN for AP management traffic</td>
      </tr>
      <tr style="border-bottom: 1px solid #161d2a;">
        <td style="padding: 9px 16px; font-family: 'Courier New', monospace; color: #e6ad35; font-size: 0.87em; vertical-align: top;">interface Vlan10<br>ip address 192.168.10.3<br><span style="color: #6e7681; font-size: 0.85em;">(SVI — switch virtual interface)</span></td>
        <td style="padding: 9px 16px; font-family: monospace; font-size: 0.87em; color: #c9d1d9; vertical-align: top;"><span style="color: #00b4d8;">ES210X Management IP</span><br><span style="color: #6e7681; font-size: 0.85em;">192.168.10.3 set in Omada Controller</span></td>
        <td style="padding: 9px 16px; color: #8b949e; font-size: 0.85em; vertical-align: top;">SVI enables in-band switch management in both</td>
      </tr>
      <tr style="border-bottom: 1px solid #161d2a;">
        <td style="padding: 9px 16px; font-family: 'Courier New', monospace; color: #e6ad35; font-size: 0.87em; vertical-align: top;">spanning-tree mode rapid-pvst</td>
        <td style="padding: 9px 16px; font-family: monospace; font-size: 0.87em; color: #c9d1d9; vertical-align: top;"><span style="color: #00b4d8;">RSTP enabled by default</span><br><span style="color: #6e7681; font-size: 0.85em;">in Omada Controller</span></td>
        <td style="padding: 9px 16px; color: #8b949e; font-size: 0.85em; vertical-align: top;">Both use 802.1w RSTP — prevents bridging loops</td>
      </tr>
      <tr>
        <td style="padding: 9px 16px; font-family: 'Courier New', monospace; color: #e6ad35; font-size: 0.87em; vertical-align: top;">ip default-gateway 192.168.10.1<br><span style="color: #6e7681; font-size: 0.85em;">(on switch)</span></td>
        <td style="padding: 9px 16px; font-family: monospace; font-size: 0.87em; color: #c9d1d9; vertical-align: top;"><span style="color: #00b4d8;">ES210X-M2 gateway</span><br><span style="color: #6e7681; font-size: 0.85em;">192.168.10.1 set in Omada Controller</span></td>
        <td style="padding: 9px 16px; color: #8b949e; font-size: 0.85em; vertical-align: top;">L2 switch needs a gateway for out-of-subnet management access</td>
      </tr>
    </tbody>
  </table>
</div>

> **Key insight:** Cisco IOS and OPNsense implement the same networking standards (IEEE 802.1Q, RFC 1918, RFC 2663 NAT). The configuration syntax differs, but the underlying packet behaviour is identical. Building this simulation first means the real lab configuration can be applied with confidence — the routing, firewall, and DHCP logic has already been verified to work.

---

## 11. Verification Commands

Run these after applying all configurations to confirm correct operation.

### Router verification

```cisco
! Check all interfaces are up/up with correct IPs
show ip interface brief

! Confirm DHCP pools have correct subnets
show ip dhcp pool

! Check NAT translations (after a client gets DHCP)
show ip nat translations

! Confirm ACLs are applied
show ip access-lists
```

### Switch verification

```cisco
! Confirm VLANs exist and ports are assigned correctly
show vlan brief

! Confirm trunk ports and allowed VLANs
show interfaces trunk

! Confirm all connected ports and their status
show interfaces status

! Confirm neighbour devices on correct ports
show cdp neighbors
```

### End-to-end connectivity tests

| Test | Command | Expected result |
|---|---|---|
| Router → ISP | `ping 203.0.113.1` from Router0 | 5/5 success |
| RPi → gateway | `ping 192.168.10.1` from SBC0(1) | 5/5 success |
| Laptop → gateway | `ping 192.168.20.1` from wireless client | 5/5 success |
| IoT blocked from Home | `ping 192.168.20.1` from IoT device | Timeout — ACL blocking |
| Guest blocked from Home | `ping 192.168.10.2` from Guest device | Timeout — ACL blocking |
| Lab blocked from internet | `ping 8.8.8.8` from Lab device | Timeout — no NAT entry |
| Switch reachable | `ping 192.168.10.3` from RPi | 5/5 success |

---

## 12. PT Discovery Commands Reference

Before configuring any device, always run these first to identify the actual port names:

```cisco
! See all interfaces and their state
show ip interface brief

! Identify which neighbour is connected to which local port
show cdp neighbors

! Get neighbour IP addresses and full detail
show cdp neighbors detail

! Switch only — clearest view of all ports, VLANs, and connection state
show interfaces status
```

> **PT interface naming conventions:**
> - `Router-PT` and `2901`: GigabitEthernet or FastEthernet depending on modules installed
> - `Switch-PT (2960)`: `FastEthernet0/1` through `Fa0/24` for regular ports, `GigabitEthernet0/1–2` for uplinks
> - `SBC-PT`: `FastEthernet0` — single port only
> - `AccessPoint-PT`: `GigabitEthernet0` (wired uplink), `Dot11Radio0` (wireless)

---

> Navigation: [[00-homelab-index]] · [[01-homelab-hardware]] · [[02-homelab-software]] · [[03-homelab-budget]]

---

*Cisco PT simulation · Jael Home Lab · April 2026*
*All Cisco IOS configs are theoretical equivalents of the open-source implementation*

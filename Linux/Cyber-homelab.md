# Multi-Node Cybersecurity Homelab: Network Architecture & Operations

![Status](https://img.shields.io/badge/Status-Active-success)
![Focus](https://img.shields.io/badge/Focus-Blue_Team_%2F_Purple_Team-blue)
![Virtualization](https://img.shields.io/badge/Hypervisors-VMware_%7C_Proxmox-orange)
![Firewall](https://img.shields.io/badge/Firewall-pfSense-red)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-00aaff)
![Credential](https://img.shields.io/badge/Credential-CEH-informational)

## Overview
This repository documents my self-hosted, multi-tier cybersecurity homelab built by repurposing consumer and legacy hardware rather than relying on paid cloud infrastructure. Every layer is structured so reviewers and hiring managers can see both **what was built** and **why it matters** for network segmentation, defensive monitoring, and purple-team validation.

## Network Architecture Diagram

![Home Lab Network Architecture with Android Cluster & Proxmox](./MyPortfolio/Linux/homelab-architecture.jpeg)

> **Note:** Place the diagram image at `docs/homelab-architecture.jpg` (or update the path above to match your filename in the repository).

## Hardware & Infrastructure Inventory

| Layer / Role | Specs | OS / Platform | VLAN / Port Mapping | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Primary Workstation (HOST)** | Intel Core i5-6500, ASUS H110M-F, 16GB RAM, RTX 3050, 2x SSD, 2x HDD | Ubuntu Desktop LTS + VMware Workstation / Hypervisor | 802.1Q Trunk (VLANs 10, 20, 30) | Hosts pfSense VM, Ubuntu Server VM (Lab Services), and Kali/Parrot CLI VM (Sandbox) |
| **Unmanaged Switch (T1)** | TP-Link SL180D (Gigabit Unmanaged) | Hardware L2 | Uplink from ISP Gateway to CS1 & Host | Extends physical Layer 1/2 connectivity between ISP modem, main PC, and managed switch |
| **Managed Switch (CS1)** | Cisco Catalyst 2960 | Cisco IOS | Trunk to pfSense + `Gi0/1`, `Gi0/2`, `Gi0/3` | Physical 802.1Q VLAN segmentation, access port isolation, and MAC table inspection |
| **Admin Laptop** | Legacy Laptop | Ubuntu Server | **VLAN 10** (`Gi0/1` — Management) | Dedicated management access and administrative tasks |
| **Laptop 2 (Hypervisor)** | Legacy Laptop (Pentium/Celeron, 4-8GB RAM) | Proxmox VE | **VLAN 20** (`Gi0/2` — Lab Services) | Bare-metal hypervisor for lab services, Wazuh SIEM stack, and Docker targets |
| **File Server** | Legacy Node | Ubuntu Server | **VLAN 20** (Lab Services) | Local storage and service hosting |
| **Android Cluster (x3)** | 3x Smartphones (incl. Vivo V20; 8GB, 7GB, 4GB RAM) | Android + Termux | **VLAN 20** (IP/DHCP in VLAN 20) | Lightweight distributed compute and Python automation |
| **Target Device / Testing Node** | Lab Target Host | Isolated Target OS / Containers | **VLAN 30** (`Gi0/3` — Offensive Testing Sandbox) | Segmented sandbox for safe reconnaissance and exploitation testing |

## Setup & Architecture

1. **pfSense Router/Firewall VM & 802.1Q VLAN Trunking**
   - **Action:** Deployed a virtualized **pfSense** VM on the main Ubuntu Desktop PC with `EM0 (WAN)`, `LAN1` (Lab Services), and `LAN2` (Sandbox) connected via an **802.1Q VLAN Trunk** carrying **VLAN 10**, **VLAN 20**, and **VLAN 30**.
   - **Why:** Prevents unrestricted lateral movement on a flat network. All inter-VLAN routing and inspection pass through pfSense, keeping the **Offensive Testing Sandbox (VLAN 30)** isolated and blocking unauthorized access to the **Management (VLAN 10)** plane and switch.
2. **Physical Switching (`T1` Unmanaged + `CS1` Cisco Catalyst 2960)**
   - **Action:** Linked the ISP modem through the unmanaged switch (`T1`) to the **Cisco Catalyst 2960 (`CS1`)**, assigning dedicated access ports: `Gi0/1` (VLAN 10 — Management), `Gi0/2` (VLAN 20 — Lab Services), and `Gi0/3` (VLAN 30 — Offensive Testing Sandbox).
   - **Why:** Builds real Layer 2 trunking, port-isolation, and MAC-table verification habits beyond virtual switches.
   - **Verify (Cisco IOS):**
     ```cisco
     show vlan brief
     show interfaces trunk
     show mac address-table dynamic
     ```
3. **Wazuh SIEM Stack & Lab Services (VLAN 20)**
   - **Action:** Deployed **Wazuh** (Manager, Indexer, Dashboard, and endpoint Agents) alongside the **Proxmox VE** host, **Ubuntu Server** file server, and **Android Termux cluster**.
   - **Why:** Enables purple-team validation by correlating simulated scans and exploits from the Kali/Parrot sandbox against detection rules and host telemetry.
   - **Verify (Linux):**
     ```bash
     sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard
     sudo /var/ossec/bin/agent_control -l
     ```
4. **Docker Vulnerable Targets**
   - **Action:** Hosted DVWA, OWASP Juice Shop, and WebGoat inside isolated Docker containers.
   - **Why:** Supports rapid state resets and low-overhead OWASP Top 10 testing without exposing host systems.
   - **Verify:**
     ```bash
     docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
     ```
5. **Repurposed Laptops & Termux Cluster**
   - **Action:** Ran Proxmox VE and headless Linux on older laptops plus Termux across three Android nodes receiving IP/DHCP inside VLAN 20.
   - **Why:** Demonstrates systems pragmatism—maximizing existing hardware within power and memory envelopes.

## Troubleshooting Log

1. **Linux Boot-Up & Initialization Failures**
   - **Symptom:** Boot stalls or service initialization errors on workstation or lab nodes.
   - **Action:** Verified boot order, bootloader/initramfs, and failing `systemd` units; recorded recovery notes.
   - **Why:** Repeatable recovery steps prevent destructive reinstalls and prove Linux administration rigor.
2. **Static IP & Inter-VLAN Routing Drift**
   - **Symptom:** Reachability gaps, broken SIEM heartbeats, or unexpected ACL behavior across VLANs 10, 20, and 30.
   - **Action:** Locked static IPs on infrastructure (pfSense, `CS1`, Proxmox, Wazuh) and aligned VMware virtual adapters explicitly to pfSense trunk/VLAN interfaces.
   - **Why:** Deterministic addressing keeps firewall rules, routing tables, and audit logs consistent.
3. **Memory & CPU Contention on 4GB-8GB Nodes**
   - **Symptom:** Heavy swap usage and sluggish response on Pentium/Celeron laptops.
   - **Action:** Switched to headless Linux (Ubuntu Server / Debian 12), offloaded GUIs to the i5-6500/RTX 3050 workstation, and containerized targets.
   - **Why:** Right-sizing OS footprints protects SIEM uptime inside hardware limits.

## Evidence & Roadmap
- **Attach:** Sanitized screenshots of pfSense VLANs/rules, Cisco `show vlan brief` / `show interfaces trunk`, Wazuh active agents + sample alert, and boot-recovery notes.
- **Next:** Local recon/correlation dashboard (Nmap, Shodan, GeoIP), TrueNAS + Tailscale HTTPS backups, and mapped purple-team case studies.

*Maintained by Asraf | CEH | `asrafridzuan/MyPortfolio.git`*

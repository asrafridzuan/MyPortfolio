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

```mermaid
graph TB
    ISP[Internet / Home Router] --> WAN[WAN Interface]

    subgraph Workstation ["Primary Workstation (i5-6500 | 16GB RAM | RTX 3050)"]
        WAN --> pfSense["pfSense Firewall (VMware Workstation)"]
        pfSense -->|VLAN 10: Management & Core| Mgmt["Management / Core Lab"]
        pfSense -->|VLAN 20: Offensive / Lab Client| Parrot["Parrot OS / RHEL 10.3 / Ubuntu LTS"]
        pfSense -->|VLAN 30: Isolated Targets| DockerTargets["Docker Targets (DVWA, Juice Shop, WebGoat)"]
    end

    subgraph Switching ["Physical Layer 2 Infrastructure"]
        Mgmt --> Cisco["Cisco Catalyst 2960 (Managed Switch)"]
        Cisco --> TPLink["TP-Link SL180D (Unmanaged Switch)"]
    end

    subgraph Nodes ["Repurposed Lab Compute Nodes"]
        Cisco --> Node1["Laptop 1: Proxmox VE"]
        Cisco --> Node2["Laptop 2: Ubuntu Server"]
        TPLink --> Node3["Laptop 3: Debian 12"]
        Node1 -.-> Wazuh["Wazuh SIEM Stack (Manager / Indexer / Dashboard)"]
        Node2 -.-> Agent1["Wazuh Agent"]
        Node3 -.-> Agent2["Wazuh Agent"]
    end

    subgraph Mobile ["Mobile Compute Cluster (Android + Termux)"]
        Phone1["Vivo V20 (8GB)"] --- Phone2["Node 2 (7GB)"] --- Phone3["Node 3 (4GB)"]
    end

    Wazuh -.->|Log Ingestion & Alerts| Parrot
    Wazuh -.->|Host & App Telemetry| DockerTargets
```

## Hardware & Infrastructure Inventory

| Layer / Role | Specs | OS / Platform | Purpose |
| :--- | :--- | :--- | :--- |
| **Primary Workstation** | Intel Core i5-6500, ASUS H110M-F, 16GB RAM, RTX 3050, 2x SSD, 2x HDD (HDMI to Sharp TV) | Parrot OS, RHEL 10.3, Ubuntu Desktop LTS + VMware Workstation | Virtualized pfSense/VLANs, offensive tooling, and heavy UI/analysis workflows |
| **Managed Switch** | Cisco Catalyst 2960 | Cisco IOS | Physical Layer 2 trunking, access ports, and MAC table inspection |
| **Secondary Switch** | TP-Link SL180D | Unmanaged L2 | Extra physical port density for edge/lab nodes |
| **Compute Nodes (x3)** | Legacy laptops (Intel Pentium 4-8GB RAM, Intel Celeron 4GB RAM) | Proxmox VE, Ubuntu Server, Debian 12 | Dedicated hypervisor and headless Linux services |
| **Mobile Cluster (x3)** | Android smartphones (incl. Vivo V20; 8GB, 7GB, 4GB RAM) | Android + Termux | Lightweight distributed compute and Python automation |
| **Power Delivery** | 2 wall outlets, 3 extension strips (11 plug points), standing fan, chargers | Physical Ops | Controlled power distribution and thermal management |

## Setup & Architecture

1. **pfSense + VLANs (10, 20, 30) in VMware Workstation**
   - **Action:** Deployed virtualized pfSense with static IP addressing and segmented VLANs 10, 20, and 30.
   - **Why:** Prevents unrestricted lateral movement on a flat network by routing inter-zone traffic through explicit firewall ACLs.
2. **Cisco Catalyst 2960 + TP-Link SL180D**
   - **Action:** Connected physical lab nodes across managed and unmanaged switching.
   - **Why:** Builds real Layer 2 trunking, port-isolation, and MAC-table verification habits beyond virtual switches.
   - **Verify:** `show vlan brief`, `show interfaces trunk`, `show mac address-table dynamic`
3. **Wazuh SIEM Stack**
   - **Action:** Deployed Manager, Indexer, Dashboard, and endpoint Agents across hosts.
   - **Why:** Enables purple-team validation by correlating simulated scans and exploits against detection rules and host telemetry.
   - **Verify:** `sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard` and `sudo /var/ossec/bin/agent_control -l`
4. **Docker Vulnerable Targets**
   - **Action:** Hosted DVWA, OWASP Juice Shop, and WebGoat inside isolated containers.
   - **Why:** Supports rapid state resets and low-overhead OWASP Top 10 testing without exposing host systems.
   - **Verify:** `docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"`
5. **Repurposed Laptops & Termux Cluster**
   - **Action:** Ran Proxmox VE and headless Linux on older laptops plus Termux across three Android nodes.
   - **Why:** Demonstrates systems pragmatism—maximizing existing hardware within power and memory envelopes.

## Troubleshooting Log

1. **Linux Boot-Up & Initialization Failures**
   - **Symptom:** Boot stalls or service initialization errors on workstation or lab nodes.
   - **Action:** Verified boot order, bootloader/initramfs, and failing `systemd` units; recorded recovery notes.
   - **Why:** Repeatable recovery steps prevent destructive reinstalls and prove Linux administration rigor.
2. **Static IP & Inter-VLAN Routing Drift**
   - **Symptom:** Reachability gaps, broken SIEM heartbeats, or unexpected ACL behavior across VLANs 10, 20, and 30.
   - **Action:** Locked static IPs on infrastructure and mapped VMware virtual adapters explicitly to pfSense interfaces.
   - **Why:** Deterministic addressing keeps firewall rules, routing tables, and audit logs consistent.
3. **Memory & CPU Contention on 4GB-8GB Nodes**
   - **Symptom:** Heavy swap usage and sluggish response on Pentium/Celeron laptops.
   - **Action:** Switched to headless Linux (Ubuntu Server / Debian 12), offloaded GUIs to the i5-6500/RTX 3050 workstation, and containerized targets.
   - **Why:** Right-sizing OS footprints protects SIEM uptime inside hardware limits.

## Evidence & Roadmap
- **Attach:** Sanitized screenshots of pfSense VLANs/rules, Cisco `show vlan brief`/`show interfaces trunk`, Wazuh active agents + sample alert, and boot-recovery notes.
- **Next:** Local recon/correlation dashboard (Nmap, Shodan, GeoIP), TrueNAS + Tailscale HTTPS backups, and mapped purple-team case studies.

*Maintained by Asraf | CEH | `asrafridzuan/MyPortfolio.git`*

# Multi-Node Cybersecurity Homelab: Network Architecture & Operations

![Status](https://img.shields.io/badge/Status-Active-success)
![Focus](https://img.shields.io/badge/Focus-Blue_Team_%2F_Purple_Team-blue)
![Virtualization](https://img.shields.io/badge/Hypervisors-VMware_%7C_Proxmox-orange)
![Firewall](https://img.shields.io/badge/Firewall-pfSense-red)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-00aaff)

## Overview
This repository documents the design, deployment, and troubleshooting of my self-hosted, multi-tier cybersecurity homelab. Rather than relying on paid cloud infrastructure, I architected an enterprise-style network by repurposing consumer and legacy hardware—integrating virtualized firewalling, 802.1Q VLAN segmentation, managed switching, containerized vulnerable targets, and centralized SIEM monitoring.

**Objective:** Simulate real-world corporate network segmentation to practice both offensive security (reconnaissance, exploitation) and defensive operations (traffic inspection, log correlation, incident response) from first principles.

---

## Network Architecture Diagram

```mermaid
graph TB
    ISP[Internet / Home Router] --> WAN[WAN Interface]
    
    subgraph Workstation ["Primary Workstation (i5-6500 | 16GB RAM | RTX 3050)"]
        WAN --> pfSense["pfSense Firewall (VMware Workstation)"]
        pfSense -->|VLAN 10: Management / Lab| vSwitch10[Management & Core Services]
        pfSense -->|VLAN 20: Attacker / Offensive| Parrot[Parrot OS / Offensive Tools]
        pfSense -->|VLAN 30: Isolated Targets| DockerTargets["Docker Targets<br/>(DVWA, Juice Shop, WebGoat)"]
    end

    subgraph Switching ["Physical Layer 2 Infrastructure"]
        vSwitch10 --> Cisco["Cisco Catalyst 2960 (Managed Switch)"]
        Cisco --> TPLink["TP-Link SL180D (Unmanaged Switch)"]
    end

    subgraph Nodes ["Repurposed Lab Compute Nodes"]
        Cisco --> Node1["Laptop Node 1: Proxmox VE"]
        Cisco --> Node2["Laptop Node 2: Ubuntu Server"]
        TPLink --> Node3["Laptop Node 3: Debian 12"]
        Node1 -.-> Wazuh["Wazuh SIEM Stack<br/>(Manager / Indexer / Dashboard)"]
        Node2 -.-> Agents1[Wazuh Agent]
        Node3 -.-> Agents2[Wazuh Agent]
    end

    subgraph Mobile ["Mobile Compute Cluster (Android + Termux)"]
        Phone1[Vivo V20 - 8GB] --- Phone2[Node 2 - 7GB] --- Phone3[Node 3 - 4GB]
    end

    Wazuh -.->|Log Ingestion & Alerts| Parrot
    Wazuh -.->|Telemetry| DockerTargets


**Objective:** Simulate real-world corporate network segmentation to practice both offensive security (reconnaissance, exploitation) and defensive operations (traffic inspection, log correlation, incident response) from first principles.

---

## Hardware & Infrastructure Inventory

| Device Role | Specifications | OS / Hypervisor | Purpose |
| :--- | :--- | :--- | :--- |
| **Primary Workstation** | Intel Core i5-6500, ASUS H110M-F, 16GB RAM, RTX 3050, 2x SSD, 2x HDD | Parrot OS / RHEL 10.3 / Ubuntu Desktop LTS + VMware Workstation | Daily driver, offensive tooling host, and virtualized lab environment (pfSense + VLANs). |
| **Lab Compute Nodes (x3)** | Legacy Laptops (Intel Pentium 4–8GB RAM, Intel Celeron 4GB RAM) | Proxmox VE, Ubuntu Server, Debian 12 | Dedicated bare-metal hypervisor and Linux server nodes for hosting persistent lab services. |
| **Core Switching** | Cisco Catalyst 2960 (Managed) & TP-Link SL180D (Unmanaged) | Cisco IOS | Physical Layer 2 segmentation, trunking, and access port isolation. |
| **Mobile Compute Cluster** | 3x Android Smartphones (incl. Vivo V20; 8GB, 7GB, 4GB RAM nodes) | Android + Termux | Lightweight distributed compute cluster for automation, Python scripting, and auxiliary tasks. |

---

## Part 1: Architecture & Setup

Every architectural decision below was implemented to mirror enterprise security best practices while maximizing modest hardware resources.

### 1. Network Segmentation (pfSense & VLANs)
* **Action:** Deployed a virtualized **pfSense** firewall in VMware Workstation configured with static IP addressing and three distinct VLANs: **VLAN 10**, **VLAN 20**, and **VLAN 30**.
* **Why (Intent):** Flat networks allow unrestricted lateral movement once a single host is compromised. Implementing VLANs forces all inter-zone traffic through the pfSense firewall, allowing me to enforce granular ACLs (Access Control Lists), isolate intentionally vulnerable targets from my primary workstation/LAN, and inspect east-west traffic.

### 2. Physical Layer 2 Switching
* **Action:** Integrated a **Cisco Catalyst 2960** managed switch alongside a **TP-Link SL180D** unmanaged switch to interconnect the physical lab nodes.
* **Why (Intent):** Virtual switches alone don't build hands-on competence with physical enterprise gear. Using a managed Cisco switch provided practical experience configuring switchport modes (access vs. trunk), managing MAC address tables, and bridging physical bare-metal servers with virtualized lab segments.

### 3. Security Monitoring & SIEM Deployment (Wazuh)
* **Action:** Deployed a full **Wazuh SIEM** stack (**Manager**, **Indexer**, **Dashboard**, and endpoint **Agents**) across the lab nodes.
* **Why (Intent):** Effective cybersecurity requires visibility. Deploying Wazuh allows me to practice the "dual-perspective" (purple team) methodology: after launching simulated attacks or reconnaissance scans, I pivot to the SIEM dashboard to analyze log ingestion, validate detection rules, tune alerts, and trace Indicators of Compromise (IoCs).

### 4. Containerized Vulnerable Targets
* **Action:** Deployed **Docker** containers hosting intentionally vulnerable web applications—**DVWA (Damn Vulnerable Web Application)**, **OWASP Juice Shop**, and **WebGoat**—inside the isolated target segment.
* **Why (Intent):** Running vulnerable apps in Docker ensures rapid teardown, clean state resets, and minimal CPU/RAM overhead on older hardware. Keeping them strictly segmented ensures safe, repeatable practice of OWASP Top 10 vulnerabilities without risking the host network.

### 5. Hardware Repurposing & Distributed Compute
* **Action:** Configured Proxmox VE and Debian/Ubuntu Server on legacy laptops (Pentium/Celeron) and built a 3-node Termux cluster on retired Android smartphones.
* **Why (Intent):** Demonstrates resourcefulness and systems-level efficiency. Instead of defaulting to high-cost enterprise racks or cloud bills, I optimized lightweight Linux distributions and Termux environments to run distributed tasks within strict power and memory envelopes.

---

## Part 2: Troubleshooting & Problem-Solving Log

Building on heterogeneous, repurposed hardware surfaces real-world operational challenges. Below are the key issues encountered, how they were diagnosed, and the rationale behind each fix.

### 1. Linux Boot-Up & System Initialization Faults
* **Issue:** Encountered boot-up and initialization failures during Linux OS deployments across the workstation and repurposed lab nodes.
* **Action:** Diagnosed boot sequences, verified bootloader/service states, and documented step-by-step recovery procedures in the portfolio repository.
* **Why (Intent):** Treating boot failures as learning opportunities builds core Linux system administration confidence. Documenting the root cause and recovery ensures reproducible builds and demonstrates structured troubleshooting under pressure.

### 2. Static IP & Inter-VLAN Routing Alignment (VMware + pfSense)
* **Issue:** Devices across virtualized VLANs (10, 20, 30) and physical segments require strict IP addressing and gateway alignment to prevent routing loops or accidental isolation.
* **Action:** Standardized static IP assignments on critical infrastructure (firewall interfaces, SIEM Manager, hypervisor nodes) and explicitly mapped VMware virtual network adapters to correspond with pfSense interfaces.
* **Why (Intent):** Dynamic IPs break SIEM agent heartbeats, firewall rules, and documentation accuracy. Enforcing static addressing ensures deterministic routing, reliable log collection, and clean separation between management, attacker, and target zones.

### 3. Resource Bottlenecks on Legacy Nodes (4GB–8GB RAM)
* **Issue:** Running full desktop environments or heavy hypervisor stacks concurrently on older Intel Pentium/Celeron laptops caused memory contention and sluggish performance.
* **Action:** Stripped out unnecessary GUIs in favor of headless Linux installations (Ubuntu Server / Debian 12), offloaded heavy UI workloads to the primary i5-6500/RTX 3050 workstation, and containerized target apps with Docker.
* **Why (Intent):** Enterprise engineering requires respecting hardware constraints. Optimizing service footprints ensures stable uptime for the SIEM and target nodes without needing hardware upgrades.

---

## Future Roadmap
* **Automated Reconnaissance Dashboard:** Integrate Nmap, Shodan, and GeoIP into a self-hosted web dashboard for automated threat correlation.
* **Zero-Trust Remote Access & Storage:** Evaluate self-hosted TrueNAS with Tailscale HTTPS tunneling for secure lab backups and remote management.
* **Purple-Team Playbooks:** Map specific simulated attack chains (e.g., OWASP Juice Shop exploits) directly to custom Wazuh detection rules and incident response notes.

---
*Maintained by Asraf | Certified Ethical Hacker (CEH)*

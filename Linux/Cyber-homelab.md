# Multi-Node Cybersecurity Homelab: Network Architecture & Operations

![Status](https://img.shields.io/badge/Status-Active-success)
![Focus](https://img.shields.io/badge/Focus-Blue_Team_%2F_Purple_Team-blue)
![Virtualization](https://img.shields.io/badge/Hypervisors-VMware_%7C_Proxmox-orange)
![Firewall](https://img.shields.io/badge/Firewall-pfSense-red)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-00aaff)
![Credential](https://img.shields.io/badge/Credential-CEH-informational)

## Executive Summary

This repository provides end-to-end technical documentation for my self-hosted, multi-tier cybersecurity homelab. Rather than relying on paid cloud infrastructure, I designed and operated an enterprise-style environment by repurposing consumer and legacy hardware—integrating virtualized firewalling, VLAN segmentation, managed switching, containerized vulnerable targets, and centralized SIEM telemetry.

**Core Intent for Reviewers & Hiring Managers:**
- Demonstrate **first-principles networking** (Layer 2 switching, trunking, inter-VLAN routing, static addressing).
- Prove **purple-team execution** (deploying realistic attack surfaces and validating detection/alerting in a SIEM).
- Show **systems engineering pragmatism** (extracting reliable uptime and security boundaries from constrained, repurposed hardware).

---

## Network Architecture Diagram

```mermaid
graph TB
    ISP[Internet / Home Router] --> WAN[WAN Interface]

    subgraph Workstation ["Primary Workstation (i5-6500 | 16GB RAM | RTX 3050)"]
        WAN --> pfSense["pfSense Firewall (VMware Workstation)"]
        pfSense -->|VLAN 10: Management & Core| Mgmt["Management / Core Lab"]
        pfSense -->|VLAN 20: Offensive / Lab Client| Parrot["Parrot OS / RHEL 10.3 / Ubuntu LTS"]
        pfSense -->|VLAN 30: Isolated Targets| DockerTargets["Docker Targets<br/>(DVWA, Juice Shop, WebGoat)"]
    end

    subgraph Switching ["Physical Layer 2 Infrastructure"]
        Mgmt --> Cisco["Cisco Catalyst 2960 (Managed Switch)"]
        Cisco --> TPLink["TP-Link SL180D (Unmanaged Switch)"]
    end

    subgraph Nodes ["Repurposed Lab Compute Nodes"]
        Cisco --> Node1["Laptop 1: Proxmox VE"]
        Cisco --> Node2["Laptop 2: Ubuntu Server"]
        TPLink --> Node3["Laptop 3: Debian 12"]
        Node1 -.-> Wazuh["Wazuh SIEM Stack<br/>(Manager / Indexer / Dashboard)"]
        Node2 -.-> Agent1["Wazuh Agent"]
        Node3 -.-> Agent2["Wazuh Agent"]
    end

    subgraph Mobile ["Mobile Compute Cluster (Android + Termux)"]
        Phone1["Vivo V20 (8GB)"] --- Phone2["Node 2 (7GB)"] --- Phone3["Node 3 (4GB)"]
    end

    Wazuh -.->|Log Ingestion & Alerts| Parrot
    Wazuh -.->|Host & App Telemetry| DockerTargets

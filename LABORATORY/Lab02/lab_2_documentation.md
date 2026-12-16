# Lab 2: Secure & Scalable VLAN Design

This repository contains the configuration verification, network topology details, and security assessment for **Lab 2: Secure & Scalable VLAN Design**.

> **Note:** Only `Lab 2 _ Secure & Scalable VLAN Design.pdf` was provided. If you have a second file (such as a Cisco Packet Tracer `.pkt` file or running-configuration backup), feel free to upload it to expand this documentation.

---

## 📋 Overview

The objective of this lab is to implement and verify a secure, segmented network using Virtual LANs (VLANs) and Inter-VLAN Routing (Router-on-a-Stick). Security best practices are enforced by isolating management traffic, shutting down unused ports, and assigning unused ports to a dedicated blackhole VLAN.

---

## 🌐 Network Architecture & IP Addressing

### VLAN Allocation
| VLAN ID | Name | Purpose | Assigned Ports (Switch S1) |
| :--- | :--- | :--- | :--- |
| **10** | `USERS` | End-user workstations (e.g., PC-A) | `Fa0/1` |
| **20** | `SERVERS` | Server infrastructure (e.g., PC-B) | `Fa0/2` |
| **99** | `MANAGEMENT` | Switch SVI & network administration | `Fa0/3` |
| **999** | `BLACKHOLE` | Security quarantine for unused ports | `Fa0/4` – `Fa0/24` (Shutdown) |

### Router-on-a-Stick & SVI Addressing
| Device | Interface | VLAN | IP Address | Status / Protocol |
| :--- | :--- | :--- | :--- | :--- |
| **Router R1** | `GigabitEthernet0/0.10` | 10 | `192.168.10.1` | `up / up` |
| **Router R1** | `GigabitEthernet0/0.20` | 20 | `192.168.10.65` | `up / up` |
| **Router R1** | `GigabitEthernet0/0.99` | 99 | `192.168.10.129` | `up / up` |
| **Switch S1** | `Vlan99` (SVI) | 99 | `192.168.10.131` | `up / up` |
| **Switch S1** | `GigabitEthernet0/1` | Trunk (10, 20, 99) | — | `802.1Q Trunking` |

---

## ✅ Verification Checklist Summary

All configuration checkpoints from **Worksheet 1** were verified using Cisco IOS CLI commands and connectivity tests:

* **VLAN Creation (`show vlan brief`):** Verified VLANs `10`, `20`, `99`, and `999` are created and active.
* **Access Port Assignment (`show vlan brief`):** Confirmed `Fa0/1`, `Fa0/2`, and `Fa0/3` are mapped to their respective VLANs.
* **Port Security / Unused Ports (`show interfaces status`):** Verified ports `Fa0/4` through `Fa0/24` are administratively `disabled` and assigned to `VLAN 999`.
* **802.1Q Trunking (`show interfaces trunk`):** Confirmed `Gig0/1` is actively trunking and permits only VLANs `10`, `20`, and `99`.
* **Inter-VLAN Routing (`show ip interface brief`):** Verified subinterfaces on Router `R1` (`G0/0.10`, `G0/0.20`, `G0/0.99`) and the Management SVI on Switch `S1` (`Vlan99`) are `up/up`.
* **End-to-End Connectivity (`ping`):**
  * **PC-A to PC-B (`192.168.10.70`):** 4/4 packets received (0% loss) — **Pass**
  * **PC-A to Switch S1 (`192.168.10.131`):** 4/4 packets received (0% loss) — **Pass**

---

## 🛡️ Security & Design Principles

Key architectural takeaways documented in **Worksheet 2 & Assessment Questions**:

1. **Dedicated Management VLAN (VLAN 99):** Isolates administrative control traffic from standard user data and avoids using the default `VLAN 1`, mitigating VLAN hopping and unauthorized management access.
2. **Blackhole VLAN & Port Shutdown (VLAN 999):** Prevents unauthorized physical access (rogue devices plugging into open wall jacks) by disabling unused switch ports and isolating them from active subnets.
3. **IEEE 802.1Q Tagging:** Appends a VLAN ID tag to Ethernet frames traversing the `Gig0/1` trunk link, allowing Switch `S1` and Router `R1` to distinguish traffic across multiple VLANs over a single physical link.
4. **Subnet Segmentation:** Assigning a unique IP subnet to each VLAN enables Layer 3 routing on Router `R1` (`Inter-VLAN Routing`) to accurately forward traffic between isolated broadcast domains.
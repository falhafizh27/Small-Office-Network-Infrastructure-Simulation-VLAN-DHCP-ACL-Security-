<!-- HEADER BANNER -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=220&section=header&text=Small%20Office%20Network%20Simulation&fontSize=36&fontColor=ffffff&fontAlignY=38&desc=VLAN%20Segmentation%20%7C%20Multi-Pool%20DHCP%20%7C%20Asymmetric%20ACL%20Firewall&descAlignY=58&descSize=16" width="100%" alt="Header Banner"/>
</div>

<!-- BADGES -->
<div align="center">
  <img src="https://img.shields.io/badge/Cisco_Packet_Tracer-049FD9?style=for-the-badge&logo=cisco&logoColor=white" alt="Cisco Packet Tracer"/>
  <img src="https://img.shields.io/badge/VLAN_802.1Q-2EA44F?style=for-the-badge&logo=ubiquiti&logoColor=white" alt="VLAN"/>
  <img src="https://img.shields.io/badge/Router--on--a--Stick-FF6F00?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Router on a Stick"/>
  <img src="https://img.shields.io/badge/Extended_ACL_Firewall-D73A49?style=for-the-badge&logo=fortinet&logoColor=white" alt="ACL Security"/>
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" alt="Status"/>
</div>

<br/>
<div align="center">
  <img src="https://github.com/falhafizh27/Small-Office-Network-Infrastructure-Simulation-VLAN-DHCP-ACL-Security-/blob/main/Capture.PNG?raw=true" alt="Office Network Topology" width="100%"/>
  <br/>
  <sub><i>Figure 1: Multi-room Small Office Network Floorplan & Topology in Cisco Packet Tracer</i></sub>
</div>

A complete end-to-end **Local Area Network (LAN)** and **Wireless** simulation for a multi-room small office built in **Cisco Packet Tracer**. The topology covers a main workspace with **4 staff PCs**, a reception desk with **1 staff PC** and **guest waiting area**, a **meeting room**, and a **manager's office**—all connected through a centralized $\color{#049FD9}{\textsf{Router-on-a-Stick}}$ architecture.

> **Repository:** [Small-Office-Network-Infrastructure-Simulation](https://github.com/falhafizh27/Small-Office-Network-Infrastructure-Simulation-VLAN-DHCP-ACL-Security-)

---

## Problem vs. Solution

<table>
  <tr>
    <th width="50%">🔴 The Problem</th>
    <th width="50%">🟢 The Solution</th>
  </tr>
  <tr>
    <td>
      In a small office environment where internal employees, management, and visiting guests share the same physical network hardware, connecting everyone to a single flat network creates $\color{#D73A49}{\textbf{critical security risks}}$—allowing guests to access sensitive internal staff devices—and makes manual IP address management inefficient.
    </td>
    <td>
      Designed a segmented network using a single Cisco Switch and Router to logically separate $\color{#2EA44F}{\textbf{Internal Staff Traffic (VLAN 10)}}$ from $\color{#FF6F00}{\textbf{Guest Wi-Fi Traffic (VLAN 20)}}$ without buying extra hardware. Automated IP assignment using multi-pool DHCP and enforced an $\color{#049FD9}{\textbf{Asymmetric ACL Firewall}}$ for strict guest isolation.
    </td>
  </tr>
</table>

---

## Features

* $\textcolor{#2EA44F}{\textsf{Logical Network Segmentation (VLAN 10 and VLAN 20)}}$ — Separates 5 wired staff PCs and the manager's wireless laptop (`192.168.10.0/24`) from the reception guest Wi-Fi (`192.168.20.0/24`).
* $\textcolor{#049FD9}{\textsf{Dual Wireless Access Point Deployment}}$ — Dedicated internal Wi-Fi (`staff`) for the manager and meeting room, and isolated guest Wi-Fi (`guest`) for visitors.
* $\textcolor{#FF6F00}{\textsf{Automated Multi-Pool DHCP Server}}$ — Automatic IP address, subnet mask, and default gateway distribution directly from the Cisco Router.
* $\textcolor{#D73A49}{\textsf{Asymmetric Firewall (Extended ACL)}}$ — Blocks guests from initiating connections or pinging internal staff devices, while allowing one-way ICMP replies when staff ping guest devices.
* $\textcolor{#8957E5}{\textsf{Device Hardening}}$ — Secured Router and Switch CLI access using encrypted `enable secret`, console password, VTY remote password, and `service password-encryption`.
---

## 🏗️ Network Architecture & IP Addressing

### Hardware Inventory
* **Router:** `1x Cisco 2911` (Inter-VLAN Routing, DHCP Server, Extended ACL)
* **Switch:** `1x Cisco 2960-24TT` (VLAN Switching & 802.1Q Trunking)
* **Wireless:** `2x Access Points (AP-PT)` (`staff` & `guest`)
* **End Devices:** `5x Wired PCs` (4 Workspace + 1 Reception) & `2x Wireless Laptops` (1 Manager + 1 Guest)

### VLAN & Subnet Allocation Table

| VLAN ID | Segment Name | Network Address | Subnet Mask | Default Gateway | Assigned Devices | Security Policy |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| **VLAN 10** | `staff` | `192.168.10.0/24` | `255.255.255.0` | `192.168.10.1` | 4 Workspace PCs, 1 Reception PC, Manager Laptop | Full Internal & Outbound Access |
| **VLAN 20** | `guest` | `192.168.20.0/24` | `255.255.255.0` | `192.168.20.1` | Guest Laptop (Reception Area) | $\color{#D73A49}{\textsf{Inbound Blocked to VLAN 10}}$ |

### Switch Port Mapping (`Cisco 2960-24TT`)

| Switch Port | Connected To | Port Mode | Assigned VLAN |
| :--- | :--- | :--- | :--- |
| `FastEthernet 0/1` | Cisco 2911 Router (`GigabitEthernet 0/0/0`) | **Trunk (802.1Q)** | `VLAN 10, 20` |
| `FastEthernet 0/2` | Access Point Guest (`guest`) | **Access** | `VLAN 20` |
| `FastEthernet 0/3` | Access Point Internal (`staff`) | **Access** | `VLAN 10` |
| `FastEthernet 0/4 - 0/7` | 4x Staff PCs (Main Workspace) | **Access** | `VLAN 10` |
| `FastEthernet 0/8` | 1x Staff PC (Reception Desk) | **Access** | `VLAN 10` |

---


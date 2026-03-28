# Azure-VM-Deployment-Troubleshooting
Technical deep dive into Azure VM deployment &amp; security hardening. Documents troubleshooting of vCPU quota bottlenecks, manual NSG orchestration (Priority 280), and IP-restricted Least Privilege access for Windows Admin Center. Focused on bypassing automated deployment hurdles to perform manual cloud infrastructure hardening.
# Azure VM Deployment & Security Troubleshooting Case Study

## 📌 Project Overview
This repository documents the end-to-end deployment, configuration, and security hardening of a Windows Server 2022 Virtual Machine (**Cyberpotentialserver2**) in Microsoft Azure. 

The project highlights a 12-hour technical "deep dive" navigating from automated deployment failures to manual infrastructure-as-a-service (IaaS) management, focusing on **Network Security Group (NSG)** architecture and **Windows Admin Center (WAC)** integration.

---

## 🛠 Phase 1: Overcoming Deployment Hurdles

### 1. Subscription & Quota Management
* **The Challenge:** Initial attempts to deploy a **Standard Bsv2** series VM failed due to a `0 of 0 vCPU` regional quota limit.
* **The Investigation:** Verified that the subscription lacked available cores for the B-series family in the target region.
* **The Pivot:** Successfully redeployed using the **D-Series** (Standard_D2s_v3) family, adjusting for specific availability zones and VM Generation compatibility.
<img width="1272" height="691" alt="Family-Standard-Bsv2_vCPU" src="https://github.com/user-attachments/assets/739f789e-3ac3-483e-8bad-4af1ca9965ad" />

### 2. Manual Network Security Group (NSG) Hardening
* **The Challenge:** Automated WAC configuration tools were unavailable, leaving Port **6516** closed and the management console unreachable.
* **The Troubleshooting:** * Navigated directly to the NSG resource to bypass Portal UI glitches.
    * Resolved a **Rule Priority Conflict** (error: unique priority required) by shifting the rule from **290** to **280**.
* **The Security Win:** Implemented **Least Privilege Access** by restricting the Source IP specifically to my authorized workstation IP instead of opening it to the public internet.

---

## 🔒 Phase 2: Post-Deployment & Connectivity

### Resolving the "Invisible" Handshake
After opening the network firewall, the connection initially returned a JSON "File not found" error. 
* **Root Cause:** The browser was silently blocking the self-signed SSL certificate required for the WAC agent.
* **Resolution:** Performed a manual browser-level handshake by navigating directly to the VM's Public IP over Port 6516 and accepting the certificate, which allowed the Azure Portal to successfully "hook" into the VM's management layer.

---

## 📊 Technical Environment & Tools
* **Cloud Provider:** Microsoft Azure
* **OS:** Windows Server 2022
* **Networking:** Azure NSG, TCP/IP Port 6516, Port 3389 (RDP)
* **Management:** Windows Admin Center (WAC), Azure Portal, PowerShell

---

## 🧠 Lessons Learned for SOC/Cyber Ops
1. **IaaS Visibility:** Automated deployment "wizards" often obscure underlying network requirements. Manual NSG configuration provides a clearer understanding of the attack surface.
2. **Investigative Resilience:** Technical debt (like quota limits) requires a quick pivot to alternative resource families without compromising project timelines.
3. **Troubleshooting Layers:** Connectivity issues must be analyzed in three distinct layers: **The Cloud Fabric** (Azure Rules), **The OS** (Local Firewall), and **The Browser** (SSL/TLS Handshakes).

---

### **How to Use This Project**
This repo serves as a reference for troubleshooting Azure-specific connectivity issues and a blueprint for setting up secure, IP-restricted management consoles in a lab environment.

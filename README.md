# AWS Two-Tier VPC Architecture & Peering Lab

## 📌 Overview
This project demonstrates the design and deployment of a secure, two-tier network architecture in AWS, featuring isolated public and private subnets, a Bastion Host for secure SSH tunneling, and VPC Peering connectivity.

---

## 📐 Architecture Breakdown

* **Custom VPC (`10.1.0.0/16`)**
  * **Public Subnet (`10.1.1.0/24`):** Hosts the `Public-Server` (Bastion Host) with direct Internet Gateway access.
  * **Private Subnet (`10.1.2.0/24`):** Hosts the `Private-Server`, isolated from direct internet access.
* **Network Components:**
  * **Internet Gateway (IGW):** Attached to the Public Subnet route table for external traffic.
  * **S3 Gateway Endpoint:** Configured for private S3 access without exposing instances to the public internet.
  * **VPC Peering:** Connects Custom VPC with Default VPC (`172.31.0.0/16`).

---

## 🛠️ Verification & Testing

1. **Bastion Host Access & SSH Tunneling:**
   * Connected securely to `Public-Server` via SSH.
   * Leveraged SSH key forwarding to jump into `Private-Server` (`10.1.2.175`).

2. **Network Isolation Validation:**
   * Executed `ping 8.8.8.8` from `Private-Server`.
   * Result: **100% Packet Loss**, proving complete network isolation from the public internet.

3. **Public Connectivity Check:**
   * Executed `ping 8.8.8.8` from `Public-Server`.
   * Result: Successful ICMP response via Internet Gateway.

---

## 🚀 Key Takeaways
* Built secure multi-tier network perimeters using AWS Security Groups and Custom Route Tables.
* Configured jump hosts (Bastion) for administrative tasks in private subnets.
* Verified network routing and isolation boundaries via standard networking tools (`icmp/ping`, `ssh`).

# AWS VPC Peering & Private Instance Communication

## 📌 Project Overview
This project demonstrates how to establish private network connectivity between two isolated Amazon VPCs (`Dev-VPC` and `Dev-Private-VPC`) using **AWS VPC Peering**. It also showcases secure access to a private EC2 instance via a Bastion Host (Public EC2) without exposing the private server to the public internet.

---

## 🏗️ Architecture & Network Design
![AWS VPC Peering Architecture](architecture-diagram.png.jpeg)

| Component | Dev Environment (`Dev-VPC`) | Private Environment (`Dev-Private-VPC`) |
| :--- | :--- | :--- |
| **VPC CIDR** | `10.0.0.0/16` | `172.16.0.0/16` |
| **Subnet Type** | Public Subnet | Private Subnet |
| **EC2 Instance** | `Dev-Public-EC2` (Bastion Host) | `Dev-Private-EC2` |
| **Public IP** | Enabled | Disabled |
| **Routing** | Target: `172.16.0.0/16` → Peering ID | Target: `10.0.0.0/16` → Peering ID |

---

## 🛠️ Key Implementation Steps
1. **VPC & Subnet Setup:** Created two separate VPCs with non-overlapping CIDR blocks (`10.0.0.0/16` and `172.16.0.0/16`).
2. **EC2 Provisioning:**
   - Launched `Dev-Public-EC2` in the public subnet with SSH access enabled.
   - Launched `Dev-Private-EC2` in the private subnet with no public IP.
3. **VPC Peering Configuration:**
   - Created and accepted a VPC Peering connection (`Dev-Public-Peering`) between both VPCs.
   - Updated both VPC Route Tables to route traffic across the peering connection.
4. **Security Group Hardening:**
   - Configured `Dev-Private-EC2` Security Group to allow **SSH (Port 22)** and **ICMP (Ping)** traffic strictly from the `Dev-VPC` CIDR (`10.0.0.0/16`).

---

## ✅ Verification & Proof of Work

### 1. VPC Peering Connection (Active)
Established and accepted the VPC Peering connection between `Dev-VPC` (`10.0.0.0/16`) and `Dev-Private-VPC` (`172.16.0.0/16`).
![VPC Peering Active](Screenshot%202026-12-31%20012928.png)

### 2. ICMP Ping Test (0% Packet Loss)
Verified private IP reachability from `Dev-Public-EC2` (`10.0.175.94`) to `Dev-Private-EC2` (`172.16.1.67`).
![Ping Test](Screenshot%202026-12-31%20012753.png)

### 3. SSH Login via Bastion Host
Successfully logged into `Dev-Private-EC2` from `Dev-Public-EC2` using SSH key authentication over the private network.
![SSH Login](Screenshot%202026-12-31%20011215.png)

---

## 🧹 Resource Cleanup
All EC2 instances, VPC Peering connections, and VPCs were terminated after testing to maintain AWS Free Tier compliance and avoid unnecessary charges.

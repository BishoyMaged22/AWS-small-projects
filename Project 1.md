# 🚀 AWS Two-Tier Web Application Architecture

## 📌 Overview
This project demonstrates the design of a **secure, highly available, and fault-tolerant two-tier web application** hosted on AWS.

The architecture follows AWS best practices for:
- Network isolation
- Secure access control
- High availability
- Cost optimization

---

## 🏗️ Architecture Type
- Two-tier architecture:
  - Web/Application Tier
  - Database Tier

---

## 🌐 Traffic Flow
1. Client sends request over the Internet  
2. Request reaches Internet-facing Load Balancer  
3. Load Balancer forwards traffic to Web/Application tier  
4. Web tier communicates with Database tier privately  

---

## 🖥️ Compute & Database

### Web/Application Tier
- Amazon EC2 instances
- Deployed in private subnets
- Handles application logic

### Database Tier
- Amazon RDS (MySQL)
- Deployed in isolated private subnets
- Not publicly accessible

---

## 🔐 Security Design

- No direct Internet access to EC2 or RDS
- Only Load Balancer is public
- Security Groups:
  - EC2 reached from ELB
  - RDS reached from EC2
- Proper subnet isolation between tiers
- Separate routing tables for each tier

---

## 🌍 Networking

- VPC with minimum number of subnets:
  - Public Subnets → Load Balancer
  - Private Subnets → EC2
  - Isolated Subnets → RDS
- NAT Gateway for outbound Internet access
- No direct Internet Gateway access for private resources

---

## ⚖️ Load Balancing & Traffic Management

- Internet-facing Elastic Load Balancer (ELB)
- Distributes traffic across multiple EC2 instances
- Ensures high availability

---

## 🔐 Encryption

- **In-transit encryption باستخدام HTTPS**
- SSL termination at Load Balancer
- Certificates managed at ELB (no need on EC2)

---

## 🛡️ Availability & Fault Tolerance

- Multi-AZ deployment
- Load Balancer across multiple Availability Zones
- EC2 instances distributed across AZs
- RDS configured for high availability (Multi-AZ)

---

## 💰 Cost Optimization

- SSL offloading at ELB reduces EC2 load
- Smaller instance sizes can be used
- Efficient subnet and routing design

---

## ✅ Key Highlights

- Secure (no public access to backend)
- Highly available (Multi-AZ)
- Fault tolerant
- Cost-efficient
- Follows AWS best practices
----
<img width="1160" height="601" alt="image" src="https://github.com/user-attachments/assets/4cef0447-0247-4b87-86fb-ad7a1d5a3759" />

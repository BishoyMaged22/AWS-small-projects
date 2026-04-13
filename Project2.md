# 📘 Scenario & Requirements

## 🧩 Scenario
A company plans to deploy a secure and scalable web application on AWS following a two-tier architecture. The application will be accessed by internal users connecting from the company’s on-premises network over the Internet.

Due to strict security policies, the company firewall allows outbound traffic only to **two specific public IP addresses**. Therefore, the AWS environment must expose only limited and controlled entry points to ensure compliance.

The company requires a highly available and fault-tolerant web/application tier capable of handling varying workloads while maintaining strict access control and network isolation.

---

## 📋 Requirements

### 🏗️ Architecture
- The solution must follow a **two-tier architecture**:
  - Web/Application Tier
  - Database Tier (out of scope)
- The design should focus only on the **web/app tier**

---

### 🌐 Connectivity
- Users will connect from the **on-premises network over the Internet**
- The on-premises firewall must allow access to:
  - Only **two public IP addresses**
- All incoming traffic must pass through a **controlled front-end entry point**

---

### 🔐 Security
- Access to the application must be restricted to:
  - Only the **whitelisted public IP addresses**
- Direct access to backend instances must be **prohibited**
- Security controls must include:
  - Security Groups
  - Network isolation between tiers
- The web/app tier should accept traffic **only from the front-end layer**

---

### ⚙️ Compute
- No strict requirement for compute type:
  - EC2, Containers, or Serverless can be used
- The solution must support **scalable compute resources**

---

### 📈 Scalability & Availability
- The web/app tier must:
  - Be deployed across **multiple Availability Zones**
  - Support **Auto Scaling**
- The system must handle:
  - Traffic spikes
  - Instance failures
- High availability must be ensured through:
  - Redundancy
  - Load balancing

---

### 🔄 Fault Tolerance
- The system must automatically:
  - Replace unhealthy or failed instances
- Traffic must be routed only to **healthy resources**

---

### 🚫 Scope Limitation
- The **Database Tier is out of scope**
- Only the **web/application tier design** is required

-----

<img width="1557" height="700" alt="image" src="https://github.com/user-attachments/assets/e21f0a11-ff94-4034-b4b6-e5e9f18d6799" />

# AWS-RDS-production-architecture-project
Production-ready AWS architecture with VPC, ALB, EC2, RDS

# AWS Production Architecture Project

## Project Overview
This project demonstrates a real-world production-ready AWS architecture with secure networking, high availability, and scalability.

---

## Architecture
User → ALB → EC2 (Public Subnet) → RDS (Private Subnet)

---

## Objectives
- Secure infrastructure design
- High availability using Multi-AZ
- Scalable architecture with Load Balancer
- Private database deployment

---

## Components Used
- VPC (Custom CIDR)
- Public & Private Subnets
- Internet Gateway
- NAT Gateway
- EC2 Instances
- RDS (MySQL)
- Application Load Balancer
- Security Groups

---

## 🛠️ Implementation Steps

### 1. Create VPC
- CIDR: 10.0.0.0/16

### 2. Create Subnets
- Public: 10.0.1.0/24, 10.0.2.0/24  
- Private: 10.0.3.0/24, 10.0.4.0/24  

---

### 3. Internet Gateway
- Attach to VPC

---

### 4. Route Tables
- Public → Internet Gateway  
- Private → NAT Gateway  

---

### 5. NAT Gateway
- Created in Public Subnet  
- Attached Elastic IP  

---

### 6. EC2 Setup
- Deployed in Public Subnet  
- Installed web server  

---

### 7. RDS Setup (Private 🔒)
- Public Access: Disabled  
- Subnet: Private  
- Multi-AZ: Enabled  

---

### 8. Security Groups
- EC2: SSH (22), HTTP (80)  
- RDS: MySQL (3306) only from EC2  

---

### 9. EC2 → RDS Connection
```bash
mysql -h <RDS-ENDPOINT> -u admin -p
```

### 10. Read Replica
- Enabled for scaling and reporting

### 11. Load Balancer (optional)
Application Load Balancer
Attached EC2 instances

# Key Learnings
- Secure VPC architecture
- Private database design
- NAT Gateway usage
- High availability (Multi-AZ)
- Read replicas for scaling

# Screenshots

<img width="1329" height="287" alt="Screenshot 2026-04-09 092627" src="https://github.com/user-attachments/assets/7ceb4ca4-09ed-4a7a-8c68-52f654575882" />


<img width="1322" height="407" alt="Screenshot 2026-04-09 092641" src="https://github.com/user-attachments/assets/2b2f103a-337e-4cfd-ba34-3c147f52fdf1" />


<img width="1125" height="745" alt="Screenshot 2026-04-09 092709" src="https://github.com/user-attachments/assets/1ad81222-1c08-44da-b607-2aa72652e508" />


<img width="1889" height="517" alt="Screenshot 2026-04-09 093440" src="https://github.com/user-attachments/assets/3cb09dda-b8b4-4b9f-84d4-e49f94696e3c" />

<img width="1919" height="339" alt="Screenshot 2026-04-09 093732" src="https://github.com/user-attachments/assets/db874634-ac3d-4402-a84f-b1779d98b19d" />


<img width="1350" height="302" alt="Screenshot 2026-04-09 094556" src="https://github.com/user-attachments/assets/c1460539-a440-4db5-acf3-4f7e43f6fb0f" />


<img width="1021" height="859" alt="Screenshot 2026-04-09 095049" src="https://github.com/user-attachments/assets/bcab3728-38e0-4462-b401-72f694ce471d" />


<img width="1866" height="609" alt="Screenshot 2026-04-09 095652" src="https://github.com/user-attachments/assets/c2348061-10ad-44ac-a08e-dd0bd41642a4" />


<img width="1430" height="364" alt="Screenshot 2026-04-09 100659" src="https://github.com/user-attachments/assets/5c6c514a-36a0-442f-9bc5-393fc8101633" />


# Author:
- Dhinakar M

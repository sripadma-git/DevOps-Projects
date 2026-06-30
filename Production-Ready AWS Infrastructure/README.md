# 🚀 Production-Ready AWS Infrastructure using VPC, Auto Scaling & Application Load Balancer

## 📌 Project Overview

This project demonstrates how to build a secure, highly available, and production-style infrastructure on AWS using multiple AWS services.

The infrastructure includes:

- Custom VPC
- Public & Private Subnets
- Internet Gateway
- NAT Gateway
- Bastion Host
- Launch Template
- Auto Scaling Group
- Application Load Balancer (ALB)
- Target Group
- EC2 Instances
- Python HTTP Server

The Application Load Balancer distributes incoming requests across two EC2 instances running different web pages (Cafe & Restaurant) deployed in separate Availability Zones.

---

# 🏗 Architecture

```
                     Internet
                         │
                 Internet Gateway
                         │
            ┌─────────────────────────┐
            │ Application Load Balancer│
            └─────────────────────────┘
                    │           │
         ┌──────────┘           └──────────┐

     Availability Zone-1           Availability Zone-2

      Public Subnet                Public Subnet
      ├── NAT Gateway              ├── NAT Gateway
      └── Bastion Host             └── ALB Node

      Private Subnet               Private Subnet
      ├── EC2 (Restaurant)         ├── EC2 (Cafe)
      └──────── Auto Scaling Group ─────────────┘
```

---

# 🎯 Objectives

- Build a Production-like AWS Infrastructure
- Understand VPC Networking
- Deploy EC2 instances in Private Subnets
- Access Private Servers using Bastion Host
- Configure Auto Scaling
- Configure Application Load Balancer
- Distribute traffic across multiple EC2 instances
- Learn AWS High Availability Architecture

---

# ☁ AWS Services Used

- Amazon VPC
- EC2
- Auto Scaling Group
- Launch Template
- Application Load Balancer
- Target Group
- Internet Gateway
- NAT Gateway
- Route Tables
- Security Groups

---

# 📂 Project Workflow

```
Create VPC
      │
Create Public & Private Subnets
      │
Attach Internet Gateway
      │
Create NAT Gateway
      │
Create Launch Template
      │
Create Auto Scaling Group
      │
Launch Bastion Host
      │
SSH into Private EC2 Instances
      │
Deploy HTML Websites
      │
Run Python HTTP Server
      │
Create Target Group
      │
Create Application Load Balancer
      │
Access Website using ALB DNS
```

---


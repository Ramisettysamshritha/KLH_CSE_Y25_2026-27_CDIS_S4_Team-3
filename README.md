# ☁️ Cloud-Based Personal Finance and Expense Management System

## 📌 Project Overview

The **Cloud-Based Personal Finance and Expense Management System** is a cloud-hosted application designed to help users efficiently track their income, expenses, budgets, and spending patterns.

The system aims to provide a secure, responsive, and scalable platform for managing personal finances. It is deployed using Amazon Web Services (AWS) cloud infrastructure, with Docker containerization and auto-scaling capabilities to handle varying workloads.

## 🎯 Objectives

- Track income and expenses digitally.
- Organize transactions into categories.
- Set monthly budgets and identify overspending.
- View financial summaries and spending patterns.
- Deploy a scalable and reliable application on AWS.
- Monitor application performance and resource utilization.

## ✨ Key Features

- **User Authentication:** Secure registration and login.
- **Income Management:** Record and manage income transactions.
- **Expense Tracking:** Record daily expenses.
- **Categorization:** Organize transactions into different categories.
- **Budget Management:** Set monthly budgets and flag overspending.
- **Financial Summaries:** View monthly totals and category-wise spending.
- **Cloud Scalability:** Scale application instances based on demand.
- **Monitoring:** Monitor traffic, CPU usage, logs, and system performance.

## 🏗️ Cloud Architecture

The application is deployed using Amazon Web Services (AWS).

- **Amazon EC2:** Hosts the Dockerized application.
- **EC2 Auto Scaling:** Automatically adds or removes instances based on demand.
- **Application Load Balancer (ALB):** Distributes incoming requests across healthy instances.
- **Amazon VPC:** Provides an isolated cloud network with public and private subnets.
- **Amazon RDS (PostgreSQL):** Stores application data in a managed database.
- **Amazon ECR:** Stores Docker container images.
- **AWS IAM:** Manages access permissions and roles.
- **Security Groups:** Control inbound and outbound network traffic.
- **Amazon CloudWatch:** Monitors logs, metrics, and alarms.

## ☁️ AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon EC2 | Hosts the application containers |
| EC2 Auto Scaling | Scales instances according to workload |
| Application Load Balancer | Distributes traffic across instances |
| Amazon VPC | Provides isolated networking infrastructure |
| Amazon RDS (PostgreSQL) | Managed database service |
| Amazon ECR | Stores Docker images |
| AWS IAM | Manages access and permissions |
| Security Groups | Network-level security |
| Amazon CloudWatch | Monitoring, logs, metrics and alarms |

## 🔄 System Workflow

1. Users access the application through the web interface.
2. Requests are routed through the Application Load Balancer.
3. The ALB forwards requests to healthy EC2 instances.
4. EC2 instances run the application inside Docker containers.
5. The application interacts with Amazon RDS PostgreSQL hosted in private subnets.
6. EC2 Auto Scaling adjusts the number of instances based on workload.
7. Amazon CloudWatch monitors application performance and resource usage.

## 🔐 Security & Reliability

- Private database deployment using Amazon RDS.
- Security Groups for controlled network access.
- IAM roles for AWS resource permissions.
- Load balancing for traffic distribution.
- Auto Scaling for workload management.
- CloudWatch monitoring and alarms.

## 🧪 Testing & Validation

The deployment is intended to be validated through load testing to observe:

- Application responsiveness under varying workloads.
- EC2 Auto Scaling behavior.
- Load Balancer traffic distribution.
- CPU utilization across instances.
- CloudWatch monitoring dashboards and alarms.

## 👥 Project Team

**Team Number:** 3  
**Section:** 4

- Ramisetty Samshritha
- Laxmi Sri Gundla
- Teja Hasini Reddy

## 🎓 Academic Information

**Course:** Cloud Infrastructure and Services (25CS2206E)  
**Academic Year:** 2026–2027  
**Institution:** KLH University  
**Guide:** Dr. V. Sireesha

---

> This project is developed as part of the Cloud Infrastructure and Services course to demonstrate cloud deployment, containerization, scalability, networking, database management, and monitoring using AWS.

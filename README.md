# Cloud-Based Personal Finance and Expense Management System

A secure, scalable, cloud-based application for managing personal finances, tracking income and expenses, setting monthly budgets, and analyzing spending patterns.

## 1. Project Overview

The **Cloud-Based Personal Finance and Expense Management System** is designed to provide users with a centralized platform to manage their financial activities.

The application enables users to record income and expenses, organize transactions into categories, establish monthly budgets, monitor spending, and generate financial reports.

The system follows a cloud-native architecture using AWS services, Docker containerization, and scalable infrastructure to support reliability, security, and performance.

## 2. Project Objectives

- Digitize personal income and expense management.
- Organize financial transactions into categories.
- Create and monitor monthly budgets.
- Identify overspending through budget alerts.
- Provide financial summaries and spending analytics.
- Generate monthly financial reports.
- Deploy a secure, scalable application using AWS.
- Monitor application performance and resource utilization.

## 3. Key Features

- **User Authentication:** Secure registration and login.
- **Income Management:** Record and manage income transactions.
- **Expense Tracking:** Record and monitor daily expenses.
- **Transaction Categories:** Organize transactions by category.
- **Budget Management:** Create monthly budgets and track spending limits.
- **Overspending Alerts:** Identify when expenses exceed budget limits.
- **Financial Dashboard:** View income, expenses, savings, and spending patterns.
- **Reports:** Generate monthly financial summaries and PDF reports.
- **Cloud Scalability:** Support changing workloads through AWS infrastructure.
- **Monitoring:** Track application health, logs, and resource utilization.

## 4. Technology Stack

| Component | Technology |
|---|---|
| Frontend | React.js |
| Backend | Python Flask REST API |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Authentication | JWT |
| Password Security | Werkzeug Password Hashing |
| Data Visualization | Chart.js |
| Containerization | Docker |
| Cloud Platform | Amazon Web Services (AWS) |
| Infrastructure as Code | Terraform |
| CI/CD | GitHub Actions |
| Monitoring | Amazon CloudWatch |
| Version Control | Git and GitHub |

## 5. AWS Cloud Architecture

The proposed application architecture uses the following AWS services:

| AWS Service | Purpose |
|---|---|
| Amazon VPC | Provides an isolated cloud network |
| Public and Private Subnets | Separates application access and backend resources |
| Application Load Balancer | Distributes incoming application traffic |
| Amazon EC2 | Hosts application containers |
| EC2 Auto Scaling | Adjusts application instances based on demand |
| Amazon RDS (PostgreSQL) | Provides managed relational database storage |
| Amazon ECR | Stores Docker container images |
| Amazon S3 | Stores generated financial reports and files |
| AWS IAM | Manages identities, roles, and permissions |
| Security Groups | Controls network traffic |
| Amazon CloudWatch | Monitors logs, metrics, and alarms |
| AWS Lambda | Supports event-driven background processing |

## 6. System Workflow

1. Users access the application through the React-based web interface.
2. The frontend communicates with the Flask REST API.
3. The backend authenticates users and processes financial transactions.
4. Application data is stored in PostgreSQL.
5. Monthly budgets and expense records are analyzed to identify overspending.
6. Financial summaries and reports are generated for users.
7. Docker containers package the application for deployment.
8. AWS infrastructure hosts and manages the application.
9. CloudWatch monitors application performance and resource utilization.

## 7. Project Structure

```text
Personal-Finance-Management/
├── .github/
│   └── workflows/
├── backend/
│   ├── app/
│   │   ├── config/
│   │   ├── models/
│   │   ├── routes/
│   │   └── services/
│   └── tests/
├── database/
│   ├── migrations/
│   └── seeds/
├── docker/
├── docs/
├── frontend/
│   ├── public/
│   └── src/
│       ├── assets/
│       ├── components/
│       ├── pages/
│       └── services/
├── scripts/
├── terraform/
│   ├── environments/
│   └── modules/
├── .gitignore
├── README.md
└── README-project-draft.md
```

## 8. Security Considerations

- Passwords are stored using secure password hashing.
- JWT-based authentication protects authorized API operations.
- Environment variables are used for sensitive configuration.
- AWS IAM follows the principle of least privilege.
- Security Groups restrict unnecessary network access.
- Database resources are intended to remain in private subnets.
- Secrets and credentials must not be committed to GitHub.

## 9. Project Team

| Team Member | Responsibility |
|---|---|
| Samshritha Ramisetty | Backend Development and Database |
| Laxmi Sri Gundla | Frontend Development and Dashboard |
| Teja Hasini Reddy | AWS Cloud Infrastructure and DevOps |

**Team:** 3  
**Section:** 4  
**Academic Year:** 2026–2027

## 10. Project Status

**Current Phase:** Initial Setup and Development

The project repository and initial directory structure have been created. Backend, frontend, database integration, containerization, cloud infrastructure, testing, and deployment will be implemented progressively.

## 11. Future Enhancements

- Advanced financial analytics.
- Automated recurring transaction management.
- Personalized spending insights.
- Improved notification and alert mechanisms.
- Enhanced report generation.
- Production-ready cloud deployment and CI/CD automation.

---

**Developed as part of the Cloud Infrastructure and Services (CIS) project.**
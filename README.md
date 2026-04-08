# 🚀 Production-Grade DevOps Project – Python Todo Application

This repository serves as a **central entry point** for a complete end-to-end DevOps implementation of a Python-based Todo application.

It demonstrates real-world DevOps practices including:

* Infrastructure provisioning
* Containerization
* CI/CD automation
* Kubernetes deployment
* Secrets management
* Scalable architecture on AWS

---

## 📦 Project Repositories

This project is split into two dedicated repositories:

### 🔹 Application Code

👉 [https://github.com/Saikarthik-M/python_todo_app](https://github.com/Saikarthik-M/python_todo_app)

Contains:

* Python backend application
* Dockerfile for containerization
* Application dependencies and runtime configuration

---

### 🔹 Infrastructure Code

👉 [https://github.com/Saikarthik-M/python_todo_app_infra](https://github.com/Saikarthik-M/python_todo_app_infra)

Contains:

* Terraform scripts for AWS infrastructure provisioning
* Kubernetes cluster setup using kops
* CI/CD pipelines (Jenkins & GitHub Actions)
* Helm charts and Kubernetes manifests
* Secrets management using AWS Secrets Manager & External Secrets Operator

---

## 🏗️ Architecture Overview

```
Developer → GitHub → CI/CD Pipeline → Docker Build → Container Registry → Kubernetes (AWS) → End Users
```

### Key Components:

* **Cloud Provider:** AWS (VPC, EC2, S3, IAM, ECR)
* **Containerization:** Docker
* **Orchestration:** Kubernetes (kops)
* **Infrastructure as Code:** Terraform
* **CI/CD:** Jenkins & GitHub Actions
* **Security:** AWS Secrets Manager + External Secrets Operator
* **Networking:** NGINX Ingress + AWS Load Balancer
* **Monitoring & Logging:** AWS CloudWatch

---

## ⚙️ CI/CD Workflow

1. Code pushed to GitHub
2. Pipeline triggered (Jenkins / GitHub Actions)
3. Docker image built
4. Vulnerability scan using Trivy
5. Image pushed to registry
6. Deployment to Kubernete

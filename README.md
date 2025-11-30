# 🚀 **DevOps Guide – Zero to Hero (by AtulKamble)**

*Complete Concepts + Tools + Workflows + Codes + Best Practices*

---

## 📌 **1. What is DevOps?**

DevOps is a **culture + practices + tools** that enable faster software delivery by integrating *Development* and *Operations* teams.
Goal → **Speed + Quality + Reliability + Automation + Observability**

### 🔑 Principles:

* **CI/CD automation**
* **Infrastructure as Code (IaC)**
* **Version control everywhere**
* **Shift-left testing**
* **Monitoring & logging**
* **Continuous feedback loop**

---

# 🧱 **2. DevOps Lifecycle Overview**

**PLAN → CODE → BUILD → TEST → RELEASE → DEPLOY → OPERATE → MONITOR → FEEDBACK**

---

# 🗂️ **3. Version Control – Git & GitHub/GitLab/Azure Repos**

### 🔥 Essential Git Commands

```bash
git init
git clone <repo-url>
git add .
git commit -m "message"
git push origin main
git pull origin main
git branch feature-x
git checkout feature-x
git merge feature-x
git log --oneline --graph --decorate --all
```

### 🗂️ Git Best Practices

* Always use **feature branches**
* Write meaningful **commit messages**
* Use **PR reviews**
* Maintain **main branch clean & deployable**

---

# ⚙️ **4. CI/CD (Continuous Integration / Continuous Delivery)**

## Tools:

* **Jenkins**
* **GitHub Actions**
* **GitLab CI/CD**
* **Azure DevOps Pipelines**
* **AWS CodePipeline**

## GitHub Actions Example:

```yaml
name: CI Pipeline

on:
  push:
    branches: [ "main" ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - name: Install dependencies
      run: npm install
    - name: Run tests
      run: npm test
```

---

# 📦 **5. Build & Artifact Management**

Tools: **Maven, Gradle, Docker Hub, GitHub Packages, Azure Artifacts**

## Publish Docker Image:

```bash
docker build -t atuljkamble/myapp:v1 .
docker push atuljkamble/myapp:v1
```

---

# 🐳 **6. Containerization – Docker**

### Dockerfile (Node.js app)

```dockerfile
FROM node:18
WORKDIR /app
COPY package*.json .
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm","start"]
```

### Basic Docker Commands

```bash
docker run -d -p 3000:3000 myapp
docker ps
docker logs <container>
docker stop <id>
docker rm <id>
```

---

# ☸️ **7. Kubernetes (K8s)**

Orchestrates containers at scale.

### Core Components:

* Pod
* ReplicaSet
* Deployment
* Service (ClusterIP / NodePort / LoadBalancer)
* Ingress
* ConfigMap
* Secret

### Example Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nodeapp
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nodeapp
  template:
    metadata:
      labels:
        app: nodeapp
    spec:
      containers:
      - name: nodeapp
        image: atuljkamble/nodehelloworld:v1
        ports:
        - containerPort: 3000
```

---

# 🛠️ **8. Infrastructure as Code (IaC)**

Tools:

* **Terraform**
* **AWS CloudFormation**
* **Azure Bicep & ARM**
* **Ansible (Configuration Management)**

## Terraform Example

```hcl
resource "aws_instance" "demo" {
  ami           = "ami-0c02fb55956c7d316"
  instance_type = "t2.micro"
  tags = {
    Name = "devops-demo"
  }
}
```

---

# 📊 **9. Monitoring & Observability**

Tools:

* **Prometheus + Grafana**
* **ELK / EFK Stack**
* **Datadog**
* **New Relic**
* **CloudWatch / Azure Monitor**

### Node Exporter + Prometheus + Grafana Architecture

---

# 🧪 **10. Testing in DevOps**

* Unit Testing (JUnit, pytest, mocha)
* Integration Tests
* Smoke Tests
* Security Tests (SAST/DAST)
* Load Testing (JMeter, Locust)

---

# 🔐 **11. Security – DevSecOps**

* SAST Tools: SonarQube, Checkov
* Container scanning: Trivy
* Secrets scanning: GitLeaks
* Least privilege IAM
* Automated security gates in CI/CD

---

# 🚀 **12. Deployment Strategies**

* Rolling Update
* Blue-Green
* Canary
* A/B Testing
* Feature Flags

---

# ☁️ **13. Cloud DevOps (AWS / Azure / GCP)**

### AWS:

* EC2, EKS, IAM, S3, RDS, CodePipeline

### Azure:

* AKS, VMs, ACR, Azure DevOps

### GCP:

* GKE, Cloud Build, IAM

---

# 🧭 **14. DevOps Real-World Projects**

### ✔️ Project 1 – Jenkins + Docker + Kubernetes CI/CD

Pipeline → Build → Test → Dockerize → Push to ACR/ECR → Deploy to AKS/EKS

### ✔️ Project 2 – Terraform Multi-Module

VPC + EC2 + RDS + SG + S3

### ✔️ Project 3 – Monitoring Stack

Prometheus + Node Exporter + Grafana on EC2

---

# 📘 **15. DevOps Interview Questions**

* Explain CI vs CD
* Difference: Blue-Green vs Canary
* How does Kubernetes scheduler work?
* How to troubleshoot container crashloops?
* Terraform state locking?

---

# 📂 **16. Folder Structure (Recommended for Projects)**

```
project/
 ├── .github/workflows/
 ├── docker/
 ├── k8s/
 ├── terraform/
 ├── scripts/
 ├── src/
 └── README.md
```

---

# 🧑‍🏫 **17. Best Practices**

* Automate everything
* Everything in Git
* Use secrets manager
* Write reusable modules
* Kubernetes readiness/liveness probes
* Use branching strategy (GitFlow)
* Observability from day one
* Use cost alerts

---

# 📄 **18. DevOps Tools Cheat Sheet**

* CI/CD: Jenkins, GitHub Actions
* IaC: Terraform, Bicep
* Containers: Docker, Podman
* Orchestration: Kubernetes, Nomad
* Monitoring: Prometheus, Grafana
* Config: Ansible, Chef
* SCM: GitHub, GitLab

---

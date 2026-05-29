# 🔐 DevSecOps 3-Tier Application Deployment

<div align="center">

[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)](https://www.jenkins.io/)
[![SonarQube](https://img.shields.io/badge/SonarQube-4E98CD?style=for-the-badge&logo=sonarqube&logoColor=white)](https://www.sonarqube.org/)
[![OWASP](https://img.shields.io/badge/OWASP-000000?style=for-the-badge&logo=owasp&logoColor=white)](https://owasp.org/)

**Complete 3-Tier Application with Security Scanning and DevSecOps Best Practices**

[Overview](#overview) • [Quick Start](#quick-start) • [Security](#security)

</div>

---

## 📋 Overview

A comprehensive DevSecOps implementation for a 3-tier web application (Frontend, Backend, Database) with integrated security scanning, vulnerability detection, and automated deployment pipeline.

### Key Features

- ✅ Frontend: React.js with security headers
- ✅ Backend: Node.js/Python microservices
- ✅ Database: PostgreSQL with encryption
- ✅ Container Security: Docker image scanning with Trivy
- ✅ Code Quality: SonarQube integration
- ✅ SAST: Static Application Security Testing
- ✅ DAST: Dynamic Application Security Testing
- ✅ Container Registry: Private image registry
- ✅ Network Security: Network policies
- ✅ Compliance: Security compliance checks

---

## 🚀 Quick Start

### Prerequisites

```bash
- Docker & Docker Compose 20.10+
- Kubernetes cluster (EKS/GKE/AKS)
- kubectl 1.24+
- Jenkins with Docker plugin
- SonarQube instance
```

### Local Development

1. Clone repository
```bash
git clone https://github.com/sairamkarpurapu2803/3tierapplicationdeplyDevSecOps.git
cd 3tierapplicationdeplyDevSecOps
```

2. Start with Docker Compose
```bash
docker-compose up -d
```

3. Access services
- Frontend: http://localhost:3000
- Backend API: http://localhost:5000
- PostgreSQL: localhost:5432

---

## 🐳 Container Security

### Dockerfile Best Practices

#### Frontend (Multi-stage build)
```dockerfile
FROM node:16-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

FROM node:16-alpine
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nodejs -u 1001
WORKDIR /app
COPY --from=builder --chown=nodejs:nodejs /app/node_modules ./node_modules
COPY --chown=nodejs:nodejs . .
USER nodejs
EXPOSE 3000
CMD ["npm", "start"]
```

#### Backend (Security hardened)
```dockerfile
FROM python:3.9-slim
WORKDIR /app
RUN apt-get update && apt-get install -y --no-install-recommends gcc && rm -rf /var/lib/apt/lists/*
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
RUN useradd -m -u 1000 appuser
USER appuser
COPY --chown=appuser:appuser . .
EXPOSE 5000
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:app"]
```

### Image Scanning

```bash
trivy image --severity HIGH,CRITICAL sairamkarpurapu2803/frontend:latest
trivy image --severity HIGH,CRITICAL sairamkarpurapu2803/backend:latest
```

---

## ☸️ Kubernetes Deployment

### Secure Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
      containers:
      - name: backend
        image: sairamkarpurapu2803/backend:latest
        ports:
        - containerPort: 5000
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 5000
          initialDelaySeconds: 30
        securityContext:
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
```

### Network Policies

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-network-policy
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 5000
```

---

## 🔄 CI/CD Pipeline

### Jenkinsfile

```groovy
pipeline {
    agent any
    
    stages {
        stage('SAST - SonarQube') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh 'sonar-scanner -Dsonar.projectKey=3tier-app'
                }
            }
        }
        
        stage('Build Images') {
            steps {
                sh '''
                    docker build -t sairamkarpurapu2803/frontend:${BUILD_NUMBER} ./frontend
                    docker build -t sairamkarpurapu2803/backend:${BUILD_NUMBER} ./backend
                '''
            }
        }
        
        stage('Container Scanning') {
            steps {
                sh '''
                    trivy image --severity HIGH,CRITICAL sairamkarpurapu2803/frontend:${BUILD_NUMBER}
                    trivy image --severity HIGH,CRITICAL sairamkarpurapu2803/backend:${BUILD_NUMBER}
                '''
            }
        }
        
        stage('Push & Deploy') {
            steps {
                sh '''
                    docker push sairamkarpurapu2803/frontend:${BUILD_NUMBER}
                    docker push sairamkarpurapu2803/backend:${BUILD_NUMBER}
                    kubectl set image deployment/frontend frontend=sairamkarpurapu2803/frontend:${BUILD_NUMBER} -n production
                    kubectl set image deployment/backend backend=sairamkarpurapu2803/backend:${BUILD_NUMBER} -n production
                '''
            }
        }
    }
}
```

---

## 🔐 Security Best Practices

- ✅ Non-root container users
- ✅ Read-only root filesystems
- ✅ Resource limits & requests
- ✅ Health checks & probes
- ✅ Network policies
- ✅ RBAC configuration
- ✅ Image scanning & vulnerability detection

---

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/sairamkarpurapu2803/3tierapplicationdeplyDevSecOps/issues)
- **Email**: sairamkarpurapu2803@gmail.com
- **LinkedIn**: [Sairam Karpurapu](https://www.linkedin.com/in/sairam-karpurapu-22174b2b7)

---

<div align="center">

**Made with ❤️ by Sairam Karpurapu**

*Secure. Scalable. DevSecOps. 🔐*

</div>

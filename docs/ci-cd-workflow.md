# CI/CD Workflow

The project follows a Continuous Integration and Continuous Deployment workflow.

## Pipeline Flow

```
Developer
      │
      ▼
GitHub Repository
      │
      ▼
Jenkins Pipeline
      │
      ├── Checkout Source Code
      ├── Install Dependencies
      ├── Build Application
      ├── SonarQube Analysis
      ├── OWASP Dependency Check
      ├── Trivy Scan
      ├── Docker Build
      ├── Docker Image Push
      ├── Kubernetes Deployment
      ├── Deployment Verification
      └── Monitoring
```

## Pipeline Stages

### Source Control

- Git
- GitHub

### Continuous Integration

- Jenkins
- SonarQube
- Dependency Check
- Trivy

### Containerization

- Docker
- Docker Hub

### Deployment

- Kubernetes

### Monitoring

- Prometheus
- Grafana
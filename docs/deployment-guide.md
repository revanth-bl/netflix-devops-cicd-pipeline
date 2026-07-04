# Deployment Guide

## Step 1

Clone the repository.

```bash
git clone https://github.com/<username>/netflix-devops-cicd-pipeline.git
```

## Step 2

Navigate into the project.

```bash
cd netflix-devops-cicd-pipeline
```

## Step 3

Configure environment variables.

## Step 4

Build the Docker image.

```bash
docker build -f docker/Dockerfile -t netflix-clone .
```

## Step 5

Run the application.

```bash
docker compose -f docker/docker-compose.yml up -d
```

## Step 6

Push the Docker image.

```bash
docker push <dockerhub-username>/netflix-clone
```

## Step 7

Deploy to Kubernetes.

```bash
kubectl apply -f kubernetes/base/
```

## Step 8

Verify deployment.

```bash
kubectl get pods
kubectl get svc
```

## Step 9

Access Grafana and Prometheus dashboards for monitoring.

> **Note:** These commands will become fully functional once the application, Docker configuration, and Kubernetes manifests are implemented.
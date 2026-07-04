# Troubleshooting

## Docker Issues

- Verify Docker service is running.
- Check Docker image build logs.

## Jenkins Issues

- Verify Jenkins plugins are installed.
- Check pipeline logs.

## Kubernetes Issues

- Verify cluster status.
- Check pod logs.
- Verify deployments.

## SonarQube Issues

- Verify SonarQube server is running.
- Check authentication token.

## Trivy Issues

- Update Trivy vulnerability database.
- Verify Docker daemon access.

## General

Useful commands:

```bash
docker ps
docker images
kubectl get pods
kubectl get services
kubectl describe pod <pod-name>
kubectl logs <pod-name>
```
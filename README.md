# Helm Charts

Personal Helm chart repository for Kubernetes deployments.

## Charts

| Chart | Description | Version |
|-------|-------------|---------|
| [webapp](./webapp) | Flexible web application deployment | 0.1.0 |
| [azure-devops-agent](./azure-devops-agent) | Azure DevOps build agent | - |
| [image-puller](./image-puller) | Image puller utility | - |
| [cronjobs](./cronjobs) | Cronjob templates | - |

## Usage

```bash
# Add the repository
helm repo add raynosc https://raynosc.github.io/helm-charts

# Update helm repositories
helm repo update

# Install a chart
helm install my-release raynosc/<chart-name>

# Search for charts
helm search repo raynosc/

# Upgrade a release
helm upgrade my-release raynosc/<chart-name>

# Uninstall a release
helm uninstall my-release
```

## Available Charts

### webapp

A flexible Helm chart for deploying web applications on Kubernetes.

Features:
- Deployment with configurable replicas
- Service (ClusterIP, NodePort, LoadBalancer)
- Ingress support
- HorizontalPodAutoscaler (HPA)
- Persistent storage (NFS, PVC)
- Kong API Gateway integration
- Custom environment variables
- Health probes (liveness/readiness)
- Security contexts
- Node affinity and tolerations

### azure-devops-agent

Deploy Azure DevOps self-hosted agents on Kubernetes.

### image-puller

Utility chart for pre-pulling container images.

### cronjobs

Templates for cronjobs.

## Development

### Create a new chart

```bash
# Create a new chart
helm create my-chart

# Package a chart
helm package my-chart

# Update index
helm repo index .
```

### Validate charts

```bash
# Lint all charts
for chart in */; do
  helm lint "$chart"
done

# Template validation
helm template test-release <chart>
```

## Contributing

Contributions are welcome! Please submit a Pull Request.

## License

[Apache 2.0](./LICENSE)

## Maintainer

| Name | Email | GitHub |
|------|-------|--------|
| Rayneris Sanchez Capote | raynosc@email.com | @raynosc |
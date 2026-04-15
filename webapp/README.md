# webapp

A flexible Helm chart for deploying web applications on Kubernetes.

## TL;DR

```bash
helm install my-webapp raynosc/webapp
```

## Introduction

This chart deploys a web application on Kubernetes using Deployment, Service, and optionally Ingress, HorizontalPodAutoscaler, PersistentVolumeClaim, and Kong integration.

## Installation

```bash
helm repo add raynosc https://raynosc.github.io/helm-charts
helm install my-webapp raynosc/webapp
```

## Uninstalling the Chart

```bash
helm uninstall my-webapp
```

## Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `nameOverride` | Chart name override | `whoami` |
| `cluster` | Cluster name | `on-premise` |
| `environment` | Environment (dev, staging, prod) | `develop` |
| `team` | Team name | `devops` |
| `project` | Project name | `devsecops` |

### Deployment

| Parameter | Description | Default |
|-----------|-------------|---------|
| `deploy.replicaCount` | Number of replicas | `1` |
| `deploy.image.repository` | Image repository | `traefik/whoami` |
| `deploy.image.tag` | Image tag | `v1.6.1` |
| `deploy.image.imagePullPolicy` | Image pull policy | `IfNotPresent` |
| `deploy.image.ports` | Port configurations | `[{name: http, containerPort: 80, servicePort: 80}]` |
| `deploy.imagePullSecrets` | Image pull secrets | `[azure-container-registry]` |
| `deploy.envVars` | Environment variables | `{TZ: America/La_Paz}` |
| `deploy.resources` | Resource limits/requests | `{limits: {memory: 128Mi}, requests: {memory: 128Mi}}` |
| `deploy.revisionHistoryLimit` | Revision history limit | `5` |
| `deploy.strategy` | Deployment strategy | `RollingUpdate` |
| `deploy.dnsPolicy` | DNS policy | `ClusterFirst` |

### Health Probes

| Parameter | Description | Default |
|-----------|-------------|---------|
| `deploy.health.livenessProbe` | Liveness probe config | See values.yaml |
| `deploy.health.readinessProbe` | Readiness probe config | See values.yaml |

### Security

| Parameter | Description | Default |
|-----------|-------------|---------|
| `deploy.image.securityContext` | Container security context | `{}` |
| `deploy.securityContext` | Pod security context | `{}` |

### Autoscaling (HPA)

| Parameter | Description | Default |
|-----------|-------------|---------|
| `autoscaling.enabled` | Enable HPA | `false` |
| `autoscaling.minReplicas` | Minimum replicas | `1` |
| `autoscaling.maxReplicas` | Maximum replicas | `5` |
| `autoscaling.targetCPUUtilizationPercentage` | Target CPU % | `80` |
| `autoscaling.targetMemoryUtilizationPercentage` | Target memory % | `75` |

### Storage

| Parameter | Description | Default |
|-----------|-------------|---------|
| `storage.enabled` | Enable storage | `false` |
| `storage.persistentVolume.capacity` | PV capacity | `5Gi` |
| `storage.persistentVolume.nfs.server` | NFS server | `nil` |
| `storage.persistentVolume.nfs.path` | NFS path | `nil` |
| `storage.persistentVolumeClaim.storageClassName` | Storage class | `manual` |

### Networking

| Parameter | Description | Default |
|-----------|-------------|---------|
| `networking.service.type` | Service type | `ClusterIP` |
| `networking.ingress` | Ingress config | `[]` |
| `networking.kong.enabled` | Enable Kong | `false` |

### Init Containers

| Parameter | Description | Default |
|-----------|-------------|---------|
| `deploy.initContainers` | Init container definitions | `[]` |

### Volumes

| Parameter | Description | Default |
|-----------|-------------|---------|
| `deploy.volumes` | Volume definitions | `[]` |
| `deploy.volumeMounts` | Volume mount definitions | `[]` |

### Node Affinity

| Parameter | Description | Default |
|-----------|-------------|---------|
| `deploy.nodeSelector` | Node selector | `{}` |
| `deploy.tolerations` | Tolerations | `[]` |
| `deploy.affinity` | Affinity rules | `{}` |

## Values Examples

### Basic Deployment

```yaml
deploy:
  replicaCount: 2
  image:
    repository: myregistry/myapp
    tag: v1.0.0
```

### With Ingress

```yaml
networking:
  ingress:
    - name: my-ingress
      enabled: true
      hosts:
        - host: myapp.example.com
          paths:
            - path: /
              pathType: Prefix
```

### With HPA

```yaml
autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 80
```

### With NFS Storage

```yaml
storage:
  enabled: true
  persistentVolume:
    nfs:
      server: nfs-server.example.com
      path: /exports/app
```

### With Kong Integration

```yaml
networking:
  kong:
    enabled: true
    plugins:
      - name: basic-auth
        plugin: basicauth
```

### With Custom Environment Variables

```yaml
deploy:
  envVars:
    DATABASE_URL: postgres://user:pass@db:5432/app
    NODE_ENV: production
```

### With External Secrets

```yaml
deploy:
  extEnvVars:
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: password
```

### With Ingress and TLS

```yaml
networking:
  ingress:
    - name: my-app
      enabled: true
      annotations:
        cert-manager.io/cluster-issuer: letsencrypt-prod
      hosts:
        - host: myapp.example.com
          paths:
            - path: /
              pathType: Prefix
          tls:
            - secretName: myapp-tls
              hosts:
                - myapp.example.com
```

## Troubleshooting

### Check deployment status

```bash
kubectl get pods -l app.kubernetes.io/name=whoami
kubectl get svc whoami
kubectl describe deployment whoami
```

### View logs

```bash
kubectl logs -l app.kubernetes.io/name=whoami
```

### Rollback

```bash
kubectl rollout undo deployment/whoami
```

## Maintainers

| Name | Email | URL |
|------|------|-----|
| Rayneris Sanchez Capote | raynosc@email.com | https://github.com/raynosc |

## License

[Apache 2.0](./LICENSE)
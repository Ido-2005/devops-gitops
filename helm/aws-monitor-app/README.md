# AWS Monitoring Application - GitOps Helm Chart

## Overview

This directory contains the Helm chart used by ArgoCD
to deploy and manage the AWS Monitoring Application
across DEV, QA and PRD environments.

This chart represents the active deployment configuration
and is the source of truth for application deployments.

## Files

| File | Description |
|---|---|
| Chart.yaml | Helm chart metadata |
| values.yaml | Default application configuration |
| values-dev.yaml | DEV environment configuration |
| values-qa.yaml | QA environment configuration |
| values-prd.yaml | PRD environment configuration |
| templates/deployment.yaml | Kubernetes Deployment template |
| templates/service.yaml | Kubernetes Service template |
| .helmignore | Files excluded from Helm packaging |

## Environment Configuration

| Environment | Replicas | CPU Request | Memory Request | CPU Limit | Memory Limit |
|---|---:|---:|---:|---:|---:|
| DEV | 1 | 100m | 128Mi | 300m | 256Mi |
| QA | 1 | 100m | 128Mi | 500m | 512Mi |
| PRD | 2 | 200m | 256Mi | 500m | 512Mi |

## Application Configuration

- Docker image repository: ido2005/aws-monitor-app
- Application port: 5001
- Service type: ClusterIP
- AWS credentials: Existing Kubernetes Secret named aws-credentials

## Jenkins Integration

Jenkins automatically updates the application image tag
in values-dev.yaml after successfully building and
publishing a new Docker image.

QA and PRD image tags are managed through manual
version promotion.

## ArgoCD Integration

The ApplicationSet Git File Generator discovers
the environment configuration files.

Each generated application references this Helm chart
and its corresponding environment-specific values file.

ArgoCD renders the Helm templates and automatically
synchronizes the generated Kubernetes resources.

## Helm Validation

Run the following commands from the GitOps repository root:

```bash
helm lint ./helm/aws-monitor-app -f ./helm/aws-monitor-app/values-dev.yaml
helm lint ./helm/aws-monitor-app -f ./helm/aws-monitor-app/values-qa.yaml
helm lint ./helm/aws-monitor-app -f ./helm/aws-monitor-app/values-prd.yaml
```

## Render Kubernetes Manifests

```bash
helm template aws-monitor-dev ./helm/aws-monitor-app -f ./helm/aws-monitor-app/values-dev.yaml
```

## Security

AWS credentials are provided through existing
Kubernetes Secrets.

Sensitive credential values must not be stored
in Helm values files or committed to Git.

## Deployment Management

Application deployments are managed exclusively
through ArgoCD.

Manual Helm installations or upgrades should not
be performed against the active environments.

Configuration changes should be committed to Git
and synchronized automatically by ArgoCD.

The application repository contains a separate copy
of the Helm chart for development and validation.

Template changes must be coordinated between
the two repositories when necessary.

## Author

Ido Mounk
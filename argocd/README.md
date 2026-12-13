# ArgoCD ApplicationSet

## Overview

This directory contains the ArgoCD ApplicationSet configuration
used to manage the AWS Monitoring Application across three
Kubernetes environments.

## Files

| File | Description |
|---|---|
| applicationset.yaml | Defines the ApplicationSet and its Git File Generator |

## Git File Generator

The ApplicationSet uses a Git File Generator to discover
rendered Kubernetes manifests matching the following path:

```text
systems/*/*/*.yaml
```

The repository follows the structure:

```text
systems/<department>/<environment>/<application>.yaml
```

The ApplicationSet uses Go templates to extract information
from the discovered file paths and dynamically generate
ArgoCD applications.

| Application | Namespace | Source Path |
|---|---|---|
| aws-monitor-dev | dev | systems/monitoring/dev |
| aws-monitor-qa | qa | systems/monitoring/qa |
| aws-monitor-prd | prd | systems/monitoring/prd |

Each application references its corresponding rendered
Kubernetes manifest.

The Helm chart is maintained in the application repository.
Jenkins uses Helm to generate the DEV manifest and publishes
it to the GitOps repository.

ArgoCD consumes the rendered manifests directly instead of
rendering a Helm chart.

## Managed Kubernetes Resources

Each environment contains:

- Deployment
- Service
- ConfigMap

The Deployment also references an existing Kubernetes Secret
named aws-credentials.

The ConfigMap provides non-sensitive application configuration:

- APP_ENV
- AWS_REGION

## Synchronization Policy

The ApplicationSet enables:

- Automated synchronization.
- Self-healing.
- Automated pruning.
- Automatic namespace creation.

Git is the source of truth for the desired deployment configuration.

## Prerequisites

- A running Kubernetes cluster.
- ArgoCD installed in the argocd namespace.
- The ApplicationSet Custom Resource Definition.
- An existing aws-credentials Secret in each application namespace.

## Deployment

Apply the ApplicationSet on the remote K3s server:

```bash
sudo k3s kubectl apply -f https://raw.githubusercontent.com/Ido-2005/devops-gitops/main/argocd/applicationset.yaml
```

## Verification

```bash
sudo k3s kubectl get applicationsets -n argocd
sudo k3s kubectl get applications -n argocd
```

Verify the application source paths:

```bash
sudo k3s kubectl get applications -n argocd -o custom-columns='NAME:.metadata.name,SOURCE:.spec.source.path,SYNC:.status.sync.status,HEALTH:.status.health.status'
```

All three applications are expected to report:

- Sync Status: Synced
- Health Status: Healthy

## Generator Migration

The ApplicationSet evolved through three configurations:

1. List Generator.
2. Git File Generator using JSON environment configuration files.
3. Git File Generator using rendered Kubernetes manifests.

During the initial migration from the List Generator to
the Git File Generator, the generated applications and their
managed deployments were temporarily deleted and recreated.

The exact cause of the temporary deletion was not confirmed.

During the latest migration, the existing application names
were preserved to reduce the risk of unnecessary resource
deletion and recreation.

The updated configuration was validated using a server-side
dry run before being applied.

Following the migration, all three applications were verified
as Synced and Healthy, using the new source paths.

DEV was successfully deployed with image version 14,
and application functionality was verified.

## Security

AWS credential values are not stored in the ApplicationSet
or the GitOps repository.

Sensitive credentials are managed through Kubernetes Secrets.

Non-sensitive configuration is managed through ConfigMaps.

ArgoCD management access is provided through an SSH tunnel.

## Author

Ido Mounk
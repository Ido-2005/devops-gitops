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
environment configuration files matching the following path:

```text
environments/*/config.json
```

Each configuration file defines an environment name.

The generator automatically creates the following applications:

| Application | Namespace |
|---|---|
| aws-monitor-dev | dev |
| aws-monitor-qa | qa |
| aws-monitor-prd | prd |

Each application references the shared Helm chart and its
corresponding environment-specific values file.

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

All three applications are expected to report:

- Sync Status: Synced
- Health Status: Healthy

## Generator Migration

The original ApplicationSet used a List Generator.

It was subsequently migrated to a Git File Generator.

During the migration, the generated applications and their
managed deployments were temporarily deleted and recreated.

All three applications subsequently returned to a Synced
and Healthy state.

The exact cause of the temporary deletion was not confirmed.

Future generator migrations should be carefully planned to
avoid unnecessary application downtime.

## Security

AWS credential values are not stored in the ApplicationSet
or the GitOps repository.

ArgoCD management access is provided through an SSH tunnel.

## Author

Ido Mounk
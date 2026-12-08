# Environment Configuration

## Overview

This directory contains the environment configuration files
used by the ArgoCD ApplicationSet Git File Generator.

## Supported Environments

| Environment | Configuration File | Kubernetes Namespace |
|---|---|---|
| DEV | dev/config.json | dev |
| QA | qa/config.json | qa |
| PRD | prd/config.json | prd |

## Configuration Format

Each environment contains a JSON configuration file.

Example for the DEV environment:

```json
{
  "environment": "dev"
}
```

The environment parameter is used by the ApplicationSet
to dynamically configure:

- ArgoCD application name.
- Kubernetes namespace.
- Helm release name.
- Environment-specific Helm values file.

## Git File Generator

The ApplicationSet discovers configuration files using
the following path pattern:

```text
environments/*/config.json
```

This approach allows environment definitions to be
managed declaratively through Git.

## Environment Management

DEV is automatically updated by the Jenkins CI/CD pipeline.

QA and PRD are updated through manual version promotion.

Application image versions and resource configurations
are maintained in the corresponding Helm values files.

## Security

These JSON files contain environment identifiers only.

AWS credentials, passwords and authentication tokens
must not be stored in these configuration files.

## Important Notes

Removing an environment configuration file may cause
ArgoCD to delete the corresponding generated application
and its managed Kubernetes resources.

Environment configuration changes must be reviewed
carefully before being committed.

## Author

Ido Mounk
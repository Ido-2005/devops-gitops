# DevOps Final Project - GitOps Repository

## 1. Overview

This repository contains the GitOps configuration for the AWS Monitoring Application, developed as part of an End-to-End DevOps Final Project.

The repository serves as the source of truth for application deployments in Kubernetes.

ArgoCD continuously monitors this repository and automatically synchronizes the Kubernetes cluster with the desired configuration stored in Git.

The project supports three application environments:

- DEV - Development
- QA - Quality Assurance
- PRD - Production demonstration

---

## 2. Technologies Used

| Technology | Purpose |
|---|---|
| Git | Version control |
| GitHub | GitOps configuration repository |
| Jenkins | Continuous Integration and automated version updates |
| Docker Hub | Container image registry |
| Kubernetes | Container orchestration |
| K3s | Lightweight Kubernetes distribution |
| Helm | Kubernetes application templating |
| ArgoCD | GitOps-based Continuous Delivery |
| YAML | Declarative configuration |
| JSON | Environment discovery configuration |

---

## 3. GitOps Architecture

```text
Application Repository
         |
         | Push to DEV branch
         v
      Jenkins
         |
         +----------------------+
         |                      |
         v                      v
     Docker Hub          GitOps Repository
     Docker Image        Updated Image Tag
                                |
                                v
                             ArgoCD
                                |
                                v
                        Kubernetes Cluster
                                |
                +---------------+---------------+
                |               |               |
                v               v               v
               DEV             QA              PRD
```

Jenkins builds and publishes Docker images to Docker Hub.

After a successful build, Jenkins updates the DEV environment configuration in this repository.

ArgoCD detects the configuration change and automatically deploys the new image version to Kubernetes.

---

## 4. Repository Structure

```text
devops-gitops/
|
|-- README.md
|
|-- argocd/
|   |-- applicationset.yaml
|   |-- README.md
|
|-- environments/
|   |-- README.md
|   |-- dev/config.json
|   |-- qa/config.json
|   |-- prd/config.json
|
|-- helm/
    |-- aws-monitor-app/
        |-- Chart.yaml
        |-- values.yaml
        |-- values-dev.yaml
        |-- values-qa.yaml
        |-- values-prd.yaml
        |-- .helmignore
        |-- README.md
        |
        |-- templates/
            |-- deployment.yaml
            |-- service.yaml
```

| File | Description |
|---|---|
| applicationset.yaml | Generates ArgoCD applications for all environments |
| environments/*/config.json | Defines environment names for the Git file generator |
| Chart.yaml | Helm chart metadata |
| values.yaml | Default application configuration |
| values-dev.yaml | DEV environment configuration |
| values-qa.yaml | QA environment configuration |
| values-prd.yaml | PRD environment configuration |
| deployment.yaml | Reusable Kubernetes Deployment template |
| service.yaml | Reusable Kubernetes Service template |

---

## 5. GitOps Principles

This repository implements the following GitOps principles:

- Declarative infrastructure and application configuration.
- Git as the source of truth.
- Version-controlled deployment configuration.
- Automated synchronization.
- Continuous reconciliation.
- Environment-specific configuration.
- Traceable deployment changes.

Application deployments are managed by modifying the desired configuration in Git rather than manually editing Kubernetes resources.

---

## 6. Kubernetes Environments

The application is deployed to three separate Kubernetes namespaces.

| Environment | Namespace | Application Name | Replicas |
|---|---|---|---:|
| DEV | dev | aws-monitor-dev | 1 |
| QA | qa | aws-monitor-qa | 1 |
| PRD | prd | aws-monitor-prd | 2 |

Each environment has its own:

- Kubernetes Deployment
- Kubernetes Service
- Kubernetes Secret
- Helm values file
- Application image version
- CPU and memory configuration

The environments share a single remote K3s cluster running on AWS EC2.

---

## 7. Environment Resource Configuration

| Environment | CPU Request | Memory Request | CPU Limit | Memory Limit |
|---|---:|---:|---:|---:|
| DEV | 100m | 128Mi | 300m | 256Mi |
| QA | 100m | 128Mi | 500m | 512Mi |
| PRD | 200m | 256Mi | 500m | 512Mi |

Resource requests and limits are defined per application container.

The PRD environment uses two replicas to demonstrate horizontal replication.

Because the cluster contains only one node, these replicas do not provide node-level high availability.

---

## 8. Helm Chart

The Helm chart is located in:

```text
helm/aws-monitor-app/
```

The chart generates the Kubernetes Deployment and Service resources.

The following parameters are configurable:

- Application image repository
- Application image tag
- Replica count
- Container port
- Service port
- Service type
- Environment name
- Existing Kubernetes Secret
- CPU requests and limits
- Memory requests and limits

The application uses port 5001 and a ClusterIP Service.

### Helm Validation

Validate the DEV configuration:

```bash
helm lint ./helm/aws-monitor-app -f ./helm/aws-monitor-app/values-dev.yaml
```

Validate the QA configuration:

```bash
helm lint ./helm/aws-monitor-app -f ./helm/aws-monitor-app/values-qa.yaml
```

Validate the PRD configuration:

```bash
helm lint ./helm/aws-monitor-app -f ./helm/aws-monitor-app/values-prd.yaml
```

Render the DEV Kubernetes manifests:

```bash
helm template aws-monitor-dev ./helm/aws-monitor-app -f ./helm/aws-monitor-app/values-dev.yaml
```

The Helm chart in this repository is the deployment source used by ArgoCD.

The application repository also contains a copy of the Helm chart for development and documentation purposes.

Future template changes must be synchronized between the repositories when necessary.

---

## 9. ArgoCD ApplicationSet

The ApplicationSet configuration is located in:

```text
argocd/applicationset.yaml
```

The ApplicationSet uses a Git file generator that discovers environment configuration files from the main branch of this repository:

```text
environments/*/config.json
```

Each environment has its own JSON file:

| File | Content |
|---|---|
| environments/dev/config.json | `{"environment": "dev"}` |
| environments/qa/config.json | `{"environment": "qa"}` |
| environments/prd/config.json | `{"environment": "prd"}` |

The generator passes the `environment` parameter to the ApplicationSet template, which determines the application name, Helm release name, values file and destination namespace.

The original list generator was replaced with this Git file generator to support environment discovery directly from Git.

The ApplicationSet automatically generates:

- aws-monitor-dev
- aws-monitor-qa
- aws-monitor-prd

Each generated application references:

- This GitOps repository.
- The main branch.
- The shared Helm chart.
- Its environment-specific values file.
- Its destination Kubernetes namespace.

---

## 10. ArgoCD Synchronization Policy

The ApplicationSet enables the following synchronization features:

### Automated Sync

Automatically applies configuration changes detected in Git.

### Self-Healing

Reconciles managed Kubernetes resources when their live configuration differs from the desired configuration.

### Pruning

Removes managed Kubernetes resources that are no longer defined in the desired configuration.

### Namespace Creation

Allows ArgoCD to create destination namespaces when necessary.

The required AWS credentials must still be configured separately in each namespace.

---

## 11. ArgoCD Installation

ArgoCD was installed on the remote K3s cluster.

Create the ArgoCD namespace:

```bash
sudo k3s kubectl create namespace argocd
```

Install ArgoCD:

```bash
sudo k3s kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Verify the installation:

```bash
sudo k3s kubectl get pods -n argocd
```

Verify the required Custom Resource Definitions:

```bash
sudo k3s kubectl get crd | grep argoproj
```

During the initial installation, the ApplicationSet CRD was missing.

The issue was resolved by applying the ApplicationSet CRD separately using server-side apply.

The installed ArgoCD version during project implementation was v3.6.4.

```bash
sudo k3s kubectl apply --server-side -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.4/manifests/crds/applicationset-crd.yaml
```

The exact cause of the missing CRD was not confirmed.

---

## 12. ApplicationSet Deployment

After installing ArgoCD and preparing the application namespaces and secrets, apply the ApplicationSet:

```bash
sudo k3s kubectl apply -f https://raw.githubusercontent.com/Ido-2005/devops-gitops/main/argocd/applicationset.yaml
```

Verify the ApplicationSet:

```bash
sudo k3s kubectl get applicationsets -n argocd
```

Verify the generated applications:

```bash
sudo k3s kubectl get applications -n argocd
```

Expected application status:

```text
NAME              SYNC STATUS   HEALTH STATUS
aws-monitor-dev   Synced        Healthy
aws-monitor-prd   Synced        Healthy
aws-monitor-qa    Synced        Healthy
```

---

During the migration from the list generator to the Git file generator, the three Applications and their managed deployments were temporarily deleted and recreated. All three Applications subsequently returned to Synced and Healthy, with the expected replica counts. The exact cause of the temporary deletion was not confirmed. Generator changes should be reviewed carefully because they can affect managed workloads.

---

## 13. Jenkins Integration

Jenkins automatically updates this repository after successfully building and publishing an application image.

Before building the image, Jenkins runs Python syntax validation and a mock security scan in parallel. The mock scan does not perform actual vulnerability detection.

The pipeline performs the following actions:

1. Builds the Docker image.
2. Tags the image using the Jenkins build number.
3. Pushes the image to Docker Hub.
4. Clones the GitOps repository.
5. Updates the DEV environment image tag.
6. Commits the configuration change.
7. Pushes the change to the main branch.

The automatically updated file is:

```text
helm/aws-monitor-app/values-dev.yaml
```

Example configuration:

```yaml
image:
  tag: "8"
```

Example automated commit message:

```text
Deploy image 8 to DEV
```

Jenkins authenticates to GitHub using a fine-grained Personal Access Token stored in Jenkins Credentials.

Credential identifier:

```text
github-gitops-credentials
```

The token is restricted to this repository and has the permissions required to update its contents.

Authentication tokens are not stored in this repository.

---

## 14. Version Promotion Strategy

The project implements independent application versions for each environment.

```text
Docker Image
     |
     v
DEV - Automatic update by Jenkins
     |
     | Manual GitOps promotion
     v
QA
     |
     | Manual GitOps promotion
     v
PRD
```

### DEV Deployment

Jenkins automatically updates the DEV image tag after a successful pipeline execution.

### QA Promotion

To promote a version to QA, update:

```text
helm/aws-monitor-app/values-qa.yaml
```

Example:

```yaml
image:
  tag: "8"
```

Commit and push the configuration:

```bash
git pull --ff-only origin main
git add helm/aws-monitor-app/values-qa.yaml
git commit -m "Promote image version 8 to QA"
git push origin main
```

### PRD Promotion

To promote a version to PRD, update:

```text
helm/aws-monitor-app/values-prd.yaml
```

Example:

```yaml
image:
  tag: "8"
```

Commit and push the configuration:

```bash
git pull --ff-only origin main
git add helm/aws-monitor-app/values-prd.yaml
git commit -m "Promote image version 8 to PRD"
git push origin main
```

ArgoCD automatically synchronizes each environment after its configuration changes.

The version promotion workflow was successfully demonstrated using image version 8.

Version promotion is manual and does not include automated QA tests or formal approval gates.

---

## 15. AWS Credentials and Kubernetes Secrets

The application retrieves AWS resource information using read-only IAM credentials.

Each application namespace contains a Kubernetes Secret named:

```text
aws-credentials
```

The secret provides the following environment variables:

- AWS_ACCESS_KEY_ID
- AWS_SECRET_ACCESS_KEY

The Helm Deployment template references the existing secret.

The secret values are not included in the Helm chart or stored in Git.

The same read-only AWS identity is used across the three educational environments.

Verify that the required secrets exist:

```bash
sudo k3s kubectl get secret aws-credentials -n dev
sudo k3s kubectl get secret aws-credentials -n qa
sudo k3s kubectl get secret aws-credentials -n prd
```

---

## 16. Accessing ArgoCD

On the remote Ubuntu server, run:

```bash
sudo k3s kubectl port-forward svc/argocd-server -n argocd 8081:443
```

On the local machine, establish an SSH tunnel:

```bash
ssh -i ~/.ssh/devops-builder -L 8081:localhost:8081 -N ubuntu@BUILDER_PUBLIC_IP
```

Open ArgoCD in a web browser:

```text
https://localhost:8081
```

The port-forwarding session and SSH tunnel must remain active while accessing the ArgoCD interface.

ArgoCD is not publicly exposed through an AWS security group rule.

---

## 17. Deployment Verification

Verify ArgoCD applications:

```bash
sudo k3s kubectl get applications -n argocd
```

Verify DEV deployment:

```bash
sudo k3s kubectl get deployments -n dev -o wide
```

Verify QA deployment:

```bash
sudo k3s kubectl get deployments -n qa -o wide
```

Verify PRD deployment:

```bash
sudo k3s kubectl get deployments -n prd -o wide
```

Verify application pods:

```bash
sudo k3s kubectl get pods -n dev
sudo k3s kubectl get pods -n qa
sudo k3s kubectl get pods -n prd
```

The expected number of application replicas is:

- DEV: 1
- QA: 1
- PRD: 2

---

## 18. Application Access

On the remote Ubuntu server:

```bash
sudo k3s kubectl port-forward service/aws-monitor-dev-service -n dev 5001:5001
```

On the local machine:

```bash
ssh -i ~/.ssh/devops-builder -L 5001:localhost:5001 -N ubuntu@BUILDER_PUBLIC_IP
```

Open the application:

```text
http://localhost:5001
```

The application displays:

- EC2 Instances
- VPCs
- Load Balancers
- Account-owned AMIs

---

## 19. Deployment Rollback Strategy

Application versions are controlled through environment-specific Helm values files.

To roll back an environment, update its image tag to a previously validated version and commit the change to Git.

ArgoCD will reconcile the environment with the updated configuration.

For DEV, coordinate rollback with Jenkins to prevent a subsequent pipeline execution from automatically replacing the selected version.

This rollback strategy is supported by the configuration but was not separately tested during project implementation.

The previous manually installed Helm release metadata was removed after deployment management was transferred to ArgoCD.

ArgoCD is now responsible for managing the application deployments.

---

## 20. End-to-End Validation

The automated GitOps workflow was successfully demonstrated.

The validation included:

- Automatic Jenkins pipeline triggering.
- Docker image creation.
- Docker Hub image publishing.
- Automated GitOps repository updates.
- Automatic ArgoCD synchronization.
- Kubernetes deployment updates.
- Successful application access.
- Version promotion from DEV to QA.
- Version promotion from QA to PRD.

Image version 8 was successfully deployed across all three environments.

A subsequent Docker security improvement was automatically deployed to DEV using Jenkins build number 9.

Jenkins build number 11 successfully validated the parallel validation stages, image publication and automated DEV image tag update. After the Git file generator migration, all three applications recovered to Synced and Healthy.

Verified deployment snapshot after the migration:

| Environment | Image Tag | Ready Replicas |
|---|---:|---:|
| DEV | 11 | 1/1 |
| QA | 8 | 1/1 |
| PRD | 8 | 2/2 |

This is a historical verification snapshot, not a live status report.

All three ArgoCD applications were verified as Synced and Healthy.

The DEV image tag may continue to change as Jenkins processes additional commits.

The environment-specific values files represent the current desired deployment versions.

---

## 21. Security Considerations

The following security measures were implemented:

- AWS credentials excluded from Git.
- Kubernetes Secrets used for application authentication.
- Read-only IAM permissions for application monitoring.
- Jenkins Credentials used for GitHub authentication.
- Fine-grained GitHub access token.
- Separate Kubernetes namespaces.
- CPU and memory requests and limits.
- Internal ClusterIP Services.
- ArgoCD access through SSH tunneling.
- Version-controlled deployment configuration.

Kubernetes Secrets require appropriate access controls.

Additional encryption at rest and external secret management were not implemented.

---

## 22. Project Limitations

This GitOps environment was implemented for educational purposes.

The following limitations apply:

- All environments share a single Kubernetes cluster.
- The cluster contains one node.
- Jenkins and Kubernetes share the same EC2 instance.
- QA and PRD promotion is performed manually.
- Automated QA tests are not implemented.
- Formal production approval gates are not implemented.
- The same read-only AWS identity is used across all environments.
- External secret management is not implemented.
- High availability is not implemented.
- The Helm chart is maintained in two repositories.
- Jenkins updates Helm values in Git; ArgoCD renders the manifests rather than Jenkins publishing rendered manifests.
- Generator migration caused a temporary workload interruption; its exact cause was not confirmed.

A production implementation would require additional environment isolation, security controls, monitoring, automated testing and deployment approval mechanisms.

---

## 23. Related Repositories

### Application Repository

https://github.com/Ido-2005/containerized-app

### Terraform Repository

https://github.com/Ido-2005/devops-terraform

### Docker Hub Repository

https://hub.docker.com/r/ido2005/aws-monitor-app

---

## 24. Project Status

- [x] GitOps repository creation
- [x] Helm chart integration
- [x] DEV environment configuration
- [x] QA environment configuration
- [x] PRD environment configuration
- [x] ArgoCD installation
- [x] ApplicationSet configuration
- [x] Git file generator and environment discovery
- [x] Post-migration application health verification
- [x] Automated synchronization
- [x] Self-healing configuration
- [x] Automated pruning configuration
- [x] Jenkins GitOps integration
- [x] Parallel Jenkins validation stages
- [x] Automated DEV deployment
- [x] QA version promotion
- [x] PRD version promotion
- [x] Kubernetes deployment verification
- [x] Application functionality verification
- [x] GitOps documentation

---

## 25. Conclusion

This repository demonstrates GitOps-based Continuous Delivery using ArgoCD and Helm.

The integration between Jenkins, Docker Hub, GitHub and Kubernetes provides an automated and traceable application delivery workflow.

Application versions and environment configurations are managed declaratively through Git.

The complete automated deployment workflow was successfully implemented and validated.

---

## Author

Ido Mounk

End-to-End DevOps Final Project
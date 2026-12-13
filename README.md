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
| Trivy | Filesystem vulnerability and secret scanning |
| Pytest | Automated application testing |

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
     Docker Image        Rendered DEV YAML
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

After validation, image creation and publication, Jenkins renders the DEV manifests using Helm from the application repository and commits them to this repository.

ArgoCD detects the configuration change and automatically deploys the new image version to Kubernetes.

---

## 4. Repository Structure

```text
devops-gitops/
|-- README.md
|-- argocd/
|   |-- applicationset.yaml
|   |-- README.md
|-- systems/
    |-- monitoring/
        |-- dev/aws-monitor-app.yaml
        |-- qa/aws-monitor-app.yaml
        |-- prd/aws-monitor-app.yaml
```

| File | Description |
|---|---|
| argocd/applicationset.yaml | Generates ArgoCD applications for all environments |
| systems/monitoring/dev/aws-monitor-app.yaml | Rendered DEV manifests, automatically updated by Jenkins |
| systems/monitoring/qa/aws-monitor-app.yaml | Rendered QA manifests |
| systems/monitoring/prd/aws-monitor-app.yaml | Rendered PRD manifests |

The structure follows `systems/<department>/<environment>/<application>.yaml`. Each manifest file contains a ConfigMap, Service and Deployment. The Helm chart is maintained only in the application repository.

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
- Kubernetes ConfigMap
- Environment-specific Helm values file in the application repository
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

The single source of Helm templates is the application repository (`containerized-app`), under `helm/aws-monitor-app/`. The chart generates ConfigMap, Deployment and Service resources using default and environment-specific values.

Configurable parameters include image repository and tag, replicas, ports, Service type, environment name, AWS region, existing Secret name, and CPU and memory requests and limits.

The application uses port 5001 and a ClusterIP Service.

### Helm Validation

Run these commands from the application repository root:

```bash
helm lint ./helm/aws-monitor-app -f ./helm/aws-monitor-app/values-dev.yaml
helm lint ./helm/aws-monitor-app -f ./helm/aws-monitor-app/values-qa.yaml
helm lint ./helm/aws-monitor-app -f ./helm/aws-monitor-app/values-prd.yaml
```

Render the DEV manifests locally (example tag 14):

```bash
helm template aws-monitor-dev ./helm/aws-monitor-app -f ./helm/aws-monitor-app/values-dev.yaml --set-string image.tag=14
```

`helm template` renders YAML without installing resources into Kubernetes. Jenkins publishes the rendered DEV YAML to GitOps. ArgoCD reads the resulting manifests directly rather than rendering a Helm chart.

### ConfigMap

Each environment has a ConfigMap named `aws-monitor-<environment>-config`. It provides `APP_ENV` and `AWS_REGION` through the Deployment's `envFrom` configuration. The AWS region is `eu-north-1`. Sensitive AWS credentials remain in a separate Secret.

Image 14 reads `AWS_REGION` from the environment, with `eu-north-1` as a fallback. The older image 8 still uses the hardcoded region. ConfigMap environment variable changes require new pods to take effect.

---

## 9. ArgoCD ApplicationSet

The ApplicationSet configuration is located in `argocd/applicationset.yaml`.

The Git file generator discovers rendered YAML files from the main branch:

```text
systems/*/*/*.yaml
```

Go templating is enabled. The template uses the file path to determine the application name, source directory, included filename and destination namespace.

| Application | Source directory | Namespace |
|---|---|---|
| aws-monitor-dev | systems/monitoring/dev | dev |
| aws-monitor-qa | systems/monitoring/qa | qa |
| aws-monitor-prd | systems/monitoring/prd | prd |

Each application includes `aws-monitor-app.yaml` from its source directory and targets the local Kubernetes cluster. The existing application names were retained during migration to avoid unnecessary replacement.

The current naming template assumes one application per environment. Supporting multiple applications per environment would require unique names that also incorporate the application identity.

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

The subsequent migration from JSON discovery and Helm sources to rendered YAML discovery retained the existing application names. All three applications were verified as Synced and Healthy with the new source paths, and DEV application access was verified.

---

## 13. Jenkins Integration

Jenkins automatically updates this repository after successfully validating, building and publishing an application image.

The pipeline performs the following actions:

1. Checks out the application repository.
2. Runs Python syntax validation, Trivy filesystem scanning (HIGH and CRITICAL severity), and Pytest in parallel. The test uses Moto to mock AWS services.
3. Builds the Docker image and tags it with the Jenkins build number and `latest`.
4. Pushes both tags to Docker Hub.
5. Clones the GitOps repository.
6. Runs `helm template` using the chart and DEV values from the application repository, overriding the image tag with the build number.
7. Writes the rendered YAML to `systems/monitoring/dev/aws-monitor-app.yaml`.
8. Commits and pushes the configuration change to main if the file changed.

Example Deployment image reference:

```yaml
image: "ido2005/aws-monitor-app:14"
```

Example automated commit message:

```text
Deploy image 14 to DEV
```

Jenkins authenticates to GitHub using a fine-grained Personal Access Token stored in Jenkins Credentials under `github-gitops-credentials`. The token is restricted to this repository and has the permissions required to update its contents. Authentication tokens are not stored in Git.

Build 14 completed successfully, including Trivy, Pytest and the rendered manifest update (GitOps commit `e77a597`). Trivy reported zero vulnerability findings for the scanned requirements file at the configured severity levels. This is not a full container image scan.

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

Jenkins automatically renders and publishes the DEV manifest after a successful pipeline execution.

### QA Promotion

After validating a DEV image, render the QA configuration using the corresponding application source revision and QA values. The following PowerShell example assumes the local repositories are arranged as in the project workspace. Run it from the GitOps repository root. Tag 14 was successfully used to validate the promotion workflow.

```powershell
git pull --ff-only origin main
$chart = "../DOCKER/containerized-app/helm/aws-monitor-app"
helm template aws-monitor-qa $chart -f "$chart/values-qa.yaml" --set-string image.tag=14 | Set-Content -Encoding utf8 systems/monitoring/qa/aws-monitor-app.yaml
```

Check that Helm succeeded (`$LASTEXITCODE` is 0), then review the generated changes before committing:

```powershell
git diff -- systems/monitoring/qa/aws-monitor-app.yaml
git add systems/monitoring/qa/aws-monitor-app.yaml
git commit -m "Promote image version 14 to QA"
git push origin main
```

### PRD Promotion

After verifying QA, repeat the process using the same validated image tag and PRD values:

```powershell
git pull --ff-only origin main
$chart = "../DOCKER/containerized-app/helm/aws-monitor-app"
helm template aws-monitor-prd $chart -f "$chart/values-prd.yaml" --set-string image.tag=14 | Set-Content -Encoding utf8 systems/monitoring/prd/aws-monitor-app.yaml
```

Check Helm's exit code and review the diff before committing:

```powershell
git diff -- systems/monitoring/prd/aws-monitor-app.yaml
git add systems/monitoring/prd/aws-monitor-app.yaml
git commit -m "Promote image version 14 to PRD"
git push origin main
```

ArgoCD automatically synchronizes each environment after its configuration changes. Verify synchronization, pod readiness and application functionality before promoting further.

Version 8 was previously promoted across all three environments using the old GitOps structure.

The new rendered manifest promotion workflow was successfully validated using image version 14. Both QA and PRD returned HTTP 200 after deployment (one of two PRD pods tested).

There are no automated QA environment tests or formal approval gates.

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

The Helm Deployment template and rendered Deployment manifests reference the existing Secret through `envFrom`.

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

Application versions are controlled through the rendered environment-specific manifests stored in Git.

To roll back an environment, restore a previously validated manifest from Git history or regenerate it using the appropriate chart revision, environment values and image tag. Review and commit the change to Git.

ArgoCD will reconcile the environment with the updated configuration.

For DEV, coordinate rollback with Jenkins to prevent a subsequent pipeline execution from automatically replacing the selected version.

This rollback strategy is supported by the configuration but was not separately tested during project implementation.

The previous manually installed Helm release metadata was removed after deployment management was transferred to ArgoCD.

ArgoCD is now responsible for managing the application deployments.

---

## 20. End-to-End Validation

The automated GitOps workflow was successfully demonstrated, including automatic Jenkins triggering, image creation and publishing, GitOps updates, ArgoCD synchronization, Kubernetes deployment updates and application access.

Build 14 successfully executed Python syntax validation, Trivy filesystem scanning and Pytest, published the Docker image and committed rendered DEV manifests to GitOps.

The updated ApplicationSet was successfully applied and all three applications were verified as Synced and Healthy. The DEV ConfigMap and application access were verified.

Image version 14 was subsequently promoted from DEV to QA and PRD using the new rendered manifest workflow.

- QA promotion commit: 043ee25
- PRD promotion commit: 71df12f
- QA ready replicas: 1/1
- PRD ready replicas: 2/2
- QA HTTP response: 200
- PRD HTTP response: 200 (one of two pods tested)

All three ArgoCD applications were verified as Synced and Healthy after promotion. A hard refresh was requested for QA and PRD to accelerate Git change detection.

Jenkins builds 15 and 16 were subsequently triggered by application documentation changes and completed successfully.

### Latest Verified Deployment Versions

Verification snapshot (December 13, 2026):

| Environment | Deployment Image Tag |
|---|---:|
| DEV | 16 |
| QA | 14 |
| PRD | 14 |

This demonstrates that Jenkins automatically updates DEV without changing the independently managed QA and PRD versions.

This is a historical verification snapshot, not a live status report. HTTP functionality was verified for version 14, not separately for version 16.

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
- Automated tests against the deployed QA environment are not implemented; CI includes one mocked application test.
- Formal production approval gates are not implemented.
- The same read-only AWS identity is used across all environments.
- External secret management is not implemented.
- High availability is not implemented.
- Trivy scans the source filesystem, not the built container image.
- The ApplicationSet naming convention currently assumes one application per environment.
- The earlier list-to-JSON generator migration caused a temporary workload interruption; its exact cause was not confirmed.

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
- [x] Trivy filesystem scan
- [x] Pytest application test
- [x] ConfigMap integration
- [x] Jenkins-rendered manifests and updated ApplicationSet
- [x] Automated DEV deployment
- [x] QA version promotion (original workflow)
- [x] PRD version promotion (original workflow)
- [x] QA and PRD promotion using the rendered manifest workflow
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
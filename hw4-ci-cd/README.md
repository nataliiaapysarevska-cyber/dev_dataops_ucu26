# HW4 — CI/CD and GitOps

## Infrastructure

- Google Kubernetes Engine (GKE), provisioned with Terraform.
- GitHub Actions authentication via Workload Identity Federation.
- Docker Hub as a container registry.
- Kubernetes manifests managed with Kustomize.

## Task 3 — Blue/Green CI/CD

Workflow: [hw4-app.yml](../.github/workflows/hw4-app.yml)

- Run unit tests and build Docker images
- Deploy a new application version and verify readiness
- Switch traffic using a single Service
- Update Kubernetes manifests through an automated pull request

Successfully tested releases: v1 -> v2 -> v3

## Task 4 — Blue/Green with ArgoCD

Workflow: [hw4-argocd.yml](../.github/workflows/hw4-argocd.yml)

- GitHub Actions builds images and updates Kubernetes manifests
- ArgoCD automatically synchronizes changes from Git
- Sync Wave 0: deploy the new version and wait for readiness
- Sync Wave 1: update the Service selector

Successfully tested release v3 -> v4, reaching Healthy and Synced status

## Screenshots

### GitHub Actions CI/CD

![img_4.png](img/img_4.png)

### ArgoCD Blue/Green Deployment
![img_2.png](img/img_2.png)

![img_3.png](img/img_3.png)
# Argo CD GitOps deployment

This project demonstrates a simple GitOps deployment workflow using Argo CD
and Kustomize. Kubernetes deployment configuration is stored in Git, and Argo
CD continuously reconciles the cluster with the desired state.

## Repository structure

```text
argocd-install/
├── namespace.yaml       # Argo CD namespace
├── argocd-app.yaml      # Argo CD Application resource
└── README.md            # Argo CD installation and UI access

gitops-config/
├── base/
│   ├── deployment.yaml  # nginx Deployment, resources, readiness probe
│   ├── service.yaml     # ClusterIP Service
│   └── kustomization.yaml
└── overlays/
    ├── staging/         # 1 replica
    └── production/      # 3 replicas

GITOPS-DESIGN.md         # Access control and operating model
quick-start.md           # Step-by-step deployment guide
```

## What is deployed

- An nginx Deployment with resource requests and limits.
- An HTTP readiness probe.
- A ClusterIP Service.
- A staging overlay with one replica.
- A production overlay with three replicas.
- An Argo CD Application with automated sync, pruning, and self-healing.

## Quick start

See [quick-start.md](quick-start.md) for the complete setup procedure.

For Argo CD installation and UI access details, see
[argocd-install/README.md](argocd-install/README.md).

Before creating the Argo CD Application, update `repoURL` in
`argocd-install/argocd-app.yaml` to the Git repository containing the
`gitops-config` directory. If `gitops-config` is the repository root, keep the
application path as `overlays/production`; if it is a subdirectory, update the
path accordingly.

## Evidence

### Cluster
![Cluster](01-cluster-running.png)

### Kustomize
![Kustomize](02-kustomize.png)

### Deployment Status
![Deployment Status](03-deployment-status.png)

### Live Application
![Live Application](04-live-application.png)
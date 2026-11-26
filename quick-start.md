# Quick start

This guide deploys the production nginx overlay with Argo CD.

## Prerequisites

Install and configure:

- A running Kubernetes cluster.
- `kubectl` connected to the target cluster.
- Git.
- An accessible Git repository containing `gitops-config/`.

Check the cluster connection:

```sh
kubectl cluster-info
```

## 1. Publish the GitOps configuration

Commit and push the `gitops-config/` directory to a Git repository. The
repository root should contain:

```text
base/
overlays/staging/
overlays/production/
```

If the repository uses a different layout, update the `path` in the Argo CD
Application manifest to match it.

## 2. Configure the Argo CD Application

Edit `argocd-install/argocd-app.yaml` and replace:

```yaml
repoURL: https://github.com/your-org/gitops-config.git
```

with the actual Git repository URL. Keep `targetRevision: main` unless the
configuration uses another branch.

## 3. Install Argo CD

From the `argocd-install` directory, run:

```sh
kubectl apply -f namespace.yaml
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Wait for the Argo CD components to become ready:

```sh
kubectl wait --for=condition=Ready pods --all -n argocd --timeout=180s
```

## 4. Access the Argo CD UI

Forward the Argo CD server locally:

```sh
kubectl -n argocd port-forward svc/argocd-server 8080:443
```

Open [https://localhost:8080](https://localhost:8080).

The initial username is `admin`. Retrieve the initial password with the Argo
CD CLI:

```sh
argocd admin initial-password -n argocd
```

Change the generated password after the first login.

## 5. Create the Argo CD Application

In another terminal, from the repository root, run:

```sh
kubectl apply -f argocd-install/argocd-app.yaml
```

Argo CD will create the `sample-nginx` namespace and deploy the production
overlay with three nginx replicas.

## 6. Verify the deployment

Check the Argo CD Application:

```sh
kubectl get application sample-nginx-production -n argocd
```

Check the Kubernetes resources:

```sh
kubectl get deployment,pods,service -n sample-nginx
kubectl rollout status deployment/nginx -n sample-nginx
```

The Deployment should report three ready replicas and the Service should be a
`ClusterIP` service.

## 7. Test self-healing

Make a temporary change directly in the cluster:

```sh
kubectl scale deployment/nginx --replicas=1 -n sample-nginx
kubectl get deployment/nginx -n sample-nginx -w
```

Because self-healing is enabled, Argo CD should restore the desired replica
count of three. Permanent changes must be made in Git and merged through the
normal review process.

## Cleanup

Delete the Argo CD Application and its managed namespace:

```sh
kubectl delete application sample-nginx-production -n argocd
kubectl delete namespace sample-nginx
```

To remove Argo CD itself, follow the uninstall instructions for the version
installed in your cluster.

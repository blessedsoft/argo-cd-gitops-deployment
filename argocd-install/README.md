# Argo CD installation

These commands install Argo CD into the `argocd` namespace and expose its UI
locally through port forwarding.

```sh
kubectl apply -f namespace.yaml
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

kubectl -n argocd port-forward svc/argocd-server 8080:443
```

Open <https://localhost:8080> and accept the browser's local certificate warning.

Retrieve the initial admin password in a second terminal:

```sh
argocd admin initial-password -n argocd
```

The username is `admin`. After logging in, change the generated password.

Before applying `argocd-app.yaml`, replace `spec.source.repoURL` with the Git
repository that contains `base/` and `overlays/`. Then create the application:

```sh
kubectl apply -f argocd-app.yaml
```

The application targets the `overlays/production` Kustomize overlay.

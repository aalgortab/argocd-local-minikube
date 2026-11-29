# Local Minikube GitOps

`cluster-apps` manages itself and the Argo CD, Kueue, and Envoy Gateway
applications. Argo CD also manages the dashboard NodePort; the host proxy and
Minikube system components are outside this repository.

## Bootstrap

With Argo CD already installed on `dev-lab`:

```sh
kubectl --context dev-lab apply -f apps/cluster-apps.yaml
```

Push changes to `main` for automatic sync. Argo CD and `cluster-apps` self-heal
without pruning; Kueue syncs without either. Envoy Gateway self-heals and
prunes. Plan deletions explicitly, especially for Kueue resources.

Argo CD's manifest is pinned to an upstream commit but uses a mutable `latest`
image. This public repository controls the cluster: protect write access and
never commit secrets.

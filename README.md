# Local Minikube GitOps

The `cluster-apps` Argo CD application manages the Application manifests in
`apps/`, including itself. The `argocd` application manages Argo CD and the
NodePort service used by the local dashboard proxy. Kueue and Envoy Gateway
are installed from their upstream Helm charts.

The Argo CD installation manifest is pinned to the same upstream commit used
for the original installation. It currently references the mutable `latest`
Argo CD image; update the installation deliberately when choosing a release.
The host-side systemd socket and proxy are not managed by Kubernetes or this
repository. Minikube and Kubernetes system components are also outside its
scope.

## Bootstrap

For an existing Argo CD installation on the `dev-lab` context:

```sh
kubectl --context dev-lab apply -f apps/cluster-apps.yaml
```

Argo CD reads the public `main` branch, so changes must be pushed before the
cluster can see them. Automatic sync and self-healing are enabled for the new
applications; automatic pruning is disabled for them. The imported Kueue and
Envoy Gateway policies are unchanged: Envoy Gateway has automatic pruning and
self-healing enabled, while Kueue has automatic sync without either.
Removing a manifest does not automatically delete a child Application or the
new apps' resources. Plan deletions explicitly, especially for Kueue resources
that require their controller for cleanup.

This repository controls cluster applications using the default Argo CD
project; anyone who can modify its `main` branch can affect the cluster. Never
commit credentials or other secrets to this public repository.

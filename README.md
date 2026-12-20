# KubernetesSubmissionsManifests

GitOps manifests for the [DevOps with Kubernetes (2026)](https://courses.mooc.fi/org/uh-cs/courses/devops-with-kubernetes-2026) course project.

Application source lives in [KubernetesSubmissions](https://github.com/joonarafael/KubernetesSubmissions). GitHub Actions in that repository publish images and write the new tags into the overlay `kustomization.yaml` files here. ArgoCD applies this repository.

- `overlays/staging` — every project commit to `master` of the code repository
- `overlays/production` — every tagged commit of the code repository

Build an environment from this repository root with:

```bash
kubectl apply -k overlays/staging
kubectl apply -k overlays/production
```

Postgres secrets stay outside ArgoCD and are applied from the code repository:

```bash
kubectl apply -n staging -f todo_backend/manifests/secret.yaml
kubectl apply -n production -f todo_backend/manifests/secret.yaml
```

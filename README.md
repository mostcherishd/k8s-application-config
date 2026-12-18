# k8s-application-config

GitOps deployment of a Go e-commerce application to Kubernetes (AWS EKS) using **ArgoCD**, **Sealed Secrets** and **Stakater Reloader**.

This repository is the single source of truth for the application's Kubernetes configuration. ArgoCD watches it and keeps the cluster in sync with whatever is committed here.

## Architecture

```
 git push ──► GitHub (this repo) ──► ArgoCD (watches appmanifest/)
                                          │  auto-sync, self-heal, prune
                                          ▼
                     EKS cluster ── namespace: abayomi
                     ├── ConfigMap   k8secommerce-config   (sync-wave 1)
                     ├── SealedSecret → Secret k8secommerce-secret
                     ├── Deployment  k8secommerce  (2 replicas)
                     └── Service     k8secommerce  (port 80 → 8080)
```

## Repository structure

| Path | Purpose |
|------|---------|
| `application.yaml` | ArgoCD `Application`: points ArgoCD at `appmanifest/` and enables automated sync |
| `appmanifest/deployment.yaml` | Deployment: 2 replicas, health probes, resource requests and limits |
| `appmanifest/service.yaml` | Service: exposes port 80 and forwards to container port 8080 |
| `appmanifest/configmap.yaml` | Non-secret app settings (port, environment, store name, promo banner, currency, session TTL) |
| `appmanifest/sealed-secret.yaml` | Encrypted app credentials, safe to commit to Git |

## Key features

- **GitOps with ArgoCD**: automated sync with `selfHeal: true` (manual changes in the cluster are reverted to match Git) and `prune: true` (resources deleted from Git are deleted from the cluster). `CreateNamespace=true` creates the target namespace if it does not exist.
- **Sync waves**: the ConfigMap is applied in wave 1, so configuration exists before the app that depends on it.
- **Health checks**: readiness and liveness HTTP probes on `/healthz:8080`, so traffic only goes to ready pods and unhealthy pods are restarted.
- **Resource management**: CPU requests and limits of 100m / 250m, and memory requests and limits of 64Mi / 128Mi.
- **Secrets management**: credentials are encrypted with Bitnami Sealed Secrets. Only the controller in the cluster can decrypt them, so no plain-text secrets are stored in Git.
- **Configuration from environment**: all ConfigMap and Secret keys are loaded into the container with `envFrom`.
- **Automatic rollouts on config change**: the Deployment is annotated for Stakater Reloader, so pods restart automatically when their ConfigMap or Secret changes.

## How to deploy

Prerequisites: `kubectl` access to the cluster, with ArgoCD and the Sealed Secrets controller installed.

```bash
aws eks update-kubeconfig --name <cluster-name> --region <region>

kubectl apply -f application.yaml

kubectl get applications -n argocd
kubectl get all -n abayomi
```

After this, every change pushed to `appmanifest/` is deployed automatically.

### Creating or rotating the sealed secret

```bash
kubectl create secret generic k8secommerce-secret -n abayomi \
  --from-literal=APP_USERNAME=<user> \
  --from-literal=APP_PASSWORD=<password> \
  --from-literal=SESSION_SECRET=<secret> \
  --dry-run=client -o yaml \
| kubeseal --format yaml > appmanifest/sealed-secret.yaml
```

### Verifying

```bash
kubectl rollout status deployment/k8secommerce -n abayomi
kubectl get pods -n abayomi
kubectl port-forward svc/k8secommerce 8080:80 -n abayomi
```

Then open http://localhost:8080.

## Tools

Kubernetes, AWS EKS, ArgoCD, Bitnami Sealed Secrets, Stakater Reloader, kubectl, YAML

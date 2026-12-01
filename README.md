# ask-the-docs-k8s

**Helm chart + Kubernetes deployment for a production RAG stack** (Ask the Docs: Next.js web + FastAPI API). Runs on any Kubernetes (k3s, EKS, GKE, AKS) behind an Ingress, with autoscaling, health probes and disruption budgets.

The images come from the [`ask-the-docs`](https://github.com/joshbarros/ask-the-docs) CI pipeline (GHCR). This repo is the **deploy layer**: how you actually run the system reliably.

## What's in the box
- Deployments for **web** and **api** with `requests/limits`, **readiness + liveness** probes
- **HorizontalPodAutoscaler** (CPU) per service
- **PodDisruptionBudget** (minAvailable 1) so rolling updates/node drains don't take you down
- **Ingress** (Traefik class by default; swap `ingressClassName` for nginx)
- Secret-based API key injection (`envFrom secretRef`)
- CI that runs `helm lint`, `helm template` and **kubeconform -strict**

## Why it exists
Most RAG demos stop at `docker run`. Real teams run on Kubernetes with probes, rolling updates, autoscaling and disruption budgets. This chart shows that the app is **operationally deployable**, not just runnable.

## Quick start

```bash
# 1) secret with the model key
kubectl create namespace ask-the-docs
kubectl -n ask-the-docs create secret generic ask-the-docs-secrets \
  --from-literal=OPENROUTER_API_KEY=sk-or-...

# 2) install (pin tags to the ask-the-docs image SHAs)
helm upgrade --install ask ./helm/ask-the-docs -n ask-the-docs \
  --set services.web.tag=<sha> --set services.api.tag=<sha>

# 3) watch
kubectl -n ask-the-docs rollout status deploy/ask-the-docs-web
kubectl -n ask-the-docs get hpa,pdb,pods
```

## k3s on a single VPS (cheap, real K8s)

```bash
curl -sfL https://get.k3s.io | sh -                       # k3s with Traefik
# k3s ships Traefik; point DNS ask.example.com -> the VPS, then install the chart.
```

## Config (values.yaml)
| key | meaning |
|---|---|
| `services.web/api.image` + `.tag` | images from GHCR (pin to the ask-the-docs SHA) |
| `services.*.env` | non-secret env (model, chunking, etc.) |
| `seedSecretName` | secret injected via `envFrom` (holds `OPENROUTER_API_KEY`) |
| `ingress.host` / `className` / `tls` | Traefik (default) or nginx |
| `hpa.min/max/targetCPU` | autoscaling policy |
| `imagePullSecrets` | for private GHCR images |

## Verification
CI runs on every push:
`helm lint` → `helm template` → `kubeconform -strict`.

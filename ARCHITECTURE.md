# Architecture

```mermaid
flowchart TB
    U[User] -->|HTTPS| T[Traefik Ingress]
    T -->|/| WS[Service: ask-the-docs-web]
    WS --> W[Deployment: web x2]
    W -->|API_URL| AS[Service: ask-the-docs-api]
    AS --> A[Deployment: api x2]
    A -->|injected via secret| K[(OPENROUTER_API_KEY)]
    A --> V[(in-memory hybrid index<br/>BM25 + embeddings + RRF)]
    H[HPA cpu 70%] -.scales.-> W
    H -.scales.-> A
    P[PDB minAvailable 1] -.protects.-> W
    P -.protects.-> A
```

## Components
| resource | count | purpose |
|---|---|---|
| Deployment (web, api) | 2 | run the images from ask-the-docs CI |
| Service (ClusterIP) | 2 | stable in-cluster DNS |
| Ingress | 1 | TLS + host routing via Traefik |
| HPA | 2 | CPU-based autoscaling 2→6 |
| PDB | 2 | keep 1 pod up during disruptions |
| Secret (external) | 1 | injects `OPENROUTER_API_KEY` |

## Key decisions
- **Pin image tags to SHAs** — `latest` is a footgun in production.
- **Probes on `/health` (api) and `/` (web)** — readiness gates traffic; liveness restarts bad pods.
- **HPA by CPU** — the API is CPU-bound on retrieval/reranking; CPU is a good first signal.
- **PDB minAvailable 1** — rolling updates and node drains never take the service fully down.
- **Secret via envFrom** — the key never lives in values.yaml or the chart.
- **Chart is ingress-agnostic** — Traefik by default, nginx by changing `ingressClassName`.

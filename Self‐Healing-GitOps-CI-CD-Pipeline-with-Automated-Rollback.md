# Self-Healing GitOps CI/CD Pipeline — Project Wiki

## Overview

This project implements a complete, production-style CI/CD pipeline that deploys automatically, monitors real traffic during rollout, and rolls back on its own when a release is broken — without human intervention.

It was built incrementally, one layer at a time, with each layer tested and verified working before moving to the next.

## Architecture
Code push
↓
GitHub Actions (CI)
→ runs unit tests
→ builds Docker image
→ pushes to GitHub Container Registry (GHCR), tagged with commit SHA
↓
Argo CD (GitOps CD)
→ watches the k8s/ folder in this repo
→ automatically syncs any manifest change to the cluster
→ selfHeal: true — reverts any manual cluster drift back to match Git
↓
Argo Rollouts (Progressive Delivery)
→ deploys new versions as a canary, not an instant swap
→ steps: 20% traffic → automated analysis → 50% traffic → 30s pause → 100%
↓
Prometheus (Metrics)
→ scrapes /metrics from every pod every 15s
→ tracks http_requests_total and http_request_duration_seconds
→ labels each pod with its Argo Rollouts revision hash
↓
AnalysisTemplate (Automated Decision-Making)
→ during the canary phase, queries Prometheus for the CANARY POD'S
error rate specifically (not the whole fleet)
→ if error rate exceeds 10% even once, the rollout aborts automatically
→ traffic reverts fully to the last known-good stable version
↓
Grafana (Observability)
→ dashboard: request rate by status, error rate %, p95 latency, healthy pod count


## Tech Stack

| Layer | Tool |
|---|---|
| App | Node.js / Express |
| Containers | Docker (multi-stage build, non-root user) |
| Local cluster | kind (Kubernetes in Docker) |
| CI | GitHub Actions |
| Registry | GitHub Container Registry (GHCR) |
| CD | Argo CD |
| Progressive delivery | Argo Rollouts |
| Metrics | Prometheus (via kube-prometheus-stack) |
| Dashboards | Grafana |

## Repo Structure

├── server.js # Express app: /health, /, /metrics
├── Dockerfile # Multi-stage build, non-root user, HEALTHCHECK
├── test/server.test.js # Unit tests (Node's built-in test runner)
├── .github/workflows/ci.yml # CI: test → build → push to GHCR
└── k8s/
├── rollout.yaml # Argo Rollouts canary strategy (replaces Deployment)
├── service.yaml # ClusterIP service, named "http" port
├── servicemonitor.yaml # Tells Prometheus what to scrape + relabels
│ rollouts-pod-template-hash for canary-specific queries
├── analysistemplate.yaml # The automated rollback logic (Prometheus query)
└── argocd-app.yaml # Argo CD Application — the GitOps entry point


## How a Deployment Actually Works, End to End

1. Code (or just a config value like `FAIL_RATE`) changes and gets committed.
2. Push to `main` triggers `.github/workflows/ci.yml`.
3. CI runs `npm test`. If tests fail, nothing else happens — no image gets built.
4. CI builds the Docker image and pushes it to `ghcr.io/<username>/devops-cicd-app`, tagged with both `latest` and the commit SHA.
5. If `k8s/rollout.yaml` was updated to reference the new image tag, Argo CD detects the diff between Git and the live cluster state.
6. Argo CD applies the change. Since the resource is a `Rollout` (not a plain `Deployment`), Argo Rollouts takes over the actual rollout mechanics.
7. Argo Rollouts creates a new "canary" ReplicaSet at low scale (enough for 20% of total traffic) while keeping the "stable" ReplicaSet running at full scale minus the canary's share.
8. The `analysis` step runs: an `AnalysisRun` resource is created, which queries Prometheus every 15 seconds, 5 times, checking whether the canary's specific error rate stays under 10%.
9. **If it fails even once:** the Rollout aborts. The canary ReplicaSet scales to zero. The stable ReplicaSet remains fully in place. Nobody's traffic was meaningfully affected.
10. **If it passes:** the Rollout proceeds — 50% traffic, a 30-second pause, then full promotion to 100%, and the new version becomes the new "stable."

## The Central Bug (and why it matters)

The first version of the `AnalysisTemplate`'s Prometheus query looked like this:

```promql
sum(rate(http_requests_total{job="devops-cicd-app", status=~"5.."}[1m]))
/
sum(rate(http_requests_total{job="devops-cicd-app"}[1m]))
```

This measures the error rate across **every pod matching the job label** — both the stable version and the canary combined. During testing, a deliberately broken canary (80% failure rate on its own) was diluted by 3 healthy stable pods, bringing the *combined* fleet error rate down to roughly 5–6% — under the 10% threshold. **The broken version passed analysis and got promoted to production.**

Worse: when the situation reversed (3 broken "stable" pods, 1 healthy canary attempting to fix things), the same untargeted query caused the system to see a high *overall* error rate and incorrectly abort the healthy canary — actively defending the broken version instead of replacing it.

### The Fix

Three coordinated changes were needed to scope the query correctly:

1. **ServiceMonitor relabeling** — added a `relabelings` rule so Prometheus captures each pod's `rollouts-pod-template-hash` label (Argo Rollouts' internal revision identifier) as a queryable Prometheus label:
```yaml
relabelings:
  - sourceLabels: [__meta_kubernetes_pod_label_rollouts_pod_template_hash]
    targetLabel: rollouts_pod_template_hash
```

2. **Rollout args** — used Argo Rollouts' built-in `podTemplateHashValue: Latest` mechanism to automatically pass the *current canary's* specific hash into the analysis:
```yaml
- analysis:
    templates:
      - templateName: error-rate-check
    args:
      - name: canary-hash
        valueFrom:
          podTemplateHashValue: Latest
```

3. **AnalysisTemplate query** — filtered the Prometheus query using that exact hash, so it only ever measures the pods currently being tested:
```promql
sum(rate(http_requests_total{job="devops-cicd-app", status=~"5..", rollouts_pod_template_hash="{{args.canary-hash}}"}[1m]))
/
sum(rate(http_requests_total{job="devops-cicd-app", rollouts_pod_template_hash="{{args.canary-hash}}"}[1m]))
```

After this fix, redeploying the exact same broken version was caught within 3 analysis cycles (~45 seconds) and rolled back automatically, with the stable version completely unaffected.

**Lesson:** in canary analysis, the query has to isolate exactly the population you're testing. An aggregate metric can hide a real problem or falsely blame a healthy release, depending on which side currently holds the majority of pods.

## Local Setup

```bash
# 1. App
npm install && npm test
docker build -t devops-cicd-app:v1 .

# 2. Cluster
kind create cluster --name devops-project
kind load docker-image devops-cicd-app:v1 --name devops-project

# 3. Argo CD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml --server-side

# 4. Argo Rollouts
kubectl create namespace argo-rollouts
kubectl apply -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml

# 5. Prometheus + Grafana
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
kubectl create namespace monitoring
helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false

# 6. Apply the app's manifests directly (one-time — Argo CD takes over afterward)
kubectl apply -f k8s/argocd-app.yaml

# 7. Watch a rollout live
kubectl argo rollouts get rollout devops-cicd-app --watch
```

## Simulating a Bad Deploy (for testing rollback)

The app exposes a `FAIL_RATE` environment variable (0.0–1.0) that controls what fraction of requests to `/` return a 500 error. `/health` always returns 200 regardless — deliberately, to demonstrate that liveness/readiness probes alone don't catch business-logic failures; real traffic-based analysis is required.

```yaml
env:
  - name: FAIL_RATE
    value: "0.8"   # 80% of requests to "/" will fail
```

Deploy this via the normal GitOps flow (edit `k8s/rollout.yaml`, commit, push) and watch `kubectl argo rollouts get rollout devops-cicd-app --watch` — the canary should be caught and rolled back automatically within about a minute, with zero manual commands.

## Future Improvements

- Move image builds to reference GHCR directly instead of `kind load docker-image` (currently local-only for development)
- Add Slack/webhook notifications on automated rollback
- Deploy to a real cloud cluster (EKS/GKE) instead of local `kind`
- Add a second AnalysisTemplate metric (e.g. p95 latency) alongside error rate









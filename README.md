# Online Boutique: From CI/CD to GitOps

Pulse internship project. Four Online Boutique services (`frontend`, `productcatalogservice`, `currencyservice`, `cartservice`) plus `redis-cart`, running on Minikube (Azure Ubuntu VM) and deployed by Argo CD using Helm.

## Architecture

![CI/CD and GitOps architecture](architecture.png)

1. A push to the application repository triggers Jenkins.
2. Jenkins runs tests, SonarQube analysis, the quality gate, the image build and a Trivy scan.
3. Images are pushed to Docker Hub (`mohammed102003/<service>:<tag>`).
4. The new tag is committed to the GitOps repository.
5. Argo CD syncs the Helm chart to the `boutique` namespace.

## Repositories

- Application and CI: [CI-CD-Project-Pulse-Internship](https://github.com/mohammedhamdy102003/CI-CD-Project-Pulse-Internship)
- GitOps: [boutique-ci-cd-gitops](https://github.com/mohammedhamdy102003/boutique-ci-cd-gitops)

## Argo CD Application

| Setting | Value |
|---|---|
| Application | `boutique` (namespace `argocd`) |
| Chart path | `charts/boutique` |
| Target revision | `main` |
| Destination namespace | `boutique` |
| Sync policy | Automated, `prune: true`, `selfHeal: true` |

## Release Evidence

### 1. Baseline

The application is `Synced` and `Healthy`, and all five deployments are ready.

![Before drift](Online-Boutique-GitOps-Evidence/01-before-drift.PNG)

### 2. Self-Heal

The frontend is scaled manually to 2 replicas. Argo CD restores the value declared in Git (1 replica).

```bash
kubectl scale deployment frontend -n boutique --replicas=2
```

![Self-heal verified](Online-Boutique-GitOps-Evidence/02-self-heal-verified.PNG)

### 3. Drift Detection

With `selfHeal` temporarily disabled, the same manual change stays in the cluster (2/2) and the application is reported `OutOfSync`.

![Drift detected](Online-Boutique-GitOps-Evidence/03-drift-detected.PNG)

Re-enabling `selfHeal` returns the frontend to 1 replica and the application to `Synced` / `Healthy`.

```bash
kubectl patch application boutique -n argocd --type merge \
  -p '{"spec":{"syncPolicy":{"automated":{"selfHeal":true}}}}'
```

![Self-heal restored](Online-Boutique-GitOps-Evidence/04-self-heal-restored.PNG)

### 4. Safe Prune

A test ConfigMap (`prune-demo`) is added through Git and synced by Argo CD.

![Prune resource created](Online-Boutique-GitOps-Evidence/05-prune-resource-created.PNG)

After it is removed from Git, Argo CD deletes it from the cluster. The application stays `Synced` / `Healthy`.

![Safe prune verified](Online-Boutique-GitOps-Evidence/06-safe-prune-verified.PNG)

### 5. Failed Release

An intentionally invalid Deployment (selector does not match the pod labels) is committed. Kubernetes rejects it, the sync fails and retries, and the application is `OutOfSync`. The running services stay `Healthy`.

![Failed release](Online-Boutique-GitOps-Evidence/07-failed-release.PNG)

### 6. Revert

The bad commit is reverted in Git, and the application returns to `Synced` / `Healthy` with all pods running.

```bash
git revert HEAD
git push origin main
```

![Release reverted](Online-Boutique-GitOps-Evidence/08-release-reverted.PNG)

## Traceable Git Changes

| Commit | Change |
|---|---|
| `d5db6e8` | Add Boutique Helm chart and Argo CD application |
| `bfe09d0` | Release `cartservice` `ddb2fbf` |
| `cb6b2a5` | Release `currencyservice` `ddb2fbf` |
| `0de7533` | Release `frontend` `ddb2fbf` |
| `6fb77e4` | Release `productcatalogservice` `ddb2fbf` |
| `cc53982` | Add `prune-demo` ConfigMap |
| `3fdd0f8` | Remove `prune-demo` (prune) |
| `daf039d` | Add invalid Deployment (failed release) |
| `bf97e59` | Revert the failed release |

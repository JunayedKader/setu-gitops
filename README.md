# setu-gitops

What runs where for [Setu](https://github.com/JunayedKader/Setu), an e-commerce app on Kubernetes (k3s). Argo CD runs
inside the cluster, reads this repo and makes the cluster match it (GitOps).

## How a new version gets here

1. **Staging, automatic:** after a merge to `main`, Setu's CI builds the image and commits its version here.
2. Argo CD deploys it: secrets, database migration, app, then a smoke test.
3. **Production, by pull request:** the workflow **Promote staging to prod** opens a PR with staging's version.
   Merging it deploys the same image to production.

**Rollback:** `git revert` the deploy commit. Database migrations are not undone, so check those first.

## What is in this repo

| Path | Content |
|---|---|
| `apps/` | One Argo CD `Application` per file. A root Application watches this folder. |
| `paused/` | Apps that are switched off. Argo CD doesn't read this folder. |
| `platform/` | Cluster settings: namespaces, the local certificate authority, the gateway's certificate, Grafana's sealed password |
| `envs/<env>/sealed/` | Each environment's secrets, encrypted with Sealed Secrets |
| `sealed-secrets-cert.pem` | The public certificate used to encrypt them |
| `.github/workflows/promote.yml` | Opens the promotion PR |

Adding a file to `apps/` installs an app. Deleting one only stops Argo CD from managing it: what it installed keeps
running, so a database can't disappear by accident.

### Production is paused

Both production files are in `paused/` while monitoring is being built (Setu Phase 16), because the servers are too
small to run everything at once. The promotion workflow fails on purpose until they are back. To switch production on:

```bash
git mv paused/setu-prod.yaml paused/setu-data-prod.yaml apps/
```

Do it on a branch and merge the pull request, then promote staging's version. On a cluster where production is already
running, this pause would not stop it.

## Secrets

No secret is stored in plain text. Only the controller inside the cluster can decrypt them, and each one works only
under its own name and namespace. They are made with `make seal ENV=<env>` in the Setu repo.

## New server

The hostnames contain the server's IP address. Change it in `apps/setu-staging.yaml`, `setu-prod.yaml` (in `apps/`,
or in `paused/` while production is off) and `platform/cert-manager/gateway-certificate.yaml`. The full steps are in Setu's
[runbook](https://github.com/JunayedKader/Setu/blob/main/docs/runbook.md).

# setu-gitops

What runs where for [Setu](https://github.com/JunayedKader/Setu). Argo CD, running in the k3s cluster, reads this
repo and makes the cluster match it (GitOps). A commit here is a deploy; `git revert` is a rollback.

- `apps/`: one Argo CD `Application` per file. The root Application (installed with Argo CD by `make argocd` in
  the Setu repo) watches this folder, so adding a file installs an app and deleting it removes the app.
- `platform/`: cluster-wide settings of our own (the local certificate authority and the gateway's certificate).
- `envs/<env>/sealed/`: the secrets of each environment, as Sealed Secrets.
- `sealed-secrets-cert.pem`: the cluster's PUBLIC sealing certificate. Anyone may use it to encrypt a secret for
  this cluster; only the controller inside the cluster can decrypt.

Nothing secret is stored here in plain text. Secrets are committed only as Sealed Secrets (made with `make seal
ENV=<env>` in the Setu repo), and each one unlocks only under its own name and namespace.

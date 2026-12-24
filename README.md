# setu-gitops

What runs where for [Setu](https://github.com/JunayedKader/Setu). Argo CD, running in the k3s cluster, reads this
repo and makes the cluster match it (GitOps). A commit here is a deploy; `git revert` is a rollback.

- `apps/`: one Argo CD `Application` per file. The root Application (installed with Argo CD by `make argocd` in
  the Setu repo) watches this folder, so adding a file installs an app and deleting it removes the app.

Nothing secret is stored here in plain text: secrets are committed only as Sealed Secrets, which only the
cluster can decrypt.

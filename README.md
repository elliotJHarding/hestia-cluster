# hestia-cluster

The GitOps repository for Hestia on the MicroK8s cluster (162.244.31.253). ArgoCD syncs `main`. Do not change the cluster with `kubectl`: ArgoCD reverts it.

## Layout

| Path | What it holds |
|---|---|
| `argocd/root.yaml` | The root Application. It is the only file applied by hand. |
| `argocd/apps/` | The AppProject `hestia`, the Applications `hestia`, `registry` and `sealed-secrets` (Helm chart, in `kube-system`). |
| `hestia/` | Everything in the namespace `hestia`: `hestia-server`, `hestia-web`, `meals-client-web`, the Ingress, the Issuer, RBAC and the sealed secrets. |
| `platform/registry/` | The certificate of the registry (`registry.elliotharding.dev:32000`), and a monthly restart so that the registry loads the renewed certificate. |
| `.github/actions/set-image/` | The action that app CI uses to commit a new image tag. |

## Deploys

1. CI in `hestia-server` or `hestia-app` builds an image tagged with the commit SHA.
2. CI runs `set-image`, which commits the new tag here. It uses the repository secret `CLUSTER_DEPLOY_KEY`.
3. ArgoCD sees the commit and deploys it.

To roll back, revert the tag commit.

## Secrets

Secrets are SealedSecrets. Only the controller in the cluster can decrypt them. To change a value, seal a new Secret:

```
kubectl create secret generic hestia-server -n hestia --from-literal=KEY=value --dry-run=client -o yaml \
  | kubeseal --controller-namespace kube-system --controller-name sealed-secrets-controller --format yaml --merge-into hestia/hestia-server/sealed-secret.yaml
```

The controller's private key is backed up in `~/token/hestia-sealed-secrets-key.yaml`. If the cluster is rebuilt, apply that file to `kube-system` before the controller starts. Without the key, no sealed value can be decrypted.

## First install on a new cluster

1. Install ArgoCD, and give it a repository key for `git@github.com:elliotJHarding/hestia-cluster.git`.
2. Apply the sealed-secrets key backup to `kube-system`.
3. Run `kubectl apply -f argocd/root.yaml`.

## ArgoCD UI

There is no public ingress. Run `kubectl port-forward -n argocd svc/argocd-server 8443:443`, then open https://localhost:8443.

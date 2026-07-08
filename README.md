# Observability

Monitoring & management stack for the k3s homelab (2× Raspberry Pi 5 — rb01/rb02).

| Component | What | Where |
|-----------|------|-------|
| **kube-prometheus-stack** | Prometheus + Grafana + node-exporter (DaemonSet on both Pis) + kube-state-metrics + ready-made dashboards | Helm chart via k3s' built-in helm-controller ([k8s/kube-prometheus-stack.yaml](k8s/kube-prometheus-stack.yaml)) |
| **Portainer CE** | Web GUI to manage the cluster (workloads, logs, shell, etc.) | plain manifests ([k8s/portainer.yaml](k8s/portainer.yaml)) |

Both are exposed through the existing Cloudflare tunnel (managed by the
`personal-website-v2` repo's OpenTofu):

- Grafana → https://grafana.neumannmarques.com
- Portainer → https://k8s.ui… (see the infra repo for the exact hostname)

Both hostnames sit behind **Cloudflare Zero Trust Access** (email OTP) *and* their own logins.

## Deploy

CI applies `k8s/` on push to `main` (see [.github/workflows/deploy.yml](.github/workflows/deploy.yml)).
Required repo config (same values as the website repo):

- secrets `KUBE_CONFIG`, `CF_ACCESS_CLIENT_ID`, `CF_ACCESS_CLIENT_SECRET`
- variable `K8S_API_HOSTNAME`

Manual deploy from a machine on the LAN:

```bash
kubectl apply -f k8s/namespace.yaml
kubectl -n observability create secret generic grafana-admin \
  --from-literal=admin-user=admin --from-literal=admin-password='<strong password>'   # once
kubectl apply -f k8s/portainer.yaml
kubectl apply -f k8s/kube-prometheus-stack.yaml
```

## Notes

- Prometheus (7d retention, 8Gi PVC) and Grafana are pinned to rb01 (`disk=large`).
- Alertmanager is disabled to keep the footprint small — Grafana alerting covers the basics.
- k3s control-plane scrape targets (scheduler/controller-manager/proxy/etcd) are disabled:
  k3s embeds them and doesn't expose the standard metrics endpoints.
- Portainer: the first access creates the admin user — do it right after the deploy
  (it locks after ~5 min; `kubectl -n observability rollout restart deploy/portainer` reopens it).

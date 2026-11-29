# k8s-flightsim-gitops

Desired state of the [k8s-flightsim](https://github.com/s3n-ops/k8s-flightsim)
lab cluster. Argo CD watches `main` and keeps the cluster in line with it.
Only declarative manifests live here.

## At a glance

- App of apps: one root Application, one Application per component.
- Least privilege: two Argo CD projects, the `default` project allows nothing.
- `main` changes only through squash-merged pull requests that pass schema
  validation ([policy](GITHUB_RELEASE_POLICY.md)).
- No secrets in git, not even encrypted ones.
- One Gateway API entry point, one certificate per hostname.
- Every version is pinned, in exactly one file.

## How it works

```mermaid
flowchart LR
    lab["lab repository<br/>just secrets, just argocd"] --> argocd["Argo CD<br/>and projects"]
    argocd --> root["root Application"]
    root --> platform["platform project"]
    root --> apps["apps project"]
```

| Sync wave | Application | Project | Source |
|---|---|---|---|
| -10 | local-path-provisioner | platform | `platform/local-path-provisioner` |
| -8 | cert-manager | platform | Jetstack Helm chart |
| -7 | cert-manager-issuers | platform | `platform/cert-manager-issuers` |
| -7 | kube-prometheus-stack | platform | Prometheus, Alertmanager and Grafana Helm chart, scrape targets of the platform components, Loki as a Grafana data source |
| -6 | envoy-gateway | platform | Envoy Gateway Helm chart (OCI), with Gateway API CRDs |
| -6 | loki | platform | Loki Helm chart, single binary, logs kept for 7 days |
| -6 | blackbox-exporter | platform | blackbox-exporter Helm chart, probes HTTPS through the Gateway and DNS through CoreDNS |
| -5 | fluent-bit | platform | Fluent Bit Helm chart, sends container logs, the kubelet and containerd journal and the API audit log to Loki |
| -5 | cloudnative-pg | platform | CloudNativePG Helm chart |
| -4 | gateway | platform | `platform/gateway` |
| -4 | barman-cloud | platform | Barman Cloud plugin Helm chart for CloudNativePG |
| -3 | velero | platform | Velero Helm chart, node agent with Kopia |
| -3 | alerting | platform | `platform/alerting`, ntfy as the Alertmanager receiver, alert rules for backups, certificates, CoreDNS and log delivery, probes and the Miniflux SLO |
| -3 | dashboards | platform | `platform/dashboards`, Grafana dashboards: a lab overview, CloudNativePG, Envoy Gateway and the Miniflux SLO |
| 0 | miniflux | apps | `apps/miniflux`, PostgreSQL with 3 instances and Barman backups, starter feeds |

A wave starts only after the Applications of the previous wave are
healthy. Argo CD needs a health check for Applications for that, set in
`argocd-cm` by `bootstrap/argocd`.

## Projects

| Project | Destinations | Cluster-scoped kinds |
|---|---|---|
| platform | `argocd`, `local-path-storage`, `cnpg-system`, `cert-manager`, `envoy-gateway-system`, `gateway`, `velero`, `monitoring`, `kube-system` | Namespace, CRDs, webhooks, ClusterRoles, StorageClass, ClusterIssuer, GatewayClass |
| apps | `miniflux` | Namespace |

`bootstrap/argocd/projects.yaml` is applied by `just argocd`, not by the
root Application, so a merge here cannot widen its own rights.

## Security

### Pod Security

Every namespace in this repository carries
[Pod Security Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/)
labels. The API server rejects pods that break the `enforce` level. `warn`
is `restricted` everywhere, so the API server returns a warning for every
pod or workload that would not pass the strictest level.

| Namespace | enforce | Reason |
|---|---|---|
| `argocd`, `cert-manager`, `cnpg-system`, `envoy-gateway-system`, `gateway`, `miniflux` | restricted | |
| `monitoring` | privileged | node-exporter uses the host network, PID namespace and filesystem, Fluent Bit reads the log files of the node |
| `velero` | privileged | the node agent mounts the volumes of the node |
| `local-path-storage` | privileged | the helper pods create volume directories on the node |

The labels come from `managedNamespaceMetadata` in the Applications,
from `bootstrap/argocd/namespace.yaml` and from a patch in
`platform/local-path-provisioner`. `kube-system`, `calico-system` and
`tigera-operator` are not managed here.

### Network policies

`miniflux` and `monitoring` deny all incoming connections except the ones
their pods need. Outgoing connections stay open. Calico enforces the
policies. The kubelet on a pod's own node is always allowed.

| Namespace | Accepts connections from |
|---|---|
| `miniflux` | the Gateway's Envoy proxies and the feed import job (Miniflux), Miniflux and the replicas (PostgreSQL), the CloudNativePG operator, Prometheus |
| `monitoring` | pods in `monitoring`, the Gateway's Envoy proxies (Grafana, ntfy), the API server on the control plane nodes (operator webhook, Prometheus API) |

The manifests are `apps/miniflux/network-policies.yaml` and
`platform/alerting/network-policies.yaml`.

### Secrets

| Secret | Namespace | Created by |
|---|---|---|
| `miniflux-admin` | miniflux | `just secrets` |
| `miniflux-db-app` | miniflux | CloudNativePG |
| `lab-intermediate-ca` | cert-manager | `just secrets` |
| `velero-s3`, `velero-repo-credentials` | velero | `just secrets` |
| `cnpg-s3` | miniflux | `just secrets` |
| `grafana-admin` | monitoring | `just secrets` |
| `lab-root-ca` (ConfigMap, public) | monitoring | `just secrets` |
| `argocd-secret`, keys `accounts.operator.password` and `accounts.viewer.password` | argocd | `just argocd` |

## Gateway and TLS

The Gateway `gateway/lab` listens on `10.17.3.100`; the lab DNS points
`*.k8s-flightsim.internal` there. Each hostname has its own HTTPS listener,
certificate and list of namespaces allowed to attach routes. cert-manager
issues the certificates from an intermediate CA; the root stays offline,
and both are name-constrained to `k8s-flightsim.internal`. Port 80 only
redirects.

## Updates

[Renovate](https://docs.renovatebot.com) opens a pull request when a new
version of a Helm chart, an image, a remote manifest or a GitHub Action
is out. A version must be 14 days old first. Renovate runs on Monday
mornings and never merges: every update is reviewed and passes the
`validate` check like any other change. The settings are in
`renovate.json`.

## Bootstrap

From the lab repository: `just secrets`, then `just argocd`.

## License

MIT, see [LICENSE](LICENSE).

## AI Disclosure

Development was assisted by AI tools (Claude, OpenCode with OpenRouter, Junie).

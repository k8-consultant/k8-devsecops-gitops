# Monitoring stack

Local Kubernetes lab configuration, reconstructed from the tested Helm values and AlertmanagerConfig. The application ServiceMonitor and PrometheusRule remain in environments/dev/templates. This folder is version-controlled but not yet reconciled by Argo CD.

## Install or upgrade

From this directory:

```sh
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack --namespace monitoring --create-namespace --version 93.9.0 -f values.yaml --wait --timeout 10m
```

Provision an Opaque Secret named slack-webhook in monitoring with key webhook-url using a secure local workflow. Never commit the credential, even base64 encoded. A local YAML using stringData worked after an earlier terminal paste introduced an escape character (0x1b). Remove the local plaintext file after use. The ignored filename is slack-secret.yaml.

```sh
kubectl apply --dry-run=server -f alertmanagerconfig.yaml
kubectl apply -f alertmanagerconfig.yaml
kubectl describe alertmanagerconfig devsecops-slack -n monitoring
kubectl port-forward svc/monitoring-kube-prometheus-alertmanager 9093:9093 -n monitoring
```

Check the Status page for receiver monitoring/devsecops-slack/slack-devsecops and the application matcher. Do not expose the webhook. The broad config selectors and disabled namespace matcher are deliberate single-team lab settings, not a multi-tenant production baseline.

## Verified evidence

Prometheus detected a controlled outage of devsecops-api. Slack FIRING delivery was confirmed by the operator and RESOLVED delivery by screenshot. Six application rules were loaded; only the outage rule was tested end-to-end. The webhook validation error was diagnosed using Kubernetes events and corrected with declarative Secret configuration.

For a local outage test only, temporarily disable application auto-sync, scale the Rollout to zero, observe alerts, then promptly restore two replicas and the original auto-sync policy (selfHeal true, prune false), even if notifications fail. Verify healthy replicas and sync after recovery.

Grafana dashboard export is maintained in the application repository under docs/16-grafana-next. Grafana persistence and dashboard re-import have not been verified.

Install one CalendarGate operator per cluster in a dedicated namespace. You need Kubernetes 1.35 or later, a running cert-manager installation, and a Kubernetes context with permission to create cluster-scoped resources. Use Helm for the chart-based installation.

## Install with Helm

Download the chart for the release you want to install. The `v0.1.0` chart references the `v0.1.0` operator image.

```sh
curl -fLO https://github.com/ahmershahdev/calendargate/releases/download/v0.1.0/calendargate-0.1.0.tgz
helm upgrade --install gate ./calendargate-0.1.0.tgz \
  --namespace calendargate-system --create-namespace --wait
```

Wait for the serving certificate and CA bundle before testing admission.

```sh
kubectl -n calendargate-system wait certificate/gate-calendargate-webhook \
  --for=condition=Ready --timeout=90s
kubectl wait validatingwebhookconfiguration/gate-calendargate-calendargate-system \
  --for='jsonpath={.webhooks[0].clientConfig.caBundle}' --timeout=90s
```

## Install with kubectl

Use the standalone release manifest for a manifest-based installation.

```sh
kubectl apply -f https://github.com/ahmershahdev/calendargate/releases/download/v0.1.0/install.yaml
```

## Verify admission

The [example policy](https://github.com/ahmershahdev/calendargate/blob/v0.1.0/config/samples/calendargate_v1alpha1_changefreeze.yaml) selects workloads with `release-tier=protected` in the `production` namespace. Use a test Deployment that already matches that selector.

```sh
kubectl apply -f https://raw.githubusercontent.com/ahmershahdev/calendargate/v0.1.0/config/samples/calendargate_v1alpha1_changefreeze.yaml
kubectl describe changefreeze production-window
kubectl -n production patch deployment/your-workload --type=merge \
  --patch '{"spec":{"template":{"metadata":{"annotations":{"calendargate.ahmershah.dev/probe":"dry-run"}}}}}' \
  --dry-run=server
```

During a freeze, the dry run returns an admission denial. During an open window, it returns the proposed patch without persisting it.

## Uninstall

Delete any scale-down policies first and confirm that affected workloads have regained their intended replica counts.

- **Helm installation.** Run `helm uninstall gate -n calendargate-system`. Helm leaves the CRD and its policies installed.
- **Manifest installation.** Delete the same release manifest you applied. This removes the CRD and all CalendarGate policies.

See [Policy and operations](https://github.com/ahmershahdev/calendargate/wiki/Operations) to configure calendars, inspect conditions, and troubleshoot admission.

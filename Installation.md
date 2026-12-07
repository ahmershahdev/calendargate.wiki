# Installation

Use Kubernetes 1.35 or later, Helm, cert-manager, and a cluster context with permission to install cluster-scoped resources. Install CalendarGate once per cluster in a dedicated namespace.

## Helm

Download the chart archive from the [release assets](https://github.com/ahmershahdev/calendargate/releases). Use the chart and image from the same release. From a source checkout, you can pass `./charts/calendargate` instead and supply `image.repository` and `image.tag` for an image reachable by the cluster.

```sh
helm upgrade --install gate ./calendargate-0.1.0.tgz \
  --namespace calendargate-system --create-namespace --wait
kubectl -n calendargate-system wait certificate/gate-calendargate-webhook \
  --for=condition=Ready --timeout=90s
kubectl wait validatingwebhookconfiguration/gate-calendargate-calendargate-system \
  --for='jsonpath={.webhooks[0].clientConfig.caBundle}' --timeout=90s
```

The release also includes an `install.yaml` for installing with `kubectl apply -f install.yaml`.

## Check admission

Apply the [example policy](https://github.com/ahmershahdev/calendargate/blob/main/config/samples/calendargate_v1alpha1_changefreeze.yaml) from the source checkout. It matches Deployment, StatefulSet and DaemonSet workloads labeled `release-tier=protected` in the `production` namespace.

```sh
kubectl apply -f config/samples/calendargate_v1alpha1_changefreeze.yaml
kubectl describe changefreeze production-window
kubectl -n production patch deployment/your-workload --type=merge \
  --patch '{"spec":{"template":{"metadata":{"annotations":{"calendargate.ahmershah.dev/probe":"dry-run"}}}}}' \
  --dry-run=server
```

During a freeze, the dry run for a matching workload returns an admission denial. Run this check against a test workload whose existing metadata has the sample label.

## Uninstall

Delete the scale-down policies and confirm the workloads have their normal replicas before removing the operator. Uninstall the Helm release with `helm uninstall gate -n calendargate-system`. Helm leaves the CRD installed. Delete it separately only if you intend to remove all remaining CalendarGate policies.

# Policy and operations

## Evaluate a policy

A `ChangeFreeze` is cluster-scoped. Select targets by namespace and workload metadata labels. A rollout is admitted only when all matching policies allow it. Manage policy edits and changes to the matching labels through Kubernetes RBAC.

| Input | Effect |
| --- | --- |
| `businessHours` | Opens the listed windows in an IANA time zone. The start is inclusive and the end is exclusive. An overnight window belongs to its start weekday. |
| `calendars`, `extraDates` | Freeze a full local date. Calendar dates use UTC when `businessHours` is absent. |
| `allowedDates` | Opens the full local day for this policy. Other matching policies still apply. |
| `action` | `Block` rejects pod-template updates. `ScaleDown` also pauses Deployments and StatefulSets. |

The controller records desired replicas in `calendargate.ahmershah.dev/original-replicas` when it scales workload replicas to zero. It restores that value after the last applicable scale-down freeze resolves. For workloads managed by a scale-down policy, coordinate with other controllers that write the desired replica count.

## Connect calendar data

Set the Helm value `holidayOps.url` to the root of your HolidayOps instance. For authenticated requests, create a Secret in the operator namespace and supply its name as `holidayOps.tokenSecret`. The default key is `token`. The default refresh interval is six hours.

Country entries use `country` with optional `subdivision` and `categories`. For market entries, map a code such as `XNYS` to a HolidayOps company calendar using `holidayOps.marketCalendars`, or configure an independent adapter with `holidayOps.marketURL`. Half days from HolidayOps company calendars are excluded from all-day freezes.

## Observe and troubleshoot

```sh
kubectl get changefreezes
kubectl describe changefreeze production-window
kubectl -n calendargate-system get pods,certificates
kubectl -n calendargate-system logs -l app.kubernetes.io/name=calendargate
kubectl get events -A --field-selector reason=RolloutBlocked
```

| Signal | Meaning |
| --- | --- |
| `Ready`, `Active` | Schedule evaluation and current freeze state. |
| `nextFreezeStart`, `nextFreezeEnd` | Known schedule boundaries over the next 366 days. |
| `calendargate_active_freezes` | Count of policies that are currently active. |
| `calendargate_blocked_rollouts_total` | Prometheus counter for rollout denials. The individual policy's `blockedChanges` status is best effort. |

Check webhook certificate readiness and the injected CA bundle when the API server reports a connection or TLS error. For a schedule error, inspect the policy's conditions, the configured time zone, and connectivity to the calendar provider. A matching rollout stays blocked while its required schedule cannot be evaluated.

Report security issues through the [security policy](https://github.com/ahmershahdev/calendargate/blob/main/SECURITY.md).

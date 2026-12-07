## Choose a policy scope

A `ChangeFreeze` is cluster-scoped. Use `selector.namespaces` and `selector.labelSelector` to target workloads by namespace and metadata labels. A rollout is admitted only when all matching policies allow it. Manage policy edits and changes to the matching labels through Kubernetes RBAC.

| Field | Effect |
| --- | --- |
| `businessHours` | Opens the listed windows in an IANA time zone. The start is inclusive and the end is exclusive. An overnight window belongs to its start weekday. |
| `calendars`, `extraDates` | Freeze a full local date. Calendar dates use UTC when `businessHours` is absent. |
| `allowedDates` | Opens the full local day for this policy. Other matching policies still apply. |
| `action` | `Block` rejects pod-template updates. `ScaleDown` also pauses Deployments and StatefulSets. |

For `ScaleDown`, CalendarGate stores the desired replica count in the workload annotation `calendargate.ahmershah.dev/original-replicas`. It restores the count after the last applicable scale-down freeze resolves. Coordinate with any other controller that writes the workload's replica count.

## Connect calendar data

Set `holidayOps.url` to the root of your HolidayOps instance. For authenticated requests, create a Secret in the operator namespace and supply its name as `holidayOps.tokenSecret`. The default key is `token`, and CalendarGate refreshes cached data every six hours by default.

- **Country calendars.** Set `country`, with optional `subdivision` and `categories`.
- **Market calendars.** Map a market code such as `XNYS` to a HolidayOps company calendar with `holidayOps.marketCalendars`, or configure an independent adapter with `holidayOps.marketURL`. CalendarGate excludes company-calendar half days from all-day freezes.

## Monitor a freeze

```sh
kubectl get changefreezes
kubectl describe changefreeze production-window
kubectl get events -A --field-selector reason=RolloutBlocked
```

| Signal | Meaning |
| --- | --- |
| `Ready`, `Active` | Schedule evaluation and current freeze state. |
| `nextFreezeStart`, `nextFreezeEnd` | Known schedule boundaries over the next 366 days. |
| `calendargate_active_freezes` | Number of currently active policies. |
| `calendargate_blocked_rollouts_total` | Prometheus counter for rollout denials. Each policy's `blockedChanges` status is best effort. |

## Troubleshoot admission

```sh
kubectl -n calendargate-system get pods,certificates
kubectl -n calendargate-system logs -l app.kubernetes.io/name=calendargate
```

- A connection or TLS error usually calls for checking webhook certificate readiness and the injected CA bundle.
- A schedule error calls for checking the policy conditions, configured time zone, and connectivity to HolidayOps. CalendarGate blocks matching rollouts while a required schedule cannot be evaluated.

Report security issues through the [security policy](https://github.com/ahmershahdev/calendargate/blob/main/SECURITY.md).

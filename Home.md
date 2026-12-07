<img src="https://raw.githubusercontent.com/wiki/ahmershahdev/calendargate/images/mark.png" width="72" height="72" alt="CalendarGate logo">

# CalendarGate

CalendarGate is a Kubernetes operator for holiday-aware rollout windows. A cluster-scoped `ChangeFreeze` policy selects workloads and evaluates business hours, holidays and exception dates. The admission webhook blocks pod-template updates during a freeze. The reconciler can also pause and restore Deployment and StatefulSet replicas.

- [Installation](https://github.com/ahmershahdev/calendargate/wiki/Installation) covers prerequisites, Helm, cert readiness and a rollout check.
- [Policy and operations](https://github.com/ahmershahdev/calendargate/wiki/Operations) covers calendar setup, metrics and troubleshooting.
- [Source and architecture](https://github.com/ahmershahdev/calendargate) links to the API model, example manifests and contributor setup.

## Policy simulator

The browser companion evaluates the sample production policy. The screenshots show a blocked rollout during its year-end freeze.

| Desktop | Mobile |
| --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/ahmershahdev/calendargate/images/desktop.png" width="640" alt="Desktop simulator showing a blocked rollout on December 24"> | <img src="https://raw.githubusercontent.com/wiki/ahmershahdev/calendargate/images/mobile.png" width="180" alt="Mobile simulator showing the freeze and sample manifest"> |

Start the simulator from the source checkout with `node web/serve.mjs` and open http://127.0.0.1:4173/.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/ahmershahdev/calendargate/images/mark.png" width="96" height="96" alt="CalendarGate logo">
</p>

<h1 align="center">CalendarGate</h1>

<p align="center">Holiday-aware deployment windows for Kubernetes</p>

<p align="center">
  <a href="https://github.com/ahmershahdev/calendargate/wiki/Installation"><strong>Install CalendarGate</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ahmershahdev/calendargate/wiki/Operations">Policy and operations</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ahmershahdev/calendargate/releases/tag/v0.1.0">Release v0.1.0</a>
</p>

---

## Policy simulator

The simulator lets you try a sample rollout policy by choosing a date and time. It shows whether the policy would allow the rollout and lets you copy the corresponding YAML.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/ahmershahdev/calendargate/images/simulator-desktop.png">
    <img src="https://raw.githubusercontent.com/wiki/ahmershahdev/calendargate/images/simulator-desktop.png" width="960" alt="CalendarGate desktop simulator showing a blocked rollout on December 24 during the year-end freeze">
  </a>
</p>
<p align="center"><em>Desktop simulator during the year-end freeze.</em></p>

### Mobile preview

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/ahmershahdev/calendargate/images/simulator-mobile.png">
    <img src="https://raw.githubusercontent.com/wiki/ahmershahdev/calendargate/images/simulator-mobile.png" width="354" alt="CalendarGate mobile simulator showing a rollout allowed during working hours on December 23">
  </a>
</p>
<p align="center"><em>Mobile simulator during an open business-hours window.</em></p>

To run the simulator, start `node web/serve.mjs` from the repository root and open [localhost:4173](http://127.0.0.1:4173/).

## How CalendarGate works

1. A cluster-scoped `ChangeFreeze` selects workload namespaces and labels and evaluates business hours, holidays, and exception dates.
2. The validating webhook blocks pod-template updates to matching Deployments, StatefulSets, and DaemonSets during a freeze.
3. A policy using `ScaleDown` also pauses matching Deployment and StatefulSet replicas and restores them after the last applicable scale-down freeze ends.

See the [architecture and policy data model](https://github.com/ahmershahdev/calendargate#architecture) for the operator flow and Mermaid diagrams.

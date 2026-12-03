---
type: Playbook
title: podinfo unavailable — PodinfoNoAvailableReplica is usually a false positive (alert-rule label typo), not a real outage
description: 'When the podinfo Deployment in the apps namespace looks unavailable, the most likely cause is a firing PodinfoNoAvailableReplica alert whose PromQL matches a mistyped or non-existent deployment label, so absent() evaluates to 1 while the real Deployment is healthy.'
resource: apps/podinfo
tags: [runlore, playbook, podinfo, alertingrule, false-positive, vmalert, promql, observability, deployment]
timestamp: "2026-12-03T00:45:00Z"
---

## Symptom

- A `PodinfoNoAvailableReplica` alert (critical) fires against the `apps` namespace and keeps
  firing, while everything else in the cluster looks normal.
- The alert expression wraps the deployment availability metric in `absent()`:
  `absent(kube_deployment_status_replicas_available{namespace="apps", deployment="<name>"} > 0)`.
- The actual `podinfo` Deployment in `apps` is healthy: 1 available replica, pod
  `Running` and `ready=1/1`, flat `kube_deployment_status_replicas_available` across the whole
  incident window, and no Warning events in the namespace.
- That mismatch — an "unavailable" alert over a workload that `kubectl` shows as healthy — is the
  tell that the alert itself is broken, not the workload. This is what happened in the recorded
  incident
  [[podinfonoavailablereplica-alert-is-a-false-positive-rule-expression-has-a-typo-deployment-podnfo-instead-of-a3863358]].

## Cause

Most likely first:

1. **The alert rule matches a label value that does not exist, so `absent()` is permanently 1.**
   In the recorded incident the rule in the rendered vmalert rules file
   (`/etc/vmalert/rules-out/rules-src-0/rules.yaml`) used `deployment="podnfo"` — a typo missing
   the second `i` — while the real Deployment is `podinfo`. No series exists for the typo, and
   `absent(<non-existent series>)` always evaluates to 1, so the alert fires permanently regardless
   of podinfo's real health.
   - Source: the incident entry above (alert_rule, query_metrics for both label values, events and
     pod status all captured in its `## Investigate` section).
   - The typo was fixed in Smana/cloud-native-ref#2638 (merged as `eb562c1`), but the pattern
     generalises: any label typo, rename of the Deployment, or move to another namespace re-creates
     the same permanent firing.
2. **A genuine availability problem** — the Deployment is actually scaled to 0, the pod is
   crash-looping, or a HelmRelease/rollback left the replica set with no available replicas. This
   is real but was *not* what the recorded incident showed; rule it out with the commands below
   before touching the alerting rule.

## Resolution

1. Check the workload first, so a real outage is never missed:
   ```
   kubectl -n apps get deploy podinfo -o wide
   kubectl -n apps get pods -l app=podinfo
   kubectl -n apps get events --field-selector type=Warning --sort-by=.lastTimestamp
   ```
2. Compare the alert's expression with the real series:
   ```
   # the metric the alert actually matches (expect: no series when the rule is broken)
   kube_deployment_status_replicas_available{namespace="apps", deployment="podnfo"}
   # the real series (expect: 1 when podinfo is healthy)
   kube_deployment_status_replicas_available{namespace="apps", deployment="podinfo"}
   ```
   No series for the alert's label value plus a healthy real series ⇒ the alert is a false
   positive; a `0` on the real series ⇒ a genuine outage — debug the Deployment, not the rule.
3. Fix the rule in Git, never in the rendered file. `/etc/vmalert/rules-out/rules-src-0/rules.yaml`
   is rendered from the GitOps source in the platform repository (the observability VictoriaMetrics
   stack), so find the `PodinfoNoAvailableReplica` rule there and correct the `deployment` label
   value (or drop the `absent()` guard if a missing series should not page). In the recorded
   incident this was done in Smana/cloud-native-ref#2638. After the Git change syncs, vmalert
   reloads and the alert clears (~1–2 min on this platform); no pod restart is needed.
4. Verify:
   ```
   # alert series clears after the reload
   ALERTS{alertname="PodinfoNoAvailableReplica"}
   ```

## Sources

- Incident entry (this repository):
  `incidents/podinfonoavailablereplica-alert-is-a-false-positive-rule-expression-has-a-typo-deployment-podnfo-instead-of-a3863358.md`
  — alert rule expression, metric queries for `podnfo` and `podinfo`, pod status and events.
- Fix for the recorded incident: https://github.com/Smana/cloud-native-ref/pull/2638 (merge sha
  `eb562c16241a18b0803c6c8eb7fcec4ce0b85f40`), recorded in that incident's frontmatter.
- Upstream project: https://github.com/stefanprodan/podinfo — Deployment naming and health
  behaviour of the demo workload.
- Playbook pattern for `absent()`-based structural false positives on this platform:
  [[eks-control-plane-down-alerts-false-positive]].

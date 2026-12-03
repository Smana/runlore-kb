---
type: Playbook
title: podinfo unavailable — the Deployment has 0 available replicas (Crossplane App scaled to 0, paused, or Flux suspended)
description: 'The critical PodinfoUnavailable alert (absent over kube_deployment_status_replicas_available for apps/podinfo) fires when the podinfo Deployment has no available replicas — most often its Crossplane App composite apps.cloud.ogenki.io/podinfo is scaled to 0, carries the crossplane.io/paused annotation, or the Flux apps Kustomization is suspended; image pull and crash-loop failures come next.'
resource: apps/podinfo
tags: [runlore, playbook, podinfo, crossplane, flux, deployment, replicas, vmalert, observability]
timestamp: "2026-12-03T00:55:00Z"
---

## Symptom

- The `PodinfoUnavailable` alert (`critical`, from the observability VMRules) fires:
  `absent(kube_deployment_status_replicas_available{namespace="apps",deployment="podinfo"} > 0)`.
- The `podinfo` Deployment in `apps` has 0 available replicas — `kubectl -n apps get deploy podinfo`
  shows `0/0` or `0/N`, or the Deployment is gone — and
  `kube_deployment_status_replicas_available{namespace="apps",deployment="podinfo"}` returns 0 or
  no series. This is what the real outage behind gap #217 looked like.
- Historical name: the alert used to fire as `PodinfoNoAvailableReplica`; see the linked incident
  in Sources, where its expression's `deployment` label was typo'd `podnfo` and the workload was
  healthy. If `kubectl` shows the Deployment healthy while the alert fires, skip to cause 3.

## Cause

Most likely first:

1. **The Deployment is at 0 replicas — the Crossplane App that owns it is scaled down, paused, or
   its GitOps sync is suspended.** podinfo is not a plain Deployment: it is managed by the
   Crossplane `App` composite `apps.cloud.ogenki.io podinfo` in the `apps` namespace, and the
   Deployment follows that composite. Check its `spec` replicas, a `crossplane.io/paused`
   annotation, and the Flux `apps` Kustomization being suspended. With sync paused or the
   composite scaled to 0, `kube_deployment_status_replicas_available` for `podinfo` disappears or
   reads 0, and the `absent()` alert fires — a genuine unavailability.
2. **Image pull or crash-loop failures** — the pod exists but never becomes ready:
   `ImagePullBackOff` (wrong tag, registry or pull credentials) or `CrashLoopBackOff` (the app
   exits or its probes fail), leaving 0 available replicas while the Deployment still desires N.
3. **A broken alert rule (the historical typo case)** — the alert fires while the real Deployment
   is healthy. In the recorded incident the rule matched `deployment="podnfo"` (typo, since fixed
   in Smana/cloud-native-ref#2638), so `absent()` was permanently 1. Least likely; only conclude
   this after the workload is confirmed healthy.

## Resolution

1. Check the workload first, so the alert is never trusted blind:
   ```
   kubectl -n apps get deploy podinfo -o wide
   kubectl -n apps get pods -l app=podinfo
   kubectl -n apps get events --field-selector type=Warning --sort-by=.lastTimestamp
   ```
   0 available replicas or no Deployment → cause 1 or 2. Healthy `1/1` while the alert fires →
   cause 3.
2. Check the Crossplane App composite that owns the Deployment — replicas and the paused
   annotation:
   ```
   kubectl -n apps get apps.cloud.ogenki.io podinfo -o yaml
   kubectl get kustomization -n flux-system apps -o jsonpath='{.spec.suspend}'
   ```
   - `spec` replicas at 0 → raise them **in Git** (the composite's source), not with
     `kubectl scale` — the composite's reconciler would revert an imperative change.
   - `crossplane.io/paused` annotation present → remove it in Git so the composite reconciles
     again.
   - Kustomization `suspend: true` → if the suspension was not intentional,
     `flux resume kustomization apps -n flux-system`.
3. If the pods exist but never become ready (cause 2): `kubectl -n apps describe pod -l app=podinfo`
   and the Warning events above name the failing image, pull secret or probe; fix the image or
   values in the composite's Git source.
4. Only if the real series is healthy and the alert still fires (cause 3): compare the alert's
   expression with the real series, then fix the rule **in Git**, never in the rendered
   `/etc/vmalert/rules-out/rules-src-0/rules.yaml`:
   ```
   kube_deployment_status_replicas_available{namespace="apps",deployment="podinfo"}
   ```
   Precedent: the `podnfo` typo, fixed in Smana/cloud-native-ref#2638.
5. Verify:
   ```
   kubectl -n apps get deploy podinfo       # back to 1/1 available
   ALERTS{alertname="PodinfoUnavailable"}   # clears after the fix (vmalert reloads, ~1-2 min)
   ```

## Sources

- Maintainer review on PR #218 — the live alert name `PodinfoUnavailable`, its `critical` severity
  and `absent(kube_deployment_status_replicas_available{namespace="apps",deployment="podinfo"} > 0)`
  expression in the observability VMRules, podinfo being the Crossplane `App` composite
  `apps.cloud.ogenki.io podinfo` in `apps` (`spec` replicas, `crossplane.io/paused`, the Flux
  `apps` Kustomization), and the real 0-available-replicas outage behind gap #217.
- Incident entry (this repository):
  `incidents/podinfonoavailablereplica-alert-is-a-false-positive-rule-expression-has-a-typo-deployment-podnfo-instead-of-a3863358.md`
  — the historical `PodinfoNoAvailableReplica` false positive: `deployment="podnfo"` typo, rule
  expression, metric queries for both label values, pod status and events.
- Fix for that incident: https://github.com/Smana/cloud-native-ref/pull/2638 (merge sha
  `eb562c16241a18b0803c6c8eb7fcec4ce0b85f40`), recorded in that incident's frontmatter.
- Upstream project: https://github.com/stefanprodan/podinfo — the demo workload this alert guards.
- Pattern for `absent()`-based structural false positives on this platform:
  [[eks-control-plane-down-alerts-false-positive]].

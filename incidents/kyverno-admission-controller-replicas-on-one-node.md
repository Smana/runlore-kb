---
type: Incident
title: 'Kyverno blocks all pod creation after a node is lost (both replicas on one node)'
description: 'Both admission-controller replicas can run on the same node, because their anti-affinity is only a preference. Losing that node leaves kyverno-svc with no endpoints, and its fail-closed webhooks reject requests across the cluster until new pods start.'
resource: security/kyverno-admission-controller
alert_resource: flux-system/agent-policies
affected_resources:
    - flux-system/agent-policies
    - flux-system/apps
    - llm/vllm-semantic-router
tags:
    - runlore
    - incident
    - deployment
    - security
    - webhook
    - kyverno
    - node-rotation
timestamp: "2026-12-26T15:30:00Z"
confidence: 0.82
origin: runlore
---

## Symptom

Kustomizations, HelmReleases and ReplicaSets fail across namespaces with:

```
failed calling webhook "vpol.validate.kyverno.svc-fail": no endpoints available for service "kyverno-svc"
```

## Investigate

1. `kubectl -n security get pods -o wide | grep kyverno-admission-controller`: are both replicas on the same node, or did they start together just now?
2. `kubectl get nodes`: was a node replaced just before the failure?

## Cause

`Deployment/security/kyverno-admission-controller` runs two replicas, but its `podAntiAffinity` is `preferredDuringSchedulingIgnoredDuringExecution` with weight 1. The scheduler can put both on one node. When that node is replaced, the fail-closed webhooks have nothing to answer them.

## Resolution

- Right now: nothing, once the new pods are ready. Then reconcile what is still failing.
- To stop it: make the anti-affinity on `kubernetes.io/hostname` required, or add a topology spread constraint with `whenUnsatisfiable: DoNotSchedule`.

## Evidence

Seen in these drafts, all from one GKE node replacement:

- [#229](https://github.com/Smana/runlore-kb/pull/229)
- [#230](https://github.com/Smana/runlore-kb/pull/230)
- [#231](https://github.com/Smana/runlore-kb/pull/231)

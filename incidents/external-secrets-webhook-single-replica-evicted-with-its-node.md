---
type: Incident
title: 'external-secrets-webhook has no endpoints after its node is lost (single replica)'
description: 'The webhook runs one replica, so losing its node leaves the Service with no endpoints until a new pod starts. Flux dry-runs of any ExternalSecret fail in the meantime. It recovers by itself, usually within two minutes.'
resource: security/external-secrets-webhook
alert_resource: flux-system/zitadel
affected_resources:
    - flux-system/envoy-gateway
    - flux-system/flux-notifications
    - flux-system/flux-operator
    - flux-system/llm-gateway
    - flux-system/merge-gate-secrets
    - flux-system/observability
    - flux-system/security-openbao
    - flux-system/zitadel
tags:
    - runlore
    - incident
    - deployment
    - security
    - webhook
    - node-rotation
timestamp: "2026-12-26T15:30:00Z"
confidence: 0.82
origin: runlore
---

## Symptom

A Flux Kustomization that contains an ExternalSecret reports `ReconciliationFailed`:

```
no endpoints available for service external-secrets-webhook
```

Several Kustomizations can fail at once. They recover on a later reconciliation.

## Investigate

1. `kubectl -n security get deploy external-secrets-webhook`: is there only one replica?
2. `kubectl -n security get events --field-selector reason=Evicted`: was its pod evicted, or its node removed, just before the failure?
3. If the new pod is slow to start, look for `FailedCreatePodSandBox` with `all CIDR ranges are exhausted`. The new node then has no free Cilium address, which makes the outage longer. See the entry "a node at Cilium ENI IPAM capacity blocks a DaemonSet pod".

## Cause

`Deployment/security/external-secrets-webhook` runs with `replicas: 1`. When its node goes away (spot reclaim, node rotation or consolidation), nothing answers the validating webhook until the replacement pod is ready.

The PodDisruptionBudget `external-secrets-pdb` does not help. It selects `app.kubernetes.io/name=external-secrets`, while the webhook pods are labelled `external-secrets-webhook`. A budget would not stop a spot reclaim anyway.

## Resolution

- Right now: nothing. Flux retries, or run `flux reconcile kustomization <name>`.
- To stop it: set `webhook.replicaCount: 2` or more, spread over nodes, in `security/base/external-secrets/helmrelease.yaml`.

## Evidence

Seen in these drafts:

- [#126](https://github.com/Smana/runlore-kb/pull/126)
- [#173](https://github.com/Smana/runlore-kb/pull/173)
- [#175](https://github.com/Smana/runlore-kb/pull/175)
- [#189](https://github.com/Smana/runlore-kb/pull/189)
- [#190](https://github.com/Smana/runlore-kb/pull/190)
- [#192](https://github.com/Smana/runlore-kb/pull/192)
- [#193](https://github.com/Smana/runlore-kb/pull/193)
- [#199](https://github.com/Smana/runlore-kb/pull/199)
- [#239](https://github.com/Smana/runlore-kb/pull/239)
- [#240](https://github.com/Smana/runlore-kb/pull/240)

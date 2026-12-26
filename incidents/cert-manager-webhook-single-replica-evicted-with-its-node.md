---
type: Incident
title: 'cert-manager-webhook has no endpoints after its node is lost (single replica)'
description: 'The webhook runs one replica and has no PodDisruptionBudget, so losing its node leaves the Service with no endpoints until a new pod starts. Flux dry-runs of any Certificate or Issuer fail in the meantime. It recovers by itself once the pod is scheduled.'
resource: security/cert-manager-webhook
alert_resource: flux-system/zitadel
affected_resources:
    - flux-system/room-broker
    - flux-system/security-openbao
    - flux-system/zitadel
    - infrastructure/cloudnative-pg-barman-plugin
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

A Flux Kustomization that contains a Certificate, Issuer or ClusterIssuer reports `ReconciliationFailed`:

```
no endpoints available for service cert-manager-webhook
```

## Investigate

1. `kubectl -n security get deploy cert-manager-webhook`: is there only one replica?
2. `kubectl -n security get events`: was its pod evicted, or its node removed, just before the failure?
3. If the new pod stays `Pending`, look for `FailedScheduling` with `Insufficient cpu` or `Insufficient memory`. When several nodes go at once, the remaining ones can be full, and the outage lasts until a new node joins.

## Cause

`Deployment/security/cert-manager-webhook` runs with `replicas: 1` and no PodDisruptionBudget. When its node goes away (spot reclaim, node rotation or consolidation), nothing answers the validating webhook until the replacement pod is ready.

## Resolution

- Right now: nothing. Flux retries, or run `flux reconcile kustomization <name>`.
- To stop it: set `webhook.replicaCount: 2` or more, spread over nodes, in `security/base/cert-manager/helmrelease.yaml`, and add a PodDisruptionBudget.

## Evidence

Seen in these drafts:

- [#142](https://github.com/Smana/runlore-kb/pull/142)
- [#143](https://github.com/Smana/runlore-kb/pull/143)
- [#176](https://github.com/Smana/runlore-kb/pull/176)
- [#200](https://github.com/Smana/runlore-kb/pull/200)
- [#204](https://github.com/Smana/runlore-kb/pull/204)
- [#235](https://github.com/Smana/runlore-kb/pull/235)

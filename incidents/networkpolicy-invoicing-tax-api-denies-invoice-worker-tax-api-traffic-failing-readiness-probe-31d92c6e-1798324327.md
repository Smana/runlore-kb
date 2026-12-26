---
type: Incident
title: NetworkPolicy invoicing/tax-api denies invoice-worker→tax-api traffic, failing readiness probe
description: 'The NetworkPolicy invoicing/tax-api allows ingress to tax-api:8080 ONLY from pods labeled app.kubernetes.io/name: invoice-api, but the actual caller is the invoice-worker Deployment whose pods carry app.kubernetes.io/name: invoice-worker. There is no invoice-api Deployment in the invoicing namespace (only invoice-worker and tax-api exist), so the ingress from.podSelector matches nothing and the policy denies all traffic from the only real caller. Cilium enforces this as POLICY_DENIED, so invoice-worker''s readiness probe (wget -T 3 -qO- http://tax-api:8080/) times out, the pod stays Running/ready=0/1, and the Deployment reports 0 of 1 replicas available.'
resource: invoicing/tax-api
alert_resource: invoicing/invoice-worker
tags:
    - runlore
    - incident
    - networkpolicy
    - invoicing
timestamp: "2026-12-26T22:32:08Z"
fingerprint: 31d92c6ed56d680f7861e4ea2e4f4c711cfc9501af2d106e49a756c1c3a81ac9
confidence: 0.94
origin: runlore
---

## Decision

- **why keep:** The NetworkPolicy invoicing/tax-api allows ingress to tax-api:8080 ONLY from pods labeled app.kubernetes.io/name: invoice-api, but the actual caller is the invoice-worker Deployment whose pods carry app.kubernetes.io/name: invoice-worker. There is no invoice-api Deployment in the invoicing namespace (only invoice-worker and tax-api exist), so the ingress from.podSelector matches nothing and the policy denies all traffic from the only real caller. Cilium enforces this as POLICY_DENIED, so invoice-worker's readiness probe (wget -T 3 -qO- http://tax-api:8080/) times out, the pod stays Running/ready=0/1, and the Deployment reports 0 of 1 replicas available.
- **confidence:** 94%

## Symptom

NetworkPolicy invoicing/tax-api denies invoice-worker→tax-api traffic, failing readiness probe

Affected resource: NetworkPolicy invoicing/tax-api

## Investigate

- network_drops: 'invoicing/invoice-worker-6df8d54bf9-2bn2m -> invoicing/tax-api-68bc9d7688-dq5cg DROPPED (POLICY_DENIED) (x66, first 2026-12-26T22:29:57Z → last 2026-12-26T22:30:43Z)' — Cilium policy enforcement is denying the flow
- resource_spec NetworkPolicy invoicing/tax-api: spec.ingress[0].from[0].podSelector.matchLabels.app.kubernetes.io/name: invoice-api; spec.podSelector.matchLabels.app.kubernetes.io/name: tax-api; policyTypes: [Ingress] — only invoice-api pods are allowed, invoice-worker is not
- resource_spec Deployment invoicing/invoice-worker: spec.template.metadata.labels.app.kubernetes.io/name: invoice-worker — the caller's label does not match the NetworkPolicy's ingress allowlist
- list_resources Deployment in invoicing: only 'invoice-worker' and 'tax-api' — no 'invoice-api' Deployment exists, so the NetworkPolicy's from.podSelector matches zero pods
- pod_status: invoice-worker-6df8d54bf9-2bn2m Running ready=0/1; tax-api-68bc9d7688-dq5cg Running ready=1/1 — the downstream is healthy, the problem is network policy denial
- kube_events: Pod/invoice-worker-6df8d54bf9-2bn2m Unhealthy (x19): 'Readiness probe failed: wget: download timed out' — the probe calls http://tax-api:8080/ which is being denied
- query_metrics_range kube_deployment_status_replicas_available{namespace=invoicing,deployment=invoice-worker}: first=0 last=0 min=0 max=0 — 0 available replicas throughout the incident window
- kb_search matched runbook: 'A CiliumNetworkPolicy that omits a caller makes it fail its readiness probe' — exact same pattern: policy omits the actual caller, probe fails, Deployment reports 0 available replicas

## Cause

1. **The NetworkPolicy invoicing/tax-api allows ingress to tax-api:8080 ONLY from pods labeled app.kubernetes.io/name: invoice-api, but the actual caller is the invoice-worker Deployment whose pods carry app.kubernetes.io/name: invoice-worker. There is no invoice-api Deployment in the invoicing namespace (only invoice-worker and tax-api exist), so the ingress from.podSelector matches nothing and the policy denies all traffic from the only real caller. Cilium enforces this as POLICY_DENIED, so invoice-worker's readiness probe (wget -T 3 -qO- http://tax-api:8080/) times out, the pod stays Running/ready=0/1, and the Deployment reports 0 of 1 replicas available.** (94%)

## Resolution

- Fix the NetworkPolicy invoicing/tax-api ingress from.podSelector to allow app.kubernetes.io/name: invoice-worker (the actual caller) instead of app.kubernetes.io/name: invoice-api (which does not exist). Alternatively, add a second ingress from clause for app.kubernetes.io/name: invoice-worker. After the policy update, the readiness probe should succeed within its next check window (periodSeconds=10) and the Deployment will report available replicas. (reversible=true)

## Unresolved

- The exact intent of the NetworkPolicy's ingress allowlist is unknown: whether 'invoice-api' was a typo for 'invoice-worker', or whether a separate invoice-api service was planned but never created. A human should confirm which app labels should be permitted before applying the fix.


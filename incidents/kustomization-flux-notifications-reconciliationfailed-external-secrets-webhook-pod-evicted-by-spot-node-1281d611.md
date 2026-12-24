---
type: Incident
title: Kustomization/flux-notifications ReconciliationFailed — external-secrets-webhook pod evicted by spot node…
description: 'Karpenter spot node terminations (2 spot instances terminated in the ''default'' nodepool per cloud_resource_health) evicted the external-secrets-webhook pod (original pod external-secrets-webhook-65b58cdd57-6jx8j on instance 100.64.20.31). Because Deployment/security/external-secrets-webhook is configured with replicas: 1, the eviction left Service/external-secrets-webhook with zero backing endpoints. The ExternalSecret/flux-system/flux-slack-app dry-run validation at 08:03:02Z failed with ''no endpoints available for service external-secrets-webhook'', causing Kustomization/flux-system/flux-notifications to report ReconciliationFailed.'
resource: security/external-secrets-webhook
alert_resource: flux-system/flux-notifications
tags:
    - runlore
    - incident
    - deployment
    - security
timestamp: "2026-12-24T08:28:24Z"
fingerprint: 1281d611700b919dd2a6e5f59e5d1618ffc6137b115d2c4100ebb51b67e528d1
confidence: 0.82
provenance:
    - No GitOps change; Karpenter spot node termination (Server.SpotInstanceTermination) at ~08:02Z evicted external-secrets-webhook pod
origin: runlore
---

## Decision

- **why keep:** Karpenter spot node terminations (2 spot instances terminated in the 'default' nodepool per cloud_resource_health) evicted the external-secrets-webhook pod (original pod external-secrets-webhook-65b58cdd57-6jx8j on instance 100.64.20.31). Because Deployment/security/external-secrets-webhook is configured with replicas: 1, the eviction left Service/external-secrets-webhook with zero backing endpoints. The ExternalSecret/flux-system/flux-slack-app dry-run validation at 08:03:02Z failed with 'no endpoints available for service external-secrets-webhook', causing Kustomization/flux-system/flux-notifications to report ReconciliationFailed.
- **confidence:** 82%
- **provenance:** No GitOps change; Karpenter spot node termination (Server.SpotInstanceTermination) at ~08:02Z evicted external-secrets-webhook pod

## Symptom

Kustomization/flux-notifications ReconciliationFailed — external-secrets-webhook pod evicted by spot node termination left zero webhook endpoints (self-healed)

Affected resource: Deployment security/external-secrets-webhook

## Investigate

- gitops_resource_status Kustomization/flux-notifications: Ready=True (ReconciliationSucceeded at 08:22:04Z), with Warning ReconciliationFailed event at 08:03:02Z: 'ExternalSecret/flux-system/flux-slack-app dry-run failed (InternalError): ... no endpoints available for service external-secrets-webhook'
- resource_spec Deployment/security/external-secrets-webhook: spec.replicas = 1 (single replica — any eviction leaves zero endpoints)
- query_metrics_range up{namespace=security,pod=~external-secrets-webhook.*}: two pods observed — original external-secrets-webhook-65b58cdd57-6jx8j (instance 100.64.20.31, up=1 from 07:10) and replacement external-secrets-webhook-65b58cdd57-dbb7f (instance 100.64.175.143, up=1 first at 08:04:00Z), confirming pod replacement around the failure time
- kube_events security: Pod/kyverno-admission-controller-76f45c9b97-r5hxf Evicted: 'Evicted pod: Forceful Termination' at 08:03:07Z; Pod/external-secrets-webhook-65b58cdd57-dbb7f Scheduled at 08:02:34Z, Started at 08:02:47Z on ip-10-0-44-158
- cloud_resource_health: 'Karpenter nodepool default: instances=8 spot=8 terminated=2 spot-term-reasons=[Server.SpotInstanceTermination]' — 2 spot instances terminated
- pod_status security: all security pods (kyverno, cert-manager, external-secrets, zitadel) have ages ~18-20m at time of check, consistent with mass eviction/rescheduling around 08:02-08:04
- what_changed namespace=security: only crds-external-secrets and crds-kyverno Kustomization syncs, both from November (2026-11-10 and 2026-11-11) — no recent GitOps change to security namespace
- kube_events security: SQLInstance/xplane-zitadel ComposeResources failed at 08:03:04Z with the same 'no endpoints available for service external-secrets-webhook' error — the webhook outage affected multiple controllers (Flux kustomize-controller AND Crossplane), confirming the webhook is required for all ExternalSecret operations
- The external-secrets Helm chart (v2.15.0 per Deployment image) defaults its ValidatingWebhookConfiguration failurePolicy to Fail, which means any webhook unavailability rejects the request rather than allowing it through

## Cause

1. **Karpenter spot node terminations (2 spot instances terminated in the 'default' nodepool per cloud_resource_health) evicted the external-secrets-webhook pod (original pod external-secrets-webhook-65b58cdd57-6jx8j on instance 100.64.20.31). Because Deployment/security/external-secrets-webhook is configured with replicas: 1, the eviction left Service/external-secrets-webhook with zero backing endpoints. The ExternalSecret/flux-system/flux-slack-app dry-run validation at 08:03:02Z failed with 'no endpoints available for service external-secrets-webhook', causing Kustomization/flux-system/flux-notifications to report ReconciliationFailed.** (82%) — change: No GitOps change; Karpenter spot node termination (Server.SpotInstanceTermination) at ~08:02Z evicted external-secrets-webhook pod
2. **The external-secrets ValidatingWebhookConfiguration likely uses failurePolicy: Fail (the default for external-secrets), which converts the transient 'no endpoints' condition into a hard rejection of all ExternalSecret operations rather than allowing them through. This is why the flux-notifications dry-run failed entirely instead of proceeding without validation. (Could not directly confirm failurePolicy due to RBAC — see data_gaps.)** (42%)

## Resolution

- Increase Deployment/security/external-secrets-webhook replicas to >=2 with anti-affinity/topologySpreadConstraints so a single node eviction never removes all webhook endpoints. Additionally, add a PodDisruptionBudget (minAvailable: 1) to prevent voluntary eviction of the last replica. This mirrors the recurring pattern documented in the KB incident (karpenter-nodepools ArtifactFailed) where node rotation evicted admission-webhook pods and caused cascading GitOps reconciliation failures. (reversible=true)
- If appropriate for this cluster's risk model, consider setting the external-secrets ValidatingWebhookConfiguration failurePolicy to Ignore (or adding a namespaceSelector exempting critical system namespaces like flux-system) so that a transient webhook outage does not hard-block GitOps reconciliation of ExternalSecrets. This requires human review of the security trade-off. (reversible=true)

## Unresolved

- Which specific spot instances were terminated and whether they hosted the original external-secrets-webhook-6jx8j pod could not be pinpointed, since the original pod's node IP (100.64.20.31) was not directly mapped to an EC2 instance-id in the available data. The causal chain (spot termination → pod eviction → zero endpoints) is well-supported but the specific instance identity is not confirmed.

## Citations

[1] No GitOps change; Karpenter spot node termination (Server.SpotInstanceTermination) at ~08:02Z evicted external-secrets-webhook pod


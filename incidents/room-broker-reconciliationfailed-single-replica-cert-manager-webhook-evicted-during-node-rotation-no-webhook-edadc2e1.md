---
type: Incident
title: 'room-broker ReconciliationFailed: single-replica cert-manager-webhook evicted during node rotation → no webhook…'
description: 'The cert-manager-webhook Deployment (security/cert-manager-webhook) runs with spec.replicas=1 and no PodDisruptionBudget, so when its pod cert-manager-webhook-57f565cf59-qx2f6 was Evicted at 2026-12-20T14:13:37Z (reason: ''Evicted pod: Underutilized'' — a node consolidation/rotation decision consistent with Karpenter node churn of default terminated=3 / agents-gvisor terminated=3), the cert-manager-webhook Service immediately had zero endpoints. When Flux''s kustomize-controller reconciled Kustomization flux-system/room-broker at 14:15:52Z, the server-side dry-run of Certificate/agent-system/room-broker-tls called the cert-manager validating webhook (webhook.cert-manager.io), which failed with ''no endpoints available for service cert-manager-webhook'' → ReconciliationFailed. The Kustomization self-healed on its next run at 14:16:23Z once the replacement webhook pod (cert-manager-webhook-57f565cf59-h7kzv) started serving, and was fully Ready=True by 14:27:29Z.'
resource: security/cert-manager-webhook
alert_resource: flux-system/room-broker
tags:
    - runlore
    - incident
    - deployment
    - security
timestamp: "2026-12-20T14:35:57Z"
fingerprint: edadc2e194ebf063acced040c5f9db9ae7a51071a2fa84d18c6f0f659f45136b
confidence: 0.78
provenance:
    - No GitOps change; node consolidation/rotation evicted the single cert-manager-webhook replica at 2026-12-20T14:13:37Z
origin: runlore
---

## Decision

- **why keep:** The cert-manager-webhook Deployment (security/cert-manager-webhook) runs with spec.replicas=1 and no PodDisruptionBudget, so when its pod cert-manager-webhook-57f565cf59-qx2f6 was Evicted at 2026-12-20T14:13:37Z (reason: 'Evicted pod: Underutilized' — a node consolidation/rotation decision consistent with Karpenter node churn of default terminated=3 / agents-gvisor terminated=3), the cert-manager-webhook Service immediately had zero endpoints. When Flux's kustomize-controller reconciled Kustomization flux-system/room-broker at 14:15:52Z, the server-side dry-run of Certificate/agent-system/room-broker-tls called the cert-manager validating webhook (webhook.cert-manager.io), which failed with 'no endpoints available for service cert-manager-webhook' → ReconciliationFailed. The Kustomization self-healed on its next run at 14:16:23Z once the replacement webhook pod (cert-manager-webhook-57f565cf59-h7kzv) started serving, and was fully Ready=True by 14:27:29Z.
- **confidence:** 78%
- **provenance:** No GitOps change; node consolidation/rotation evicted the single cert-manager-webhook replica at 2026-12-20T14:13:37Z

## Symptom

room-broker ReconciliationFailed: single-replica cert-manager-webhook evicted during node rotation → no webhook endpoints for ~1 min; self-healed

Affected resource: Deployment security/cert-manager-webhook

## Investigate

- kube_events(security): '2026-12-20T14:13:37Z Normal Pod/cert-manager-webhook-57f565cf59-qx2f6 Killing: Stopping container cert-manager-webhook' and 'Evicted: Evicted pod: Underutilized' — the single webhook replica was evicted
- kube_events(security): '2026-12-20T14:15:08Z Warning Pod/cert-manager-webhook-57f565cf59-h7kzv FailedCreatePodSandBox ... plugin type="cilium-cni" failed (add): unable to create endpoint: Cilium API client timeout exceeded' — replacement pod delayed on new node ip-10-0-0-55
- gitops_resource_status(Kustomization flux-system/room-broker): event '2026-12-20T14:15:52Z Warning ReconciliationFailed(x2) Certificate/agent-system/room-broker-tls dry-run failed (InternalError): failed calling webhook webhook.cert-manager.io: no endpoints available for service cert-manager-webhook', followed by '2026-12-20T14:16:23Z Normal ReconciliationSucceeded' and '2026-12-20T14:27:29Z Normal ReconciliationSucceeded' — Ready=True, recovered
- resource_spec(Deployment security/cert-manager-webhook): spec.replicas=1, status.readyReplicas=1, no PDB listed; list_resources(PodDisruptionBudget, security) returned only external-secrets-pdb, kyverno-admission-controller, xplane-zitadel-cnpg-cluster-primary — no PDB protects cert-manager-webhook
- pod_status(security): cert-manager-webhook-57f565cf59-h7kzv Running ready=1/1 age=18m on node ip-10-0-0-55 (a newly-provisioned node, distinct from the 2h-old control-plane pods on ip-10-0-8-144) — confirms the pod was freshly rescheduled after eviction
- cloud_resource_health: Karpenter nodepool default instances=9 terminated=3, agents-gvisor instances=4 terminated=3 — active node churn consistent with consolidation-driven eviction
- query_metrics_range(sum(up{namespace=security,pod=~cert-manager-webhook.*})): trend shows min=0 at 2026-12-20T14:14:00Z (webhook down) recovering to last=1 — corroborates the ~1-2 min gap with zero healthy webhook pods
- kube_events(security): '2026-12-20T14:15:08Z Warning Pod/cert-manager-webhook-57f565cf59-h7kzv FailedCreatePodSandBox ... plugin type="cilium-cni" failed (add): unable to create endpoint: Cilium API client timeout exceeded'
- query_metrics_range(sum(cilium_operator_ipam_nodes{category="at-capacity"})): first=0 last=0 min=0 max=0 across the full 120m window — rules out the IPAM-exhaustion root cause documented in the victoria-logs runbook
- kube_events(security): '2026-12-20T14:16:00Z Pulling image', '14:16:02Z Pulled', '14:16:02Z Created', '14:16:02Z Started' — Cilium recovered and the pod came up ~54s after the sandbox failure

## Cause

1. **The cert-manager-webhook Deployment (security/cert-manager-webhook) runs with spec.replicas=1 and no PodDisruptionBudget, so when its pod cert-manager-webhook-57f565cf59-qx2f6 was Evicted at 2026-12-20T14:13:37Z (reason: 'Evicted pod: Underutilized' — a node consolidation/rotation decision consistent with Karpenter node churn of default terminated=3 / agents-gvisor terminated=3), the cert-manager-webhook Service immediately had zero endpoints. When Flux's kustomize-controller reconciled Kustomization flux-system/room-broker at 14:15:52Z, the server-side dry-run of Certificate/agent-system/room-broker-tls called the cert-manager validating webhook (webhook.cert-manager.io), which failed with 'no endpoints available for service cert-manager-webhook' → ReconciliationFailed. The Kustomization self-healed on its next run at 14:16:23Z once the replacement webhook pod (cert-manager-webhook-57f565cf59-h7kzv) started serving, and was fully Ready=True by 14:27:29Z.** (78%) — change: No GitOps change; node consolidation/rotation evicted the single cert-manager-webhook replica at 2026-12-20T14:13:37Z
2. **The replacement cert-manager-webhook pod (cert-manager-webhook-57f565cf59-h7kzv) experienced a transient Cilium CNI setup failure on the freshly-provisioned node ip-10-0-0-55: 'FailedCreatePodSandBox ... cilium-cni failed (add): unable to create endpoint: Cilium API client timeout exceeded' at 14:15:08Z. This extended the webhook downtime window by ~1 min until Cilium completed endpoint registration and the container could start at 14:16:02Z. This was a transient new-node bring-up delay, NOT the IPAM-capacity-exhaustion failure mode (cilium_operator_ipam_nodes{category="at-capacity"}=0 throughout the window).** (45%)

## Resolution

- Increase resilience of the cert-manager validating webhook so a single pod eviction cannot zero its endpoints: (1) scale cert-manager-webhook Deployment security/cert-manager-webhook to replicas>=2 with topologySpreadConstraints / podAntiAffinity across nodes/AZs, and (2) add a PodDisruptionBudget (minAvailable: 1) so voluntary evictions cannot remove all replicas at once. This addresses the same single-replica-webhook fragility noted as a compounding factor in the past incident (kyverno-svc no-endpoints during node rotation). The room-broker Kustomization itself needs no action — it already self-healed. (reversible=true)

## Unresolved

- The exact cloud-control-plane trigger for the node consolidation that evicted cert-manager-webhook (EKS managed-nodegroup rotation vs Karpenter consolidation vs spot reclamation) was not definitively isolated — the 'Evicted: Underutilized' message and Karpenter terminated=3 counts point to consolidation, but a specific TerminateInstances/CompleteLifecycleAction event was not captured within the truncated CloudTrail window.

## Citations

[1] No GitOps change; node consolidation/rotation evicted the single cert-manager-webhook replica at 2026-12-20T14:13:37Z


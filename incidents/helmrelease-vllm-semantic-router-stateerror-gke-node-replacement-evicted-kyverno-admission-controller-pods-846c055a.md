---
type: Incident
title: HelmRelease/vllm-semantic-router StateError — GKE node replacement evicted Kyverno admission-controller pods,…
description: GKE replaced node gke-gcp-0-static-9008958c-d5nf (~18:18-18:19), which was hosting the Kyverno admission-controller pods (kyverno-admission-controller-5cccc5cd44-2884r, -pf7xb). During the ~5 minute window before the replacement pods (2lhhg, 66t6w) on node gke-gcp-0-static-9008958c-h52g became Ready, the kyverno-svc service had no endpoints, so the validating webhook vpol.validate.kyverno.svc-fail-64224f84 rejected ALL pod creation calls with 'no endpoints available for service kyverno-svc'. This blocked the HelmRelease/vllm-semantic-router dry-run (which the helm-controller uses to determine release state), causing the StateError alert. The incident self-healed once the new Kyverno pods became Ready at ~18:19:14.
resource: security/kyverno-admission-controller
alert_resource: llm/vllm-semantic-router
tags:
    - runlore
    - incident
    - pod
    - security
timestamp: "2026-12-15T18:57:26Z"
fingerprint: 846c055ad141701ec3db2db7a9187d5d59ffc42e139a9ac3ba42d26c11967265
confidence: 0.82
provenance:
    - GKE node replacement of gke-gcp-0-static-9008958c-d5nf at 2026-12-15T18:18-18:19Z (no GitOps change)
origin: runlore
---

## Decision

- **why keep:** GKE replaced node gke-gcp-0-static-9008958c-d5nf (~18:18-18:19), which was hosting the Kyverno admission-controller pods (kyverno-admission-controller-5cccc5cd44-2884r, -pf7xb). During the ~5 minute window before the replacement pods (2lhhg, 66t6w) on node gke-gcp-0-static-9008958c-h52g became Ready, the kyverno-svc service had no endpoints, so the validating webhook vpol.validate.kyverno.svc-fail-64224f84 rejected ALL pod creation calls with 'no endpoints available for service kyverno-svc'. This blocked the HelmRelease/vllm-semantic-router dry-run (which the helm-controller uses to determine release state), causing the StateError alert. The incident self-healed once the new Kyverno pods became Ready at ~18:19:14.
- **confidence:** 82%
- **provenance:** GKE node replacement of gke-gcp-0-static-9008958c-d5nf at 2026-12-15T18:18-18:19Z (no GitOps change)

## Symptom

HelmRelease/vllm-semantic-router StateError — GKE node replacement evicted Kyverno admission-controller pods, causing transient webhook outage

Affected resource: Pod security/kyverno-admission-controller-5cccc5cd44-2884r

## Investigate

- kube_events (llm): FailedCreate ReplicaSet/vllm-semantic-router-564fcd7c8c at 2026-12-15T18:18:16Z: 'failed calling webhook vpol.validate.kyverno.svc-fail-64224f84: ... no endpoints available for service kyverno-svc', repeated x15 at 18:19:18
- pod_status (security): kyverno-admission-controller-5cccc5cd44-2lhhg and -66t6w are Running ready=2/2 age=34m (restarted during incident), on node gke-gcp-0-static-9008958c-h52g; old pods -2884r and -pf7xb are gone
- kube_events (security, all_types): at 18:18:11 new pods Scheduled to gke-gcp-0-static-9008958c-h52g; containers Started at 18:19:14; at 18:19:18 TaintManagerEviction 'Cancelling deletion of Pod kyverno-admission-controller-5cccc5cd44-2884r' (old pod being evicted from d5nf)
- query_metrics_range kube_node_status_condition: node gke-gcp-0-static-9008958c-d5nf went NotReady (max=1 at 2026-12-15T18:18:00Z), recovered to 0 — the only static node that went down
- cloud_what_changed (failed_only, resource=gke-gcp-0-static-9008958c-d5nf): at 18:19:17 kube-proxy pod delete FAILED NOT_FOUND; at 18:19:09 node-controller patch FAILED ABORTED (object modified); at 18:19:19 io.k8s.core.v1.nodes.create by system:node — node was recreated/replaced
- gitops_resource_status HelmRelease/llm/vllm-semantic-router: NOW Ready=True (InstallSucceeded) — 'Helm install succeeded for release llm/vllm-semantic-router.v1 with chart semantic-router@0.2.0+c5967d17c22a' — the StateError was transient and has self-healed
- helm-controller logs: at 18:29:19Z 'release in-sync with desired state' for vllm-semantic-router — fully recovered
- resource_spec HelmRelease/security/kyverno: spec.values.admissionController.replicas=2, podDisruptionBudget.enabled=true, minAvailable=1 — only 2 replicas, PDB allows 1 to be down
- kube_events (llm): webhook name is 'vpol.validate.kyverno.svc-fail-64224f84' — the '-fail' suffix indicates failurePolicy=Fail, which rejects rather than skips when the webhook is unreachable
- kb_search: prior incident '[Pre-existing/recurrent] karpenter-nodepools ArtifactFailed' documented the exact same Kyverno webhook failure pattern and recommended 'Consider failurePolicy: IfNotPresent for the kyverno webhook' to avoid blocking critical system namespace operations during Kyverno pod restarts
- security namespace events show the same webhook outage also blocked Crossplane/CNPG webhooks: 'no endpoints available for service cnpg-webhook-service' at 18:20-18:21 — the disruption was cluster-wide, not specific to vllm-semantic-router

## Cause

1. **GKE replaced node gke-gcp-0-static-9008958c-d5nf (~18:18-18:19), which was hosting the Kyverno admission-controller pods (kyverno-admission-controller-5cccc5cd44-2884r, -pf7xb). During the ~5 minute window before the replacement pods (2lhhg, 66t6w) on node gke-gcp-0-static-9008958c-h52g became Ready, the kyverno-svc service had no endpoints, so the validating webhook vpol.validate.kyverno.svc-fail-64224f84 rejected ALL pod creation calls with 'no endpoints available for service kyverno-svc'. This blocked the HelmRelease/vllm-semantic-router dry-run (which the helm-controller uses to determine release state), causing the StateError alert. The incident self-healed once the new Kyverno pods became Ready at ~18:19:14.** (82%) — change: GKE node replacement of gke-gcp-0-static-9008958c-d5nf at 2026-12-15T18:18-18:19Z (no GitOps change)
2. **The Kyverno admission webhook is configured with failurePolicy=Fail (the vpol.validate.kyverno.svc-fail-64224f84 webhook), meaning when the Kyverno admission-controller pods are unavailable, pod creation is REJECTED rather than skipped. With only 2 replicas and a PDB of minAvailable=1, a single node replacement can briefly take both pods offline (or leave them in a not-yet-Ready state simultaneously), making the entire cluster unable to create pods — a systemic availability risk that amplifies any Kyverno pod disruption into a cluster-wide pod creation outage.** (45%)

## Resolution

- Increase Kyverno admission-controller resilience: (1) Add anti-affinity/topologySpreadConstraints so the 2 replicas are never co-located on the same node (they were both on d5nf when it was replaced); (2) Consider raising replicas to 3 with minAvailable=2 so a single node loss cannot take the webhook below quorum; (3) Evaluate setting failurePolicy=IfNotPresent for system namespaces (flux-system, kube-system) so GitOps reconciliation is not blocked during Kyverno pod restarts. The KB precedent for the identical prior incident recommends the same. (reversible=true)

## Unresolved

- The specific GKE-internal reason for replacing node gke-gcp-0-static-9008958c-d5nf (auto-repair, auto-upgrade, host error, or preemption) is not visible in the available cloud audit logs — only the recreation sequence is visible

## Citations

[1] GKE node replacement of gke-gcp-0-static-9008958c-d5nf at 2026-12-15T18:18-18:19Z (no GitOps change)


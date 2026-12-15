---
type: Incident
title: Kustomization/apps ReconciliationFailed — GKE node replacement took down both co-located Kyverno…
description: GKE node gke-gcp-0-static-9008958c-d5nf was replaced at ~18:18Z (node Ready condition went false at 18:18:00Z; new node created via io.k8s.core.v1.nodes.create at 18:19:19Z, new CSINode/CiliumNode/kube-proxy created at 18:19:19-49Z, disks attached at 18:19:53-18:20:01Z). Both kyverno-admission-controller replicas (pods 2884r and pf7xb) were co-located on this node (host_ip=10.10.0.8) and terminated simultaneously at 18:17:51Z ('stopping registered resources sync' / 'terminated' in logs). New replacement pods (2lhhg, 66t6w) on node gke-gcp-0-static-9008958c-h52g did not become Ready until 18:20:00Z. The Flux Kustomization/apps dry-run at 18:18:38Z hit the Kyverno validating webhook vpol.validate.kyverno.svc-fail-64224f84 during this ~2-minute gap when no endpoints were available for service kyverno-svc, producing the ReconciliationFailed. The Kustomization self-healed — 486 subsequent ReconciliationSucceeded events, last at 19:07:21Z.
resource: security/kyverno-admission-controller
alert_resource: flux-system/apps
tags:
    - runlore
    - incident
    - deployment
    - security
timestamp: "2026-12-15T19:15:09Z"
fingerprint: 7a28544b4a176946e6a951147eb5e52a013df7711dc5af8b191a8a117bf6c150
confidence: 0.85
provenance:
    - GKE node gke-gcp-0-static-9008958c-d5nf replacement at 2026-12-15T18:18Z (no GitOps change)
origin: runlore
---

## Decision

- **why keep:** GKE node gke-gcp-0-static-9008958c-d5nf was replaced at ~18:18Z (node Ready condition went false at 18:18:00Z; new node created via io.k8s.core.v1.nodes.create at 18:19:19Z, new CSINode/CiliumNode/kube-proxy created at 18:19:19-49Z, disks attached at 18:19:53-18:20:01Z). Both kyverno-admission-controller replicas (pods 2884r and pf7xb) were co-located on this node (host_ip=10.10.0.8) and terminated simultaneously at 18:17:51Z ('stopping registered resources sync' / 'terminated' in logs). New replacement pods (2lhhg, 66t6w) on node gke-gcp-0-static-9008958c-h52g did not become Ready until 18:20:00Z. The Flux Kustomization/apps dry-run at 18:18:38Z hit the Kyverno validating webhook vpol.validate.kyverno.svc-fail-64224f84 during this ~2-minute gap when no endpoints were available for service kyverno-svc, producing the ReconciliationFailed. The Kustomization self-healed — 486 subsequent ReconciliationSucceeded events, last at 19:07:21Z.
- **confidence:** 85%
- **provenance:** GKE node gke-gcp-0-static-9008958c-d5nf replacement at 2026-12-15T18:18Z (no GitOps change)

## Symptom

Kustomization/apps ReconciliationFailed — GKE node replacement took down both co-located Kyverno admission-controller pods (self-healed)

Affected resource: Deployment security/kyverno-admission-controller

## Investigate

- query_metrics_range kube_node_status_condition: node gke-gcp-0-static-9008958c-d5nf Ready=true dropped to Ready=false at exactly 18:18:00Z (biggest jump -1@18:18:00Z), recovering by 18:20:00Z
- cloud_what_changed for d5nf: kube-proxy pod deleted (FAILED NOT_FOUND) at 18:19:17Z, new node created at 18:19:19Z (io.k8s.core.v1.nodes.create), new CSINode created at 18:19:20Z, CiliumNode created at 18:19:49Z, disks attached at 18:19:53-18:20:01Z — confirms node replacement
- pod_logs (kyverno container): old pods show 'terminated' and 'stopping registered resources sync' at 18:17:51-52Z (x2 across 2 pods); new pod 2lhhg shows 'started leading' at 18:19:28Z
- query_metrics_range kube_pod_container_status_ready: old pods 2884r/pf7xb Ready=1 at 17:13:00Z then gone; new pods 2lhhg/66t6w Ready=1 starting at 18:20:00Z — confirming the ~2 min gap with no Ready pods
- kube_pod_info: old pods 2884r/pf7xb both on node gke-gcp-0-static-9008958c-d5nf (host_ip=10.10.0.8); new pods 2lhhg/66t6w on node gke-gcp-0-static-9008958c-h52g (host_ip=10.10.0.26)
- gitops_resource_status Kustomization/apps: Ready=True (ReconciliationSucceeded), ReconciliationFailed event at 18:18:38Z with exact webhook error, then 486 ReconciliationSucceeded events through 19:07:21Z
- resource_spec Deployment/kyverno-admission-controller: spec.template.spec.affinity.podAntiAffinity contains only preferredDuringSchedulingIgnoredDuringExecution (weight: 1, topologyKey: kubernetes.io/hostname) — no requiredDuringSchedulingIgnoredDuringExecution entry
- kube_pod_info: both old pods (2884r host_ip=10.10.0.8, pf7xb host_ip=10.10.0.8) were on the same node gke-gcp-0-static-9008958c-d5nf — the weak anti-affinity did not separate them
- resource_spec PodDisruptionBudget/kyverno-admission-controller: spec.minAvailable=1, status.disruptionsAllowed=1, currentHealthy=2 — PDB allows 1 voluntary disruption but cannot prevent both pods being lost when their node fails
- kb_search returned prior incident: 'kyverno admission-controller pods were simultaneously evicted by the same node rotation, causing no endpoints available for service kyverno-svc' with resolution 'Ensure Kyverno admission-controller pods have adequate PDB or are scheduled on nodes not subject to simultaneous rotation' — same recurrence pattern

## Cause

1. **GKE node gke-gcp-0-static-9008958c-d5nf was replaced at ~18:18Z (node Ready condition went false at 18:18:00Z; new node created via io.k8s.core.v1.nodes.create at 18:19:19Z, new CSINode/CiliumNode/kube-proxy created at 18:19:19-49Z, disks attached at 18:19:53-18:20:01Z). Both kyverno-admission-controller replicas (pods 2884r and pf7xb) were co-located on this node (host_ip=10.10.0.8) and terminated simultaneously at 18:17:51Z ('stopping registered resources sync' / 'terminated' in logs). New replacement pods (2lhhg, 66t6w) on node gke-gcp-0-static-9008958c-h52g did not become Ready until 18:20:00Z. The Flux Kustomization/apps dry-run at 18:18:38Z hit the Kyverno validating webhook vpol.validate.kyverno.svc-fail-64224f84 during this ~2-minute gap when no endpoints were available for service kyverno-svc, producing the ReconciliationFailed. The Kustomization self-healed — 486 subsequent ReconciliationSucceeded events, last at 19:07:21Z.** (85%) — change: GKE node gke-gcp-0-static-9008958c-d5nf replacement at 2026-12-15T18:18Z (no GitOps change)
2. **The kyverno-admission-controller Deployment (security/kyverno-admission-controller) has podAntiAffinity set to preferredDuringSchedulingIgnoredDuringExecution with weight 1 — a weak preference, not requiredDuringSchedulingIgnoredDuringExecution. This allowed both replicas to be scheduled on the same node (gke-gcp-0-static-9008958c-d5nf). When that node was replaced, both pods were lost simultaneously, defeating the 2-replica redundancy and the PodDisruptionBudget (minAvailable: 1, disruptionsAllowed: 1). A PDB cannot protect against node failure — it only governs voluntary disruptions like drains/evictions. This is the same pattern documented in the prior Kyverno-webhook-down-during-node-churn incident.** (65%)

## Resolution

- Change the kyverno-admission-controller Deployment's podAntiAffinity from preferredDuringSchedulingIgnoredDuringExecution to requiredDuringSchedulingIgnoredDuringExecution (same topologyKey: kubernetes.io/hostname) so the scheduler is forced to place the 2 replicas on different nodes. This prevents both pods from being lost when a single node is replaced. Additionally, since the node pool 'static' has autoscaling 2..3, ensure at least 2 nodes are available for the required anti-affinity to be satisfiable. The Helm values for the Kyverno chart (security-kyverno HelmRelease) should set admissionController.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution instead of the current preferred variant. (reversible=true)

## Unresolved

- The exact GCP operation that triggered the node d5nf replacement (auto-repair, maintenance event, host error, or preemption) could not be determined from the available audit log entries — only the recreation side was visible. A human with access to GKE node management logs or Compute Engine serial console output for instance gke-gcp-0-static-9008958c-d5nf could determine the trigger.

## Citations

[1] GKE node gke-gcp-0-static-9008958c-d5nf replacement at 2026-12-15T18:18Z (no GitOps change)


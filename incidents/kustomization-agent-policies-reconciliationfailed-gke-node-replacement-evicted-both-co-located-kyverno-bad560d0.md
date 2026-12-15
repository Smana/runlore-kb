---
type: Incident
title: Kustomization/agent-policies ReconciliationFailed — GKE node replacement evicted both co-located Kyverno…
description: 'GKE replaced node gke-gcp-0-static-9008958c-d5nf at ~18:18-18:19Z (node went NotReady at 18:18:00Z, then a NEW node with the same name was created at 18:19:19Z per Cloud Audit Logs: io.k8s.core.v1.nodes.create by system:node, kube-proxy pod deleted-then-recreated). Both Kyverno admission-controller replicas (pods 2884r and pf7xb) were co-located on this single node because the Deployment''s podAntiAffinity is only preferredDuringSchedulingIgnoredDuringExecution with weight 1 (soft), NOT requiredDuringScheduling (hard). When the node was replaced, both pods were lost simultaneously, leaving the kyverno-svc service with zero endpoints and blocking all webhook validations (validate-policy.kyverno.svc, vpol.validate.kyverno.svc-fail) for ~1-44 minutes until new pods rescheduled.'
resource: security/kyverno-admission-controller
alert_resource: flux-system/agent-policies
tags:
    - runlore
    - incident
    - deployment
    - security
timestamp: "2026-12-15T19:10:27Z"
fingerprint: bad560d0860f96d21756e3e3c27055e156d4b903635ad2c12dab43dee26e0f47
confidence: 0.82
provenance:
    - GKE node replacement of gke-gcp-0-static-9008958c-d5nf at 2026-12-15T18:18:00Z–18:19:19Z
origin: runlore
---

## Decision

- **why keep:** GKE replaced node gke-gcp-0-static-9008958c-d5nf at ~18:18-18:19Z (node went NotReady at 18:18:00Z, then a NEW node with the same name was created at 18:19:19Z per Cloud Audit Logs: io.k8s.core.v1.nodes.create by system:node, kube-proxy pod deleted-then-recreated). Both Kyverno admission-controller replicas (pods 2884r and pf7xb) were co-located on this single node because the Deployment's podAntiAffinity is only preferredDuringSchedulingIgnoredDuringExecution with weight 1 (soft), NOT requiredDuringScheduling (hard). When the node was replaced, both pods were lost simultaneously, leaving the kyverno-svc service with zero endpoints and blocking all webhook validations (validate-policy.kyverno.svc, vpol.validate.kyverno.svc-fail) for ~1-44 minutes until new pods rescheduled.
- **confidence:** 82%
- **provenance:** GKE node replacement of gke-gcp-0-static-9008958c-d5nf at 2026-12-15T18:18:00Z–18:19:19Z

## Symptom

Kustomization/agent-policies ReconciliationFailed — GKE node replacement evicted both co-located Kyverno admission-controller pods (soft anti-affinity)

Affected resource: Deployment security/kyverno-admission-controller

## Investigate

- query_metrics_range: kube_node_status_condition{node="gke-gcp-0-static-9008958c-d5nf",status!="true"} max=1 at 2026-12-15T18:18:00Z — node went NotReady exactly when Kyverno webhooks started failing
- cloud_what_changed: 'io.k8s.core.v1.nodes.create by system:node:gke-gcp-0-static-9008958c-d5nf' at 18:19:19Z and 'io.k8s.core.v1.pods.delete by system:gcp-controller-manager — FAILED: NOT_FOUND' for kube-proxy at 18:19:17Z — a new node with the same name was created (full replacement, not a reboot)
- kube_events (flux-system): Kustomization/agent-policies ReconciliationFailed at 18:18:31Z 'no endpoints available for service kyverno-svc'; also agent-gateway at 18:18:21Z, apps at 18:18:38Z, and ReplicaSet/flux-operator FailedCreate at 18:19:16Z
- kube_pod_info metrics: both old pods (2884r, pf7xb) were on node d5nf (host_ip=10.10.0.8); both new pods (2lhhg, 66t6w) rescheduled to node h52g (host_ip=10.10.0.26) at 18:19:36Z — confirming both replicas were co-located on the replaced node
- resource_spec Deployment/kyverno-admission-controller: podAntiAffinity uses preferredDuringSchedulingIgnoredDuringExecution with weight: 1 and topologyKey: kubernetes.io/hostname — a soft constraint that allows co-location
- gitops_resource_status: Kustomization agent-policies Ready=True at 19:02:51Z (ReconciliationSucceeded x91) — the failure was transient and self-healed once Kyverno pods restarted
- kube_events (flux-system): FailedCreatePodSandbox at 18:20:24Z and 18:21:57Z 'cilium-cni failed (add): unable to create endpoint: [PUT /endpoint/{id}][429] putEndpointIdTooManyRequests'
- kube_events (flux-system): GitOperationFailed at 18:19:22Z 'dial tcp: lookup github.com: i/o timeout' — DNS resolution failure
- kube_events (security): cnpg-webhook-service 'no endpoints available' at 18:20:01Z and 18:21:32Z — same pattern as Kyverno, different webhook
- kube_events (flux-system): FailedScheduling at 18:19:40Z '0/6 nodes are available: 2 untolerated taints, 4 Insufficient cpu'

## Cause

1. **GKE replaced node gke-gcp-0-static-9008958c-d5nf at ~18:18-18:19Z (node went NotReady at 18:18:00Z, then a NEW node with the same name was created at 18:19:19Z per Cloud Audit Logs: io.k8s.core.v1.nodes.create by system:node, kube-proxy pod deleted-then-recreated). Both Kyverno admission-controller replicas (pods 2884r and pf7xb) were co-located on this single node because the Deployment's podAntiAffinity is only preferredDuringSchedulingIgnoredDuringExecution with weight 1 (soft), NOT requiredDuringScheduling (hard). When the node was replaced, both pods were lost simultaneously, leaving the kyverno-svc service with zero endpoints and blocking all webhook validations (validate-policy.kyverno.svc, vpol.validate.kyverno.svc-fail) for ~1-44 minutes until new pods rescheduled.** (82%) — change: GKE node replacement of gke-gcp-0-static-9008958c-d5nf at 2026-12-15T18:18:00Z–18:19:19Z
2. **The node replacement cascaded into a broader cluster disruption: CNPG webhook (cnpg-webhook-service.infrastructure.svc) also lost endpoints at 18:20:01Z, Cilium CNI rate-limited pod creation (FailedCreatePodSandbox: putEndpointIdTooManyRequests 429) at 18:20:24Z and 18:21:57Z, DNS resolution timed out for github.com at 18:19:22Z, and flux-operator pods failed to schedule (FailedScheduling: Insufficient cpu) at 18:19:40Z. These compounded the Kyverno outage by preventing rapid rescheduling of pods that depend on admission webhooks, DNS, and CNI — extending the recovery window.** (30%)

## Resolution

- Harden the Kyverno admission-controller Deployment's podAntiAffinity from preferredDuringScheduling (soft, weight 1) to requiredDuringScheduling (hard) on topologyKey kubernetes.io/hostname, so the two replicas are never co-located on the same node. This prevents a single node failure/replacement from taking down all webhook endpoints. Additionally, consider increasing replicas to 3 for a 2-node-failure quorum, and setting the Kyverno webhook failurePolicy to IfNotPresent for critical system namespaces (flux-system, kube-system) to avoid blocking reconciliation during brief webhook outages. (reversible=true)

## Unresolved

- The exact GKE-internal reason for replacing node gke-gcp-0-static-9008958c-d5nf (auto-repair due to unhealthy node, auto-upgrade, scheduled maintenance, or preemptive host event) is not visible in the available Cloud Audit Logs — this requires GKE node pool upgrade history or GCE instance preemption/maintenance tracking.

## Citations

[1] GKE node replacement of gke-gcp-0-static-9008958c-d5nf at 2026-12-15T18:18:00Z–18:19:19Z


---
type: Incident
title: 'xplane-gemma-4-26b unschedulable: GCE L4 GPU quota exceeded preventing node pool provisioning'
description: 'GCE GPU quota exceeded in zone europe-west4-a prevents the GKE cluster autoscaler from provisioning the L4 GPU node that pod xplane-gemma-4-26b-7ccccc5746-q7d8n requires. The pod''s nodeSelector requires cloud.google.com/compute-class: gpu-l4 and requests nvidia.com/gpu: 1, but all 5 cluster nodes are CPU-only. At 2026-12-29T08:20:41Z the compute.instances.insert for gke-gcp-0-nap-g2-standard-4-spot-gpu1-18d4872c-pjdf FAILED with RESOURCE_EXHAUSTED (QUOTA_EXCEEDED), and FailedScaleUp events confirm ''GCE quota exceeded''. The node pool uses spot GPU instances (nap-g2-standard-4-spot-gpu1), which are subject to both quota limits and preemption. A new node pool (nap-g2-standard-4-spot-gpu1-b60zrtul) was created at 08:40:44Z with an instance currently in CREATING/STAGING, but it is not yet confirmed provisioned and may hit the same quota wall.'
resource: llm/xplane-gemma-4-26b
tags:
    - runlore
    - incident
    - deployment
    - llm
timestamp: "2026-12-29T08:44:05Z"
fingerprint: 71ac4ce5cc8ebe112757045e5554ce62bcba1ed1df6768f1ba3a9395493f70c6
confidence: 0.88
provenance:
    - 'compute.instances.insert FAILED: RESOURCE_EXHAUSTED (QUOTA_EXCEEDED) at 2026-12-29T08:20:41Z on gke-gcp-0-nap-g2-standard-4-spot-gpu1-18d4872c-pjdf'
origin: runlore
---

## Decision

- **why keep:** GCE GPU quota exceeded in zone europe-west4-a prevents the GKE cluster autoscaler from provisioning the L4 GPU node that pod xplane-gemma-4-26b-7ccccc5746-q7d8n requires. The pod's nodeSelector requires cloud.google.com/compute-class: gpu-l4 and requests nvidia.com/gpu: 1, but all 5 cluster nodes are CPU-only. At 2026-12-29T08:20:41Z the compute.instances.insert for gke-gcp-0-nap-g2-standard-4-spot-gpu1-18d4872c-pjdf FAILED with RESOURCE_EXHAUSTED (QUOTA_EXCEEDED), and FailedScaleUp events confirm 'GCE quota exceeded'. The node pool uses spot GPU instances (nap-g2-standard-4-spot-gpu1), which are subject to both quota limits and preemption. A new node pool (nap-g2-standard-4-spot-gpu1-b60zrtul) was created at 08:40:44Z with an instance currently in CREATING/STAGING, but it is not yet confirmed provisioned and may hit the same quota wall.
- **confidence:** 88%
- **provenance:** compute.instances.insert FAILED: RESOURCE_EXHAUSTED (QUOTA_EXCEEDED) at 2026-12-29T08:20:41Z on gke-gcp-0-nap-g2-standard-4-spot-gpu1-18d4872c-pjdf

## Symptom

xplane-gemma-4-26b unschedulable: GCE L4 GPU quota exceeded preventing node pool provisioning

Affected resource: Deployment llm/xplane-gemma-4-26b

## Investigate

- pod_status (llm): pod xplane-gemma-4-26b-7ccccc5746-q7d8n is Pending/Unschedulable: '0/5 nodes are available: 5 node(s) didn't match Pod's node affinity/selector. preemption: 0/5 nodes are available: 5 Preemption is not helpful for scheduling.'
- resource_spec (Deployment llm/xplane-gemma-4-26b): spec.template.spec.nodeSelector = cloud.google.com/compute-class: gpu-l4, resources.limits.nvidia.com/gpu = 1, tolerations: nvidia.com/gpu=Exists. status: unavailableReplicas=1, Available=False 'Deployment does not have minimum availability.'
- kube_events (llm): FailedScaleUp at 08:20:43Z: 'Node scale up in zones europe-west4-a associated with this pod failed: GCE quota exceeded. Pod is at risk of not being scheduled.' (4 events across 2 pods)
- cloud_what_changed (failed_only): 2026-12-29T08:20:41Z compute.googleapis.com gce_instance gke-gcp-0-nap-g2-standard-4-spot-gpu1-18d4872c-pjdf — v1.compute.instances.insert FAILED: RESOURCE_EXHAUSTED (QUOTA_EXCEEDED)
- cloud_what_changed (g2-standard): node pool nap-g2-standard-4-spot-gpu1-t1qj7kh8 deleted at 08:20:49Z after quota failure; instance group manager and templates deleted 08:20:53-08:21:00Z
- cloud_resource_health: cluster has 5 nodes across pools static, agents-gvisor, nap-e2-standard-4 — none are GPU pools. New pool nap-g2-standard-4-spot-gpu1-b60zrtul status=RUNNING with instance gke-gcp-0-nap-g2-standard-4-spot-gpu1-9e869c24-dllz in CREATING (STAGING) state.
- query_metrics: kube_deployment_status_replicas_available{namespace="llm",deployment="xplane-gemma-4-26b"} = 0 (confirmed now and flat at 0 across the full 60m range since 07:50:24Z)
- kube_events (pod-scoped): NotTriggerScaleUp x177 events from 08:36:26Z — 'Pod didn't trigger scale-up' — autoscaler stopped attempting after quota failure

## Cause

1. **GCE GPU quota exceeded in zone europe-west4-a prevents the GKE cluster autoscaler from provisioning the L4 GPU node that pod xplane-gemma-4-26b-7ccccc5746-q7d8n requires. The pod's nodeSelector requires cloud.google.com/compute-class: gpu-l4 and requests nvidia.com/gpu: 1, but all 5 cluster nodes are CPU-only. At 2026-12-29T08:20:41Z the compute.instances.insert for gke-gcp-0-nap-g2-standard-4-spot-gpu1-18d4872c-pjdf FAILED with RESOURCE_EXHAUSTED (QUOTA_EXCEEDED), and FailedScaleUp events confirm 'GCE quota exceeded'. The node pool uses spot GPU instances (nap-g2-standard-4-spot-gpu1), which are subject to both quota limits and preemption. A new node pool (nap-g2-standard-4-spot-gpu1-b60zrtul) was created at 08:40:44Z with an instance currently in CREATING/STAGING, but it is not yet confirmed provisioned and may hit the same quota wall.** (88%) — change: compute.instances.insert FAILED: RESOURCE_EXHAUSTED (QUOTA_EXCEEDED) at 2026-12-29T08:20:41Z on gke-gcp-0-nap-g2-standard-4-spot-gpu1-18d4872c-pjdf

## Resolution

- No action suggested by the investigation — see `## Unresolved`.

## Unresolved

- Whether the new node pool nap-g2-standard-4-spot-gpu1-b60zrtul (instance in CREATING/STAGING since 08:40:58Z) will successfully provision or hit the same quota limit — this requires monitoring for the next few minutes.
- Whether the GPU quota limit was recently reduced or if this is a steady-state constraint that will affect all future GPU workload scheduling in this zone.

## Citations

[1] compute.instances.insert FAILED: RESOURCE_EXHAUSTED (QUOTA_EXCEEDED) at 2026-12-29T08:20:41Z on gke-gcp-0-nap-g2-standard-4-spot-gpu1-18d4872c-pjdf


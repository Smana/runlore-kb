---
type: Incident
title: flux-notifications ArtifactFailed — source-controller PVC stuck during EKS node rotation (self-healed)
description: EKS managed-nodegroup rotation (CompleteLifecycleAction by EKS at 2026-12-02T09:08:48Z) terminated node i-0a90b9208a7effbb0, which was hosting the source-controller pod. Its RWO EBS PVC (pvc-f3f5ff94-fb89-4271-9ec2-4a909ff99422) remained attached to the terminating pod (source-controller-6bdbbd975-hvxqg) on the dead node, causing a ~1min window (09:09:34→09:10:33) where the source-controller could not start and serve artifacts. The flux-notifications Kustomization — whose sourceRef is ExternalArtifact/flux-artifact served by source-controller — reported ArtifactFailed ('Source is not ready, artifact not found') during this window. The incident self-healed at 09:11:20Z when the PVC detached, reattached to the new pod on ip-10-0-40-135, and source-controller resumed serving artifacts.
resource: flux-system/source-controller
alert_resource: flux-system/flux-notifications
tags:
    - runlore
    - incident
    - pod
    - flux-system
timestamp: "2026-12-02T09:14:16Z"
fingerprint: 6aa161d181db04b47b7893ede0802fd761de3073dec5e2e501fca1cf1d7e707d
confidence: 0.8
provenance:
    - EKS managed-nodegroup rotation — CompleteLifecycleAction by EKS at 2026-12-02T09:08:48Z for ASG eks-main-e37b667ecb5802eaaa7cd81dd3
origin: runlore
---

## Decision

- **why keep:** EKS managed-nodegroup rotation (CompleteLifecycleAction by EKS at 2026-12-02T09:08:48Z) terminated node i-0a90b9208a7effbb0, which was hosting the source-controller pod. Its RWO EBS PVC (pvc-f3f5ff94-fb89-4271-9ec2-4a909ff99422) remained attached to the terminating pod (source-controller-6bdbbd975-hvxqg) on the dead node, causing a ~1min window (09:09:34→09:10:33) where the source-controller could not start and serve artifacts. The flux-notifications Kustomization — whose sourceRef is ExternalArtifact/flux-artifact served by source-controller — reported ArtifactFailed ('Source is not ready, artifact not found') during this window. The incident self-healed at 09:11:20Z when the PVC detached, reattached to the new pod on ip-10-0-40-135, and source-controller resumed serving artifacts.
- **confidence:** 80%
- **provenance:** EKS managed-nodegroup rotation — CompleteLifecycleAction by EKS at 2026-12-02T09:08:48Z for ASG eks-main-e37b667ecb5802eaaa7cd81dd3

## Symptom

flux-notifications ArtifactFailed — source-controller PVC stuck during EKS node rotation (self-healed)

Affected resource: Pod flux-system/source-controller-6bdbbd975-nbqdj

## Investigate

- kube_events: FailedAttachVolume at 09:09:34Z — 'Waiting for detach for volume pvc-f3f5ff94-fb89-4271-9ec2-4a909ff99422 Volume is already used by pod(s) source-controller-6bdbbd975-hvxqg' (the old pod on the terminated node)
- cloud_what_changed: CompleteLifecycleAction by EKS at 09:08:48Z for ASG eks-main-e37b667ecb5802eaaa7cd81dd3; DeregisterTargets for i-0a90b9208a7effbb0 at 09:08:33Z; CreateFleet/RunInstances by AutoScaling at 09:08:42Z (replacement node)
- cloud_resource_health: EC2 i-0a90b9208a7effbb0 state=terminated
- resource_spec Pod/source-controller-6bdbbd975-nbqdj: status.phase=Running, container started at 09:10:46Z, PVC source-controller mounted at /data via persistentVolumeClaim
- kube_events: FailedAttachVolume (x6) at 09:10:16Z — 'CSINode ip-10-0-40-135 does not contain driver ebs.csi.aws.com' (new node not yet registered)
- kube_events: SuccessfulAttachVolume at 09:10:33Z — PVC finally attached
- query_metrics_range: kube_pod_status_phase Pending=1 from 09:09:47→09:11:17, then Running=1 at 09:11:17Z
- gitops_resource_status flux-notifications: was Ready=False (ArtifactFailed) 'Source is not ready, artifact not found', now Ready=True (ReconciliationSucceeded) at 09:11:56Z
- controller_logs kustomize-controller: at 09:11:20Z 'All dependencies are ready, proceeding with reconciliation' → 'server-side apply completed' for flux-notifications
- kb_search: past incident 'karpenter-nodepools ArtifactFailed' documents the same RWO PVC + EKS node rotation Multi-Attach failure pattern as a recurrent cause

## Cause

1. **EKS managed-nodegroup rotation (CompleteLifecycleAction by EKS at 2026-12-02T09:08:48Z) terminated node i-0a90b9208a7effbb0, which was hosting the source-controller pod. Its RWO EBS PVC (pvc-f3f5ff94-fb89-4271-9ec2-4a909ff99422) remained attached to the terminating pod (source-controller-6bdbbd975-hvxqg) on the dead node, causing a ~1min window (09:09:34→09:10:33) where the source-controller could not start and serve artifacts. The flux-notifications Kustomization — whose sourceRef is ExternalArtifact/flux-artifact served by source-controller — reported ArtifactFailed ('Source is not ready, artifact not found') during this window. The incident self-healed at 09:11:20Z when the PVC detached, reattached to the new pod on ip-10-0-40-135, and source-controller resumed serving artifacts.** (80%) — change: EKS managed-nodegroup rotation — CompleteLifecycleAction by EKS at 2026-12-02T09:08:48Z for ASG eks-main-e37b667ecb5802eaaa7cd81dd3

## Resolution

- Make source-controller resilient to node rotation (this is now the 3rd occurrence): (a) switch source-controller's PVC to a storage class that allows faster detach/reattach or remove node-affinity constraints, (b) schedule source-controller on nodes exempt from ASG rotation (on-demand, not spot/rotated), or (c) add a PodDisruptionBudget to source-controller to prevent eviction during node rotation. The current RWO PVC + EKS managed-nodegroup rotation pattern has caused repeated ArtifactFailed incidents across multiple Kustomizations. (reversible=true)

## Unresolved

- The specific trigger for the EKS managed-nodegroup rotation at 09:08:48Z (EKS version update, ASG refresh, or spot reclamation) could not be determined — the CompleteLifecycleAction event indicates an EKS-managed operation but does not specify the underlying cause.

## Citations

[1] EKS managed-nodegroup rotation — CompleteLifecycleAction by EKS at 2026-12-02T09:08:48Z for ASG eks-main-e37b667ecb5802eaaa7cd81dd3


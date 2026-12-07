---
type: Incident
title: flux-sources Kustomization ArtifactFailed — EKS node rotation evicted source-controller (PVC detach/reattach window)
description: EKS managed-nodegroup node rotation (CompleteLifecycleAction by EKS at 09:12:37Z → TerminateInstances by AutoScaling at 09:12:38Z for i-0a90b9208a7effbb0) evicted the source-controller pod. Its RWO EBS PVC (pvc-f3f5ff94-fb89-4271-9ec2-4a909ff99422 / vol-0c22d26ab04fe93d0) was node-affinity-bound and got stuck waiting for detach from the previous pod (source-controller-6bdbbd975-hvxqg) at 09:09:34Z, then failed to attach to the new node ip-10-0-40-135 six times (09:10:16Z, 'CSINode does not contain driver ebs.csi.aws.com') until the EBS CSI driver completed DetachVolume at 09:09:55Z and AttachVolume at 09:10:30Z. During this ~1min window source-controller was unavailable, the ExternalArtifact/flux-artifact source could not be served, and the flux-sources Kustomization reported ArtifactFailed ('Source is not ready, artifact not found, retrying in 10s'). The BidEvictedEvent at 09:10:33Z and two nodes (ip-10-0-35-51, ip-10-0-4-120) going NotReady confirm node churn. This is the SAME pattern as the documented pre-existing incident (karpenter-nodepools ArtifactFailed), now affecting flux-sources directly — the 3rd known occurrence of this failure mode.
resource: flux-system/flux-sources
tags:
    - runlore
    - incident
    - kustomization
    - flux-system
timestamp: "2026-12-02T09:16:46Z"
fingerprint: 4b4e325951da39497b18375ecf1a6b1bb20fb93adb15b389ddebca2c8ebe71fe
confidence: 0.75
provenance:
    - No GitOps change; EKS nodegroup rotation (CompleteLifecycleAction by EKS at 2026-12-02T09:12:37Z for i-0a90b9208a7effbb0) + BidEvictedEvent at 09:10:33Z
origin: runlore
---

## Decision

- **why keep:** EKS managed-nodegroup node rotation (CompleteLifecycleAction by EKS at 09:12:37Z → TerminateInstances by AutoScaling at 09:12:38Z for i-0a90b9208a7effbb0) evicted the source-controller pod. Its RWO EBS PVC (pvc-f3f5ff94-fb89-4271-9ec2-4a909ff99422 / vol-0c22d26ab04fe93d0) was node-affinity-bound and got stuck waiting for detach from the previous pod (source-controller-6bdbbd975-hvxqg) at 09:09:34Z, then failed to attach to the new node ip-10-0-40-135 six times (09:10:16Z, 'CSINode does not contain driver ebs.csi.aws.com') until the EBS CSI driver completed DetachVolume at 09:09:55Z and AttachVolume at 09:10:30Z. During this ~1min window source-controller was unavailable, the ExternalArtifact/flux-artifact source could not be served, and the flux-sources Kustomization reported ArtifactFailed ('Source is not ready, artifact not found, retrying in 10s'). The BidEvictedEvent at 09:10:33Z and two nodes (ip-10-0-35-51, ip-10-0-4-120) going NotReady confirm node churn. This is the SAME pattern as the documented pre-existing incident (karpenter-nodepools ArtifactFailed), now affecting flux-sources directly — the 3rd known occurrence of this failure mode.
- **confidence:** 75%
- **provenance:** No GitOps change; EKS nodegroup rotation (CompleteLifecycleAction by EKS at 2026-12-02T09:12:37Z for i-0a90b9208a7effbb0) + BidEvictedEvent at 09:10:33Z

## Symptom

flux-sources Kustomization ArtifactFailed — EKS node rotation evicted source-controller (PVC detach/reattach window)

Affected resource: Kustomization flux-system/flux-sources

## Investigate

- kube_events flux-system: 09:09:34Z FailedAttachVolume source-controller-6bdbbd975-nbqdj 'Waiting for detach for volume pvc-f3f5ff94-fb89-4271-9ec2-4a909ff99422 Volume is already used by pod(s) source-controller-6bdbbd975-hvxqg'
- kube_events flux-system: 09:10:16Z FailedAttachVolume (x6) 'AttachVolume.Attach failed for volume pvc-f3f5ff94... CSINode ip-10-0-40-135 does not contain driver ebs.csi.aws.com'
- cloud_what_changed: 09:09:55Z DetachVolume of vol-0c22d26ab04fe93d0 by eks-aws-0-ebs-csi-co; 09:10:30Z AttachVolume of same volume
- cloud_what_changed: 09:10:33Z BidEvictedEvent; 09:12:37Z CompleteLifecycleAction by EKS; 09:12:38Z TerminateInstances by AutoScaling for i-0a90b9208a7effbb0
- cloud_resource_health i-0a90b9208a7effbb0: state=terminated
- kube_events source-controller: 09:10:33Z SuccessfulAttachVolume; 09:10:47Z Container started — recovery
- pod_status flux-system: source-controller-6bdbbd975-nbqdj Running ready=1/1 age=4m node=ip-10-0-40-135
- gitops_resource_status flux-sources: Ready=True ReconciliationSucceeded, sourceRef ExternalArtifact/flux-system/flux-artifact — recovered
- query_metrics_range kube_node_status_condition: ip-10-0-35-51 NotReady@09:11:00Z; ip-10-0-4-120 NotReady@09:05:00Z — node churn confirmed
- kb_search: pre-existing-recurrent-karpenter-nodepools incident documents identical PVC Multi-Attach + node rotation pattern causing ArtifactFailed, 80% confidence, with identical resolution recommendation
- kube_events flux-system: 09:05:59Z GitOperationFailed GitRepository/flux-system 'lookup github.com on 172.20.0.10:53: read udp i/o timeout'
- kube_events flux-system: 09:05:19Z ReadOperationFailed OCIRepository/flux-operator 'lookup ghcr.io: i/o timeout'
- These DNS timeouts at 09:05 predate the 09:09–09:10 PVC attach failures and source-controller unavailability — and flux-sources sources from ExternalArtifact/flux-artifact, not the upstream GitRepository directly

## Cause

1. **EKS managed-nodegroup node rotation (CompleteLifecycleAction by EKS at 09:12:37Z → TerminateInstances by AutoScaling at 09:12:38Z for i-0a90b9208a7effbb0) evicted the source-controller pod. Its RWO EBS PVC (pvc-f3f5ff94-fb89-4271-9ec2-4a909ff99422 / vol-0c22d26ab04fe93d0) was node-affinity-bound and got stuck waiting for detach from the previous pod (source-controller-6bdbbd975-hvxqg) at 09:09:34Z, then failed to attach to the new node ip-10-0-40-135 six times (09:10:16Z, 'CSINode does not contain driver ebs.csi.aws.com') until the EBS CSI driver completed DetachVolume at 09:09:55Z and AttachVolume at 09:10:30Z. During this ~1min window source-controller was unavailable, the ExternalArtifact/flux-artifact source could not be served, and the flux-sources Kustomization reported ArtifactFailed ('Source is not ready, artifact not found, retrying in 10s'). The BidEvictedEvent at 09:10:33Z and two nodes (ip-10-0-35-51, ip-10-0-4-120) going NotReady confirm node churn. This is the SAME pattern as the documented pre-existing incident (karpenter-nodepools ArtifactFailed), now affecting flux-sources directly — the 3rd known occurrence of this failure mode.** (75%) — change: No GitOps change; EKS nodegroup rotation (CompleteLifecycleAction by EKS at 2026-12-02T09:12:37Z for i-0a90b9208a7effbb0) + BidEvictedEvent at 09:10:33Z
2. **Transient DNS resolution failures (lookup github.com / ghcr.io on 172.20.0.10:53 i/o timeout at 09:05:19Z–09:05:59Z) compounded the source-controller downtime window, causing GitRepository/flux-system GitOperationFailed and OCIRepository/flux-operator ReadOperationFailed. These resolved before the node-rotation ArtifactFailed and are a secondary contributing factor, not the primary cause — the flux-sources Kustomization's sourceRef is an ExternalArtifact served by the local source-controller, not the upstream GitRepository directly.** (15%)

## Resolution

- Make source-controller resilient to node rotation (this is now the 3rd occurrence): (a) remove the node-affinity constraint on its PVC or switch to a storage class that allows faster detach-reattach; (b) schedule source-controller on Karpenter-provisioned nodes with interruption disruption budgets rather than the EKS managed nodegroup being rotated; or (c) pin source-controller to an on-demand node exempt from ASG rotation. The current RWO PVC + node affinity + spot/rotated nodes pattern is recurrent. (reversible=true)
- No direct action required for flux-sources (its source is the local ExternalArtifact). If DNS timeouts recur, investigate CoreDNS / node-local-dns health during node churn, as DNS resolution to external services can fail when resolver pods are rescheduled. (reversible=true)

## Unresolved

- The specific trigger for the EKS managed-nodegroup rotation (EKS version update, ASG refresh, or spot reclamation) could not be determined from available tools — the CompleteLifecycleAction by EKS and BidEvictedEvent suggest an EKS-managed/spot operation, but the initiating cause is not exposed in CloudTrail

## Citations

[1] No GitOps change; EKS nodegroup rotation (CompleteLifecycleAction by EKS at 2026-12-02T09:12:37Z for i-0a90b9208a7effbb0) + BidEvictedEvent at 09:10:33Z


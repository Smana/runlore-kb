---
type: Incident
title: Kustomization/apps ArtifactFailed — source-controller evicted by EKS nodegroup rotation (RWO PVC Multi-Attach +…
description: 'EKS managed-nodegroup node rotation (CompleteLifecycleAction by EKS → TerminateInstances by AutoScaling at 09:12:37-38 on nodegroup eks-main-e37b667ecb5802eaaa7cd81dd3) evicted the source-controller pod (source-controller-6bdbbd975-hvxqg killed at 09:09:34Z, ''Stopping container manager''). Its RWO EBS PVC pvc-f3f5ff94-fb89-4271-9ec2-4a909ff99422 was stuck: first with a Multi-Attach error (''Volume is already used by pod source-controller-6bdbbd975-hvxqg'' at 09:09:34Z), then the replacement node ip-10-0-40-135 did not have the EBS CSI driver registered (''CSINode does not contain driver ebs.csi.aws.com'' at 09:10:16Z, x6 retries). This caused ~1m13s of source-controller downtime (09:09:34→09:10:47), during which ExternalArtifact/flux-system/apps-artifact could not be served, causing Kustomization/apps to report ArtifactFailed (''Source is not ready, artifact not found''). Self-healed once the volume attached at 09:10:33 and the container started at 09:10:47; Kustomization/apps reconciled successfully at 09:11:10Z. This is a recurrence of the documented pre-existing incident (source-controller PVC Multi-Attach during EKS nodegroup rotation).'
resource: flux-system/source-controller
alert_resource: flux-system/apps
tags:
    - runlore
    - incident
    - deployment
    - flux-system
timestamp: "2026-12-02T09:20:32Z"
fingerprint: 24f4d65f30dc895b3fd99dea2881ace90066456dc72ebff5d8c289ea45e4d739
confidence: 0.78
provenance:
    - No GitOps change; EKS nodegroup rotation at 2026-12-02T09:12:37Z (CompleteLifecycleAction by EKS on nodegroup eks-main-e37b667ecb5802eaaa7cd81dd3)
origin: runlore
---

## Decision

- **why keep:** EKS managed-nodegroup node rotation (CompleteLifecycleAction by EKS → TerminateInstances by AutoScaling at 09:12:37-38 on nodegroup eks-main-e37b667ecb5802eaaa7cd81dd3) evicted the source-controller pod (source-controller-6bdbbd975-hvxqg killed at 09:09:34Z, 'Stopping container manager'). Its RWO EBS PVC pvc-f3f5ff94-fb89-4271-9ec2-4a909ff99422 was stuck: first with a Multi-Attach error ('Volume is already used by pod source-controller-6bdbbd975-hvxqg' at 09:09:34Z), then the replacement node ip-10-0-40-135 did not have the EBS CSI driver registered ('CSINode does not contain driver ebs.csi.aws.com' at 09:10:16Z, x6 retries). This caused ~1m13s of source-controller downtime (09:09:34→09:10:47), during which ExternalArtifact/flux-system/apps-artifact could not be served, causing Kustomization/apps to report ArtifactFailed ('Source is not ready, artifact not found'). Self-healed once the volume attached at 09:10:33 and the container started at 09:10:47; Kustomization/apps reconciled successfully at 09:11:10Z. This is a recurrence of the documented pre-existing incident (source-controller PVC Multi-Attach during EKS nodegroup rotation).
- **confidence:** 78%
- **provenance:** No GitOps change; EKS nodegroup rotation at 2026-12-02T09:12:37Z (CompleteLifecycleAction by EKS on nodegroup eks-main-e37b667ecb5802eaaa7cd81dd3)

## Symptom

Kustomization/apps ArtifactFailed — source-controller evicted by EKS nodegroup rotation (RWO PVC Multi-Attach + CSI driver delay); self-healed in ~1m

Affected resource: Deployment flux-system/source-controller

## Investigate

- kube_events: Pod/source-controller-6bdbbd975-hvxqg Killing at 2026-12-02T09:09:34Z: 'Stopping container manager'
- kube_events: Pod/source-controller-6bdbbd975-nbqdj FailedAttachVolume at 09:09:34Z: 'Waiting for detach for volume pvc-f3f5ff94-fb89-4271-9ec2-4a909ff99422 Volume is already used by pod(s) source-controller-6bdbbd975-hvxqg'
- kube_events: Pod/source-controller-6bdbbd975-nbqdj FailedAttachVolume (x6) at 09:10:16Z: 'AttachVolume.Attach failed for volume pvc-f3f5ff94-fb89-4271-9ec2-4a909ff99422 : CSINode ip-10-0-40-135.eu-west-3.compute.internal does not contain driver ebs.csi.aws.com'
- kube_events: Pod/source-controller-6bdbbd975-nbqdj SuccessfulAttachVolume at 09:10:33Z, Started at 09:10:47Z
- gitops_resource_status: Kustomization/apps events show DependencyNotReady (x8) at 09:11:00Z then ReconciliationSucceeded at 09:11:10Z — current state Ready=True
- incident_timeline: [cloud] CompleteLifecycleAction by EKS on AutoScalingGroup eks-main-e37b667ecb5802eaaa7cd81dd3 at 09:12:37Z and TerminateInstances by AutoScaling at 09:12:38Z
- query_metrics_range: kube_node_status_condition NotReady — ip-10-0-4-120 at 09:05:00Z, ip-10-0-35-51 at 09:11:00Z
- pod_status: all flux controller pods (source-controller, kustomize-controller, helm-controller) show age=7m, indicating restart during the incident window
- controller_logs: source-controller-6bdbbd975-nbqdj/manager startup log at 09:10:47Z: 'starting manager', 'Successfully acquired lease' — fresh startup confirming eviction+restart
- kb_search: past incident 'karpenter-nodepools ArtifactFailed — EKS nodegroup rotation evicted source-controller' documents the same PVC Multi-Attach pattern with 80% confidence
- kube_events: GitRepository/flux-system GitOperationFailed at 09:05:59Z: 'failed to checkout and determine revision: unable to list remote... dial tcp: lookup github.com on 172.20.0.10:53: read udp 100.64.190.245:36286->172.20.0.10:53: i/o timeout'
- kube_events: OCIRepository/flux-operator ReadOperationFailed at 09:05:19Z: 'failed to determine the artifact tag... Get https://ghcr.io/v2/: dial tcp: lookup ghcr.io: i/o timeout'
- query_metrics_range: kube_pod_status_phase coredns — new pods coredns-69bdb64db-g9pd5 first seen at 09:08:00Z and coredns-69bdb64db-j5hds at 09:11:00Z, indicating CoreDNS pod rescheduling during node churn

## Cause

1. **EKS managed-nodegroup node rotation (CompleteLifecycleAction by EKS → TerminateInstances by AutoScaling at 09:12:37-38 on nodegroup eks-main-e37b667ecb5802eaaa7cd81dd3) evicted the source-controller pod (source-controller-6bdbbd975-hvxqg killed at 09:09:34Z, 'Stopping container manager'). Its RWO EBS PVC pvc-f3f5ff94-fb89-4271-9ec2-4a909ff99422 was stuck: first with a Multi-Attach error ('Volume is already used by pod source-controller-6bdbbd975-hvxqg' at 09:09:34Z), then the replacement node ip-10-0-40-135 did not have the EBS CSI driver registered ('CSINode does not contain driver ebs.csi.aws.com' at 09:10:16Z, x6 retries). This caused ~1m13s of source-controller downtime (09:09:34→09:10:47), during which ExternalArtifact/flux-system/apps-artifact could not be served, causing Kustomization/apps to report ArtifactFailed ('Source is not ready, artifact not found'). Self-healed once the volume attached at 09:10:33 and the container started at 09:10:47; Kustomization/apps reconciled successfully at 09:11:10Z. This is a recurrence of the documented pre-existing incident (source-controller PVC Multi-Attach during EKS nodegroup rotation).** (78%) — change: No GitOps change; EKS nodegroup rotation at 2026-12-02T09:12:37Z (CompleteLifecycleAction by EKS on nodegroup eks-main-e37b667ecb5802eaaa7cd81dd3)
2. **Concurrent DNS resolution failures (CoreDNS 172.20.0.10:53 i/o timeout at 09:05:19-59Z) broke GitRepository/flux-system checkout ('lookup github.com on 172.20.0.10:53: i/o timeout') and OCIRepository/flux-operator lookups ('lookup ghcr.io: i/o timeout'), compounding the source-controller outage. CoreDNS pods were also being rescheduled due to the same node rotation (new pods coredns-69bdb64db-g9pd5 at 09:08, coredns-69bdb64db-j5hds at 09:11).** (30%)

## Resolution

- Make source-controller resilient to EKS nodegroup rotation (recurrent — this is the 3rd occurrence): (a) remove the node-affinity constraint on PVC pvc-f3f5ff94 / switch to a storage class that allows faster detach-reattach, or (b) schedule source-controller on Karpenter-provisioned nodes with interruption disruption budgets rather than the EKS managed nodegroup being rotated, or (c) pin source-controller to an on-demand node exempt from ASG rotation. The RWO PVC + node affinity + rotated EKS nodegroup pattern has now caused multiple ArtifactFailed incidents. (reversible=true)

## Unresolved

- Whether the EBS CSI driver registration delay on ip-10-0-40-135 was because the node was freshly provisioned (and the ebs-csi-node DaemonSet hadn't started yet) or because the node was existing but had its CSI driver registration cleared during the rotation — the cloud events show Karpenter node provisioning at 09:14:37-47 which is after the source-controller was scheduled at 09:09:34, so ip-10-0-40-135 was likely an existing node, but this is not fully confirmed

## Citations

[1] No GitOps change; EKS nodegroup rotation at 2026-12-02T09:12:37Z (CompleteLifecycleAction by EKS on nodegroup eks-main-e37b667ecb5802eaaa7cd81dd3)


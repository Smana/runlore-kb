---
type: Incident
title: Kustomization/tooling ArtifactFailed — source-controller RWO PVC Multi-Attach during node rotation (recurrence)
description: 'Node rotation/termination at ~09:05Z evicted Flux controller pods including source-controller (pod source-controller-6bdbbd975-nbqdj). The source-controller''s RWO EBS PVC (pvc-f3f5ff94-fb89-4271-9ec2-4a909ff99422 / PV vol-0c22d26ab04fe93d0) has nodeAffinity to zone eu-west-3c and is ReadWriteOnce, so when the old pod (source-controller-6bdbbd975-hvxqg) on the terminated node still held the volume, the new pod hit a Multi-Attach error: ''Waiting for detach for volume pvc-f3f5ff94... Volume is already used by pod(s) source-controller-6bdbbd975-hvxqg'' (09:09:34Z). This blocked artifact serving for ~9 minutes until the volume detached and reattached (SuccessfulAttachVolume at 09:10:33Z, container started 09:10:47Z). With source-controller down, ExternalArtifact/tooling-artifact could not be served, so Kustomization/tooling reported ArtifactFailed (''Source is not ready, artifact not found''). This is a recurrence of the same pattern documented in the September past incident — the PVC storage config was NOT remediated.'
resource: flux-system/source-controller
alert_resource: flux-system/tooling
tags:
    - runlore
    - incident
    - persistentvolumeclaim
    - flux-system
timestamp: "2026-12-02T09:27:57Z"
fingerprint: c7080ce54745d866455cff7c4a2bd4e73831cbca5a45e02100691a1f2282134b
confidence: 0.8
provenance:
    - No GitOps change; node rotation at ~2026-12-02T09:05Z (nodes ip-10-0-4-120 and ip-10-0-35-51 went NotReady)
origin: runlore
---

## Decision

- **why keep:** Node rotation/termination at ~09:05Z evicted Flux controller pods including source-controller (pod source-controller-6bdbbd975-nbqdj). The source-controller's RWO EBS PVC (pvc-f3f5ff94-fb89-4271-9ec2-4a909ff99422 / PV vol-0c22d26ab04fe93d0) has nodeAffinity to zone eu-west-3c and is ReadWriteOnce, so when the old pod (source-controller-6bdbbd975-hvxqg) on the terminated node still held the volume, the new pod hit a Multi-Attach error: 'Waiting for detach for volume pvc-f3f5ff94... Volume is already used by pod(s) source-controller-6bdbbd975-hvxqg' (09:09:34Z). This blocked artifact serving for ~9 minutes until the volume detached and reattached (SuccessfulAttachVolume at 09:10:33Z, container started 09:10:47Z). With source-controller down, ExternalArtifact/tooling-artifact could not be served, so Kustomization/tooling reported ArtifactFailed ('Source is not ready, artifact not found'). This is a recurrence of the same pattern documented in the September past incident — the PVC storage config was NOT remediated.
- **confidence:** 80%
- **provenance:** No GitOps change; node rotation at ~2026-12-02T09:05Z (nodes ip-10-0-4-120 and ip-10-0-35-51 went NotReady)

## Symptom

Kustomization/tooling ArtifactFailed — source-controller RWO PVC Multi-Attach during node rotation (recurrence)

Affected resource: PersistentVolumeClaim flux-system/source-controller

## Investigate

- kube_events: '09:09:34Z Warning Pod/source-controller-6bdbbd975-nbqdj FailedAttachVolume: Waiting for detach for volume pvc-f3f5ff94-fb89-4271-9ec2-4a909ff99422 Volume is already used by pod(s) source-controller-6bdbbd975-hvxqg'
- resource_spec PersistentVolume pvc-f3f5ff94-fb89-4271-9ec2-4a909ff99422: spec.accessModes=[ReadWriteOnce], spec.nodeAffinity.required.nodeSelectorTerms[0].matchExpressions: topology.kubernetes.io/zone In [eu-west-3c], csi.driver=ebs.csi.aws.com, volumeHandle=vol-0c22d26ab04fe93d0
- pod_status: all 10 flux-system pods have age=11m (all restarted simultaneously at ~09:10), all now Running ready=1/1
- kube_events: mass readiness probe failures at 09:09:38-09:09:43 for helm-controller, source-watcher, kustomize-controller-apps, source-controller-apps, source-watcher-apps (all connection refused)
- query_metrics_range kube_node_status_condition: ip-10-0-4-120 NotReady (Ready=false) at 09:05:00Z, ip-10-0-35-51 NotReady at 09:11:00Z
- gitops_resource_status Kustomization/tooling: Ready=True, ReconciliationSucceeded at 2026-12-02T09:18:54Z (recovery); ExternalArtifact/tooling-artifact: Ready=True 'Artifact is ready'
- kb_search: past incident 'karpenter-nodepools ArtifactFailed' documents same pattern — 'RWO EBS PVC is node-affinity-bound and got stuck with a Multi-Attach error... causing source-controller downtime... ArtifactFailed (Source is not ready, artifact not found)'
- kube_events: '09:10:16Z Warning Pod/source-controller-6bdbbd975-nbqdj FailedAttachVolume (x6): AttachVolume.Attach failed for volume pvc-f3f5ff94-fb89-4271-9ec2-4a909ff99422 : CSINode ip-10-0-40-135.eu-west-3.compute.internal does not contain driver ebs.csi.aws.com'
- kube_events: '09:10:33Z Normal Pod/source-controller-6bdbbd975-nbqdj SuccessfulAttachVolume: AttachVolume.Attach succeeded for volume pvc-f3f5ff94-fb89-4271-9ec2-4a909ff99422'

## Cause

1. **Node rotation/termination at ~09:05Z evicted Flux controller pods including source-controller (pod source-controller-6bdbbd975-nbqdj). The source-controller's RWO EBS PVC (pvc-f3f5ff94-fb89-4271-9ec2-4a909ff99422 / PV vol-0c22d26ab04fe93d0) has nodeAffinity to zone eu-west-3c and is ReadWriteOnce, so when the old pod (source-controller-6bdbbd975-hvxqg) on the terminated node still held the volume, the new pod hit a Multi-Attach error: 'Waiting for detach for volume pvc-f3f5ff94... Volume is already used by pod(s) source-controller-6bdbbd975-hvxqg' (09:09:34Z). This blocked artifact serving for ~9 minutes until the volume detached and reattached (SuccessfulAttachVolume at 09:10:33Z, container started 09:10:47Z). With source-controller down, ExternalArtifact/tooling-artifact could not be served, so Kustomization/tooling reported ArtifactFailed ('Source is not ready, artifact not found'). This is a recurrence of the same pattern documented in the September past incident — the PVC storage config was NOT remediated.** (80%) — change: No GitOps change; node rotation at ~2026-12-02T09:05Z (nodes ip-10-0-4-120 and ip-10-0-35-51 went NotReady)
2. **Compounding delay: after the volume detached from the old pod, the EBS CSI driver was not yet registered on the new node (ip-10-0-40-135) when source-controller was first scheduled there. FailedAttachVolume x6: 'CSINode ip-10-0-40-135.eu-west-3.compute.internal does not contain driver ebs.csi.aws.com' (09:10:16Z), adding ~42 seconds of delay before SuccessfulAttachVolume at 09:10:33Z. This suggests the new node was freshly provisioned (Karpenter) and the EBS CSI node plugin hadn't registered yet.** (40%)

## Resolution

- Remediate the source-controller PVC storage configuration to prevent recurrence (3rd occurrence of this pattern): (a) remove the node-affinity zone constraint on the PVC / switch to a storage class without zone pinning, (b) schedule source-controller on Karpenter-provisioned nodes with disruption budgets rather than rotated EKS managed nodegroups, or (c) switch the PVC to RWX (e.g. EFS) so multiple pods can attach simultaneously during rotation. The current RWO + zone-affinity + rotated-nodes pattern is the root cause of repeated ArtifactFailed incidents. (reversible=true)
- Ensure the EBS CSI driver DaemonSet is scheduled and ready on all nodes before workloads with EBS PVCs are placed there, or add a node readiness gate / nodeAffinity to avoid scheduling PVC-backed pods on nodes where the CSI driver hasn't registered yet. (reversible=true)

## Unresolved

- The specific trigger for the node rotation at ~09:05Z could not be determined from available tools (CloudTrail truncated, cloud_resource_health timed out). Whether it was an EKS managed-nodegroup update, ASG refresh, or spot interruption remains unknown — same open question as the past incident.

## Citations

[1] No GitOps change; node rotation at ~2026-12-02T09:05Z (nodes ip-10-0-4-120 and ip-10-0-35-51 went NotReady)


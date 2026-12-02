---
type: Incident
title: 'Harbor HelmRelease ArtifactFailed — pre-existing: source-controller Pending on EBS CSI driver race during ASG node…'
description: 'The source-controller pod (source-controller-6bdbbd975-rdn5d) is stuck Pending in flux-system because its EBS-backed PVC (pvc-f3f5ff94-fb89-4271-9ec2-4a909ff99422) cannot be attached to the new node ip-10-0-45-183. This is a two-phase race triggered by an ASG node replacement (old node i-01c3641a1c5ac74a9 terminated at 16:50:54): first the old pod source-controller-6bdbbd975-gk29g still held the volume (16:49:53 FailedAttachVolume: ''Volume is already used by pod''), then after detach the new node had not yet registered the EBS CSI driver (16:52:18 FailedAttachVolume x9: ''CSINode ip-10-0-45-183 does not contain driver ebs.csi.aws.com''). The ebs-csi-node DaemonSet pod on that node (ebs-csi-node-hm8kt) is now Ready=3/3 (age ~5m), so the CSINode registration is catching up and the attach should eventually succeed, but the pod is still Pending as of investigation time. This is the SAME fault as occurrence #1 ~2h35m ago.'
resource: flux-system/source-controller
alert_resource: tooling/harbor
tags:
    - runlore
    - incident
    - pod
    - flux-system
timestamp: "2026-12-02T16:54:33Z"
fingerprint: f518e9f7c3c0eb17534da16fce8b0ea9b1df23c0ed79e81361827691d80c1f8b
confidence: 0.85
provenance:
    - 'ASG node replacement: TerminateInstances on i-01c3641a1c5ac74a9 by AutoScaling at 2026-12-02T16:50:54Z; DetachVolume on vol-0c22d26ab04fe93d0 at 16:50:03Z'
origin: runlore
---

## Decision

- **why keep:** The source-controller pod (source-controller-6bdbbd975-rdn5d) is stuck Pending in flux-system because its EBS-backed PVC (pvc-f3f5ff94-fb89-4271-9ec2-4a909ff99422) cannot be attached to the new node ip-10-0-45-183. This is a two-phase race triggered by an ASG node replacement (old node i-01c3641a1c5ac74a9 terminated at 16:50:54): first the old pod source-controller-6bdbbd975-gk29g still held the volume (16:49:53 FailedAttachVolume: 'Volume is already used by pod'), then after detach the new node had not yet registered the EBS CSI driver (16:52:18 FailedAttachVolume x9: 'CSINode ip-10-0-45-183 does not contain driver ebs.csi.aws.com'). The ebs-csi-node DaemonSet pod on that node (ebs-csi-node-hm8kt) is now Ready=3/3 (age ~5m), so the CSINode registration is catching up and the attach should eventually succeed, but the pod is still Pending as of investigation time. This is the SAME fault as occurrence #1 ~2h35m ago.
- **confidence:** 85%
- **provenance:** ASG node replacement: TerminateInstances on i-01c3641a1c5ac74a9 by AutoScaling at 2026-12-02T16:50:54Z; DetachVolume on vol-0c22d26ab04fe93d0 at 16:50:03Z

## Symptom

Harbor HelmRelease ArtifactFailed — pre-existing: source-controller Pending on EBS CSI driver race during ASG node replacement (occurrence #2)

Affected resource: Pod flux-system/source-controller-6bdbbd975-rdn5d

## Investigate

- kube_events on source-controller-6bdbbd975-rdn5d: 'FailedAttachVolume (x9): AttachVolume.Attach failed for volume pvc-f3f5ff94-fb89-4271-9ec2-4a909ff99422: CSINode ip-10-0-45-183 does not contain driver ebs.csi.aws.com' at 2026-12-02T16:52:18Z
- kube_events on source-controller-6bdbbd975-rdn5d: 'FailedAttachVolume: Waiting for detach for volume pvc-f3f5ff94-fb89-4271-9ec2-4a909ff99422 Volume is already used by pod(s) source-controller-6bdbbd975-gk29g' at 2026-12-02T16:49:53Z
- pod_status flux-system: source-controller-6bdbbd975-rdn5d Pending ready=0/1 age=3m node=ip-10-0-45-183
- pod_status kube-system: ebs-csi-node-hm8kt Running ready=3/3 age=4m node=ip-10-0-45-183 — CSI driver DaemonSet now registered on the new node
- cloud_what_changed: ec2 TerminateInstances by AutoScaling on i-01c3641a1c5ac74a9 at 2026-12-02T16:50:54Z; ec2 DetachVolume on vol-0c22d26ab04fe93d0 by eks-aws-0-ebs-csi-co at 16:50:03Z
- gitops_resource_status HelmChart tooling/tooling-harbor: Ready=True (ChartPullSucceeded) — chart pulled harbor-1.18.3 at 16:40:12, so the chart itself is fine; the HelmRelease cannot fetch it only because source-controller's HTTP server is down
- gitops_resource_status HelmRelease tooling/harbor: Ready=False (ArtifactFailed) — 'Could not load chart: failed to download archive: GET http://source-controller.flux-system.svc.cluster.local./helmchart/tooling/tooling-harbor/harbor-1.18.3.tgz giving up after 2 attempt(s): context deadline exceeded'
- query_metrics_range kube_pod_status_phase{pod=source-controller-6bdbbd975-gk29g,phase=Pending}: first=0 last=0 (old pod recovered from its earlier Pending at ~13:53), while source-controller-6bdbbd975-rdn5d first=1 last=1 from 16:51 — confirming a second, separate occurrence of the same Pending pattern

## Cause

1. **The source-controller pod (source-controller-6bdbbd975-rdn5d) is stuck Pending in flux-system because its EBS-backed PVC (pvc-f3f5ff94-fb89-4271-9ec2-4a909ff99422) cannot be attached to the new node ip-10-0-45-183. This is a two-phase race triggered by an ASG node replacement (old node i-01c3641a1c5ac74a9 terminated at 16:50:54): first the old pod source-controller-6bdbbd975-gk29g still held the volume (16:49:53 FailedAttachVolume: 'Volume is already used by pod'), then after detach the new node had not yet registered the EBS CSI driver (16:52:18 FailedAttachVolume x9: 'CSINode ip-10-0-45-183 does not contain driver ebs.csi.aws.com'). The ebs-csi-node DaemonSet pod on that node (ebs-csi-node-hm8kt) is now Ready=3/3 (age ~5m), so the CSINode registration is catching up and the attach should eventually succeed, but the pod is still Pending as of investigation time. This is the SAME fault as occurrence #1 ~2h35m ago.** (85%) — change: ASG node replacement: TerminateInstances on i-01c3641a1c5ac74a9 by AutoScaling at 2026-12-02T16:50:54Z; DetachVolume on vol-0c22d26ab04fe93d0 at 16:50:03Z

## Resolution

- Wait 2-3 more minutes for the EBS CSI node registration to complete on ip-10-0-45-183 (ebs-csi-node-hm8kt is already Ready=3/3) — the volume attach retry should then succeed and the pod will start. If it does not progress within ~5 minutes, delete the stuck pod (kubectl -n flux-system delete pod source-controller-6bdbbd975-rdn5d) to force a fresh schedule attempt with the now-registered CSI driver. To prevent recurrence: consider adding a nodeSelector/affinity to the source-controller Deployment to pin it to stable (non-spot) nodes, since the recurring ASG/Karpenter node churn is repeatedly causing this EBS PVC reattachment race. (reversible=true)

## Unresolved

- The underlying cause of the frequent ASG/Karpenter node churn is not determined — three nodes have ages under 1 hour (33m, 48m, 3-5m), suggesting active rotation. Whether this is expected (spot interruption, scale-down) or abnormal (unhealthy nodes being replaced) needs investigation by someone with access to Karpenter/ASG logs and spot interruption notices.

## Citations

[1] ASG node replacement: TerminateInstances on i-01c3641a1c5ac74a9 by AutoScaling at 2026-12-02T16:50:54Z; DetachVolume on vol-0c22d26ab04fe93d0 at 16:50:03Z


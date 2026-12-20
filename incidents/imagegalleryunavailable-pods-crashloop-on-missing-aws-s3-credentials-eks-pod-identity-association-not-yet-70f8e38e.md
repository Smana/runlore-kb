---
type: Incident
title: ImageGalleryUnavailable — pods CrashLoop on missing AWS S3 credentials (EKS Pod Identity association not yet…
description: 'The image-gallery pods crash-loop because the EKS Pod Identity association ''xplane-image-gallery-s3-pod-identity-pod-identity-association'' (a Crossplane composed resource of the App composite apps/image-gallery) had not yet reconciled when the pods started. Both containers exit 1 with: ''error: object storage (s3): s3 bucket eu-west-3-ogenki-image-gallery: Get "http://169.254.169.254/latest/meta-data/iam/security-credentials/": dial tcp 169.254.169.254:80: i/o timeout''. Without the Pod Identity association injecting AWS credentials, the Go S3 SDK falls back to the EC2 IMDS endpoint (169.254.169.254), which times out because the pod is not on the host network and cannot reach IMDS. This is a dependency-ordering problem: the App composite created the Deployment and pods before the PodIdentityAssociation / IAM role-policy attachment composed resources were Ready (kube_events shows CannotResolveResourceReferences ''referenced field was empty'' and CannotUpdateManagedResource for these at 12:21:10–12:21:18).'
resource: apps/xplane-image-gallery-s3-pod-identity-pod-identity-association
alert_resource: apps/image-gallery
tags:
    - runlore
    - incident
    - podidentityassociation
    - apps
timestamp: "2026-12-20T12:27:14Z"
fingerprint: 70f8e38e228c5d11334208ae9ff4e74126fa257edb0d39a5d59575f73a654406
confidence: 0.78
origin: runlore
---

## Decision

- **why keep:** The image-gallery pods crash-loop because the EKS Pod Identity association 'xplane-image-gallery-s3-pod-identity-pod-identity-association' (a Crossplane composed resource of the App composite apps/image-gallery) had not yet reconciled when the pods started. Both containers exit 1 with: 'error: object storage (s3): s3 bucket eu-west-3-ogenki-image-gallery: Get "http://169.254.169.254/latest/meta-data/iam/security-credentials/": dial tcp 169.254.169.254:80: i/o timeout'. Without the Pod Identity association injecting AWS credentials, the Go S3 SDK falls back to the EC2 IMDS endpoint (169.254.169.254), which times out because the pod is not on the host network and cannot reach IMDS. This is a dependency-ordering problem: the App composite created the Deployment and pods before the PodIdentityAssociation / IAM role-policy attachment composed resources were Ready (kube_events shows CannotResolveResourceReferences 'referenced field was empty' and CannotUpdateManagedResource for these at 12:21:10–12:21:18).
- **confidence:** 78%

## Symptom

ImageGalleryUnavailable — pods CrashLoop on missing AWS S3 credentials (EKS Pod Identity association not yet reconciled) after full App composite re-creation

Affected resource: PodIdentityAssociation apps/xplane-image-gallery-s3-pod-identity-pod-identity-association

## Investigate

- pod_status (apps): image-gallery-5f9d5f6b5f-lzwhq Running ready=0/2 restarts=6, both image-gallery and worker containers in CrashLoopBackOff (last termination: Error exit 1)
- pod_logs (apps, lzwhq): 'error: object storage (s3): s3 bucket eu-west-3-ogenki-image-gallery: Get "http://169.254.169.254/latest/meta-data/iam/security-credentials/": dial tcp 169.254.169.254:80: i/o timeout' — repeated at 12:24:45 and 12:25:40 for both containers
- kube_events (apps): at 12:21:10 CannotResolveResourceReferences PodIdentityAssociation/xplane-image-gallery-s3-pod-identity-pod-identity-association 'cannot resolve references: mg.Spec.ForProvider.RoleArn: referenced field was empty (referenced resource may not yet be ready)'; at 12:21:10 RolePolicyAttachment/xplane-image-gallery-s3-pod-identity-iam-role-policy-attachment same error for PolicyArn
- kube_events (apps): Normal App/image-gallery ComposeResources at 12:21:11 'Composed resource "xplane-image-gallery-s3-pod-identity" is not yet ready'
- resource_spec Deployment/image-gallery: spec template references STORAGE_PROVIDER=s3, STORAGE_BUCKET=eu-west-3-ogenki-image-gallery; no static AWS credentials in env, relies on EKS Pod Identity for S3 access
- query_metrics_range kube_deployment_status_replicas_available: first=0 (from 12:21:30) → last=1 (12:24:00), confirming the alert condition (==0) held for the 2m for-duration
- pod_logs (apps, bfjhw previous): worker logged 'error: the worker needs Valkey: set CACHE_ADDRESS and CACHE_ENABLED=true' at 12:23:14, preceded by 'failed to connect to Redis/Valkey: context deadline exceeded' at 12:23:10
- pod_status (apps): image-gallery-5f9d5f6b5f-bfjhw Running ready=2/2 restarts=2 last-exit=2026-12-20T12:23:14Z — recovered after Valkey became reachable
- kube_events (apps): Pod/xplane-image-gallery-valkey-655fd66dbc-jxxzt FailedScheduling at 12:22:07 '0/9 nodes are available: 3 Insufficient memory, 3 node(s) had untolerated taint(s), 5 Insufficient cpu'

## Cause

1. **The image-gallery pods crash-loop because the EKS Pod Identity association 'xplane-image-gallery-s3-pod-identity-pod-identity-association' (a Crossplane composed resource of the App composite apps/image-gallery) had not yet reconciled when the pods started. Both containers exit 1 with: 'error: object storage (s3): s3 bucket eu-west-3-ogenki-image-gallery: Get "http://169.254.169.254/latest/meta-data/iam/security-credentials/": dial tcp 169.254.169.254:80: i/o timeout'. Without the Pod Identity association injecting AWS credentials, the Go S3 SDK falls back to the EC2 IMDS endpoint (169.254.169.254), which times out because the pod is not on the host network and cannot reach IMDS. This is a dependency-ordering problem: the App composite created the Deployment and pods before the PodIdentityAssociation / IAM role-policy attachment composed resources were Ready (kube_events shows CannotResolveResourceReferences 'referenced field was empty' and CannotUpdateManagedResource for these at 12:21:10–12:21:18).** (78%)
2. **A secondary failure on pod image-gallery-5f9d5f6b5f-bfjhw: the 'worker' container crashed with 'error: the worker needs Valkey: set CACHE_ADDRESS and CACHE_ENABLED=true' at 12:23:14 because the Valkey connection timed out at startup ('failed to connect to Redis/Valkey: context deadline exceeded'). The Valkey pod itself (xplane-image-gallery-valkey-655fd66dbc-jxxzt) was delayed by FailedScheduling at 12:22:07 ('0/9 nodes are available: Insufficient cpu/memory'), so it was not reachable when the worker first started. This pod eventually recovered (ready=2/2 after restarts=2 once Valkey became reachable), but it contributed to the 0-available-replica window.** (40%)

## Resolution

- Wait for the PodIdentityAssociation 'xplane-image-gallery-s3-pod-identity-pod-identity-association' and its IAM RolePolicyAttachment to reach Ready (the Crossplane App composite is still reconciling — CannotResolveResourceReferences at 12:21:10). Once the association is ready, restart the Deployment so pods pick up the injected AWS credentials: 'kubectl -n apps rollout restart deploy/image-gallery'. If the association does not reconcile, check its referenced IAM Role and Policy resources exist in AWS and that the Crossplane provider-aws is healthy. (reversible=true)
- Ensure the Valkey pod is scheduled and healthy (it is now ready=3/3). No action needed for this pod specifically — it self-recovered. Monitor to ensure Valkey is available before image-gallery pods start in future rollouts. (reversible=true)

## Unresolved

- What triggered the full re-creation of the Crossplane App composite 'image-gallery' and all its composed resources at 12:21:05 (SelectComposition event)? No GitOps change was found for image-gallery in what_changed. This could be a Crossplane composition revision change, a namespace recreation, or an out-of-band operation not visible in GitOps or CloudTrail. The root cause of the re-creation itself (which caused the dependency-ordering race) is not determined.
- Whether the EKS Pod Identity association 'xplane-image-gallery-s3-pod-identity-pod-identity-association' has since reached Ready (RBAC denied reading it). If it has not, the pods will keep crash-looping even after restart.


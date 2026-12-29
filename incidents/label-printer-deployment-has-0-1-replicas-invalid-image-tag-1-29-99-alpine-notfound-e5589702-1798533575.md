---
type: Incident
title: label-printer Deployment has 0/1 replicas — invalid image tag 1.29.99-alpine (NotFound)
description: 'The Deployment shipping/label-printer references a non-existent image tag. Its pod spec container ''api'' uses image ''public.ecr.aws/docker/library/nginx:1.29.99-alpine'', but tag 1.29.99-alpine does not exist in the ECR Public registry — the container runtime returns ''rpc error: code = NotFound desc = ... not found''. The pod is stuck in ImagePullBackOff with 0/1 ready, so the Deployment has 0 available replicas. The tag 1.29.99 appears to be a typo or a future/non-existent version (nginx does not publish a 1.29.99 patch release).'
resource: shipping/label-printer
tags:
    - runlore
    - incident
    - deployment
    - shipping
timestamp: "2026-12-29T08:39:37Z"
fingerprint: e5589702ea8e3b98b2e9e00e3c7a84ffcbd7816c69e8bb3162dc45be8edd9caf
confidence: 0.95
provenance:
    - Deployment shipping/label-printer observedGeneration=1 created 2026-12-29T08:37:17Z with image tag 1.29.99-alpine
origin: runlore
---

## Decision

- **why keep:** The Deployment shipping/label-printer references a non-existent image tag. Its pod spec container 'api' uses image 'public.ecr.aws/docker/library/nginx:1.29.99-alpine', but tag 1.29.99-alpine does not exist in the ECR Public registry — the container runtime returns 'rpc error: code = NotFound desc = ... not found'. The pod is stuck in ImagePullBackOff with 0/1 ready, so the Deployment has 0 available replicas. The tag 1.29.99 appears to be a typo or a future/non-existent version (nginx does not publish a 1.29.99 patch release).
- **confidence:** 95%
- **provenance:** Deployment shipping/label-printer observedGeneration=1 created 2026-12-29T08:37:17Z with image tag 1.29.99-alpine

## Symptom

label-printer Deployment has 0/1 replicas — invalid image tag 1.29.99-alpine (NotFound)

Affected resource: Deployment shipping/label-printer

## Investigate

- pod_status: label-printer-85457dccc9-pb5b9 Pending ready=0/1 — 'ImagePullBackOff: Back-off pulling image public.ecr.aws/docker/library/nginx:1.29.99-alpine: ErrImagePull: rpc error: code = NotFound desc = failed to pull and unpack image ... not found'
- kube_events: Pod/label-printer-85457dccc9-pb5b9 Failed (x8): 'Failed to pull image public.ecr.aws/docker/library/nginx:1.29.99-alpine: rpc error: code = NotFound ... not found' starting 2026-12-29T08:37:53Z
- resource_spec Deployment/label-printer: spec.template.spec.containers[0].image = 'public.ecr.aws/docker/library/nginx:1.29.99-alpine'; status.conditions Available=False (MinimumReplicasUnavailable), Progressing=True (ReplicaSetUpdated); observedGeneration=1 (freshly created)
- incident_timeline: first event 08:37:42 [event] Failed Pod/label-printer-85457dccc9-pb5b9 — ImagePullBackOff, matching the Deployment creation at 08:37:17Z

## Cause

1. **The Deployment shipping/label-printer references a non-existent image tag. Its pod spec container 'api' uses image 'public.ecr.aws/docker/library/nginx:1.29.99-alpine', but tag 1.29.99-alpine does not exist in the ECR Public registry — the container runtime returns 'rpc error: code = NotFound desc = ... not found'. The pod is stuck in ImagePullBackOff with 0/1 ready, so the Deployment has 0 available replicas. The tag 1.29.99 appears to be a typo or a future/non-existent version (nginx does not publish a 1.29.99 patch release).** (95%) — change: Deployment shipping/label-printer observedGeneration=1 created 2026-12-29T08:37:17Z with image tag 1.29.99-alpine

## Resolution

- Correct the image tag in the Deployment's source (the config that produced spec.template.spec.containers[0].image). Replace '1.29.99-alpine' with a tag that actually exists in public.ecr.aws/docker/library/nginx (e.g. '1.29-alpine' or 'alpine'). Since the Deployment has no Flux/Argo tracking labels and no Kustomization/HelmRelease/App composite in the shipping namespace, the fix must be applied wherever the Deployment manifest is rendered/applied (external pipeline or direct manifest). After updating, the ReplicaSet will roll a new pod that pulls successfully and the alert clears.

## Unresolved

- Which external pipeline, manifest, or operator created the Deployment shipping/label-printer with the invalid tag — this is outside the cluster's GitOps engine and could not be determined from available tooling.

## Citations

[1] Deployment shipping/label-printer observedGeneration=1 created 2026-12-29T08:37:17Z with image tag 1.29.99-alpine


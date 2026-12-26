---
type: Incident
title: billing/billing-api has 0 available replicas — manual edit set non-existent nginx image tag (1.29.99-alpine),…
description: 'A manual out-of-band edit to Deployment/billing-api changed the container image to ''public.ecr.aws/docker/library/nginx:1.29.99-alpine'', a non-existent image tag (nginx 1.29.99 has never been published). The kubelet cannot pull the image — the registry returns NotFound — so the pod stays in ImagePullBackOff and the Deployment has 0 of 1 replicas available. The workload_ownership tool confirms the Deployment live spec has DRIFTED from its last kubectl-applied configuration (a manual edit), and no GitOps object or Git change is responsible: what_changed found no GitOps object managing the billing namespace, and the Deployment carries no Flux/Argo tracking labels.'
resource: billing/billing-api
affected_resources:
    - storefront/storefront-web
    - reporting/report-builder
tags:
    - runlore
    - incident
    - deployment
    - billing
timestamp: "2026-12-26T22:27:45Z"
fingerprint: 447bbf7da9e84a5b99e6b979f94bfd2b24e62514a9a6642816bd508dc5a55962
confidence: 0.9
provenance:
    - Manual out-of-band edit to Deployment/billing-api changing container image to nginx:1.29.99-alpine (drifted from last-applied-configuration, detected ~22:25Z)
origin: runlore
---

## Decision

- **why keep:** A manual out-of-band edit to Deployment/billing-api changed the container image to 'public.ecr.aws/docker/library/nginx:1.29.99-alpine', a non-existent image tag (nginx 1.29.99 has never been published). The kubelet cannot pull the image — the registry returns NotFound — so the pod stays in ImagePullBackOff and the Deployment has 0 of 1 replicas available. The workload_ownership tool confirms the Deployment live spec has DRIFTED from its last kubectl-applied configuration (a manual edit), and no GitOps object or Git change is responsible: what_changed found no GitOps object managing the billing namespace, and the Deployment carries no Flux/Argo tracking labels.
- **confidence:** 90%
- **provenance:** Manual out-of-band edit to Deployment/billing-api changing container image to nginx:1.29.99-alpine (drifted from last-applied-configuration, detected ~22:25Z)

## Symptom

billing/billing-api has 0 available replicas — manual edit set non-existent nginx image tag (1.29.99-alpine), causing ImagePullBackOff

Affected resource: Deployment billing/billing-api

## Investigate

- pod_status (billing): billing-api-5b9659c84-vwjrs Pending ready=0/1, ImagePullBackOff: Back-off pulling image 'public.ecr.aws/docker/library/nginx:1.29.99-alpine': ErrImagePull: rpc error: code = NotFound desc = failed to pull and unpack image ... failed to resolve image: public.ecr.aws/docker/library/nginx:1.29.99-alpine: not found
- kube_events (billing): 2026-12-26T22:25:51Z Warning Pod/billing-api-5b9659c84-vwjrs Failed (x3): Failed to pull image 'public.ecr.aws/docker/library/nginx:1.29.99-alpine': rpc error: code = NotFound desc = ... not found; Error: ErrImagePull at 22:25:51Z; Error: ImagePullBackOff at 22:26:05Z
- resource_spec (Deployment/billing-api): spec.template.spec.containers[0].image = public.ecr.aws/docker/library/nginx:1.29.99-alpine — confirms the non-existent tag is the desired state
- workload_ownership (billing): Pod/billing-api-5b9659c84-vwjrs → ReplicaSet/billing-api-5b9659c84 → Deployment/billing-api (no GitOps tracking label); drift: DRIFTED — signal=last-applied-configuration; Deployment/billing-api live spec no longer matches its last kubectl-applied configuration (a manual out-of-band edit); a GitOps reconcile has not reverted it
- what_changed (billing): no GitOps object matched namespace 'billing' — no Git change is responsible for this image
- query_metrics_range: kube_deployment_status_replicas_available{namespace='billing',deployment='billing-api'} = 0 since 22:25:36Z, confirming the alert

## Cause

1. **A manual out-of-band edit to Deployment/billing-api changed the container image to 'public.ecr.aws/docker/library/nginx:1.29.99-alpine', a non-existent image tag (nginx 1.29.99 has never been published). The kubelet cannot pull the image — the registry returns NotFound — so the pod stays in ImagePullBackOff and the Deployment has 0 of 1 replicas available. The workload_ownership tool confirms the Deployment live spec has DRIFTED from its last kubectl-applied configuration (a manual edit), and no GitOps object or Git change is responsible: what_changed found no GitOps object managing the billing namespace, and the Deployment carries no Flux/Argo tracking labels.** (90%) — change: Manual out-of-band edit to Deployment/billing-api changing container image to nginx:1.29.99-alpine (drifted from last-applied-configuration, detected ~22:25Z)

## Resolution

- Revert the container image on Deployment/billing-api to a valid nginx tag (e.g., public.ecr.aws/docker/library/nginx:1.27-alpine or the previously-applied image). Since the Deployment is not GitOps-managed and was manually edited, run: kubectl -n billing set image deployment/billing-api api=public.ecr.aws/docker/library/nginx:<valid-tag> — or kubectl -n billing rollout undo deployment/billing-api if a prior revision exists. Verify with kubectl -n billing get pods -l app.kubernetes.io/name=billing-api. (reversible=true)

## Unresolved

- Who made the manual edit and why (accidental typo of a valid version like 1.27.99 vs. deliberate change) — this requires human investigation of kubectl audit logs or access records, which the available tools cannot provide

## Citations

[1] Manual out-of-band edit to Deployment/billing-api changing container image to nginx:1.29.99-alpine (drifted from last-applied-configuration, detected ~22:25Z)


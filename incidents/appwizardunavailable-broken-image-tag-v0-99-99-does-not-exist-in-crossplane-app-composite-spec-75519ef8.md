---
type: Incident
title: AppWizardUnavailable — broken image tag v0.99.99-does-not-exist in Crossplane App composite spec
description: 'A Git commit (sha 197a19b200606c042e81ce3f7935fa99de94cf41b1a3732815b0de30e2d609b8, message ''chore(app-wizard): drill broken image tag for RunL...'') set spec.image.tag to ''v0.99.99-does-not-exist'' on the Crossplane App composite apps/app-wizard. Flux synced this through ExternalArtifact flux-system/apps-artifact → Kustomization flux-system/apps at 15:18:38Z, and Crossplane reconciled it at 15:18:49Z, producing Deployment apps/app-wizard whose pod spec requests ghcr.io/smana/app-wizard:v0.99.99-does-not-exist. That image tag does not exist on ghcr.io (NotFound), so the pod app-wizard-7c99b5c558-pc2kf is in ImagePullBackOff and the Deployment has 0 available replicas.'
resource: apps/app-wizard
tags:
    - runlore
    - incident
    - app
    - apps
timestamp: "2026-12-07T15:23:01Z"
fingerprint: 75519ef8268a2d36abab9dae8de6727b9ac6dae3234af268d8699f26db055e34
confidence: 0.9
provenance:
    - flux Kustomization/apps sync to revision latest@sha256:197a19b200606c042e81ce3f7935fa99de94cf41b1a3732815b0de30e2d609b8 at 2026-12-07T15:18:38Z
origin: runlore
---

## Decision

- **why keep:** A Git commit (sha 197a19b200606c042e81ce3f7935fa99de94cf41b1a3732815b0de30e2d609b8, message 'chore(app-wizard): drill broken image tag for RunL...') set spec.image.tag to 'v0.99.99-does-not-exist' on the Crossplane App composite apps/app-wizard. Flux synced this through ExternalArtifact flux-system/apps-artifact → Kustomization flux-system/apps at 15:18:38Z, and Crossplane reconciled it at 15:18:49Z, producing Deployment apps/app-wizard whose pod spec requests ghcr.io/smana/app-wizard:v0.99.99-does-not-exist. That image tag does not exist on ghcr.io (NotFound), so the pod app-wizard-7c99b5c558-pc2kf is in ImagePullBackOff and the Deployment has 0 available replicas.
- **confidence:** 90%
- **provenance:** flux Kustomization/apps sync to revision latest@sha256:197a19b200606c042e81ce3f7935fa99de94cf41b1a3732815b0de30e2d609b8 at 2026-12-07T15:18:38Z

## Symptom

AppWizardUnavailable — broken image tag v0.99.99-does-not-exist in Crossplane App composite spec

Affected resource: App apps/app-wizard

## Investigate

- source-controller log at 2026-12-07T15:18:37Z: stored artifact for commit 'chore(app-wizard): drill broken image tag for RunL...'
- gitops_resource_status Kustomization flux-system/apps: Ready=True, Applied revision latest@sha256:197a19b200606c042e81ce3f7935fa99de94cf41b1a3732815b0de30e2d609b8, sourceRef ExternalArtifact/flux-system/apps-artifact
- gitops_resource_status ExternalArtifact flux-system/apps-artifact: Ready=True, event at 2026-12-07T15:18:38Z reconciled with revision latest@sha256:197a19b200606c042e81ce3f7935fa99de94cf41b1a3732815b0de30e2d609b8
- resource_spec App apps/app-wizard: spec.image.repository=ghcr.io/smana/app-wizard, spec.image.tag=v0.99.99-does-not-exist; status.conditions Ready=False reason=Creating message='Unready resources: app-wizard-deployment' lastTransitionTime=2026-12-07T15:18:49Z
- resource_spec Deployment apps/app-wizard: spec.template.containers[0].image=ghcr.io/smana/app-wizard:v0.99.99-does-not-exist; status.conditions Available=False reason=MinimumReplicasUnavailable message='Deployment does not have minimum availability.' lastTransitionTime=2026-12-07T15:18:39Z; status.unavailableReplicas=1
- pod_status apps: app-wizard-7c99b5c558-pc2kf Pending ready=5/6 age=2m, app-wizard container ImagePullBackOff: Back-off pulling image 'ghcr.io/smana/app-wizard:v0.99.99-does-not-exist': ErrImagePull: rpc error: code = NotFound desc = ... ghcr.io/smana/app-wizard:v0.99.99-does-not-exist: not found
- kube_events apps at 2026-12-07T15:20:26Z: Failed Pod/app-wizard-7c99b5c558-pc2kf — Failed to pull image 'ghcr.io/smana/app-wizard:v0.99.99-does-not-exist': rpc error: code = NotFound
- query_metrics_range kube_deployment_status_replicas_available{namespace="apps",deployment="app-wizard"}: first=1 last=0 min=0@2026-12-07T15:19:00Z biggest jump -1@2026-12-07T15:19:00Z — available replicas dropped from 1 to 0 at 15:19, matching the alert start at 15:20
- alert_rule AppWizardUnavailable: expr kube_deployment_status_replicas_available{namespace="apps",deployment="app-wizard"} == 0 for=1m — the rule is correct (not the historical 'app-wizzard' typo) and query_metrics confirmed the series value is 0

## Cause

1. **A Git commit (sha 197a19b200606c042e81ce3f7935fa99de94cf41b1a3732815b0de30e2d609b8, message 'chore(app-wizard): drill broken image tag for RunL...') set spec.image.tag to 'v0.99.99-does-not-exist' on the Crossplane App composite apps/app-wizard. Flux synced this through ExternalArtifact flux-system/apps-artifact → Kustomization flux-system/apps at 15:18:38Z, and Crossplane reconciled it at 15:18:49Z, producing Deployment apps/app-wizard whose pod spec requests ghcr.io/smana/app-wizard:v0.99.99-does-not-exist. That image tag does not exist on ghcr.io (NotFound), so the pod app-wizard-7c99b5c558-pc2kf is in ImagePullBackOff and the Deployment has 0 available replicas.** (90%) — change: flux Kustomization/apps sync to revision latest@sha256:197a19b200606c042e81ce3f7935fa99de94cf41b1a3732815b0de30e2d609b8 at 2026-12-07T15:18:38Z

## Resolution

- Revert the Git commit 197a19b200606c042e81ce3f7935fa99de94cf41b1a3732815b0de30e2d609b8 (or change spec.image.tag back to a valid tag) in the source repository for the App/app-wizard composite. Once Flux re-syncs the apps Kustomization, Crossplane will reconcile the Deployment with the corrected image, the pod will pull successfully, and available replicas will return to 1. The commit message 'chore(app-wizard): drill broken image tag for RunL...' suggests this was an intentional drill/test — confirm with the committer whether the broken tag should be reverted now that the drill is complete. (reversible=true)

## Unresolved

- Whether the broken image tag was set intentionally as a drill/test (the commit message 'chore(app-wizard): drill broken image tag for RunL...' strongly suggests so) and whether the drill is now complete and should be reverted — only the committer can confirm intent

## Citations

[1] flux Kustomization/apps sync to revision latest@sha256:197a19b200606c042e81ce3f7935fa99de94cf41b1a3732815b0de30e2d609b8 at 2026-12-07T15:18:38Z


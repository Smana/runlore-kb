---
type: Incident
title: ImageGalleryUnavailable — deployment recovery from fresh Crossplane App reconciliation; 0 available replicas…
description: 'The image-gallery Deployment was freshly provisioned (~10:46Z) by the Crossplane App composite apps/image-gallery (observedGeneration 4, Synced=True, Ready=True since 10:53:07Z) — all dependent resources (CNPG cluster, Valkey, ServiceAccount, ExternalSecret, Atlas migration) were recreated simultaneously. The Deployment desired 2 replicas but the ServiceAccount ''image-gallery'' was not yet created when the ReplicaSet first tried to schedule at 10:46:07Z (event: ''Error creating: pods "image-gallery-75d966dbd9-" is forbidden: error looking up service account apps/image-gallery: serviceaccount "image-gallery" not found''), and cluster-wide Insufficient CPU prevented scheduling until ~10:47:40Z. The CNPG primary (xplane-image-gallery-cnpg-cluster-1) was not Ready until 10:48:54Z, and its Secret ''xplane-image-gallery-cnpg-image-gallery'' was not available until ~10:48:58Z (AtlasMigration TransientErr ''Secret not found'' at 10:46:07Z). This left kube_deployment_status_replicas_available at 0 from at least 10:47:37Z until 10:49:37Z — a 2+ minute window that satisfied the alert''s for=2m hold and fired at 10:49:30Z. The Deployment has since recovered to 2/2 available replicas (confirmed at 10:49:37Z onward).'
resource: apps/image-gallery
tags:
    - runlore
    - incident
    - app
    - apps
timestamp: "2026-12-15T10:54:52Z"
fingerprint: f0077116f04712993b910bdb64870f138a5f22d500b17e368687278b76d7260f
confidence: 0.78
origin: runlore
---

## Decision

- **why keep:** The image-gallery Deployment was freshly provisioned (~10:46Z) by the Crossplane App composite apps/image-gallery (observedGeneration 4, Synced=True, Ready=True since 10:53:07Z) — all dependent resources (CNPG cluster, Valkey, ServiceAccount, ExternalSecret, Atlas migration) were recreated simultaneously. The Deployment desired 2 replicas but the ServiceAccount 'image-gallery' was not yet created when the ReplicaSet first tried to schedule at 10:46:07Z (event: 'Error creating: pods "image-gallery-75d966dbd9-" is forbidden: error looking up service account apps/image-gallery: serviceaccount "image-gallery" not found'), and cluster-wide Insufficient CPU prevented scheduling until ~10:47:40Z. The CNPG primary (xplane-image-gallery-cnpg-cluster-1) was not Ready until 10:48:54Z, and its Secret 'xplane-image-gallery-cnpg-image-gallery' was not available until ~10:48:58Z (AtlasMigration TransientErr 'Secret not found' at 10:46:07Z). This left kube_deployment_status_replicas_available at 0 from at least 10:47:37Z until 10:49:37Z — a 2+ minute window that satisfied the alert's for=2m hold and fired at 10:49:30Z. The Deployment has since recovered to 2/2 available replicas (confirmed at 10:49:37Z onward).
- **confidence:** 78%

## Symptom

ImageGalleryUnavailable — deployment recovery from fresh Crossplane App reconciliation; 0 available replicas during cold-start bootstrap window

Affected resource: App apps/image-gallery

## Investigate

- query_metrics_range for kube_deployment_status_replicas_available{namespace="apps",deployment="image-gallery"}: first=0 last=2 min=0@2026-12-15T10:47:37Z max=2@2026-12-15T10:49:37Z trend=0>0>0>0>2>2>2>2>2>2 biggest jump +2@2026-12-15T10:49:37Z — the exact metric the alert rule thresholds was 0 for the full hold-down window then recovered
- alert_rule: expr=kube_deployment_status_replicas_available{namespace="apps",deployment="image-gallery"} == 0 for=2m0s state=inactive — the alert fired during the 0-available window (10:47:37Z–10:49:37Z) and is now inactive because replicas recovered to 2
- kube_events (apps, 10m): 10:46:07Z ReplicaSet/image-gallery-75d966dbd9 FailedCreate: 'serviceaccount "image-gallery" not found'; 10:46:23Z–10:47:52Z multiple FailedScheduling for image-gallery pods: 'Insufficient cpu'; 10:46:07Z AtlasMigration TransientErr: 'Secret "xplane-image-gallery-cnpg-image-gallery" not found'; 10:49:00Z AtlasMigration TransientErr: 'dial tcp 10.11.5.195:5432: connect: connection refused'
- resource_spec Cluster/xplane-image-gallery-cnpg-cluster status: Ready condition=False (reason ClusterIsNotReady, lastTransitionTime 2026-12-15T10:46:08Z), phase 'Waiting for the instances to become active', instancesStatus.failed=[xplane-image-gallery-cnpg-cluster-2], currentPrimary=xplane-image-gallery-cnpg-cluster-1 currentPrimaryTimestamp=2026-12-15T10:48:54Z
- resource_spec App apps/image-gallery (cloud.ogenki.io): observedGeneration=4, Synced=True (10:46:08Z), Ready=True (10:53:07Z), Responsive=False (WatchCircuitOpen: 'Too many watch events from App/image-gallery'). The composite manages 14 resourceRefs including Deployment, ServiceAccount, CNPG cluster, ExternalSecret, SQLInstance, etc — all provisioned together
- pod_status (apps): image-gallery-75d966dbd9-9fsxl Running ready=2/2 age=5m; image-gallery-75d966dbd9-t48th Running ready=2/2 restarts=8 age=5m last-exit=2026-12-15T10:48:32Z — both pods now healthy, one had 8 restarts during startup (crash-loop resolved once DB became available)
- query_metrics_range for kube_pod_container_status_restarts_total: pod -t48th restarted 0→4 times between 10:47:54Z and 10:49:54Z (image-gallery and worker containers), pod -9fsxl had 0 restarts — confirming the crash-loop was caused by dependencies not being ready, not a code defect
- cloud_what_changed (resource=apps/image-gallery): continuous Crossplane patches by system:serviceaccount:crossplane-system:crossplane from 10:52:44Z onward, plus kustomize-controller patch at 10:53:04Z — Crossplane is actively reconciling the freshly-provisioned composite
- incident_timeline (apps, 15m): chronological sequence starts at 10:46:07Z with FailedCreate (SA not found) → AtlasMigration TransientErr (Secret not found) → FailedScheduling (Insufficient cpu) for all apps pods → CNPG cluster bootstrap → image-gallery pod readiness probe failures → BackOff restarts → alert at 10:49:30Z
- kube_events (apps): 10:46:23Z FailedScheduling Pod/image-gallery-75d966dbd9-t48th: '0/2 nodes are available: 2 Insufficient cpu'; 10:47:21Z FailedScheduling (x6): '0/3 nodes are available: 1 node(s) had untolerated taint(s), 2 Insufficient cpu'; 10:47:40Z–10:47:52Z: '0/4 nodes are available: 3 Insufficient cpu'; 10:51:12Z FailedScheduling Pod/xplane-image-gallery-cnpg-cluster-2 (x7): '0/6 nodes are available: 2 node(s) had untolerated taint(s), 4 Insufficient cpu'
- cloud_resource_health: GKE cluster gcp-0 RUNNING, node pool static (2..3), nap-e2-standard-4 (0..1000 autoscaling), 'no instance-group errors or instance churn in the window' — the autoscaler provided capacity but with a cold-start delay
- pod_status: image-gallery pods are age=5m (scheduled ~10:47–10:48Z), xplane-image-gallery-cnpg-cluster-2 is age=51s (still being scheduled at time of investigation)

## Cause

1. **The image-gallery Deployment was freshly provisioned (~10:46Z) by the Crossplane App composite apps/image-gallery (observedGeneration 4, Synced=True, Ready=True since 10:53:07Z) — all dependent resources (CNPG cluster, Valkey, ServiceAccount, ExternalSecret, Atlas migration) were recreated simultaneously. The Deployment desired 2 replicas but the ServiceAccount 'image-gallery' was not yet created when the ReplicaSet first tried to schedule at 10:46:07Z (event: 'Error creating: pods "image-gallery-75d966dbd9-" is forbidden: error looking up service account apps/image-gallery: serviceaccount "image-gallery" not found'), and cluster-wide Insufficient CPU prevented scheduling until ~10:47:40Z. The CNPG primary (xplane-image-gallery-cnpg-cluster-1) was not Ready until 10:48:54Z, and its Secret 'xplane-image-gallery-cnpg-image-gallery' was not available until ~10:48:58Z (AtlasMigration TransientErr 'Secret not found' at 10:46:07Z). This left kube_deployment_status_replicas_available at 0 from at least 10:47:37Z until 10:49:37Z — a 2+ minute window that satisfied the alert's for=2m hold and fired at 10:49:30Z. The Deployment has since recovered to 2/2 available replicas (confirmed at 10:49:37Z onward).** (78%)
2. **Cluster-wide Insufficient CPU on GKE node pool gcp-0 (6 nodes, 3 node pools) delayed scheduling of image-gallery pods and the CNPG cluster's second replica (xplane-image-gallery-cnpg-cluster-2), extending the 0-available-replicas window. Multiple pods across apps/app-wizard, apps/image-gallery, apps/podinfo, and apps/xplane-image-gallery-cnpg-cluster all hit FailedScheduling with 'Insufficient cpu' from 10:46:23Z through 10:51:12Z. The NAP node pool (nap-e2-standard-4, autoscaling 0..1000) eventually scaled up to provide capacity, but the cold-start delay contributed to the alert firing.** (35%)

## Resolution

- The alert has self-recovered — image-gallery is now 2/2 available replicas and the alert is inactive. No immediate action required for the deployment itself. However, two issues remain: (1) the CNPG cluster Ready condition is still False with instance -2 in 'failed' status and pod Pending/FailedScheduling due to Insufficient CPU — monitor for the second replica to come online or reduce the cluster's instances to 1 for the dev environment; (2) the App composite has Responsive=False (WatchCircuitOpen) which may slow future reconciliations. Consider investigating why the composite was freshly reconciled (observedGeneration 4) — this appears to be a re-provisioning event, not a normal deploy. (reversible=false)
- For the dev environment, consider reducing the CNPG cluster instances from 2 to 1 to avoid the second replica's scheduling contention, or tune the node pool minimum sizes so capacity is pre-warmed. The NAP autoscaler eventually scaled up (6 nodes at investigation time) but the cold-start delay contributed to the outage window. (reversible=true)

## Unresolved

- What caused the Crossplane App composite apps/image-gallery to be freshly reconciled (observedGeneration bumped to 4) at ~10:46Z, triggering a full re-provisioning of all 14 managed resources? The available tools show the ongoing reconciliation but not the originating change. This could be a composition revision update, a Crossplane provider restart, or a manual spec change not visible in GitOps or Cloud Audit Logs within the tool's lookback window.


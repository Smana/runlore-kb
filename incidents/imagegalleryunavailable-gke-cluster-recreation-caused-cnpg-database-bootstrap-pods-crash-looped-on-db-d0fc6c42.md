---
type: Incident
title: ImageGalleryUnavailable — GKE cluster recreation caused CNPG database bootstrap, pods crash-looped on DB…
description: 'GKE cluster ''gcp-0'' was recreated from scratch by smaine.kahlouch@ogenki.io (CreateCluster at 2026-12-10T13:02:22Z, followed by DeleteNodePool default-pool at 13:05:37Z and progressive CreateNodePool operations through 13:14:46Z). The cluster recreation triggered a full re-provisioning of all Crossplane-managed resources: at 13:14:15Z the Crossplane App composite ''apps/image-gallery'' selected its composition and began composing all resources from zero, including the CloudNativePG cluster ''xplane-image-gallery-cnpg-cluster'' (CreatingPodDisruptionBudget/CreatingServiceAccount/CreatingRole/CreatingInstance events starting 13:14:34Z). The CNPG cluster was bootstrapped fresh — its status.conditions show BootstrapCompleted at 13:14:45Z and ClusterIsReady at 13:20:36Z. During the ~6-minute bootstrap window, the database Service IP 10.11.11.220:5432 was unreachable, and the image-gallery pods (both image-gallery and worker containers) crash-looped with ''error: database: dial tcp 10.11.11.220:5432: connect: connection refused'' (12 restarts each), leaving 0 available replicas and triggering the ImageGalleryUnavailable alert.'
resource: apps/xplane-image-gallery-cnpg-cluster
alert_resource: apps/image-gallery
tags:
    - runlore
    - incident
    - cluster
    - apps
timestamp: "2026-12-10T13:26:54Z"
fingerprint: d0fc6c42d4c39f0861b6796909c6e736a3305442b02ea4c74c883c24ad99147e
confidence: 0.82
provenance:
    - container.googleapis.com ClusterManager.CreateCluster by smaine.kahlouch@ogenki.io at 2026-12-10T13:02:22Z on gcp::gke_cluster/projects/ogenki-435905/zones/europe-west4-a/clusters/gcp-0
origin: runlore
---

## Decision

- **why keep:** GKE cluster 'gcp-0' was recreated from scratch by smaine.kahlouch@ogenki.io (CreateCluster at 2026-12-10T13:02:22Z, followed by DeleteNodePool default-pool at 13:05:37Z and progressive CreateNodePool operations through 13:14:46Z). The cluster recreation triggered a full re-provisioning of all Crossplane-managed resources: at 13:14:15Z the Crossplane App composite 'apps/image-gallery' selected its composition and began composing all resources from zero, including the CloudNativePG cluster 'xplane-image-gallery-cnpg-cluster' (CreatingPodDisruptionBudget/CreatingServiceAccount/CreatingRole/CreatingInstance events starting 13:14:34Z). The CNPG cluster was bootstrapped fresh — its status.conditions show BootstrapCompleted at 13:14:45Z and ClusterIsReady at 13:20:36Z. During the ~6-minute bootstrap window, the database Service IP 10.11.11.220:5432 was unreachable, and the image-gallery pods (both image-gallery and worker containers) crash-looped with 'error: database: dial tcp 10.11.11.220:5432: connect: connection refused' (12 restarts each), leaving 0 available replicas and triggering the ImageGalleryUnavailable alert.
- **confidence:** 82%
- **provenance:** container.googleapis.com ClusterManager.CreateCluster by smaine.kahlouch@ogenki.io at 2026-12-10T13:02:22Z on gcp::gke_cluster/projects/ogenki-435905/zones/europe-west4-a/clusters/gcp-0

## Symptom

ImageGalleryUnavailable — GKE cluster recreation caused CNPG database bootstrap, pods crash-looped on DB connection refused

Affected resource: Cluster apps/xplane-image-gallery-cnpg-cluster

## Investigate

- cloud_what_changed(clusters/gcp-0): '2026-12-10T13:02:22Z google.container.v1.ClusterManager.CreateCluster by smaine.kahlouch@ogenki.io' followed by DeleteNodePool default-pool at 13:05:37Z, CreateNodePool static at 13:06:04Z, CreateNodePool nap-e2-standard-4-g14nazs6 at 13:14:46Z
- kube_events(apps, all_types, object=image-gallery): '13:14:15Z Normal App/image-gallery SelectComposition: Successfully selected composition' then '13:14:29Z Normal Deployment/image-gallery ScalingReplicaSet: Scaled up replica set image-gallery-75d966dbd9 from 0 to 1'
- kube_events(apps, all_types, object=xplane-image-gallery-cnpg-cluster): '13:14:34Z CreatingPodDisruptionBudget' → '13:14:35Z CreatingRole' → '13:14:41Z CreatingInstance: Primary instance (initdb)' — the CNPG cluster was being bootstrapped fresh
- resource_spec(Cluster/xplane-image-gallery-cnpg-cluster): status.conditions BootstrapCompleted at 13:14:45Z, ClusterIsReady at 13:20:36Z; currentPrimary: xplane-image-gallery-cnpg-cluster-1; phase: Cluster in healthy state
- pod_logs(apps, previous=true): both pods show 'error: database: dial tcp 10.11.11.220:5432: connect: connection refused' at 13:18:27-13:18:44Z
- query_metrics_range(kube_deployment_status_replicas_available): first=0 at 13:14:36Z, stayed 0 through 13:21:06Z, jumped to 2 at 13:21:36Z — the +2 jump marks when pods finally connected to the now-ready database
- kube_events(apps): '13:14:44Z FailedScheduling Pod/xplane-image-gallery-cnpg-cluster-1-initdb-lld26: 0/3 nodes are available: 1 node(s) were unschedulable, 2 Insufficient cpu' and repeated through '13:16:50Z FailedScheduling Pod/xplane-image-gallery-cnpg-cluster-1: 0/5 nodes are available: 2 node(s) had untolerated taint(s), 3 Insufficient cpu'
- query_metrics_range(count(kube_node_info)): first=3 at 13:14:36Z, max=7 at 13:17:56Z, settled at 5 — nodes were being added progressively during the outage window
- cloud_what_changed(nodePools): CreateNodePool nap-e2-standard-4-g14nazs6 by GKE robot at 13:14:46Z, DeleteNodePool nap-e2-medium-1219z7yo at 13:16:50Z — node pool churn during the critical bootstrap period

## Cause

1. **GKE cluster 'gcp-0' was recreated from scratch by smaine.kahlouch@ogenki.io (CreateCluster at 2026-12-10T13:02:22Z, followed by DeleteNodePool default-pool at 13:05:37Z and progressive CreateNodePool operations through 13:14:46Z). The cluster recreation triggered a full re-provisioning of all Crossplane-managed resources: at 13:14:15Z the Crossplane App composite 'apps/image-gallery' selected its composition and began composing all resources from zero, including the CloudNativePG cluster 'xplane-image-gallery-cnpg-cluster' (CreatingPodDisruptionBudget/CreatingServiceAccount/CreatingRole/CreatingInstance events starting 13:14:34Z). The CNPG cluster was bootstrapped fresh — its status.conditions show BootstrapCompleted at 13:14:45Z and ClusterIsReady at 13:20:36Z. During the ~6-minute bootstrap window, the database Service IP 10.11.11.220:5432 was unreachable, and the image-gallery pods (both image-gallery and worker containers) crash-looped with 'error: database: dial tcp 10.11.11.220:5432: connect: connection refused' (12 restarts each), leaving 0 available replicas and triggering the ImageGalleryUnavailable alert.** (82%) — change: container.googleapis.com ClusterManager.CreateCluster by smaine.kahlouch@ogenki.io at 2026-12-10T13:02:22Z on gcp::gke_cluster/projects/ogenki-435905/zones/europe-west4-a/clusters/gcp-0
2. **Node pool provisioning lag extended the outage window. When the Crossplane App composite began composing resources at 13:14:15Z, only 3 static-pool nodes existed (the nap-e2-standard-4-g14nazs6 node pool was not created until 13:14:46Z by the GKE robot). The CNPG primary instance pod 'xplane-image-gallery-cnpg-cluster-1' and its initdb job could not schedule — repeated FailedScheduling events from 13:14:44Z through 13:16:50Z citing 'Insufficient cpu' (0/3-4 nodes available). The image-gallery pods themselves also hit FailedScheduling initially. As new nodes from nap-e2-standard-4-g14nazs6 joined (~13:16-13:17Z), the CNPG pods could schedule and the database bootstrap proceeded. This scheduling delay added ~4 minutes to the database unavailability window.** (52%)

## Resolution

- Verify the system is fully stable: confirm the AtlasMigration (xplane-image-gallery-atlas-migration) completed successfully since the database was freshly bootstrapped and the schema must be re-applied. Check 'kubectl -n apps get atlasmigration xplane-image-gallery-atlas-migration' for its status. The database data from before the cluster recreation is lost (fresh bootstrap with initdb), which is acceptable in dev but should be confirmed. No immediate remediation needed — the deployment has self-healed with 2/2 available replicas. (reversible=true)
- No action needed for this contributing factor — the system has self-healed. For future cluster recreations, consider pre-creating node pools before triggering the Crossplane/App reconciliation, or ensuring sufficient static node capacity exists before the autoscaling pools are ready. (reversible=true)

## Unresolved

- Whether the AtlasMigration successfully applied the database schema after the CNPG cluster became Ready at 13:20:36Z — the migration had repeated TransientErr events during the outage (Secret not found at 13:14:30Z, ConfigMap atlas-db-migrations not found at 13:16:43Z, connection refused at 13:18:52Z). Its resource spec could not be read due to an unknown API group, so its final status is unverified.
- Whether the cluster recreation by smaine.kahlouch@ogenki.io at 13:02:22Z was a planned maintenance or an unintended action — the intent behind the CreateCluster/DeleteNodePool operations can only be determined by the human who performed them.

## Citations

[1] container.googleapis.com ClusterManager.CreateCluster by smaine.kahlouch@ogenki.io at 2026-12-10T13:02:22Z on gcp::gke_cluster/projects/ogenki-435905/zones/europe-west4-a/clusters/gcp-0


---
type: Incident
title: Kustomization/room-broker HealthCheckFailed — CNPG cluster bootstrap blocked by non-empty S3 WAL archive (barman…
description: 'The CNPG cluster `agent-system/xplane-rooms-cnpg-cluster` cannot start because its barman-cloud backup recovery fails: the `barman-cloud-check-wal-archive` tool checks the S3 WAL archive destination (barmanObjectName `xplane-rooms-cnpg-objectstore-recovery`, source `rooms-pre-destroy`) and finds it is NOT empty (it contains pre-existing WAL files, likely from a previous cluster instance with the same name), aborting recovery with ''Error invoking barman-cloud-check-wal-archive'' (×11) and ''Error while restoring a backup'' / ''restore error'' (×8). The cluster status reports phase ''Cluster is unrecoverable and needs manual intervention'' with instance `xplane-rooms-cnpg-cluster-1` in the failed list. This is the identical failure pattern to the verified past incident (Kustomization/zitadel HealthCheckFailed — CNPG cluster recovery blocked by non-empty S3 WAL archive). The room-broker Deployment''s `migrate` init container depends on this database being available, so the Deployment never reaches Ready, the Helm install times out, and the HelmRelease enters terminal failure.'
resource: agent-system/xplane-rooms-cnpg-cluster
alert_resource: flux-system/room-broker
tags:
    - runlore
    - incident
    - cluster
    - agent-system
timestamp: "2026-12-24T07:43:14Z"
fingerprint: 904b21ea4b007d444de3653e9d68335fb7f083cda591ad955ca3291ecb7b5840
confidence: 0.8
origin: runlore
---

## Decision

- **why keep:** The CNPG cluster `agent-system/xplane-rooms-cnpg-cluster` cannot start because its barman-cloud backup recovery fails: the `barman-cloud-check-wal-archive` tool checks the S3 WAL archive destination (barmanObjectName `xplane-rooms-cnpg-objectstore-recovery`, source `rooms-pre-destroy`) and finds it is NOT empty (it contains pre-existing WAL files, likely from a previous cluster instance with the same name), aborting recovery with 'Error invoking barman-cloud-check-wal-archive' (×11) and 'Error while restoring a backup' / 'restore error' (×8). The cluster status reports phase 'Cluster is unrecoverable and needs manual intervention' with instance `xplane-rooms-cnpg-cluster-1` in the failed list. This is the identical failure pattern to the verified past incident (Kustomization/zitadel HealthCheckFailed — CNPG cluster recovery blocked by non-empty S3 WAL archive). The room-broker Deployment's `migrate` init container depends on this database being available, so the Deployment never reaches Ready, the Helm install times out, and the HelmRelease enters terminal failure.
- **confidence:** 80%

## Symptom

Kustomization/room-broker HealthCheckFailed — CNPG cluster bootstrap blocked by non-empty S3 WAL archive (barman "Expected empty archive")

Affected resource: Cluster agent-system/xplane-rooms-cnpg-cluster

## Investigate

- resource_spec Cluster/xplane-rooms-cnpg-cluster: spec.bootstrap.recovery.source='rooms-pre-destroy' with plugin barman-cloud.cloudnative-pg.io (barmanObjectName=xplane-rooms-cnpg-objectstore-recovery, serverName=rooms-pre-destroy); status.phase='Cluster is unrecoverable and needs manual intervention', phaseReason='Instance bootstrap failed for the following Pods: xplane-rooms-cnpg-cluster-1', instancesStatus.failed=[xplane-rooms-cnpg-cluster-1], condition Ready=False (ClusterIsNotReady)
- logs_error_summary (container=plugin-barman-cloud): 11× 'Error invoking barman-cloud-check-wal-archive', 11× 'Error while handling GRPC request' (07:11:16Z→07:38:03Z) — the exact barman WAL archive check failure signature from the verified past zitadel incident
- logs_error_summary (container=bootstrap-instance): 8× 'restore error', 8× 'Error while restoring a backup' (07:12:03Z→07:38:03Z) — the recovery aborts after the WAL archive check fails
- pod_status agent-system: xplane-rooms-cnpg-cluster-1 Pending ready=2/4 restarts=10, bootstrap-instance CrashLoopBackOff (back-off 5m0s, last termination: Error exit 1)
- kube_events agent-system (object=xplane-rooms-cnpg-cluster-1): BackOff x26 restarting failed container bootstrap-instance; at 07:40 also FailedScheduling '0/10 nodes available: Insufficient cpu/memory' after pod eviction
- kb_search returned verified past incident 'Kustomization/zitadel HealthCheckFailed — CNPG cluster recovery blocked by non-empty S3 WAL archive (barman Expected empty archive)' with the identical error chain: barman-cloud-check-wal-archive fails on non-empty S3 WAL archive → recovery aborts → cluster unrecoverable → HelmRelease install times out → Kustomization HealthCheckFailed
- gitops_resource_status Kustomization/flux-system/room-broker: Ready=False (HealthCheckFailed), message 'failed early due to stalled resources: [HelmRelease/agent-system/room-broker status: Failed]', dependsOn agent-secrets/agent-policies/agent-factory-crds all Ready=True
- gitops_resource_status HelmRelease/agent-system/room-broker: Ready=False (InstallFailed), message 'Helm install failed ... timeout waiting for: [Deployment/agent-system/room-broker status: InProgress]'
- controller_logs helm-controller (resource=room-broker): 'release is in a failed state' → 'running uninstall action' → 'failed to wait for object to sync in-cache after patching: context deadline exceeded' → 'release not installed: no release in storage' → 'running install action' cycle repeated 3 times (07:09, 07:14, 07:19), then at 07:29:47Z 'Reconciler Error ... terminal error: exceeded maximum retries: cannot remediate failed release'
- gitops_resource_status HelmRelease/agent-system/room-broker: Ready=False (InstallFailed), InstallFailed events at 07:14:03, 07:19:16, 07:24:31, 07:29:47 — retries exhausted
- kb_search runbook 'helmrelease-terminal-failed-exhausted-retries': once retries are exhausted Flux stops retrying even after root cause is fixed; `flux reconcile helmrelease --reset` clears the counters

## Cause

1. **The CNPG cluster `agent-system/xplane-rooms-cnpg-cluster` cannot start because its barman-cloud backup recovery fails: the `barman-cloud-check-wal-archive` tool checks the S3 WAL archive destination (barmanObjectName `xplane-rooms-cnpg-objectstore-recovery`, source `rooms-pre-destroy`) and finds it is NOT empty (it contains pre-existing WAL files, likely from a previous cluster instance with the same name), aborting recovery with 'Error invoking barman-cloud-check-wal-archive' (×11) and 'Error while restoring a backup' / 'restore error' (×8). The cluster status reports phase 'Cluster is unrecoverable and needs manual intervention' with instance `xplane-rooms-cnpg-cluster-1` in the failed list. This is the identical failure pattern to the verified past incident (Kustomization/zitadel HealthCheckFailed — CNPG cluster recovery blocked by non-empty S3 WAL archive). The room-broker Deployment's `migrate` init container depends on this database being available, so the Deployment never reaches Ready, the Helm install times out, and the HelmRelease enters terminal failure.** (80%)
2. **The Flux HelmRelease `agent-system/room-broker` has entered a terminal failed state: helm-controller logs show 'terminal error: exceeded maximum retries: cannot remediate failed release' at 07:29:47Z after 3 install attempts (07:09, 07:14, 07:19) all timed out waiting for the Deployment to become Ready. Even after the CNPG database is fixed and the room-broker Deployment can start, Flux will NOT retry the install on its own — the install failure counters are exhausted and persist in status. A plain reconcile or suspend/resume will not clear it; `flux reconcile helmrelease --reset` is required to reset the counters and trigger a fresh install attempt.** (45%)

## Resolution

- Clear the stale WAL archive from the S3 backup destination for the rooms-pre-destroy server (barmanObjectName xplane-rooms-cnpg-objectstore-recovery) so barman finds an empty archive as expected. Determine the S3 path from the CNPG barman ObjectStore configuration referenced by barmanObjectName 'xplane-rooms-cnpg-objectstore-recovery'. Delete the WAL files under that prefix if they belong to a previous/deleted cluster, or change the cluster to restore from the correct backup. Once the S3 archive is clean, the CNPG cluster should complete recovery and become Ready. (reversible=true)
- After the CNPG cluster is fixed and the room-broker Deployment can start, reset the HelmRelease failure counters: `flux -n agent-system reconcile helmrelease room-broker --reset`. If helm release storage is wedged (helm history shows only failed revisions), `helm -n agent-system uninstall room-broker` first, then the --reset reconcile. (reversible=true)

## Unresolved

- The exact S3 bucket path and prefix for the barmanObjectName 'xplane-rooms-cnpg-objectstore-recovery' could not be read — the ObjectStore CRD kind is not served in a group my tools can resolve (list_resources returned UNKNOWN KIND for barman.cnpg.io/ObjectStorage and for other groups tried). A human with kubectl/cluster access must read the barman ObjectStore configuration (likely a BarmanObjectStore or similar CNPG plugin config resource) to determine the exact S3 destinationPath to clean.
- Whether the S3 WAL archive contains stale files from a previous cluster instance (the likely cause, matching the past zitadel incident) or the cluster is misconfigured to expect an empty archive when it should restore from an existing backup — this needs human verification against the S3 bucket contents.


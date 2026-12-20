---
type: Incident
title: Kustomization/room-broker HealthCheckFailed — HelmRelease Stalled after migrate init container CrashLoopBackOff…
description: 'The `migrate` init container in the new room-broker pod (room-broker-7b87df46b5-qv4r9, ReplicaSet from the Helm upgrade) is in CrashLoopBackOff (exit 1, 6+ restarts since 14:39:11Z). The migrate container runs `maku-broker migrate` connecting to the CNPG cluster via the `xplane-rooms-cnpg-rooms` Secret (rooms_owner role). Its log output is only ''maku-broker stopped'' with no error detail captured. Because the init container never completes, the main `room-broker` container never starts, the pod stays 0/2 Pending, and the Deployment''s RollingUpdate cannot complete. Helm''s --wait times out after 5m0s (matching the helm-controller log ''running upgrade action with timeout of 5m0s'' at 14:38:49Z → timeout at 14:43:53Z), producing ''timeout waiting for: [Deployment/agent-system/room-broker status: InProgress]''. The CNPG cluster `xplane-rooms-cnpg-cluster` is healthy (Ready=True, 1 instance, roles reconciled), and the old pods (room-broker-8665c5f6b7-bvt44/tfqkm, age 25m, ready=2/2) ran migrations successfully (''schema up to date''), so the crash is specific to the new ReplicaSet''s migrate invocation — likely a migration conflict, a transient DB connectivity issue, or a bug in chart maku@0.64.1''s migrate command. The exact error is not captured in the available logs (pod_logs is denied for agent-system; query_logs shows only ''maku-broker stopped'' without stderr/error details).'
resource: agent-system/room-broker
alert_resource: flux-system/room-broker
tags:
    - runlore
    - incident
    - deployment
    - agent-system
timestamp: "2026-12-20T14:51:23Z"
fingerprint: d53357c432d61446aa67d8fb41d81ebe6cc7611c3c3d28b65a6b4eb2e870fd8e
confidence: 0.78
provenance:
    - flux Kustomization/room-broker sync to revision c20994f67dd9044a366743bf456797a9aba3e5e5e9de66b721fc155dd28ee670 at 2026-12-20T14:47:31Z (monorepo-wide sync touching 37+ Kustomizations simultaneously)
    - HelmRelease spec has upgrade.remediation.retries=3 and remediateLastFailure=true, but the rollback-based remediation fails when no previous successful release exists
origin: runlore
---

## Decision

- **why keep:** The `migrate` init container in the new room-broker pod (room-broker-7b87df46b5-qv4r9, ReplicaSet from the Helm upgrade) is in CrashLoopBackOff (exit 1, 6+ restarts since 14:39:11Z). The migrate container runs `maku-broker migrate` connecting to the CNPG cluster via the `xplane-rooms-cnpg-rooms` Secret (rooms_owner role). Its log output is only 'maku-broker stopped' with no error detail captured. Because the init container never completes, the main `room-broker` container never starts, the pod stays 0/2 Pending, and the Deployment's RollingUpdate cannot complete. Helm's --wait times out after 5m0s (matching the helm-controller log 'running upgrade action with timeout of 5m0s' at 14:38:49Z → timeout at 14:43:53Z), producing 'timeout waiting for: [Deployment/agent-system/room-broker status: InProgress]'. The CNPG cluster `xplane-rooms-cnpg-cluster` is healthy (Ready=True, 1 instance, roles reconciled), and the old pods (room-broker-8665c5f6b7-bvt44/tfqkm, age 25m, ready=2/2) ran migrations successfully ('schema up to date'), so the crash is specific to the new ReplicaSet's migrate invocation — likely a migration conflict, a transient DB connectivity issue, or a bug in chart maku@0.64.1's migrate command. The exact error is not captured in the available logs (pod_logs is denied for agent-system; query_logs shows only 'maku-broker stopped' without stderr/error details).
- **confidence:** 78%
- **provenance:** flux Kustomization/room-broker sync to revision c20994f67dd9044a366743bf456797a9aba3e5e5e9de66b721fc155dd28ee670 at 2026-12-20T14:47:31Z (monorepo-wide sync touching 37+ Kustomizations simultaneously), HelmRelease spec has upgrade.remediation.retries=3 and remediateLastFailure=true, but the rollback-based remediation fails when no previous successful release exists

## Symptom

Kustomization/room-broker HealthCheckFailed — HelmRelease Stalled after migrate init container CrashLoopBackOff blocks Deployment rollout

Affected resource: Deployment agent-system/room-broker

## Investigate

- pod_status(agent-system): 'room-broker-7b87df46b5-qv4r9 Pending ready=0/2 restarts=6 age=8m last-exit=2026-12-20T14:44:40Z — migrate: CrashLoopBackOff: back-off 5m0s restarting failed container=migrate ... [last termination: Error (exit 1)]'
- query_logs(migrate container): 'maku-broker stopped (x5, first 2026-12-20T14:39:11Z → last 2026-12-20T14:44:40Z)' on pod room-broker-7b87df46b5-qv4r9; contrast with old pods: 'schema up to date (x4 across 4 pods)' on room-broker-8665c5f6b7-* pods
- HelmRelease status: Ready=False (UpgradeFailed) — 'Helm upgrade failed for release agent-system/room-broker with chart maku@0.64.1+8c54d8edb3c9: timeout waiting for: [Deployment/agent-system/room-broker status: InProgress]'; lastAttemptedReleaseActionDuration=5m3.89s matches the 5m0s Helm timeout
- controller_logs(helm-controller, room-broker): 14:38:49Z 'running upgrade action with timeout of 5m0s' → 14:43:53Z 'release is in a failed state' → 'Reconciler error ... terminal error: missing target release for rollback: cannot remediate failed release'
- resource_spec(Cluster/xplane-rooms-cnpg-cluster): Ready=True, phase='Cluster in healthy state', currentPrimary=xplane-rooms-cnpg-cluster-1, managed roles rooms_owner/rooms_broker/rooms_retention all 'reconciled' — database is NOT the problem
- Deployment/room-broker status: replicas=3, availableReplicas=2, updatedReplicas=1, unavailableReplicas=1 — old ReplicaSet (8665c5f6b7) serves traffic, new ReplicaSet (7b87df46b5) blocked by init container crash
- HelmRelease status.conditions: Stalled=True (reason=MissingRollbackTarget, message='Failed to perform remediation: missing target release for rollback: cannot remediate failed release', lastTransitionTime=2026-12-20T14:43:53Z)
- HelmRelease status.history: only one entry — version 6, action=upgrade, status=failed, firstDeployed=2026-12-20T12:17:59Z, lastDeployed=2026-12-20T14:38:50Z — no previous successful release exists for rollback
- controller_logs(helm-controller): 14:43:53Z 'Reconciler error ... terminal error: missing target release for rollback: cannot remediate failed release' — confirms the remediation itself failed, preventing retries
- HelmRelease spec.upgrade.remediation: retries=3, remediateLastFailure=true — but the MissingRollbackTarget error prevents remediation from executing at all, so the retry budget is never consumed

## Cause

1. **The `migrate` init container in the new room-broker pod (room-broker-7b87df46b5-qv4r9, ReplicaSet from the Helm upgrade) is in CrashLoopBackOff (exit 1, 6+ restarts since 14:39:11Z). The migrate container runs `maku-broker migrate` connecting to the CNPG cluster via the `xplane-rooms-cnpg-rooms` Secret (rooms_owner role). Its log output is only 'maku-broker stopped' with no error detail captured. Because the init container never completes, the main `room-broker` container never starts, the pod stays 0/2 Pending, and the Deployment's RollingUpdate cannot complete. Helm's --wait times out after 5m0s (matching the helm-controller log 'running upgrade action with timeout of 5m0s' at 14:38:49Z → timeout at 14:43:53Z), producing 'timeout waiting for: [Deployment/agent-system/room-broker status: InProgress]'. The CNPG cluster `xplane-rooms-cnpg-cluster` is healthy (Ready=True, 1 instance, roles reconciled), and the old pods (room-broker-8665c5f6b7-bvt44/tfqkm, age 25m, ready=2/2) ran migrations successfully ('schema up to date'), so the crash is specific to the new ReplicaSet's migrate invocation — likely a migration conflict, a transient DB connectivity issue, or a bug in chart maku@0.64.1's migrate command. The exact error is not captured in the available logs (pod_logs is denied for agent-system; query_logs shows only 'maku-broker stopped' without stderr/error details).** (78%) — change: flux Kustomization/room-broker sync to revision c20994f67dd9044a366743bf456797a9aba3e5e5e9de66b721fc155dd28ee670 at 2026-12-20T14:47:31Z (monorepo-wide sync touching 37+ Kustomizations simultaneously)
2. **The HelmRelease agent-system/room-broker is Stalled with reason `MissingRollbackTarget` — 'Failed to perform remediation: missing target release for rollback: cannot remediate failed release'. After the upgrade to chart maku@0.64.1 (Helm revision v6) failed, Flux's remediation strategy (rollback to previous release) could not find a previous successful release in Helm history to roll back to. The history shows only version 6 (status=failed). This means even after the migrate init container issue is resolved, Flux will NOT retry the upgrade on its own — the Stalled condition persists and the failure counters (failures=1, upgradeFailures=1) are stuck. A `flux reconcile helmrelease --reset` is required to clear the counters and trigger a fresh install/upgrade.** (40%) — change: HelmRelease spec has upgrade.remediation.retries=3 and remediateLastFailure=true, but the rollback-based remediation fails when no previous successful release exists

## Resolution

- 1) Get the actual migrate error: `kubectl -n agent-system logs room-broker-7b87df46b5-qv4r9 -c migrate --previous` (pod-level access needed). 2) If the migration is idempotent and the crash was transient, the old pods already applied it ('schema up to date') — consider scaling down the new ReplicaSet or allowing the migrate to succeed. 3) After resolving the init container crash, reset the Stalled HelmRelease: `flux -n agent-system reconcile helmrelease room-broker --reset` to clear the MissingRollbackTarget failure counters and trigger a fresh upgrade. 4) If Helm history is wedged (only failed revision v6), `helm -n agent-system uninstall room-broker` first, then the --reset reconcile. (reversible=true)
- After fixing the migrate init container crash, run `flux -n agent-system reconcile helmrelease room-broker --reset` to clear the Stalled/MissingRollbackTarget failure counters and trigger a fresh upgrade. If helm history shows only the failed revision v6, run `helm -n agent-system uninstall room-broker` first, then the --reset reconcile. Consider also setting upgrade.remediation.strategy=uninstall instead of rollback (the default) so remediation doesn't depend on a previous successful release existing. (reversible=true)

## Citations

[1] flux Kustomization/room-broker sync to revision c20994f67dd9044a366743bf456797a9aba3e5e5e9de66b721fc155dd28ee670 at 2026-12-20T14:47:31Z (monorepo-wide sync touching 37+ Kustomizations simultaneously)
[2] HelmRelease spec has upgrade.remediation.retries=3 and remediateLastFailure=true, but the rollback-based remediation fails when no previous successful release exists


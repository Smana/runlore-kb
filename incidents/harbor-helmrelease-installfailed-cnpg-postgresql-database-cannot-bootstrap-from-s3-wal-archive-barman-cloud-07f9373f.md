---
type: Incident
title: 'Harbor HelmRelease InstallFailed: CNPG PostgreSQL database cannot bootstrap from S3 WAL archive — barman-cloud…'
description: 'The CNPG PostgreSQL cluster `xplane-harbor-cnpg-cluster` (the Harbor database) cannot bootstrap because its barman-cloud plugin sidecar cannot authenticate to S3 to restore from the WAL archive backup. The `plugin-barman-cloud` container on pod `xplane-harbor-cnpg-cluster-1` repeatedly reports `Barman cloud WAL archive check exception: Unable to locate credentials` (x8, from 12:21:36 through 12:32:42+). The cluster is configured to bootstrap from recovery via barman-cloud from S3 bucket `eu-west-3-ogenki-cnpg-backups` path `harbor-pre-destroy`, but with no AWS credentials the restore fails (`Error while restoring a backup` x5), the CNPG Cluster enters phase `Cluster is unrecoverable and needs manual intervention`, the PostgreSQL service never starts, and harbor-core/jobservice/exporter all crash-loop with `failed to connect to tcp:xplane-harbor-cnpg-cluster-rw:5432: connection refused` → `FATAL: failed to initialize database after 60 seconds`. The Helm install then times out waiting for these Deployments → HelmRelease InstallFailed.'
resource: tooling/xplane-harbor-cnpg-cluster
alert_resource: tooling/harbor
tags:
    - runlore
    - incident
    - cluster
    - tooling
timestamp: "2026-12-20T12:34:09Z"
fingerprint: 07f9373feadb62415b073b1f3cbc0cc7bc8d16f5ac0fbcba33eda4bb4b7febdb
confidence: 0.82
origin: runlore
---

## Decision

- **why keep:** The CNPG PostgreSQL cluster `xplane-harbor-cnpg-cluster` (the Harbor database) cannot bootstrap because its barman-cloud plugin sidecar cannot authenticate to S3 to restore from the WAL archive backup. The `plugin-barman-cloud` container on pod `xplane-harbor-cnpg-cluster-1` repeatedly reports `Barman cloud WAL archive check exception: Unable to locate credentials` (x8, from 12:21:36 through 12:32:42+). The cluster is configured to bootstrap from recovery via barman-cloud from S3 bucket `eu-west-3-ogenki-cnpg-backups` path `harbor-pre-destroy`, but with no AWS credentials the restore fails (`Error while restoring a backup` x5), the CNPG Cluster enters phase `Cluster is unrecoverable and needs manual intervention`, the PostgreSQL service never starts, and harbor-core/jobservice/exporter all crash-loop with `failed to connect to tcp:xplane-harbor-cnpg-cluster-rw:5432: connection refused` → `FATAL: failed to initialize database after 60 seconds`. The Helm install then times out waiting for these Deployments → HelmRelease InstallFailed.
- **confidence:** 82%

## Symptom

Harbor HelmRelease InstallFailed: CNPG PostgreSQL database cannot bootstrap from S3 WAL archive — barman-cloud plugin has no AWS credentials (EKS Pod Identity not ready)

Affected resource: Cluster tooling/xplane-harbor-cnpg-cluster

## Investigate

- query_logs on xplane-harbor-cnpg-cluster-1 pod: `plugin-barman-cloud` reports `Barman cloud WAL archive check exception: Unable to locate credentials` (x8, first 12:21:36Z → last 12:32:42Z), and `bootstrap-instance` reports `Error while restoring a backup` / `restore error` (x5, 12:21:59Z → 12:27:27Z)
- resource_spec on CNPG Cluster xplane-harbor-cnpg-cluster: status.phase = `Cluster is unrecoverable and needs manual intervention`, phaseReason = `Instance bootstrap failed for the following Pods: xplane-harbor-cnpg-cluster-1`, instancesStatus.failed = [xplane-harbor-cnpg-cluster-1]
- pod_logs harbor-core (previous): `[FATAL] [/core/main.go:192]: failed to initialize database: failed to connect to tcp:xplane-harbor-cnpg-cluster-rw:5432 after 60 seconds` with 30x retries of `dial tcp 172.20.120.224:5432: connect: connection refused`
- pod_status: xplane-harbor-cnpg-cluster-1 Pending ready=2/4 restarts=6, bootstrap-instance CrashLoopBackOff (exit 1); harbor-core 3 restarts, harbor-jobservice 5 restarts CrashLoopBackOff (exit 2), harbor-exporter 3 restarts — all 0/1 ready
- resource_spec CNPG Cluster spec.bootstrap.recovery.source = harbor-pre-destroy with barman-cloud plugin, destinationPath s3://eu-west-3-ogenki-cnpg-backups; ObjectStore xplane-harbor-cnpg-objectstore-recovery uses s3Credentials (EKS Pod Identity)
- kube_events: 2026-12-20T12:20:55Z Warning PodIdentityAssociation/xplane-harbor-cnpg-pod-identity-association CannotResolveResourceReferences: `cannot resolve references: mg.Spec.ForProvider.RoleArn: no resources matched selector`
- kube_events: 2026-12-20T12:20:57Z Warning PodIdentityAssociation/xplane-harbor-cnpg-pod-identity-association CannotResolveResourceReferences (x2): `cannot resolve references: mg.Spec.ForProvider.RoleArn: referenced field was empty (referenced resource may not yet be ready)`
- kube_events: 2026-12-20T12:20:55Z Warning RolePolicyAttachment/xplane-harbor-cnpg-iam-role-policy-attachment CannotResolveResourceReferences: `cannot resolve references: mg.Spec.ForProvider.PolicyArn: no resources matched selector`
- resource_spec SQLInstance/xplane-harbor: status.conditions Ready=False reason=Creating message='Unready resources: xplane-harbor-cnpg-cluster, xplane-harbor-cnpg-registry'; spec.crossplane.resourceRefs include PodIdentityAssociation/xplane-harbor-cnpg-pod-identity-association, Role/xplane-harbor-cnpg-iam-role, Policy/xplane-harbor-cnpg-iam-policy, RolePolicyAttachment/xplane-harbor-cnpg-iam-role-policy-attachment
- pod_logs: plugin-barman-cloud `Unable to locate credentials` — the consequence of the unresolved PodIdentityAssociation
- kube_events: 2026-12-20T12:27:22Z Warning SQLInstance/xplane-harbor RoleBasedAccessControl: `system:serviceaccount:crossplane-system:crossplane is not allowed to [get, list, watch, create, update, patch, delete] resource scheduledbackups/status.postgresql.cnpg.io/v1 in namespace tooling`
- kube_events: 2026-12-20T12:27:21Z Warning SQLInstance/xplane-harbor ComposeResources: `cannot compose resources: cannot apply composed resource xplane-harbor-cnpg-daily-backup`

## Cause

1. **The CNPG PostgreSQL cluster `xplane-harbor-cnpg-cluster` (the Harbor database) cannot bootstrap because its barman-cloud plugin sidecar cannot authenticate to S3 to restore from the WAL archive backup. The `plugin-barman-cloud` container on pod `xplane-harbor-cnpg-cluster-1` repeatedly reports `Barman cloud WAL archive check exception: Unable to locate credentials` (x8, from 12:21:36 through 12:32:42+). The cluster is configured to bootstrap from recovery via barman-cloud from S3 bucket `eu-west-3-ogenki-cnpg-backups` path `harbor-pre-destroy`, but with no AWS credentials the restore fails (`Error while restoring a backup` x5), the CNPG Cluster enters phase `Cluster is unrecoverable and needs manual intervention`, the PostgreSQL service never starts, and harbor-core/jobservice/exporter all crash-loop with `failed to connect to tcp:xplane-harbor-cnpg-cluster-rw:5432: connection refused` → `FATAL: failed to initialize database after 60 seconds`. The Helm install then times out waiting for these Deployments → HelmRelease InstallFailed.** (82%)
2. **The Crossplane-managed IAM dependency chain for the CNPG Pod Identity Association has not fully reconciled. Kubernetes Events show `PodIdentityAssociation/xplane-harbor-cnpg-pod-identity-association CannotResolveResourceReferences: cannot resolve references: mg.Spec.ForProvider.RoleArn: no resources matched selector` (12:20:55) and then `referenced field was empty (referenced resource may not yet be ready)` (12:20:57). The IAM Role `xplane-harbor-cnpg-iam-role`, Policy `xplane-harbor-cnpg-iam-policy`, and RolePolicyAttachment `xplane-harbor-cnpg-iam-role-policy-attachment` are Crossplane-composed resources that must be Ready before the PodIdentityAssociation can resolve its RoleArn — and these were all showing CannotResolveResourceReferences at the same time. This is the upstream cause of the barman-cloud `Unable to locate credentials` error in root cause #1.** (45%)
3. **The Crossplane service account lacks RBAC permissions to manage `scheduledbackups/status.postgresql.cnpg.io/v1` resources, causing the SQLInstance composition to fail when applying the `xplane-harbor-cnpg-daily-backup` ScheduledBackup. This is a secondary issue that prevents full SQLInstance reconciliation but is not the primary blocker — the CNPG Cluster itself was created and attempted to bootstrap.** (25%)

## Resolution

- Verify and fix the EKS Pod Identity for the CNPG cluster's barman-cloud plugin. 1) Check if PodIdentityAssociation/xplane-harbor-cnpg-pod-identity-association is Ready and its RoleArn is populated: `kubectl get podidentityassociation.eks.aws.m.upbound.io -n tooling xplane-harbor-cnpg-pod-identity-association -o yaml`. 2) Check if the IAM Role xplane-harbor-cnpg-iam-role and Policy xplane-harbor-cnpg-iam-policy are synced: `kubectl get role,rolepolicyattachment,policy -n tooling -l crossplane.io/composite=xplane-harbor`. 3) If the IAM resources are stuck, force-reconcile the SQLInstance: `kubectl annotate sqlinstance.cloud.ogenki.io -n tooling xplane-harbor reconcile.crossplane.io/trigger=$(date +%s) --overwrite`. 4) Once Pod Identity is ready, restart the CNPG pod: `kubectl delete pod -n tooling xplane-harbor-cnpg-cluster-1` so it re-attempts the barman-cloud restore with valid credentials. 5) After the database is healthy, clear the HelmRelease: `flux reconcile hr harbor -n tooling --force`. (reversible=false)
- Check the Crossplane managed resources status: `kubectl get compositionroles,compositionpolicies,compositionrolepolicyattachments,podidentityassociations -n tooling -l crossplane.io/composite=xplane-harbor`. If they are stuck in CannotResolveResourceReferences, force-reconcile the parent SQLInstance: `kubectl annotate sqlinstance.cloud.ogenki.io -n tooling xplane-harbor reconcile.crossplane.io/trigger=$(date +%s) --overwrite`. The IAM Role, Policy, and RolePolicyAttachment must all be Ready before the PodIdentityAssociation can resolve its RoleArn. (reversible=true)
- Grant the Crossplane service account (`system:serviceaccount:crossplane-system:crossplane`) RBAC permissions for `scheduledbackups/status.postgresql.cnpg.io/v1` in the tooling namespace via a ClusterRoleBinding or RoleBinding. This is a Crossplane provider RBAC configuration gap. (reversible=true)

## Unresolved

- Whether the PodIdentityAssociation's RoleArn is still unresolved or has since reconciled but the pod hasn't restarted to pick up the new credentials — requires reading the PodIdentityAssociation status which is RBAC-blocked for this agent.


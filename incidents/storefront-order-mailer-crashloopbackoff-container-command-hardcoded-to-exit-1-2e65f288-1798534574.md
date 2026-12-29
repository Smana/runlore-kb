---
type: Incident
title: 'storefront/order-mailer CrashLoopBackOff: container command hardcoded to exit 1'
description: 'The Deployment storefront/order-mailer''s container ''mailer'' has a command that unconditionally executes `exit 1` after printing two echo statements. The command is: `echo "INFO order-mailer starting, smtp_user=[email] smtp_password=[REDACTED]"; echo "FATAL smtp login refused for [email]: 535 5.7.8 account disabled by administrator"; exit 1`. The container image is busybox:1.37 (not a real mailer application), so this is not a genuine SMTP login failure — the ''FATAL'' message is a hardcoded echo, and exit 1 guarantees the container crashes on every start, producing the CrashLoopBackOff and 0/1 replicas ready.'
resource: storefront/order-mailer
tags:
    - runlore
    - incident
    - deployment
    - storefront
timestamp: "2026-12-29T08:56:16Z"
fingerprint: 2e65f288acfa38a688316bde0cbc92701ec4361dd15e72fd2a9ead8a9a214e86
confidence: 0.95
origin: runlore
---

## Decision

- **why keep:** The Deployment storefront/order-mailer's container 'mailer' has a command that unconditionally executes `exit 1` after printing two echo statements. The command is: `echo "INFO order-mailer starting, smtp_user=[email] smtp_password=[REDACTED]"; echo "FATAL smtp login refused for [email]: 535 5.7.8 account disabled by administrator"; exit 1`. The container image is busybox:1.37 (not a real mailer application), so this is not a genuine SMTP login failure — the 'FATAL' message is a hardcoded echo, and exit 1 guarantees the container crashes on every start, producing the CrashLoopBackOff and 0/1 replicas ready.
- **confidence:** 95%

## Symptom

storefront/order-mailer CrashLoopBackOff: container command hardcoded to exit 1

Affected resource: Deployment storefront/order-mailer

## Investigate

- resource_spec Deployment/storefront/order-mailer: container command is `sh -c` with body `echo "INFO order-mailer starting..."; echo "FATAL smtp login refused for [email]: 535 5.7.8 account disabled by administrator"; exit 1`, image public.ecr.aws/docker/library/busybox:1.37
- query_logs (storefront/mailer): exactly two log lines matching the echo statements — 'INFO order-mailer starting, smtp_user=[email]' and 'FATAL smtp login refused for [email]: 535 5.7.8 account disabled by administrator' (x2, 08:51:32→08:52:09)
- pod_status: order-mailer-558648c448-9k6rx Running ready=0/1 restarts=3 exit=1 last-exit=2026-12-29T08:51:45Z
- kube_events: BackOff Pod/order-mailer-558648c448-9k6rx (x3): 'Back-off restarting failed container mailer'
- resource_spec Kustomization/storefront/storefront: spec.path is `./kustomise`, status Ready=False reason=ArtifactFailed message='kustomization path not found: stat /tmp/kustomization-2466207644/kustomise: no such file or directory', observedGeneration=-1
- gitops_resource_status: Kustomization storefront/storefront Ready=False (ArtifactFailed), failing every minute from 08:48:38Z to 08:52:39Z with the same path-not-found error
- controller_logs (kustomize-controller, storefront): 5 consecutive reconciliation failures from 08:48:38Z to 08:52:39Z, all with error 'kustomization path not found: stat /tmp/kustomization-<hash>/kustomise: no such file or directory', revision 6.9.0@sha1:fb3b01be30a3f353b221365cd3b4f9484a0885ea
- gitops_tree: Kustomization storefront/storefront (Ready=False, ArtifactFailed) → GitRepository storefront/storefront (Ready=True) — source is healthy, the path typo is the blocker
- workload_ownership: Pod→ReplicaSet→Deployment resolved, but 'no confirmed GitOps tracking label on the top controller — owner unresolved', consistent with the Kustomization never having applied

## Cause

1. **The Deployment storefront/order-mailer's container 'mailer' has a command that unconditionally executes `exit 1` after printing two echo statements. The command is: `echo "INFO order-mailer starting, smtp_user=[email] smtp_password=[REDACTED]"; echo "FATAL smtp login refused for [email]: 535 5.7.8 account disabled by administrator"; exit 1`. The container image is busybox:1.37 (not a real mailer application), so this is not a genuine SMTP login failure — the 'FATAL' message is a hardcoded echo, and exit 1 guarantees the container crashes on every start, producing the CrashLoopBackOff and 0/1 replicas ready.** (95%)
2. **The Flux Kustomization storefront/storefront has spec.path set to `./kustomise` (a typo — should be `./kustomize`), causing every reconciliation to fail with 'kustomization path not found: stat /tmp/kustomization-<hash>/kustomise: no such file or directory'. The Kustomization has never successfully applied (observedGeneration: -1), meaning Flux cannot manage or correct the storefront namespace resources. This is why the broken Deployment persists — there is no GitOps reconciliation path to fix it.** (70%)

## Resolution

- Fix the Deployment storefront/order-mailer container command to run the actual order-mailer application instead of echoing messages and exiting 1. If this is a placeholder/test workload, replace the busybox image and exit-1 command with the real mailer container image and entrypoint. The fix should be applied in Git and reconciled through Flux once the Kustomization path is also corrected (see root cause #2).
- Fix the Kustomization storefront/storefront spec.path from `./kustomise` to `./kustomize` (or whatever the correct directory name is in the source repository github.com/stefanprodan/podinfo tag 6.9.0). After fixing, force-reconcile with `flux reconcile kustomization storefront -n storefront --force` to verify the path resolves and manifests apply. ⚠️ may lose data, check first

## Unresolved

- The exact alert rule that fired could not be identified — alert_rule returned 'no alerting rule named StorefrontOrderMailerCritical' and 'OrderMailerCrashLoop' on this backend. The alert may be evaluated on a different backend or under a different name. This does not affect the root cause analysis since the pod-level evidence (exit 1, CrashLoopBackOff, 0/1 ready) directly confirms the alert's claim.
- Whether the order-mailer Deployment was intentionally created as a broken test/synthetic workload or is a real misconfiguration. The busybox image, hardcoded echo+exit command, and podinfo demo GitRepository source all suggest a test setup, but this cannot be confirmed from the available tools.


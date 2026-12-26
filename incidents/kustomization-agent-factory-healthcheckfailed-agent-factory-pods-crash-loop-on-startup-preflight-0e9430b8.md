---
type: Incident
title: Kustomization/agent-factory HealthCheckFailed — agent-factory pods crash-loop on startup preflight…
description: 'The agent-factory container (image ghcr.io/smana/maku-factory:v0.66.0) crash-loops with exit code 1 on startup because its preflight check (env MAKU_PREFLIGHT=true) fails before the process can bind its health/readiness ports. Both pods (agent-factory-68ff7d796f-42jfq, -ndj4m) are in CrashLoopBackOff with 5 restarts each, last exit Error (exit 1). The only log line captured is ''maku-factory exiting'' (x32 across 8 pods, 10:18:45Z→10:38:12Z). Readiness probes return HTTP 503 and liveness probes get connection-refused (port 9090 never binds before the process exits). This prevents the Deployment from reaching Ready, so Helm''s --wait times out, the HelmRelease goes InstallFailed, and the Kustomization health check fails. The specific preflight check that fails could not be confirmed from available logs (pod_logs was refused for agent-system; the ConfigMap agent-factory-config was RBAC-forbidden), but a leading candidate is the missing ''complexity-classifier'' dependency: the CiliumNetworkPolicy agent-system/agent-factory grants egress to endpoints labeled app.kubernetes.io/name=complexity-classifier on port 8080, yet no Service, Deployment, or Pod with that label exists in agent-system (confirmed via list_resources — empty listing is positive evidence of absence). If the preflight probes complexity-classifier connectivity, the missing endpoint would cause it to fail and exit.'
resource: agent-system/agent-factory
alert_resource: flux-system/agent-factory
tags:
    - runlore
    - incident
    - deployment
    - agent-system
timestamp: "2026-12-26T10:42:17Z"
fingerprint: 0e9430b8bb5bbb3c6ae225f9b354d8326071c7d0a4a676ac401543d445e0e7d5
confidence: 0.85
origin: runlore
---

## Decision

- **why keep:** The agent-factory container (image ghcr.io/smana/maku-factory:v0.66.0) crash-loops with exit code 1 on startup because its preflight check (env MAKU_PREFLIGHT=true) fails before the process can bind its health/readiness ports. Both pods (agent-factory-68ff7d796f-42jfq, -ndj4m) are in CrashLoopBackOff with 5 restarts each, last exit Error (exit 1). The only log line captured is 'maku-factory exiting' (x32 across 8 pods, 10:18:45Z→10:38:12Z). Readiness probes return HTTP 503 and liveness probes get connection-refused (port 9090 never binds before the process exits). This prevents the Deployment from reaching Ready, so Helm's --wait times out, the HelmRelease goes InstallFailed, and the Kustomization health check fails. The specific preflight check that fails could not be confirmed from available logs (pod_logs was refused for agent-system; the ConfigMap agent-factory-config was RBAC-forbidden), but a leading candidate is the missing 'complexity-classifier' dependency: the CiliumNetworkPolicy agent-system/agent-factory grants egress to endpoints labeled app.kubernetes.io/name=complexity-classifier on port 8080, yet no Service, Deployment, or Pod with that label exists in agent-system (confirmed via list_resources — empty listing is positive evidence of absence). If the preflight probes complexity-classifier connectivity, the missing endpoint would cause it to fail and exit.
- **confidence:** 85%

## Symptom

Kustomization/agent-factory HealthCheckFailed — agent-factory pods crash-loop on startup preflight (MAKU_PREFLIGHT), HelmRelease install retries exhausted

Affected resource: Deployment agent-system/agent-factory

## Investigate

- pod_status: agent-factory-68ff7d796f-42jfq Running ready=0/1 restarts=5 CrashLoopBackOff (exit 1); agent-factory-68ff7d796f-ndj4m same — both pods crash-looping
- resource_spec Deployment/agent-system/agent-factory: env MAKU_PREFLOAT=true (actually MAKU_PREFLIGHT=true) set on the container; livenessProbe /healthz port ops(9090); readinessProbe /readyz port ops(9090); startupProbe /startupz port ops(9090) — all fail because the process exits before binding
- query_logs: 'maku-factory exiting' (x32 across 8 pods, first 2026-12-26T10:18:45Z → last 2026-12-26T10:38:12Z) — the only log line, no preflight error detail captured
- kube_events: 'Readiness probe failed: HTTP probe failed with statuscode: 503' and 'Liveness probe failed: Get http://100.64.71.157:9090/healthz: dial tcp ...: connect: connection refused' — port never comes up
- resource_spec CiliumNetworkPolicy/agent-system/agent-factory: egress rule toEndpoints matchLabels app.kubernetes.io/name=complexity-classifier port 8080 — references a service that does not exist
- list_resources Service in agent-system with labelSelector app.kubernetes.io/name=complexity-classifier: NONE — confirmed no such service exists
- list_resources Pod in agent-system with labelSelector app.kubernetes.io/name=complexity-classifier: NONE — confirmed no such pod exists
- list_resources Deployment in agent-system: 10 deployments listed, none named complexity-classifier — confirmed no such deployment exists
- resource_spec HelmRelease/agent-system/agent-factory: condition Staled=True reason=RetriesExceeded message='Failed to install after 4 attempt(s)'; failures=4 installFailures=4
- resource_spec HelmRelease spec: install.remediation.retries=3, upgrade.remediation.retries=3
- controller_logs helm-controller: repeating cycle 'running install action with timeout of 5m0s' → 'release is in a failed state' → 'running uninstall action' → 'release not installed: no release in storage' → reinstall, across 4 reconcileIDs (10:18, 10:23, 10:28, 10:34)
- gitops_resource_status HelmRelease/agent-system/agent-factory: Ready=Unknown (Progressing), message 'Running install action with timeout of 5m0s', Events show InstallFailed x4

## Cause

1. **The agent-factory container (image ghcr.io/smana/maku-factory:v0.66.0) crash-loops with exit code 1 on startup because its preflight check (env MAKU_PREFLIGHT=true) fails before the process can bind its health/readiness ports. Both pods (agent-factory-68ff7d796f-42jfq, -ndj4m) are in CrashLoopBackOff with 5 restarts each, last exit Error (exit 1). The only log line captured is 'maku-factory exiting' (x32 across 8 pods, 10:18:45Z→10:38:12Z). Readiness probes return HTTP 503 and liveness probes get connection-refused (port 9090 never binds before the process exits). This prevents the Deployment from reaching Ready, so Helm's --wait times out, the HelmRelease goes InstallFailed, and the Kustomization health check fails. The specific preflight check that fails could not be confirmed from available logs (pod_logs was refused for agent-system; the ConfigMap agent-factory-config was RBAC-forbidden), but a leading candidate is the missing 'complexity-classifier' dependency: the CiliumNetworkPolicy agent-system/agent-factory grants egress to endpoints labeled app.kubernetes.io/name=complexity-classifier on port 8080, yet no Service, Deployment, or Pod with that label exists in agent-system (confirmed via list_resources — empty listing is positive evidence of absence). If the preflight probes complexity-classifier connectivity, the missing endpoint would cause it to fail and exit.** (35%)
2. **The HelmRelease agent-system/agent-factory has exhausted its install remediation retries (spec.install.remediation.retries=3) and is now Stalled with RetriesExceeded (failures=4, installFailures=4). Even after the pod-level preflight failure is fixed, Flux will NOT retry the install on its own — the failure counters persist in status and a plain reconcile or suspend/resume will not clear them. The helm-controller logs show the cycle: install → 5m timeout → 'release is in a failed state' → uninstall → 'release not installed: no release in storage' → reinstall, repeating 4 times before going Stalled. This is a secondary issue — the primary cause is the pod crash-loop — but it blocks recovery once the pod issue is resolved.** (85%)

## Resolution

- 1. Determine why the preflight check fails — check if complexity-classifier is a required dependency that should be deployed (possibly a missing Kustomization or a dependency ordering issue). 2. If complexity-classifier is expected, deploy it first. If it is not expected, update the agent-factory config/preflight to not require it. 3. The detailed preflight error is in the container's stderr — get it with: kubectl -n agent-system logs <pod> --previous (or kubectl -n agent-system logs deploy/agent-factory --previous). 4. Read the config: kubectl -n agent-system get cm agent-factory-config -o yaml to see what the preflight validates. (reversible=true)
- After fixing the pod-level preflight failure, clear the HelmRelease failure counters with: flux -n agent-system reconcile helmrelease agent-factory --reset. This resets the install/upgrade failure counts so Flux performs a fresh install attempt. If helm release storage is wedged (helm -n agent-system history agent-factory shows only failed revisions), run helm -n agent-system uninstall agent-factory first, then the --reset reconcile. (reversible=true)

## Unresolved

- The exact preflight check that fails could not be determined from available evidence. The missing complexity-classifier endpoint is the leading hypothesis (the CNP references it, it doesn't exist, and the preflight likely probes dependencies), but this could not be confirmed without reading the config or the full container crash output. A human should run: kubectl -n agent-system logs deploy/agent-factory --previous to see the preflight error, and kubectl -n agent-system get cm agent-factory-config -o yaml to read what the preflight validates.
- Whether complexity-classifier is a service that should exist in this namespace (was it removed, never deployed, or is it expected to be deployed by a different Kustomization that hasn't run yet?) — this requires knowledge of the intended architecture.


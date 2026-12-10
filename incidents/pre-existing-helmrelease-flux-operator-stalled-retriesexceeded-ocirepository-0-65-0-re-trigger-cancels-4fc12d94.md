---
type: Incident
title: '[PRE-EXISTING] HelmRelease flux-operator Stalled (RetriesExceeded) — OCIRepository 0.65.0 re-trigger cancels…'
description: 'HelmRelease flux-system/flux-operator is Stalled (RetriesExceeded, ''Failed to upgrade after 1 attempt(s)'') because the spec has NO spec.upgrade.remediation block, so upgrade remediation defaults to 0 retries. At 15:14:43Z the OCIRepository detected a new chart version (0.64.1 → 0.65.0) and triggered a HelmRelease reconciliation. The upgrade started at 15:14:44Z but was canceled 2 seconds later (15:14:46Z) when the OCIRepository re-triggered (helm-controller log: ''New reconciliation triggered, canceling health checks'' trigger=OCIRepository/flux-system/flux-operator), producing ''Helm upgrade failed ... context canceled''. One failed attempt exhausted the default-zero retry budget, and Flux will not retry on its own.'
resource: flux-system/flux-operator
tags:
    - runlore
    - incident
    - helmrelease
    - flux-system
timestamp: "2026-12-10T15:40:50Z"
fingerprint: 4fc12d946ef7879c0717b75d43e2f6d8831e29d5b8dee9c5b48556d4e6ee73b2
confidence: 0.8
provenance:
    - OCIRepository/flux-system/flux-operator detected NewArtifact 0.65.0 at 2026-12-10T15:14:43Z
    - ExternalSecret flux-ui-oidc lastTransitionTime 2026-12-10T13:13:27Z, refreshTime 2026-12-10T15:21:43Z
origin: runlore
---

## Decision

- **why keep:** HelmRelease flux-system/flux-operator is Stalled (RetriesExceeded, 'Failed to upgrade after 1 attempt(s)') because the spec has NO spec.upgrade.remediation block, so upgrade remediation defaults to 0 retries. At 15:14:43Z the OCIRepository detected a new chart version (0.64.1 → 0.65.0) and triggered a HelmRelease reconciliation. The upgrade started at 15:14:44Z but was canceled 2 seconds later (15:14:46Z) when the OCIRepository re-triggered (helm-controller log: 'New reconciliation triggered, canceling health checks' trigger=OCIRepository/flux-system/flux-operator), producing 'Helm upgrade failed ... context canceled'. One failed attempt exhausted the default-zero retry budget, and Flux will not retry on its own.
- **confidence:** 80%
- **provenance:** OCIRepository/flux-system/flux-operator detected NewArtifact 0.65.0 at 2026-12-10T15:14:43Z, ExternalSecret flux-ui-oidc lastTransitionTime 2026-12-10T13:13:27Z, refreshTime 2026-12-10T15:21:43Z

## Symptom

[PRE-EXISTING] HelmRelease flux-operator Stalled (RetriesExceeded) — OCIRepository 0.65.0 re-trigger cancels in-progress upgrade; no upgrade remediation retries configured

Affected resource: HelmRelease flux-system/flux-operator

## Investigate

- gitops_resource_status HelmRelease/flux-operator: Ready=False (HealthCheckCanceled, 'New reconciliation triggered by OCIRepository/flux-system/flux-operator'); Stalled=True (RetriesExceeded, 'Failed to upgrade after 1 attempt(s)'); Released=False (UpgradeFailed, 'context canceled')
- resource_spec HelmRelease/flux-operator: spec has spec.install but NO spec.upgrade block, so upgrade.remediation.retries defaults to 0; status.history v3 status=failed, lastAttemptedReleaseActionDuration=2.07s (canceled within 2 seconds, not a genuine timeout)
- controller_logs helm-controller: 15:14:44Z 'running upgrade action with timeout of 5m0s' → 15:14:46Z 'New reconciliation triggered, canceling health checks' trigger=OCIRepository/flux-system/flux-operator → 15:14:56Z 'Reconciler error ... terminal error: exceeded maximum retries: cannot remediate failed release'
- gitops_resource_status OCIRepository/flux-operator: Ready=True, NewArtifact event at 15:14:43Z storing revision 0.65.0@sha256:dd38b33792591c23b44e12a1ec437b0ce964793d98533fb481fb83ff9cbc05be (upstream 0.64.1)
- resource_spec ExternalSecret flux-ui-oidc: spec.refreshInterval=1h, spec.target.template.metadata.labels includes reconcile.fluxcd.io/watch: Enabled, target.name=flux-ui-oidc
- resource_spec HelmRelease/flux-operator: spec.valuesFrom references Secret/flux-ui-oidc for clientID and clientSecret
- resource_spec HelmRelease status.history: version 2 (chart 0.64.1) status=failed, lastDeployed=2026-12-10T13:13:28Z — exactly 1 second after ExternalSecret lastTransitionTime 13:13:27Z
- resource_spec ExternalSecret status: refreshTime=2026-12-10T15:21:43Z (refreshed AFTER the 15:14:46Z failure, so it is not the immediate trigger this time)
- kb_search matched a similar incident (envoy-ai-gateway) with identical mechanism: ExternalSecret Password-generator churn on valuesFrom Secret cancels in-progress Helm upgrade

## Cause

1. **HelmRelease flux-system/flux-operator is Stalled (RetriesExceeded, 'Failed to upgrade after 1 attempt(s)') because the spec has NO spec.upgrade.remediation block, so upgrade remediation defaults to 0 retries. At 15:14:43Z the OCIRepository detected a new chart version (0.64.1 → 0.65.0) and triggered a HelmRelease reconciliation. The upgrade started at 15:14:44Z but was canceled 2 seconds later (15:14:46Z) when the OCIRepository re-triggered (helm-controller log: 'New reconciliation triggered, canceling health checks' trigger=OCIRepository/flux-system/flux-operator), producing 'Helm upgrade failed ... context canceled'. One failed attempt exhausted the default-zero retry budget, and Flux will not retry on its own.** (80%) — change: OCIRepository/flux-system/flux-operator detected NewArtifact 0.65.0 at 2026-12-10T15:14:43Z
2. **PRE-EXISTING (from occurrence #3, still unfixed): ExternalSecret flux-system/flux-ui-oidc refreshes hourly (refreshInterval: 1h) and its target Secret carries label reconcile.fluxcd.io/watch: Enabled. The Secret is referenced via valuesFrom on the HelmRelease. At 13:13:27Z the ExternalSecret refreshed, and 1 second later (13:13:28Z) version 2 of the Helm release went status=failed — the same Secret-churn-cancels-upgrade pattern from occurrence #3. This left the release in a failed state, making it vulnerable to the OCIRepository trigger at 15:14:43Z. The ExternalSecret is NOT the immediate trigger this time (the OCIRepository is), but it is the upstream design defect that created the failed-state precondition.** (40%) — change: ExternalSecret flux-ui-oidc lastTransitionTime 2026-12-10T13:13:27Z, refreshTime 2026-12-10T15:21:43Z

## Resolution

- Add spec.upgrade.remediation.retries (e.g. retries: 3) to the HelmRelease flux-system/flux-operator manifest in Git so a single transient upgrade failure does not immediately stall the release. Then clear the current Stalled state with: flux -n flux-system reconcile helmrelease flux-operator --reset (or --force if --reset is refused). This will re-attempt the 0.65.0 upgrade without the OCIRepository re-trigger race. (reversible=true)

## Unresolved

- Whether the flux-operator pod is currently running the old (0.64.1) or new (0.65.0) chart version — the Helm release is Stalled but the pod (flux-operator-849c99bfbd-2m25h, age 18m) is Running 1/1, suggesting it may have been manually deployed or is running the last successful version
- The root cause of the 14:44Z transient disruption where ALL Flux controllers failed readiness probes simultaneously (source-controller, helm-controller, kustomize-controller, notification-controller) — this may have contributed to the Helm release being left in a failed state before the OCIRepository triggered

## Citations

[1] OCIRepository/flux-system/flux-operator detected NewArtifact 0.65.0 at 2026-12-10T15:14:43Z
[2] ExternalSecret flux-ui-oidc lastTransitionTime 2026-12-10T13:13:27Z, refreshTime 2026-12-10T15:21:43Z


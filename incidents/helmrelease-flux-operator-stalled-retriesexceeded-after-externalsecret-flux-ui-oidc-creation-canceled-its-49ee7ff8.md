---
type: Incident
title: HelmRelease flux-operator stalled (RetriesExceeded) after ExternalSecret flux-ui-oidc creation canceled its…
description: 'On initial cluster bootstrap, the Kustomization flux-system/flux-operator created the ExternalSecret/flux-system/flux-ui-oidc at 13:13:27Z. That ExternalSecret''s target.template.metadata carries the label reconcile.fluxcd.io/watch: Enabled, so Flux watches the generated Secret. The ExternalSecret synced immediately (13:13:27Z, ''secret created''), producing the Secret/flux-system/flux-ui-oidc that the HelmRelease references via two valuesFrom entries (clientID, clientSecret). One second later at 13:13:28Z the HelmRelease started an upgrade (chart flux-operator@0.64.1). While that upgrade was in progress (4.4s, still creating/deleting resources at 13:13:29-13:13:31), the Secret write was detected at 13:13:32Z and triggered a NEW HelmRelease reconciliation, which canceled the in-progress upgrade context (''Helm upgrade failed ... context canceled''). This is the same self-interfering pattern as KB incident incidents/helmrelease-envoy-ai-gateway-upgradefailed: a Secret referenced via valuesFrom carries the watch label, so its own creation/refresh re-triggers the release mid-upgrade.'
resource: flux-system/flux-ui-oidc
alert_resource: flux-system/flux-operator
tags:
    - runlore
    - incident
    - externalsecret
    - flux-system
timestamp: "2026-12-10T13:38:06Z"
fingerprint: 49ee7ff812470b58e1cbde316cfca7648969a8f52aacc91d492ceb97c1e4f233
confidence: 0.75
provenance:
    - Kustomization flux-system/flux-operator sync to rev 65444d3f48dee277dbf509cba83b2a3bc2940460cec7ef85f779683792364f24 at 2026-12-10T13:33:54Z (bootstrap apply)
origin: runlore
---

## Decision

- **why keep:** On initial cluster bootstrap, the Kustomization flux-system/flux-operator created the ExternalSecret/flux-system/flux-ui-oidc at 13:13:27Z. That ExternalSecret's target.template.metadata carries the label reconcile.fluxcd.io/watch: Enabled, so Flux watches the generated Secret. The ExternalSecret synced immediately (13:13:27Z, 'secret created'), producing the Secret/flux-system/flux-ui-oidc that the HelmRelease references via two valuesFrom entries (clientID, clientSecret). One second later at 13:13:28Z the HelmRelease started an upgrade (chart flux-operator@0.64.1). While that upgrade was in progress (4.4s, still creating/deleting resources at 13:13:29-13:13:31), the Secret write was detected at 13:13:32Z and triggered a NEW HelmRelease reconciliation, which canceled the in-progress upgrade context ('Helm upgrade failed ... context canceled'). This is the same self-interfering pattern as KB incident incidents/helmrelease-envoy-ai-gateway-upgradefailed: a Secret referenced via valuesFrom carries the watch label, so its own creation/refresh re-triggers the release mid-upgrade.
- **confidence:** 75%
- **provenance:** Kustomization flux-system/flux-operator sync to rev 65444d3f48dee277dbf509cba83b2a3bc2940460cec7ef85f779683792364f24 at 2026-12-10T13:33:54Z (bootstrap apply)

## Symptom

HelmRelease flux-operator stalled (RetriesExceeded) after ExternalSecret flux-ui-oidc creation canceled its in-progress upgrade

Affected resource: ExternalSecret flux-system/flux-ui-oidc

## Investigate

- kube_events all_types=true on object flux-ui-oidc: 13:13:27Z 'ExternalSecret/flux-ui-oidc Created: secret created'
- gitops_resource_status HelmRelease flux-operator: Ready=False (HealthCheckCanceled), message 'New reconciliation triggered by Secret/flux-system/flux-ui-oidc'; UpgradeFailed at 13:13:32Z 'Helm upgrade failed ... context canceled'
- resource_spec ExternalSecret flux-ui-oidc: target.template.metadata.labels includes 'reconcile.fluxcd.io/watch: Enabled'; refreshInterval: 1h; status.conditions Ready=True (SecretSynced), refreshTime 13:13:27Z
- resource_spec HelmRelease flux-operator: spec.valuesFrom references Secret/flux-ui-oidc (clientID→web.config.authentication.oauth2.clientID, clientSecret→...clientSecret), literal: true
- kube_events on flux-operator: 13:13:27Z Kustomization Progressing 'ExternalSecret/flux-system/flux-ui-oidc created' and 'HelmRelease/flux-system/flux-operator created' in the same reconciliation; 13:13:33Z HealthCheckCanceled 'Health checks canceled due to new reconciliation triggered by Secret/flux-system/flux-ui-oidc'
- HelmRelease status.history: version 2 action=upgrade status=failed, firstDeployed 13:08:09Z lastDeployed 13:13:28Z, lastAttemptedReleaseActionDuration=4.422893349s — the upgrade was canceled within seconds, not a genuine timeout
- kb_search returned matching runbook 'HelmRelease envoy-ai-gateway UpgradeFailed — ExternalSecret Password-generator churn on valuesFrom Secret cancels in-progress Helm upgrade' describing the identical mechanism
- resource_spec HelmRelease flux-operator: spec has NO spec.upgrade block at all (only spec.chartRef, spec.interval, spec.values, spec.valuesFrom); install remediation is also absent, so both default to 0 retries
- resource_spec HelmRelease status.conditions: Stalled=True (RetriesExceeded, 'Failed to upgrade after 1 attempt(s)', lastTransitionTime 13:15:00Z); Released=False (UpgradeFailed, 'context canceled'); Ready=False (HealthCheckCanceled)
- controller_logs helm-controller flux-operator 13:15:00Z: 'release is in a failed state'; 13:15:01Z: 'Reconciler Error ... terminal error: exceeded maximum retries: cannot remediate failed release'
- HelmRelease status: upgradeFailures=1, failures=1 — a single failure stalled it
- gitops_resource_status HelmRelease flux-operator (most recent call): still Ready=False (HealthCheckCanceled), UpgradeFailed at 13:13:32Z — has NOT recovered 20+ minutes later
- kb_search runbook confirms: once retries are exhausted Flux stops retrying even after root cause is fixed; 'flux reconcile helmrelease --reset' clears the counters

## Cause

1. **On initial cluster bootstrap, the Kustomization flux-system/flux-operator created the ExternalSecret/flux-system/flux-ui-oidc at 13:13:27Z. That ExternalSecret's target.template.metadata carries the label reconcile.fluxcd.io/watch: Enabled, so Flux watches the generated Secret. The ExternalSecret synced immediately (13:13:27Z, 'secret created'), producing the Secret/flux-system/flux-ui-oidc that the HelmRelease references via two valuesFrom entries (clientID, clientSecret). One second later at 13:13:28Z the HelmRelease started an upgrade (chart flux-operator@0.64.1). While that upgrade was in progress (4.4s, still creating/deleting resources at 13:13:29-13:13:31), the Secret write was detected at 13:13:32Z and triggered a NEW HelmRelease reconciliation, which canceled the in-progress upgrade context ('Helm upgrade failed ... context canceled'). This is the same self-interfering pattern as KB incident incidents/helmrelease-envoy-ai-gateway-upgradefailed: a Secret referenced via valuesFrom carries the watch label, so its own creation/refresh re-triggers the release mid-upgrade.** (50%) — change: Kustomization flux-system/flux-operator sync to rev 65444d3f48dee277dbf509cba83b2a3bc2940460cec7ef85f779683792364f24 at 2026-12-10T13:33:54Z (bootstrap apply)
2. **The HelmRelease flux-system/flux-operator has NO spec.upgrade.remediation block, so upgrade remediation defaults to 0 retries. The single canceled upgrade at 13:13:32Z was enough to exhaust the retry budget, and at 13:13:15Z [13:15:01Z] helm-controller logged 'terminal error: exceeded maximum retries: cannot remediate failed release' with status Stalled=True (RetriesExceeded, 'Failed to upgrade after 1 attempt(s)'). Flux will not retry on its own; the release remains Ready=False/Released=False/UpgradeFailed and requires a manual reset to recover.** (75%)

## Resolution

- Decouple the OIDC Secret from Flux's HelmRelease watch: either (a) remove the label reconcile.fluxcd.io/watch: Enabled from ExternalSecret flux-ui-oidc's target.template.metadata.labels (so Flux does not re-trigger the HelmRelease on every Secret write), or (b) if the valuesFrom reference must stay, ensure the HelmRelease is not mid-upgrade when the Secret first appears (e.g. the Secret pre-exists from a dependsOn'd Kustomization before the HelmRelease is applied). The Kustomization that owns the ExternalSecret is flux-system/flux-operator, source ExternalArtifact flux-system/flux-artifact. (reversible=true)
- Run 'flux -n flux-system reconcile helmrelease flux-operator --reset' to reset the exhausted upgrade failure counters and trigger a fresh install/upgrade. If helm history shows only a failed revision, run 'helm -n flux-system uninstall flux-operator' first, then the --reset reconcile. Additionally add spec.upgrade.remediation.retries (e.g. retries: 3) to the HelmRelease so a single transient upgrade failure does not immediately stall it. (reversible=true)

## Unresolved

- Whether the flux-ui-oidc Secret genuinely needs the reconcile.fluxcd.io/watch: Enabled label. The ExternalSecret writes OIDC clientID/clientSecret consumed as HelmRelease valuesFrom; if the OIDC credentials rotate on a schedule (refreshInterval 1h), the watch may be intended to push new values into the release — but in that case the upgrade-remediation-zero config guarantees repeated stalls on every rotation. A human should decide whether to keep the watch (and add retries) or remove it.

## Citations

[1] Kustomization flux-system/flux-operator sync to rev 65444d3f48dee277dbf509cba83b2a3bc2940460cec7ef85f779683792364f24 at 2026-12-10T13:33:54Z (bootstrap apply)


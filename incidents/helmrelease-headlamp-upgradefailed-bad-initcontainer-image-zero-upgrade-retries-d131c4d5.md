---
type: Incident
title: HelmRelease headlamp UpgradeFailed — bad initContainer image + zero upgrade retries
description: The initContainer image `ghcr.io/smana/headlamp-crossplane-trace:v0.1.0` specified in the HelmRelease tooling/headlamp (generation 2) returns 401 Unauthorized from ghcr.io — it is either private or does not exist. The new pod headlamp-5cc44cdfb6-vwcls is stuck in ImagePullBackOff because kubelet cannot pull this image (anonymous token fetch returns 401). This image was introduced in the HelmRelease values change that bumped configDigest from sha256:0c02b66d (v1 deployed) to sha256:dafa7ae6 (v2 failed) at 2026-12-11T14:58:25Z. Even without the 'context canceled' interruption, the Helm --wait health check would have eventually timed out waiting for this pod to become Ready.
resource: tooling/headlamp
tags:
    - runlore
    - incident
    - helmrelease
    - tooling
timestamp: "2026-12-11T15:11:03Z"
fingerprint: d131c4d5ce39b41872935261f928d17994bb554a22206deca0edb7ee201d9ed1
confidence: 0.85
origin: runlore
---

## Decision

- **why keep:** The initContainer image `ghcr.io/smana/headlamp-crossplane-trace:v0.1.0` specified in the HelmRelease tooling/headlamp (generation 2) returns 401 Unauthorized from ghcr.io — it is either private or does not exist. The new pod headlamp-5cc44cdfb6-vwcls is stuck in ImagePullBackOff because kubelet cannot pull this image (anonymous token fetch returns 401). This image was introduced in the HelmRelease values change that bumped configDigest from sha256:0c02b66d (v1 deployed) to sha256:dafa7ae6 (v2 failed) at 2026-12-11T14:58:25Z. Even without the 'context canceled' interruption, the Helm --wait health check would have eventually timed out waiting for this pod to become Ready.
- **confidence:** 85%

## Symptom

HelmRelease headlamp UpgradeFailed — bad initContainer image + zero upgrade retries

Affected resource: HelmRelease tooling/headlamp

## Investigate

- pod_status tooling: headlamp-5cc44cdfb6-vwcls Pending ready=4/6, crossplane-trace-plugin: ImagePullBackOff: Back-off pulling image 'ghcr.io/smana/headlamp-crossplane-trace:v0.1.0'
- kube_events tooling: 'Failed to pull image ghcr.io/smana/headlamp-crossplane-trace:v0.1.0: failed to authorize: failed to fetch anonymous token: [REDACTED] Unauthorized' (x5 at 15:01:43Z, x19 ImagePullBackOff at 15:03:39Z)
- resource_spec HelmRelease tooling/headlamp: spec.values.initContainers includes crossplane-trace-plugin with image ghcr.io/smana/headlamp-crossplane-trace:v0.1.0; status.history shows v1 configDigest=sha256:0c02b66d (deployed) vs v2 configDigest=sha256:dafa7ae6 (failed), confirming values changed
- The other smana image ghcr.io/smana/headlamp-plugin-app:v0.1.0 (app-plugin) pulls fine, isolating the failure to the crossplane-trace image specifically
- resource_spec HelmRelease tooling/headlamp: spec has no spec.upgrade block at all (only spec.chart, spec.values, spec.driftDetection, spec.interval) — so upgrade.remediation.retries defaults to 0
- resource_spec HelmRelease status.conditions: Stalled=True reason=RetriesExceeded message='Failed to upgrade after 1 attempt(s)', lastTransitionTime 2026-12-11T14:58:36Z
- resource_spec HelmRelease status: upgradeFailures=1, failures=1, lastAttemptedReleaseActionDuration=1.273345079s — the upgrade was canceled in ~1.3 seconds, not a genuine timeout
- kb_search confirmed: helmrelease-terminal-failed-exhausted-retries runbook states that with default-zero retries, one failure stalls the release and Flux stops retrying; requires `flux reconcile helmrelease --reset` to clear counters

## Cause

1. **The initContainer image `ghcr.io/smana/headlamp-crossplane-trace:v0.1.0` specified in the HelmRelease tooling/headlamp (generation 2) returns 401 Unauthorized from ghcr.io — it is either private or does not exist. The new pod headlamp-5cc44cdfb6-vwcls is stuck in ImagePullBackOff because kubelet cannot pull this image (anonymous token fetch returns 401). This image was introduced in the HelmRelease values change that bumped configDigest from sha256:0c02b66d (v1 deployed) to sha256:dafa7ae6 (v2 failed) at 2026-12-11T14:58:25Z. Even without the 'context canceled' interruption, the Helm --wait health check would have eventually timed out waiting for this pod to become Ready.** (85%)
2. **The HelmRelease tooling/headlamp has NO spec.upgrade.remediation block, so upgrade remediation retries default to 0. A single upgrade failure (the 'context canceled' from a new reconciliation interrupting the in-progress upgrade after only 1.27s) exhausted the retry budget, leaving the HelmRelease terminally Stalled (RetriesExceeded: 'Failed to upgrade after 1 attempt(s)'). Flux will not retry on its own even after the image is fixed.** (45%)

## Resolution

- Fix the image: either make ghcr.io/smana/headlamp-crossplane-trace:v0.1.0 public/published, configure an imagePullSecret on the headlamp ServiceAccount for private ghcr.io access, or remove the crossplane-trace-plugin initContainer from the HelmRelease values. Then reset the stalled HelmRelease: `flux -n tooling reconcile helmrelease headlamp --reset`. (reversible=true)
- Add spec.upgrade.remediation.retries (e.g. retries: 3) to the HelmRelease so a single transient upgrade failure does not immediately stall the release. Then reset the existing stalled state: `flux -n tooling reconcile helmrelease headlamp --reset`. (reversible=true)

## Unresolved

- Whether ghcr.io/smana/headlamp-crossplane-trace:v0.1.0 is private (needs auth) or simply does not exist — could not verify from inside the cluster. The 401 on the anonymous token endpoint suggests the repository is private, but the app-plugin image from the same ghcr.io/smana/ namespace pulls anonymously, so the crossplane-trace repo may not exist or may have different visibility settings.


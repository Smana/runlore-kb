---
type: Incident
title: '[Pre-existing] HelmRelease tooling/headlamp Stalled (RetriesExceeded) — context-canceled upgrade, needs --reset…'
description: HelmRelease tooling/headlamp is Stalled (RetriesExceeded, 'Failed to upgrade after 1 attempt(s)') because its Helm upgrade failed with 'context canceled' at 17:27:23Z — a new reconciliation interrupted the in-progress upgrade (~3.1s duration). The HelmRelease spec has NO spec.upgrade.remediation.retries block, so upgrade remediation defaults to 0 retries; a single canceled upgrade was enough to exhaust the retry budget and stall. Flux will not retry on its own. This is the same terminal-stalled state as the previous two occurrences — the pods are now healthy (ready=6/6) but Flux still needs `flux -n tooling reconcile helmrelease headlamp --reset` to clear the exhausted counters.
resource: tooling/headlamp
tags:
    - runlore
    - incident
    - helmrelease
    - tooling
timestamp: "2026-12-11T17:35:23Z"
fingerprint: 0fcfbab4bb963b4393c4b44dfe727231eff50ce39400ad1ce158751b480246c6
confidence: 0.82
provenance:
    - Kustomization flux-system/tooling ExternalArtifact revision changed at 17:27:21Z (sha256:fa09f0a8...)
origin: runlore
---

## Decision

- **why keep:** HelmRelease tooling/headlamp is Stalled (RetriesExceeded, 'Failed to upgrade after 1 attempt(s)') because its Helm upgrade failed with 'context canceled' at 17:27:23Z — a new reconciliation interrupted the in-progress upgrade (~3.1s duration). The HelmRelease spec has NO spec.upgrade.remediation.retries block, so upgrade remediation defaults to 0 retries; a single canceled upgrade was enough to exhaust the retry budget and stall. Flux will not retry on its own. This is the same terminal-stalled state as the previous two occurrences — the pods are now healthy (ready=6/6) but Flux still needs `flux -n tooling reconcile helmrelease headlamp --reset` to clear the exhausted counters.
- **confidence:** 82%
- **provenance:** Kustomization flux-system/tooling ExternalArtifact revision changed at 17:27:21Z (sha256:fa09f0a8...)

## Symptom

[Pre-existing] HelmRelease tooling/headlamp Stalled (RetriesExceeded) — context-canceled upgrade, needs --reset (occurrence #3)

Affected resource: HelmRelease tooling/headlamp

## Investigate

- resource_spec HelmRelease tooling/headlamp: status.conditions Stalled=True (RetriesExceeded, 'Failed to upgrade after 1 attempt(s)', lastTransitionTime 17:27:33Z, observedGeneration 4); Ready=False (HealthCheckCanceled); Released=False (UpgradeFailed, 'Helm upgrade failed ... context canceled'); failures=1, upgradeFailures=1
- resource_spec HelmRelease: spec has NO spec.upgrade block at all (only chart/values/driftDetection/initContainers) — so upgrade.remediation.retries defaults to 0
- resource_spec HelmRelease: status.history shows v1=deployed (12-10 13:14), v2=failed (14:58:25), v3=failed (16:03:07), v4=failed (17:27:20) — all upgrades after v1 failed with status=failed; lastAttemptedReleaseActionDuration=3.12s (canceled within seconds, not a genuine timeout)
- gitops_resource_status HelmRelease tooling/headlamp: Ready=False (HealthCheckCanceled), Events show UpgradeFailed 'context canceled' and HealthCheckCanceled x3 'New reconciliation triggered by HelmRelease/tooling/headlamp' at 17:27:23Z
- kube_events tooling: 17:27:23 Warning HelmRelease/headlamp UpgradeFailed 'Helm upgrade failed ... context canceled' — Helm logs show 4 resources Patched at 17:27:21 then 'warning: upgrade failed' at 17:27:23.057
- pod_status tooling: headlamp-5c66766997-f2s5c Running ready=6/6 age=4m — pods are healthy, ImagePullBackOff from previous occurrences is resolved
- resource_spec Deployment tooling/headlamp: status Available=True (1/1 ready), Progressing=True (NewReplicaSetAvailable) — the application IS running, the problem is purely GitOps reconciliation state
- kb_search returned helmrelease-terminal-failed-exhausted-retries pattern: 'once retries are exhausted Flux stops retrying even after root cause is fixed; flux reconcile helmrelease --reset clears the counters'
- resource_spec Kustomization flux-system/tooling: status.history shows 4 digests with firstReconciled at 14:58:25, 16:03:08, 17:27:21 — matching HelmRelease failure timestamps v2(14:58:25), v3(16:03:07), v4(17:27:20)
- resource_spec Kustomization: sourceRef.kind=ExternalArtifact, sourceRef.name=tooling-artifact — the source is an ExternalArtifact that changes revision
- resource_spec HelmRelease: status.history configDigest differs across ALL 4 revisions (sha256:0c02b66→dafa7ae6→3328ad3a→048fd96e) — values are changing between reconciliations, confirming the re-applies carry new content
- kube_events: HealthCheckCanceled message says 'New reconciliation triggered by HelmRelease/tooling/headlamp' — the HelmRelease object was re-applied, triggering a self-canceling reconcile

## Cause

1. **HelmRelease tooling/headlamp is Stalled (RetriesExceeded, 'Failed to upgrade after 1 attempt(s)') because its Helm upgrade failed with 'context canceled' at 17:27:23Z — a new reconciliation interrupted the in-progress upgrade (~3.1s duration). The HelmRelease spec has NO spec.upgrade.remediation.retries block, so upgrade remediation defaults to 0 retries; a single canceled upgrade was enough to exhaust the retry budget and stall. Flux will not retry on its own. This is the same terminal-stalled state as the previous two occurrences — the pods are now healthy (ready=6/6) but Flux still needs `flux -n tooling reconcile helmrelease headlamp --reset` to clear the exhausted counters.** (85%) — change: Kustomization flux-system/tooling ExternalArtifact revision changed at 17:27:21Z (sha256:fa09f0a8...)
2. **The Kustomization flux-system/tooling source (ExternalArtifact tooling-artifact) changed 3 times in ~2.5 hours (at 14:58, 16:03, and 17:27), each revision re-applying the HelmRelease and triggering a new reconciliation that cancels the in-progress Helm upgrade. The Kustomization history digests and firstReconciled timestamps match the HelmRelease failure timestamps exactly (v2→14:58:25, v3→16:03:08, v4→17:27:21). Each re-apply starts a new HelmRelease reconcile while the prior Helm upgrade is still in-flight (~3s), producing 'context canceled'.** (45%)

## Resolution

- Run `flux -n tooling reconcile helmrelease headlamp --reset` to clear the exhausted upgrade failure counters and trigger a fresh reconciliation. The pods are already healthy so this is low-risk. Additionally, add spec.upgrade.remediation.retries (e.g. retries: 3) to the HelmRelease in Git so a single transient 'context canceled' failure does not immediately stall the release in future. (reversible=true)
- Investigate why the ExternalArtifact tooling-artifact is producing new revisions so frequently (3 in 2.5h). If the source repo has frequent commits to the tooling path, consider decoupling the headlamp HelmRelease into its own Kustomization with a longer interval, or add spec.upgrade.remediation.retries to tolerate the interruptions. (reversible=true)

## Unresolved

- Whether the ExternalArtifact tooling-artifact revisions are genuinely new content (real Git commits to the tooling path) or an artifact-generation churn similar to the envoy-ai-gateway Password-generator incident — the Kustomization source is an ExternalArtifact produced by an ArtifactGenerator, and its revision changed 3 times in 2.5h, but I could not read the underlying Git diff to determine if these are real changes or generated churn
- Whether the HelmRelease's driftDetection (mode: enabled) is contributing to the re-trigger — it could detect drift during the Helm upgrade (when resources are being patched) and trigger a new reconciliation, but without helm-controller logs I cannot confirm this

## Citations

[1] Kustomization flux-system/tooling ExternalArtifact revision changed at 17:27:21Z (sha256:fa09f0a8...)


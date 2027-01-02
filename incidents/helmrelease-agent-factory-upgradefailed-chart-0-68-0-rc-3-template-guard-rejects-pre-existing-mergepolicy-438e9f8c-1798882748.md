---
type: Incident
title: 'HelmRelease agent-factory UpgradeFailed: chart 0.68.0-rc.3 template guard rejects pre-existing MergePolicy…'
description: 'Chart agent-factory@0.68.0-rc.3 (OCI digest sha256:cff2f18e23c3, built 2027-01-02T09:14:19Z) introduces or enforces a catalog guard in templates/merge-policies-catalog.yaml:21:4 that fails the upgrade with ''MergePolicy deps-minor exists and is not the catalog''s: add it to mergePolicies.catalog.exclude''. A MergePolicy named deps-minor exists in agent-system (in the HelmRelease inventory: agent-system_agent-factory_docs-links_maku.ogenki.io_MergePolicy and agent-system_docs_maku.ogenki.io_MergePolicy) but is not declared in the chart''s mergePolicies.catalog.exclude list. This is a deterministic template execution failure — not a transient or cancel-caused one — and every single upgrade attempt to rc.3 failed with the exact same error (6 consecutive failures from 09:35:56Z to 09:36:25Z). The OCIRepository was pinned to this new digest/tag (spec.ref.tag=0.68.0-rc.3) by Kustomization flux-system/ai-sources at 09:35:51Z, triggering the HelmRelease reconciliation.'
resource: agent-system/agent-factory
tags:
    - runlore
    - incident
    - ocirepository
    - agent-system
timestamp: "2027-01-02T09:39:09Z"
fingerprint: 438e9f8c0e608e4aa251d48dff744761863d039f5d91d404e797253cac23819a
confidence: 0.88
provenance:
    - OCIRepository agent-system/agent-factory pinned to tag 0.68.0-rc.3 (digest sha256:cff2f18e23c3) via Kustomization flux-system/ai-sources at 2027-01-02T09:35:51Z
origin: runlore
---

## Decision

- **why keep:** Chart agent-factory@0.68.0-rc.3 (OCI digest sha256:cff2f18e23c3, built 2027-01-02T09:14:19Z) introduces or enforces a catalog guard in templates/merge-policies-catalog.yaml:21:4 that fails the upgrade with 'MergePolicy deps-minor exists and is not the catalog's: add it to mergePolicies.catalog.exclude'. A MergePolicy named deps-minor exists in agent-system (in the HelmRelease inventory: agent-system_agent-factory_docs-links_maku.ogenki.io_MergePolicy and agent-system_docs_maku.ogenki.io_MergePolicy) but is not declared in the chart's mergePolicies.catalog.exclude list. This is a deterministic template execution failure — not a transient or cancel-caused one — and every single upgrade attempt to rc.3 failed with the exact same error (6 consecutive failures from 09:35:56Z to 09:36:25Z). The OCIRepository was pinned to this new digest/tag (spec.ref.tag=0.68.0-rc.3) by Kustomization flux-system/ai-sources at 09:35:51Z, triggering the HelmRelease reconciliation.
- **confidence:** 88%
- **provenance:** OCIRepository agent-system/agent-factory pinned to tag 0.68.0-rc.3 (digest sha256:cff2f18e23c3) via Kustomization flux-system/ai-sources at 2027-01-02T09:35:51Z

## Symptom

HelmRelease agent-factory UpgradeFailed: chart 0.68.0-rc.3 template guard rejects pre-existing MergePolicy deps-minor (rolled back to rc.1)

Affected resource: OCIRepository agent-system/agent-factory

## Investigate

- gitops_resource_status HelmRelease agent-system/agent-factory: Ready=False (RollbackSucceeded), message 'Helm rollback to previous release agent-system/agent-factory.v6 with chart agent-factory@0.68.0-rc.1+564d2c6d4500 succeeded'
- gitops_resource_status events: 6 Warning UpgradeFailed events from 09:35:56Z to 09:36:25Z, each with identical message 'execution error at (agent-factory/templates/merge-policies-catalog.yaml:21:4): MergePolicy deps-minor exists and is not the catalog's: add it to mergePolicies.catalog.exclude'
- controller_logs helm-controller: 6 Reconciler errors from 09:35:56Z to 09:36:25Z all with the same template execution error, each preceded by 'release out-of-sync with desired state: release chart changed' and 'running upgrade action with timeout of 5m0s'
- resource_spec OCIRepository agent-system/agent-factory: spec.ref.tag=0.68.0-rc.3, spec.ref.digest=sha256:cff2f18e23c3, status.artifact metadata org.opencontainers.image.version=0.68.0-rc.3, lastUpdateTime=2027-01-02T09:35:55Z, Ready=True (artifact stored and signature verified)
- resource_spec HelmRelease agent-system/agent-factory: status.lastAttemptedRevision=0.68.0-rc.3+cff2f18e23c3, status.history shows v7 (chart 0.68.0-rc.3+cff2f18e23c3, status=failed) and v8 (rollback to 0.68.0-rc.1, status=deployed), upgradeFailures=1
- resource_spec HelmRelease inventory includes MergePolicy entries: agent-system_agent-factory_docs-links_maku.ogenki.io_MergePolicy and agent-system_docs_maku.ogenki.io_MergePolicy — MergePolicy CRs are managed by this release
- what_changed: Kustomization flux-system/ai-sources synced at 2027-01-02T09:35:51Z (the OCIRepository source update), followed by Kustomization flux-system/agent-factory at 09:36:40Z
- controller_logs helm-controller at 09:36:46Z: 'New reconciliation triggered, canceling health checks' trigger=ConfigMap/agent-system/agent-factory-helm-values-skillscan
- gitops_resource_status events: HealthCheckCanceled(x2) at 09:36:46Z 'Health checks canceled due to new reconciliation triggered by ConfigMap/agent-system/agent-factory-helm-values-skillscan'
- gitops_resource_status: the 7th UpgradeFailed at 09:36:46Z has message 'context canceled' rather than the template execution error seen in attempts 1-6
- resource_spec HelmRelease spec.valuesFrom includes ConfigMap agent-factory-helm-values-skillscan (second in list)
- kb_search matched envoy-ai-gateway incident: valuesFrom Secret churn with reconcile.fluxcd.io/watch: Enabled cancels in-progress upgrades — same pattern with ConfigMap here

## Cause

1. **Chart agent-factory@0.68.0-rc.3 (OCI digest sha256:cff2f18e23c3, built 2027-01-02T09:14:19Z) introduces or enforces a catalog guard in templates/merge-policies-catalog.yaml:21:4 that fails the upgrade with 'MergePolicy deps-minor exists and is not the catalog's: add it to mergePolicies.catalog.exclude'. A MergePolicy named deps-minor exists in agent-system (in the HelmRelease inventory: agent-system_agent-factory_docs-links_maku.ogenki.io_MergePolicy and agent-system_docs_maku.ogenki.io_MergePolicy) but is not declared in the chart's mergePolicies.catalog.exclude list. This is a deterministic template execution failure — not a transient or cancel-caused one — and every single upgrade attempt to rc.3 failed with the exact same error (6 consecutive failures from 09:35:56Z to 09:36:25Z). The OCIRepository was pinned to this new digest/tag (spec.ref.tag=0.68.0-rc.3) by Kustomization flux-system/ai-sources at 09:35:51Z, triggering the HelmRelease reconciliation.** (88%) — change: OCIRepository agent-system/agent-factory pinned to tag 0.68.0-rc.3 (digest sha256:cff2f18e23c3) via Kustomization flux-system/ai-sources at 2027-01-02T09:35:51Z
2. **A secondary contributor: the ConfigMap agent-factory-helm-values-skillscan (a valuesFrom source on the HelmRelease, with reconcile.fluxcd.io/watch: Enabled) changed at 09:36:46Z mid-upgrade and triggered a new reconciliation that canceled the context of the 7th upgrade attempt ('context canceled' instead of the template error). This is the same self-interference pattern as the prior incident and the envoy-ai-gateway KB entry. It did not CAUSE the failure (the template error already blocked 6 prior attempts) but it disrupted the retry loop and is the mechanism behind the 'context canceled' message on the last attempt. The remediation (rollback to v6/rc.1) succeeded afterward regardless.** (55%)

## Resolution

- Either (a) add 'deps-minor' to mergePolicies.catalog.exclude in the HelmRelease values (via the agent-factory-helm-values ConfigMap or a valuesFrom source) so the chart's catalog guard accepts the pre-existing MergePolicy, or (b) pin the OCIRepository agent-system/agent-factory back to tag 0.68.0-rc.1 (digest sha256:564d2c6d4500) in the flux-system/ai-sources Kustomization source until the chart's merge-policies-catalog template is updated to include or declare deps-minor. The fix belongs in the chart or its values, not in live kubectl edits — the HelmRelease has driftDetection.mode=enabled. After fixing, force reconcile: flux reconcile hr agent-factory -n agent-system --force. ⚠️ may lose data, check first
- If the skillscan ConfigMap is expected to change frequently, consider removing the reconcile.fluxcd.io/watch: Enabled label from it (so Flux does not re-trigger the HelmRelease on every ConfigMap write), or consolidate its values into the primary agent-factory-helm-values ConfigMap. This is a secondary fix — the primary issue is the chart template guard.

## Unresolved

- Could not read the Git diff for the ai-sources or agent-factory Kustomization changes because what_changed reported 'the source is not a Git repository; what changed inside it was not read' — the OCIRepository source is an OCI artifact, not a Git repo, so the exact manifest change that pinned the new tag could not be inspected. The OCIRepository spec confirms the new tag/digest was applied, but the PR or commit that changed it was not visible.
- Could not list MergePolicy resources in agent-system (RBAC FORBIDDEN: 'mergepolicies.maku.ogenki.io is forbidden') to confirm whether deps-minor exists as a live CR and inspect its spec — the HelmRelease inventory lists MergePolicy entries (docs-links, docs) but the specific deps-minor MergePolicy referenced by the error could not be directly inspected. The error message itself is the primary evidence.
- Could not list ConfigMaps in agent-system (RBAC FORBIDDEN: 'configmaps is forbidden') to inspect the contents of agent-factory-helm-values-skillscan and confirm whether it carries the reconcile.fluxcd.io/watch label and what values it provides — the HelmRelease spec confirms it's a valuesFrom source, and controller logs confirm Flux watches it (trigger=ConfigMap), but the ConfigMap's own content/labels could not be read.

## Citations

[1] OCIRepository agent-system/agent-factory pinned to tag 0.68.0-rc.3 (digest sha256:cff2f18e23c3) via Kustomization flux-system/ai-sources at 2027-01-02T09:35:51Z


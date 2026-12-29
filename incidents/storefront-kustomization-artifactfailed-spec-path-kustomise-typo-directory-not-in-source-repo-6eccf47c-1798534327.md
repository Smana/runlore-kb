---
type: Incident
title: storefront Kustomization ArtifactFailed — spec.path "./kustomise" typo (directory not in source repo)
description: 'The Kustomization storefront/storefront has spec.path: ./kustomise, a directory that does not exist in its source GitRepository (github.com/stefanprodan/podinfo tag 6.9.0). The kustomize-controller unpacks the fetched artifact to /tmp/kustomization-XXX/ and stats ''kustomise'' inside it, which fails with ''no such file or directory'' on every reconcile. This is a path/name mismatch — almost certainly a typo of ./kustomize (the podinfo repo''s actual kustomize directory, spelled with a ''z''). The object has never reconciled (observedGeneration -1→1), so this is a freshly-applied misconfiguration, not a regression from a working state.'
resource: storefront/storefront
tags:
    - runlore
    - incident
    - kustomization
    - storefront
timestamp: "2026-12-29T08:52:08Z"
fingerprint: 6eccf47cc7a6bd19fb902645afaf507f6cbee6fe8c78ebaa6f0ae3376500ef08
confidence: 0.9
provenance:
    - none — freshly-applied object, no prior reconciled revision (observedGeneration -1)
origin: runlore
---

## Decision

- **why keep:** The Kustomization storefront/storefront has spec.path: ./kustomise, a directory that does not exist in its source GitRepository (github.com/stefanprodan/podinfo tag 6.9.0). The kustomize-controller unpacks the fetched artifact to /tmp/kustomization-XXX/ and stats 'kustomise' inside it, which fails with 'no such file or directory' on every reconcile. This is a path/name mismatch — almost certainly a typo of ./kustomize (the podinfo repo's actual kustomize directory, spelled with a 'z'). The object has never reconciled (observedGeneration -1→1), so this is a freshly-applied misconfiguration, not a regression from a working state.
- **confidence:** 90%
- **provenance:** none — freshly-applied object, no prior reconciled revision (observedGeneration -1)

## Symptom

storefront Kustomization ArtifactFailed — spec.path "./kustomise" typo (directory not in source repo)

Affected resource: Kustomization storefront/storefront

## Investigate

- resource_spec (Kustomization storefront/storefront, kustomize.toolkit.fluxcd.io/v1): spec.path: ./kustomise; status.conditions[Ready]: status=False, reason=ArtifactFailed, message='kustomization path not found: stat /tmp/kustomization-3373021241/kustomise: no such file or directory', observedGeneration=-1 (never reconciled)
- resource_spec (GitRepository storefront/storefront, source.toolkit.fluxcd.io/v1): spec.url=https://github.com/stefanprodan/podinfo, spec.ref.tag=6.9.0; status.conditions[Ready/ArtifactInStorage]=True, message='stored artifact for revision 6.9.0@sha1:fb3b01be30a3f353b221365cd3b4f9484a0885ea' at 2026-12-29T08:48:38Z — source is healthy, artifact exists
- controller_logs kustomize-controller: 08:48:38.398Z error 'Reconciliation failed... error=kustomization path not found: stat /tmp/kustomization-1805505657/kustomise: no such file or directory' (reconcileID 03fa0ea0); repeated at 08:49:38Z (reconcileID 65f7b6b1)
- controller_logs source-controller: 08:48:38.219Z 'stored artifact for commit Merge pull request #399' — source-controller is healthy and serving the artifact
- gitops_tree: Kustomization storefront/storefront Ready=False (ArtifactFailed); its only dependency GitRepository storefront/storefront Ready=True — root cause is the Kustomization itself, not an upstream source
- kube_events storefront: Warning ArtifactFailed on Kustomization/storefront — 'kustomization path not found: stat /tmp/kustomization-3373021241/kustomise: no such file or directory'

## Cause

1. **The Kustomization storefront/storefront has spec.path: ./kustomise, a directory that does not exist in its source GitRepository (github.com/stefanprodan/podinfo tag 6.9.0). The kustomize-controller unpacks the fetched artifact to /tmp/kustomization-XXX/ and stats 'kustomise' inside it, which fails with 'no such file or directory' on every reconcile. This is a path/name mismatch — almost certainly a typo of ./kustomize (the podinfo repo's actual kustomize directory, spelled with a 'z'). The object has never reconciled (observedGeneration -1→1), so this is a freshly-applied misconfiguration, not a regression from a working state.** (90%) — change: none — freshly-applied object, no prior reconciled revision (observedGeneration -1)

## Resolution

- Correct spec.path on Kustomization storefront/storefront from './kustomise' to the actual directory in the podinfo repo ( './kustomize' — spelled with a 'z'). The field lives in the manifest that applied this Kustomization (it has never reconciled, so check the applying Kustomization/HelmRelease in flux-system or the manual kubectl apply that created it). After fixing, run 'flux reconcile kustomization storefront --with-source' (or let the next interval reconcile) to confirm Ready=True.

## Citations

[1] none — freshly-applied object, no prior reconciled revision (observedGeneration -1)


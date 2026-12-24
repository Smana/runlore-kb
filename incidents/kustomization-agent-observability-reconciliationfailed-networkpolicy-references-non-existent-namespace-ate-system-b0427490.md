---
type: Incident
title: 'Kustomization/agent-observability ReconciliationFailed: NetworkPolicy references non-existent namespace ate-system'
description: 'The Kustomization flux-system/agent-observability (source path ./observability/aws-0/agent-platform from OCIRepository ai-native-ref, revision v4.1.53@sha1:55b533f0d92344368128b7f672fce54aee17b87e) includes a NetworkPolicy named k8s-credential-provider-metrics that targets namespace "ate-system". This namespace does not exist in the cluster — it is not among the 29 live namespaces, and it is not created by the namespaces Kustomization (flux-system/namespaces, path ./namespaces/base), whose inventory creates agent-system, agents, observability, etc. but NOT ate-system. The kustomize-controller''s server-side apply fails with `NetworkPolicy/ate-system/k8s-credential-provider-metrics not found: namespaces "ate-system" not found`. This is the first-ever reconciliation of this Kustomization (totalReconciliations=1, firstReconciled 07:09:10Z), introduced by the agent-platform parent Kustomization in revision v4.1.53. The name "ate-system" is likely either a typo for "agent-system" (which does exist and has related NetworkPolicies like egress-proxy, room-broker, run-controller) or a stale/wrong namespace reference in the manifest that should have been corrected or had its namespace created before referencing it.'
resource: flux-system/agent-observability
tags:
    - runlore
    - incident
    - kustomization
    - flux-system
timestamp: "2026-12-24T07:16:13Z"
fingerprint: b042749048f925ef8ecc3b427aea00132b206b4196a6b6f2bc09ce64a48669bc
confidence: 0.85
provenance:
    - OCIRepository ai-native-ref revision v4.1.53@sha1:55b533f0d92344368128b7f672fce54aee17b87e, artifact stored at 2026-12-24T06:56:47Z
origin: runlore
---

## Decision

- **why keep:** The Kustomization flux-system/agent-observability (source path ./observability/aws-0/agent-platform from OCIRepository ai-native-ref, revision v4.1.53@sha1:55b533f0d92344368128b7f672fce54aee17b87e) includes a NetworkPolicy named k8s-credential-provider-metrics that targets namespace "ate-system". This namespace does not exist in the cluster — it is not among the 29 live namespaces, and it is not created by the namespaces Kustomization (flux-system/namespaces, path ./namespaces/base), whose inventory creates agent-system, agents, observability, etc. but NOT ate-system. The kustomize-controller's server-side apply fails with `NetworkPolicy/ate-system/k8s-credential-provider-metrics not found: namespaces "ate-system" not found`. This is the first-ever reconciliation of this Kustomization (totalReconciliations=1, firstReconciled 07:09:10Z), introduced by the agent-platform parent Kustomization in revision v4.1.53. The name "ate-system" is likely either a typo for "agent-system" (which does exist and has related NetworkPolicies like egress-proxy, room-broker, run-controller) or a stale/wrong namespace reference in the manifest that should have been corrected or had its namespace created before referencing it.
- **confidence:** 85%
- **provenance:** OCIRepository ai-native-ref revision v4.1.53@sha1:55b533f0d92344368128b7f672fce54aee17b87e, artifact stored at 2026-12-24T06:56:47Z

## Symptom

Kustomization/agent-observability ReconciliationFailed: NetworkPolicy references non-existent namespace ate-system

Affected resource: Kustomization flux-system/agent-observability

## Investigate

- gitops_resource_status(Kustomization flux-system/agent-observability): Ready=False (ReconciliationFailed), message: 'NetworkPolicy/ate-system/k8s-credential-provider-metrics not found: namespaces "ate-system" not found', totalReconciliations=1 (first-ever), firstReconciled 2026-12-24T07:09:10Z
- resource_spec(Kustomization flux-system/agent-observability): spec.path=./observability/aws-0/agent-platform, sourceRef=OCIRepository/ai-native-ref, postBuild.substituteFrom ConfigMap eks-aws-0-vars; status.history[0].metadata.originRevision=v4.1.53@sha1:55b533f0d92344368128b7f672fce54aee17b87e, lastReconciledStatus=ReconciliationFailed
- list_resources(Namespace, cluster-scoped): 29 namespaces listed — ate-system is NOT among them (agent-system, agents, observability, etc. are)
- resource_spec(Kustomization flux-system/namespaces): Ready=True, inventory entries create namespaces: agent-gateway, agent-system, agents, apps, crossplane-system, demo, envoy-ai-gateway-system, envoy-gateway-system, harbor, infrastructure, llm, llm-gateway, merge-gate, observability, runlore, security, tailscale, tooling — ate-system is NOT in this list
- controller_logs(kustomize-controller, agent-observability): at 07:14:11Z 'Reconciliation failed after 731.864529ms ... error: NetworkPolicy/ate-system/k8s-credential-provider-metrics not found: namespaces "ate-system" not found'
- list_resources(NetworkPolicy, namespace=ate-system): NONE — no such objects; the cluster serves this kind in this scope, confirming the namespace has no NetworkPolicies because it does not exist
- what_changed(flux-system): ALL sibling agent-* Kustomizations (agent-factory-crds, agent-factory-resources, agent-gateway, agent-mcp, agent-policies, agent-router, agent-runtime, agent-sandbox, agent-secrets, etc.) synced successfully to the same revision a19609e960c938c1fd6a7b4b9b7870d72e27306f73b9925c896f8c9bf0878639 — the failure is isolated to agent-observability
- list_resources(NetworkPolicy, namespace=agent-system): 5 objects exist (egress-proxy, room-broker, room-broker-preflight, room-broker-retention, run-controller) — agent-system is the likely intended namespace for this NetworkPolicy

## Cause

1. **The Kustomization flux-system/agent-observability (source path ./observability/aws-0/agent-platform from OCIRepository ai-native-ref, revision v4.1.53@sha1:55b533f0d92344368128b7f672fce54aee17b87e) includes a NetworkPolicy named k8s-credential-provider-metrics that targets namespace "ate-system". This namespace does not exist in the cluster — it is not among the 29 live namespaces, and it is not created by the namespaces Kustomization (flux-system/namespaces, path ./namespaces/base), whose inventory creates agent-system, agents, observability, etc. but NOT ate-system. The kustomize-controller's server-side apply fails with `NetworkPolicy/ate-system/k8s-credential-provider-metrics not found: namespaces "ate-system" not found`. This is the first-ever reconciliation of this Kustomization (totalReconciliations=1, firstReconciled 07:09:10Z), introduced by the agent-platform parent Kustomization in revision v4.1.53. The name "ate-system" is likely either a typo for "agent-system" (which does exist and has related NetworkPolicies like egress-proxy, room-broker, run-controller) or a stale/wrong namespace reference in the manifest that should have been corrected or had its namespace created before referencing it.** (85%) — change: OCIRepository ai-native-ref revision v4.1.53@sha1:55b533f0d92344368128b7f672fce54aee17b87e, artifact stored at 2026-12-24T06:56:47Z

## Resolution

- Fix the manifest in the Git source at path ./observability/aws-0/agent-platform (in repository Smana/ai-native-ref, revision v4.1.53): either (a) change the NetworkPolicy k8s-credential-provider-metrics namespace from "ate-system" to "agent-system" if that is the intended namespace (agent-system exists and has related agent NetworkPolicies), or (b) if "ate-system" is a real intended namespace, add it to the namespaces Kustomization manifests (./namespaces/base) so it is created before agent-observability reconciles. Then push the fix and let Flux reconcile. To stop reconciliation churn in the interim, `flux suspend kustomization agent-observability -n flux-system`. (reversible=true)

## Unresolved

- The exact content of the manifest at ./observability/aws-0/agent-platform could not be read directly — what_changed could not locate the Git source for OCIRepository ai-native-ref (it carries no applied revision and resolvable source for diffing), so the Git diff was not inspected. The namespace name "ate-system" in the error message is the strongest evidence, but whether it is a typo for "agent-system" or a genuine intended namespace that needs to be created could not be definitively determined without reading the manifest source.
- The ConfigMap flux-system/eks-aws-0-vars could not be read (RBAC forbidden: User system:serviceaccount:runlore:runlore cannot get configmaps in namespace flux-system). If the namespace "ate-system" is a postBuild substitution variable that resolved incorrectly, the substitution values could not be verified.

## Citations

[1] OCIRepository ai-native-ref revision v4.1.53@sha1:55b533f0d92344368128b7f672fce54aee17b87e, artifact stored at 2026-12-24T06:56:47Z


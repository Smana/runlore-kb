---
type: Incident
title: Kustomization/zitadel ReconciliationFailed — external-secrets-webhook single-replica pod evicted by spot…
description: 'The Deployment/external-secrets-webhook (namespace=security) runs with replicas=1 and no effective PodDisruptionBudget protection. The PDB ''external-secrets-pdb'' has selector app.kubernetes.io/name=external-secrets, but the webhook pods carry the label app.kubernetes.io/name=external-secrets-webhook — so the PDB does not match the webhook pods and provides zero eviction protection. When a Karpenter spot instance was terminated (cloud_resource_health: Karpenter nodepool default terminated=2 spot-term-reasons=[Server.SpotInstanceTermination]), the single webhook pod external-secrets-webhook-65b58cdd57-6jx8j was force-evicted at 08:02:34Z (kube_events: ''Evicted: Evicted pod: Forceful Termination''). With zero webhook pods ready, the kustomize-controller''s server-side dry-run apply of ExternalSecret/security/zitadel-envvars at 08:02:48Z was rejected by the API server''s validating webhook with ''no endpoints available for service external-secrets-webhook'', causing Kustomization/flux-system/zitadel to report ReconciliationFailed. The incident self-healed: replacement pod external-secrets-webhook-65b58cdd57-dbb7f started at 08:02:47Z, became ready ~08:03:08Z (readinessProbe initialDelaySeconds=20), and subsequent reconciliations succeeded (kustomize-controller logs: ''server-side apply completed'' + ''Reconciliation finished'' at 08:10:43Z, 08:11:55Z, 08:12:57Z; Kustomization Ready=True).'
resource: security/external-secrets-webhook
alert_resource: flux-system/zitadel
tags:
    - runlore
    - incident
    - deployment
    - security
timestamp: "2026-12-24T08:17:59Z"
fingerprint: 3d3fb152583325acb7327b574cd22cbeb36f01334f7635bb8a6a080a72e87747
confidence: 0.82
origin: runlore
---

## Decision

- **why keep:** The Deployment/external-secrets-webhook (namespace=security) runs with replicas=1 and no effective PodDisruptionBudget protection. The PDB 'external-secrets-pdb' has selector app.kubernetes.io/name=external-secrets, but the webhook pods carry the label app.kubernetes.io/name=external-secrets-webhook — so the PDB does not match the webhook pods and provides zero eviction protection. When a Karpenter spot instance was terminated (cloud_resource_health: Karpenter nodepool default terminated=2 spot-term-reasons=[Server.SpotInstanceTermination]), the single webhook pod external-secrets-webhook-65b58cdd57-6jx8j was force-evicted at 08:02:34Z (kube_events: 'Evicted: Evicted pod: Forceful Termination'). With zero webhook pods ready, the kustomize-controller's server-side dry-run apply of ExternalSecret/security/zitadel-envvars at 08:02:48Z was rejected by the API server's validating webhook with 'no endpoints available for service external-secrets-webhook', causing Kustomization/flux-system/zitadel to report ReconciliationFailed. The incident self-healed: replacement pod external-secrets-webhook-65b58cdd57-dbb7f started at 08:02:47Z, became ready ~08:03:08Z (readinessProbe initialDelaySeconds=20), and subsequent reconciliations succeeded (kustomize-controller logs: 'server-side apply completed' + 'Reconciliation finished' at 08:10:43Z, 08:11:55Z, 08:12:57Z; Kustomization Ready=True).
- **confidence:** 82%

## Symptom

Kustomization/zitadel ReconciliationFailed — external-secrets-webhook single-replica pod evicted by spot termination, no PDB protection (selector mismatch)

Affected resource: Deployment security/external-secrets-webhook

## Investigate

- resource_spec Deployment/security/external-secrets-webhook: spec.replicas=1, strategy.type=RollingUpdate, pod template labels include app.kubernetes.io/name=external-secrets-webhook
- resource_spec PodDisruptionBudget/security/external-secrets-pdb: spec.minAvailable=1, selector.matchLabels={app.kubernetes.io/instance=external-secrets, app.kubernetes.io/name=external-secrets} — selector does NOT match webhook pods (which have name=external-secrets-webhook); status.DisruptionAllowed=False, reason=InsufficientPods, disruptionsAllowed=0
- kube_events (security ns, all_types): 08:02:34Z 'Pod/external-secrets-webhook-65b58cdd57-6jx8j Evicted: Evicted pod: Forceful Termination' and 'Killing: Stopping container webhook'
- kube_events: 08:02:34Z 'Pod/external-secrets-webhook-65b58cdd57-dbb7f Scheduled: Successfully assigned to ip-10-0-44-158'; 08:02:45Z Pulling image; 08:02:47Z 'Started: Container started'
- gitops_resource_status Kustomization/flux-system/zitadel: Ready=True (ReconciliationSucceeded); events show 08:02:48Z Warning ReconciliationFailed with the exact webhook error, then 08:06:51Z Normal ReconciliationSucceeded(x13)
- query_metrics_range kube_deployment_status_replicas_available{deployment=external-secrets-webhook}: first=1 last=1 min=0@08:03:00Z — available replicas dropped to 0 at 08:03:00Z, recovered to 1 by 08:03:30Z
- controller_logs kustomize-controller (zitadel, 60m): 08:10:54Z 'server-side apply completed' with ExternalSecret/security/zitadel-envvars=unchanged, 'Reconciliation finished in 1.70s'; subsequent reconciliations at 08:11:55Z and 08:12:57Z also succeeded
- cloud_resource_health: Karpenter nodepool default: instances=8 spot=8 terminated=2 spot-term-reasons=[Server.SpotInstanceTermination]
- cloud_resource_health: Karpenter nodepool default: terminated=2 spot-term-reasons=[Server.SpotInstanceTermination]
- kube_events: kyverno-admission-controller-76f45c9b97-r5hxf also Evicted at 08:03:07Z — same node churn event affected multiple webhook pods simultaneously
- kube_events: many security pods show age=9m at time of investigation (cert-manager, external-secrets-cert-controller, external-secrets-webhook, kyverno controllers) — all restarted around 08:02-08:03Z
- kb_search: past incident 'karpenter-nodepools ArtifactFailed' documents same pattern: 'Kyverno admission-controller pods were simultaneously evicted by the same node rotation, causing no endpoints available for service kyverno-svc... FluxInstance/flux reconciliation failed'

## Cause

1. **The Deployment/external-secrets-webhook (namespace=security) runs with replicas=1 and no effective PodDisruptionBudget protection. The PDB 'external-secrets-pdb' has selector app.kubernetes.io/name=external-secrets, but the webhook pods carry the label app.kubernetes.io/name=external-secrets-webhook — so the PDB does not match the webhook pods and provides zero eviction protection. When a Karpenter spot instance was terminated (cloud_resource_health: Karpenter nodepool default terminated=2 spot-term-reasons=[Server.SpotInstanceTermination]), the single webhook pod external-secrets-webhook-65b58cdd57-6jx8j was force-evicted at 08:02:34Z (kube_events: 'Evicted: Evicted pod: Forceful Termination'). With zero webhook pods ready, the kustomize-controller's server-side dry-run apply of ExternalSecret/security/zitadel-envvars at 08:02:48Z was rejected by the API server's validating webhook with 'no endpoints available for service external-secrets-webhook', causing Kustomization/flux-system/zitadel to report ReconciliationFailed. The incident self-healed: replacement pod external-secrets-webhook-65b58cdd57-dbb7f started at 08:02:47Z, became ready ~08:03:08Z (readinessProbe initialDelaySeconds=20), and subsequent reconciliations succeeded (kustomize-controller logs: 'server-side apply completed' + 'Reconciliation finished' at 08:10:43Z, 08:11:55Z, 08:12:57Z; Kustomization Ready=True).** (82%)
2. **Karpenter spot instance termination in nodepool 'default' (2 instances terminated with reason Server.SpotInstanceTermination) caused simultaneous eviction of multiple security-namespace pods including external-secrets-webhook and kyverno-admission-controller at 08:02-08:03Z. This is a recurrence of the same pattern documented in past incident 'karpenter-nodepools ArtifactFailed' (2026-09-08) where node rotation evicted admission webhook pods causing Flux reconciliation failures. The past incident's resolution recommended ensuring admission webhook pods have PDBs or are scheduled on nodes not subject to simultaneous rotation — this recommendation was not applied to external-secrets-webhook.** (38%)

## Resolution

- Fix the PDB selector mismatch: either (a) create a separate PodDisruptionBudget for the external-secrets-webhook Deployment (selector app.kubernetes.io/name=external-secrets-webhook, minAvailable=1), or (b) broaden the existing external-secrets-pdb selector to also match webhook pods. Additionally, increase the webhook Deployment replicas from 1 to 2+ so a single pod eviction never takes the validating webhook to zero endpoints. This is a Helm chart value (external-secrets webhook.replicas) — set it in the HelmRelease values in Git. (reversible=true)


---
okf_version: "0.1"
type: Log
title: Change log
description: Chronological record of catalog changes (one line per ingest/curation).
---

# Change log

RunLore writes the list between the two markers. The older history, written by hand, is below it.

<!-- runlore:generated:start -->

## 2026-12-26

* **Creation**: Added [An "unavailable" alert fires forever while the workload is healthy (typo in the rule's selector)](alert-fires-forever-selector-matches-nothing.md).
* **Creation**: Added [Kyverno blocks all pod creation after a node is lost (both replicas on one node)](incidents/kyverno-admission-controller-replicas-on-one-node.md).
* **Creation**: Added [cert-manager-webhook has no endpoints after its node is lost (single replica)](incidents/cert-manager-webhook-single-replica-evicted-with-its-node.md).
* **Creation**: Added [external-secrets-webhook has no endpoints after its node is lost (single replica)](incidents/external-secrets-webhook-single-replica-evicted-with-its-node.md).

## 2026-12-20

* **Creation**: Added [Harbor HelmRelease InstallFailed: CNPG PostgreSQL database cannot bootstrap from S3 WAL archive — barman-cloud…](incidents/harbor-helmrelease-installfailed-cnpg-postgresql-database-cannot-bootstrap-from-s3-wal-archive-barman-cloud-07f9373f.md).
* **Creation**: Added [image-gallery pods crash because they started before their AWS access was ready (Pod Identity)](incidents/imagegalleryunavailable-pods-crashloop-on-missing-aws-s3-credentials-eks-pod-identity-association-not-yet-70f8e38e.md).

## 2026-12-18

* **Creation**: Added [victoria-metrics-k8s-stack-grafana unavailable — pinned preinstall plugin version not in Grafana.com catalog](observability-victoria-metrics-k8s-stack-grafana-playbook.md).

## 2026-12-03

* **Creation**: Added [podinfo unavailable — the Deployment has 0 available replicas (Crossplane App scaled to 0, paused, or Flux suspended)](apps-podinfo-playbook.md).

## 2026-10-28

* **Creation**: Added [AgentFleetTokenSpendHigh — runaway agent run xplane-run-mb6bstvz burning 6.36M input tokens in retry loop](incidents/agentfleettokenspendhigh-runaway-agent-run-xplane-run-mb6bstvz-burning-6-36m-input-tokens-in-retry-loop-9d0dee6c.md).

## 2026-10-01

* **Creation**: Added [Kustomization/infrastructure ReconciliationFailed: ComputeClass taint key with reserved \`kubernetes.io\` substring…](incidents/kustomization-infrastructure-reconciliationfailed-computeclass-taint-key-with-reserved-kubernetes-io-substring-0a8706dd.md).

## 2026-09-26

* **Creation**: Added [HelmRelease envoy-ai-gateway UpgradeFailed — ExternalSecret Password-generator churn on valuesFrom Secret cancels…](incidents/helmrelease-envoy-ai-gateway-upgradefailed-externalsecret-password-generator-churn-on-valuesfrom-secret-cancels-1afdde4f.md).

## 2026-09-10

* **Creation**: Added [crossplane-configuration-aws v0.6.2 requires crossplane-configuration-core >=v0.6.1, but only v0.6.0 is installed…](incidents/crossplane-configuration-aws-v0-6-2-requires-crossplane-configuration-core-v0-6-1-but-only-v0-6-0-is-installed-072ab96d.md).

## 2026-09-08

* **Creation**: Added [source-controller cannot restart while its volume is still attached to a lost node (ArtifactFailed)](incidents/pre-existing-recurrent-karpenter-nodepools-artifactfailed-eks-nodegroup-rotation-evicted-source-controller-07c8594e.md).

## 2026-08-28

* **Creation**: Added [HelmRelease/metrics-server UninstallFailed — GKE addon manager and Flux fighting over the same metrics-server…](incidents/helmrelease-metrics-server-uninstallfailed-gke-addon-manager-and-flux-fighting-over-the-same-metrics-server-93441a42.md).

## 2026-08-23

* **Creation**: Added [Kustomization/zitadel HealthCheckFailed — CNPG cluster recovery blocked by non-empty S3 WAL archive (barman…](incidents/kustomization-zitadel-healthcheckfailed-cnpg-cluster-recovery-blocked-by-non-empty-s3-wal-archive-barman-5d199d5e.md).

## 2026-08-20

* **Creation**: Added [A CiliumNetworkPolicy that omits a caller makes it fail its readiness probe (checkout-ui → orders-api)](incidents/pre-existing-2-checkoutuiunavailable-ciliumnetworkpolicy-still-denies-checkout-ui-orders-api-traffic-failing-81fe6337.md).

## 2026-08-03

* **Creation**: Added [ImageGalleryUnavailable: AWS Secrets Manager secret manually deleted, breaking ExternalSecret → K8s Secret → pod…](incidents/imagegalleryunavailable-aws-secrets-manager-secret-manually-deleted-breaking-externalsecret-k8s-secret-pod-afe1c077.md).

## 2026-08-02

* **Creation**: Added [HelmRelease InstallFailed: a node at Cilium ENI IPAM capacity blocks a DaemonSet pod](incidents/helmrelease-installfailed-node-at-cilium-eni-ipam-capacity-blocks-a-daemonset-pod-790c3116.md).
* **Creation**: Added [Pod crashloops with AWS "Access Denied" but the pod spec has no AWS_CONTAINER_* env — Pod Identity was never injected](eks-pod-identity-credentials-never-injected.md).

## 2026-07-16

* **Creation**: Added [Crossplane KMS Alias stuck Synced=False — kms:CreateAlias denied by an aws:RequestTag condition it cannot satisfy](crossplane-kms-createalias-requesttag-accessdenied.md).
* **Creation**: Added [EKS managed control plane — KubeAPIDown / KubeControllerManagerDown / KubeSchedulerDown are false positives](eks-control-plane-down-alerts-false-positive.md).
* **Creation**: Added [LLMPlatformSemanticRouterDown fires on an LLM-free cluster — the opt-in LLM platform is suspended](llm-semantic-router-down-platform-suspended.md).

## 2026-07-13

* **Creation**: Added [envoy-gateway HelmRelease terminal-failed: chart v1.8.2 RBAC gap blocks InferencePool watch → healthz fails →…](incidents/envoy-gateway-helmrelease-terminal-failed-chart-v1-8-2-rbac-gap-blocks-inferencepool-watch-healthz-fails-c98cf34b.md).

## 2026-06-28

* **Creation**: Added [Harbor Registry Down due to IAM Access Key Quota Limit](harbor-registry-down-due-to-iam-access-key-quota-limit.md).

## 2026-06-26

* **Creation**: Added [ExternalSecret "Secret does not exist" — the base manifest points at another environment's key](externalsecret-key-from-another-environment.md).

## 2026-06-21

* **Creation**: Added [Flux Kustomization reconciliation failure](kustomization-reconciliation-failure.md).
* **Creation**: Added [HelmRelease stuck terminal-failed — exhausted retries after a transient install timeout](helmrelease-terminal-failed-exhausted-retries.md).
* **Creation**: Added [Karpenter EC2NodeClass not ready — AMI alias not found](karpenter-ec2nodeclass-ami-not-found.md).

## 2026-06-20

* **Creation**: Added [HelmRelease upgrade/install failure](helmrelease-upgrade-failure.md).

<!-- runlore:generated:end -->

# Written by hand

## 2026-12-26

* **Creation**: Added [the playbook for alerts that fire on a typo](alert-fires-forever-selector-matches-nothing.md). It replaces three entries: `AppWizardUnavailable`, `MetricsServerUnavailable` and `PodinfoNoAvailableReplica`.
* **Creation**: Added [the playbook for an ExternalSecret key from another environment](externalsecret-key-from-another-environment.md), from the Airflow entry it replaces.
* **Removal**: the synthetic `RunloreHistoryValidation` test, and the Harbor capacity entry, now an example in [its playbook](helmrelease-terminal-failed-exhausted-retries.md).
* **Creation**: Added [cert-manager-webhook has no endpoints after its node is lost (single replica)](incidents/cert-manager-webhook-single-replica-evicted-with-its-node.md).
* **Creation**: Added [external-secrets-webhook has no endpoints after its node is lost (single replica)](incidents/external-secrets-webhook-single-replica-evicted-with-its-node.md).
* **Creation**: Added [Harbor HelmRelease InstallFailed: CNPG PostgreSQL database cannot bootstrap from S3 WAL archive — barman-cloud…](incidents/harbor-helmrelease-installfailed-cnpg-postgresql-database-cannot-bootstrap-from-s3-wal-archive-barman-cloud-07f9373f.md).
* **Creation**: Added [image-gallery pods crash because they started before their AWS access was ready (Pod Identity)](incidents/imagegalleryunavailable-pods-crashloop-on-missing-aws-s3-credentials-eks-pod-identity-association-not-yet-70f8e38e.md).
* **Creation**: Added [Kyverno blocks all pod creation after a node is lost (both replicas on one node)](incidents/kyverno-admission-controller-replicas-on-one-node.md).
* **Revision**: [source-controller cannot restart while its volume is still attached to a lost node (ArtifactFailed)](incidents/pre-existing-recurrent-karpenter-nodepools-artifactfailed-eks-nodegroup-rotation-evicted-source-controller-07c8594e.md): now names the resource to blame and lists 14 affected ones.
* **Revision**: [Kustomization/zitadel HealthCheckFailed — CNPG cluster recovery blocked by non-empty S3 WAL archive (barman…](incidents/kustomization-zitadel-healthcheckfailed-cnpg-cluster-recovery-blocked-by-non-empty-s3-wal-archive-barman-5d199d5e.md): no longer advises deleting backups.
* **Revision**: [HelmRelease terminal failure](helmrelease-terminal-failed-exhausted-retries.md): added the cancelled-upgrade variant.

## 2026-11-08

* **Creation**: Added [AgentFleetTokenSpendHigh — runaway agent run xplane-run-mb6bstvz burning 6.36M input tokens in retry loop](incidents/agentfleettokenspendhigh-runaway-agent-run-xplane-run-mb6bstvz-burning-6-36m-input-tokens-in-retry-loop-9d0dee6c.md).

* **Creation**: Added [Kustomization/infrastructure ReconciliationFailed: ComputeClass taint key with reserved `kubernetes.io` substring…](incidents/kustomization-infrastructure-reconciliationfailed-computeclass-taint-key-with-reserved-kubernetes-io-substring-0a8706dd.md).

* **Creation**: Added [HelmRelease envoy-ai-gateway UpgradeFailed — ExternalSecret Password-generator churn on valuesFrom Secret cancels…](incidents/helmrelease-envoy-ai-gateway-upgradefailed-externalsecret-password-generator-churn-on-valuesfrom-secret-cancels-1afdde4f.md).

* **Creation**: Added [crossplane-configuration-aws v0.6.2 requires crossplane-configuration-core >=v0.6.1, but only v0.6.0 is installed…](incidents/crossplane-configuration-aws-v0-6-2-requires-crossplane-configuration-core-v0-6-1-but-only-v0-6-0-is-installed-072ab96d.md).

* **Creation**: Added [\[Pre-existing/recurrent\] karpenter-nodepools ArtifactFailed — EKS nodegroup rotation evicted source-controller…](incidents/pre-existing-recurrent-karpenter-nodepools-artifactfailed-eks-nodegroup-rotation-evicted-source-controller-07c8594e.md).

* **Creation**: Added [HelmRelease/metrics-server UninstallFailed — GKE addon manager and Flux fighting over the same metrics-server…](incidents/helmrelease-metrics-server-uninstallfailed-gke-addon-manager-and-flux-fighting-over-the-same-metrics-server-93441a42.md).

* **Creation**: Added [Kustomization/zitadel HealthCheckFailed — CNPG cluster recovery blocked by non-empty S3 WAL archive (barman…](incidents/kustomization-zitadel-healthcheckfailed-cnpg-cluster-recovery-blocked-by-non-empty-s3-wal-archive-barman-5d199d5e.md).

* **Creation**: Added AppWizardUnavailable.

* **Creation**: Added PodinfoNoAvailableReplica alert is a false positive — rule expression has a typo (deployment="podnfo" instead of….

## 2026-11-07

* **Creation**: Added MetricsServerUnavailable fires on a typo: VMRule runlore-kb-seed queries deployment="metrics-servr" (missing 'e'),….

## 2026-08-20

* **Creation**: Added [\[PRE-EXISTING #2\] CheckoutUiUnavailable: CiliumNetworkPolicy still denies checkout-ui→orders-api traffic, failing…](incidents/pre-existing-2-checkoutuiunavailable-ciliumnetworkpolicy-still-denies-checkout-ui-orders-api-traffic-failing-81fe6337.md).

## 2026-08-03

* **Creation**: Added [ImageGalleryUnavailable: AWS Secrets Manager secret manually deleted, breaking ExternalSecret → K8s Secret → pod…](incidents/imagegalleryunavailable-aws-secrets-manager-secret-manually-deleted-breaking-externalsecret-k8s-secret-pod-afe1c077.md).

## 2026-07-07

* **Creation**: Added RunloreHistoryValidation — synthetic validation alert, no real incident (namespace/workload do not exist).

## 2026-07-10

* **Cleanup**: Removed `harborregistrydown.md` — a duplicate of [Harbor Registry Down due to IAM Access Key Quota Limit](harbor-registry-down-due-to-iam-access-key-quota-limit.md) (same IAM-quota incident, older resource-less format).
* **Fix**: Harbor HelmRelease stuck InstallFailed and Application/airflow Degraded now carry the required `resource:` and `## Symptom` / `## Cause` sections, so the indexer stops dropping them.
* **CI**: Added `.github/workflows/validate-kb.yml` — every PR is now checked by RunLore's own `lore validate-kb`.

## 2026-07-13

* **Creation**: Added [envoy-gateway HelmRelease terminal-failed: chart v1.8.2 RBAC gap blocks InferencePool watch → healthz fails →…](incidents/envoy-gateway-helmrelease-terminal-failed-chart-v1-8-2-rbac-gap-blocks-inferencepool-watch-healthz-fails-c98cf34b.md).

## 2026-07-16

* **Creation**: Added [EKS managed control plane — KubeAPIDown/KubeControllerManagerDown/KubeSchedulerDown are false positives](eks-control-plane-down-alerts-false-positive.md).
* **Creation**: Added [LLMPlatformSemanticRouterDown on an LLM-free cluster — the opt-in LLM platform is suspended](llm-semantic-router-down-platform-suspended.md).
* **Creation**: Added [Crossplane KMS Alias stuck Synced=False — kms:CreateAlias denied by an unsatisfiable aws:RequestTag condition](crossplane-kms-createalias-requesttag-accessdenied.md).

## 2026-07-21

* **Fix**: [Harbor Registry Down due to IAM Access Key Quota Limit](harbor-registry-down-due-to-iam-access-key-quota-limit.md) gains `alert_resource: tooling/harbor` (runlore#318) — the cause recurred on the rebuilt cluster but fired as a HelmRelease-scoped trigger, which the pod-scoped `resource:` could not instant-recall.

## 2026-08-02

* **Revision**: [Harbor Registry Down due to IAM Access Key Quota Limit](harbor-registry-down-due-to-iam-access-key-quota-limit.md) — incident recurred a third time on the rebuilt cluster and was fixed end to end, so the entry's two `Unresolved` questions are now answered in place: the IAM user is `xplane-harbor`, and orphan keys are identified by a `CreateDate` predating the current cluster (or, decisively, by the `AccessKey` MR carrying an empty `EXTERNAL-NAME`, meaning this cluster owns none of them). Adds the verified 5-step remediation — including the two steps that were missing and cost the most time: `harbor-registry` needs an explicit `rollout restart` because the Deployment has already tripped `ProgressDeadlineExceeded` and will not pick the Secret up on its own, and a plain `flux reconcile hr --force` sufficed (`--reset` / `helm uninstall` were **not** needed despite 125+ failed AccessKey attempts). Adds a *Preventing the recurrence* key-sweep, and records the structural cause: the `xplane-harbor` IAM user outlives the cluster because the constitution withholds IAM delete rights from Crossplane, so every rebuild burns one of the two key slots and the third rebuild's Harbor cannot start. Supersedes RunLore PR #103. `last_validated: 2026-08-02`; tags widened for recall.
* **Creation**: Added [HelmRelease InstallFailed: a node at Cilium ENI IPAM capacity blocks a DaemonSet pod](incidents/helmrelease-installfailed-node-at-cilium-eni-ipam-capacity-blocks-a-daemonset-pod-790c3116.md) (from RunLore PR #104, generalised before merge). The draft was titled and slugged after the one node that happened to be full (`ip-10-0-3-147`), which would not have recalled for the next occurrence on a different node; the title, description and filename are now node-agnostic and the specific instance is kept as evidence. Both `Unresolved` questions answered after fixing it live: the 42-IP ceiling is the instance's ENI limit under Cilium `ipam: eni` — not a configured pool to raise — and no IPs were leaked (the node genuinely carried 46 pods). Cause #2 (`--reset` required to clear the exhausted-retry state) is **refuted**: once an IP was freed, a plain `flux reconcile hr --force` applied `0.13.9` and went Ready, so the entry now warns against reaching for `--reset`/`helm uninstall` first. Adds the direct `cilium-dbg status --all-addresses` confirmation, the verified free-an-IP fix, and the non-obvious constraint that DaemonSet pods are still placed on cordoned nodes — so a full+cordoned node is a standing deadlock.
* **Creation**: Added [Pod crashloops with AWS "Access Denied" but the pod spec has no AWS_CONTAINER_* env — Pod Identity was never injected](eks-pod-identity-credentials-never-injected.md). Captured after `xplane-image-gallery` crashlooped 36 times over ~3h on a fatal `Access Denied` from its S3 client while the EPI, the PodIdentityAssociation, the IAM policy and the bucket all reported healthy — every signal pointed at AWS and AWS was fine. The tell is in the pod spec: no `AWS_CONTAINER_*` env and no `eks-pod-identity-token` volume, because the pod was admitted before the association was usable and injection happens at admission, so no restart ever recovers it. Written as a Playbook rather than an Incident because it applies to any EPI-backed workload and reproduces on every cluster rebuild. Records the part that makes it unfixable by ordering: `Ready=True` does not mean the webhook can serve the association (one replica was admitted 1s after Ready and still got nothing) and there is no API to ask — aws/containers-roadmap#2507. A composition-level gate was tried and reverted (cloud-native-ref#1700/#1718); the entry documents why, so it is not re-attempted. Also records `automountServiceAccountToken: false` as ruled out by controlled admission test.

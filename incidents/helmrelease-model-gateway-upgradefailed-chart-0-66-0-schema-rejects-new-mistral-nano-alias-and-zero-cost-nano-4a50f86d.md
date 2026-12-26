---
type: Incident
title: 'HelmRelease model-gateway UpgradeFailed: chart 0.66.0 schema rejects new ''mistral-nano'' alias and zero-cost ''nano''…'
description: 'The HelmRelease agent-gateway/model-gateway generation-2 values introduce two new entries that violate the maku-gateway@0.66.0 chart''s JSON schema: (a) a new alias key ''mistral-nano'' under values.aliases.public, which is not a member of the chart''s enum of allowed alias names (''agent-default'',''tier-light'',''tier-standard'',''tier-frontier'',''kimi-frontier'',''mistral-standard'',''mistral-light'',''gemini-standard'',''gemini-light'',''deepseek-standard'',''deepseek-light''); and (b) a new modelCatalog.prices.nano entry with input:0 and output:0 (violating exclusiveMinimum:0) and missing the required ''cacheRead'' property that every other price entry (claude-*, gemini-*, glm-*, gpt-*, k3.1-pro, mistral-*) defines. Helm rejects these values before rendering, so every upgrade attempt fails with ''values don''t meet the specifications of the schema(s)''. The cause sits on the HelmRelease spec.values block (the committed chart values), specifically the newly-added ''mistral-nano'' alias and ''nano'' price object.'
resource: agent-gateway/model-gateway
tags:
    - runlore
    - incident
    - helmrelease
    - agent-gateway
timestamp: "2026-12-26T10:53:33Z"
fingerprint: 4a50f86d681e4e3b66e6acd96f85c7792bc9bcf0e49cf405752859e26cc331fa
confidence: 0.88
provenance:
    - flux Kustomization/model-gateway sync ..e85f9ac16252b95aa2a866702db96fb494faddbfe2c045d0b4a998eec40645c9 at 2026-12-26T10:47:25Z
origin: runlore
---

## Decision

- **why keep:** The HelmRelease agent-gateway/model-gateway generation-2 values introduce two new entries that violate the maku-gateway@0.66.0 chart's JSON schema: (a) a new alias key 'mistral-nano' under values.aliases.public, which is not a member of the chart's enum of allowed alias names ('agent-default','tier-light','tier-standard','tier-frontier','kimi-frontier','mistral-standard','mistral-light','gemini-standard','gemini-light','deepseek-standard','deepseek-light'); and (b) a new modelCatalog.prices.nano entry with input:0 and output:0 (violating exclusiveMinimum:0) and missing the required 'cacheRead' property that every other price entry (claude-*, gemini-*, glm-*, gpt-*, k3.1-pro, mistral-*) defines. Helm rejects these values before rendering, so every upgrade attempt fails with 'values don't meet the specifications of the schema(s)'. The cause sits on the HelmRelease spec.values block (the committed chart values), specifically the newly-added 'mistral-nano' alias and 'nano' price object.
- **confidence:** 88%
- **provenance:** flux Kustomization/model-gateway sync ..e85f9ac16252b95aa2a866702db96fb494faddbfe2c045d0b4a998eec40645c9 at 2026-12-26T10:47:25Z

## Symptom

HelmRelease model-gateway UpgradeFailed: chart 0.66.0 schema rejects new 'mistral-nano' alias and zero-cost 'nano' price entry in committed values

Affected resource: HelmRelease agent-gateway/model-gateway

## Investigate

- resource_spec HelmRelease agent-gateway/model-gateway: spec.values.aliases.public contains key 'mistral-nano: {model: nano, provider: model-lab}' — not present among the allowed enum values listed in the schema error
- resource_spec: spec.values.modelCatalog.prices.nano = {input: 0, output: 0} with NO 'cacheRead' key, while every other price entry (claude-haiku-5-5, claude-opus-5-5, claude-sonnet-5-5, gemini-4-hydrogen, gemini-4-neon, glm-5.3-flash, glm-5.4, gpt-5.3-codex, k3.1-pro, mistral-medium-2604, mistral-small-2603) defines cacheRead and uses non-zero input/output
- gitops_resource_status HelmRelease agent-gateway/model-gateway Ready=False (UpgradeFailed): 'values don't meet the specifications of the schema(s) ... at /modelCatalog/prices/nano: missing property cacheRead ... exclusiveMinimum: got 0, want 0 ... at /aliases/internal: invalid propertyName mistral-nano ... value must be one of agent-default, tier-light, tier-standard, tier-frontier, kimi-frontier, mistral-standard, mistral-light, gemini-standard, gemini-light, deepseek-standard, deepseek-light'
- controller_logs helm-controller model-gateway at 2026-12-26T10:50:35Z: 'release out-of-sync with desired state: release config values changed' → 'running upgrade action' → 257ms later Reconciler error: 'values don't meet the specifications of the schema(s)' — repeated identically across 7 retry attempts (10:50:35, 10:50:36, 10:50:38, 10:50:41, 10:50:48, 10:51:00, 10:51:24)
- HelmRelease status.failures=7, status.history shows only v1 (install, status=deployed, 2026-12-26T10:12:13Z) — no successful v2 upgrade has ever landed
- resource_spec: spec.values.providers.model-lab = {host: nano.model-lab.svc.cluster.local, port: 8000, path: /v1/chat/completions, preset: custom, tls: false, dataClasses: [public]} — a custom internal model-lab provider backing the 'nano' model
- resource_spec: spec.values.aliases.public.mistral-nano = {model: nano, provider: model-lab} — the alias the schema rejects
- Schema error enum does not include 'mistral-nano': 'value must be one of agent-default, tier-light, tier-standard, tier-frontier, kimi-frontier, mistral-standard, mistral-light, gemini-standard, gemini-light, deepseek-standard, deepseek-light' — the chart's closed enum of alias names has no slot for a nano tier
- All other price entries include cacheRead with positive input/output (e.g. mistral-small-2603: cacheRead 0.015, input 0.15, output 0.6); only 'nano' omits cacheRead and uses 0/0 — the schema's exclusiveMinimum:0 and required cacheRead are not satisfiable for a free/internal model under chart 0.66.0

## Cause

1. **The HelmRelease agent-gateway/model-gateway generation-2 values introduce two new entries that violate the maku-gateway@0.66.0 chart's JSON schema: (a) a new alias key 'mistral-nano' under values.aliases.public, which is not a member of the chart's enum of allowed alias names ('agent-default','tier-light','tier-standard','tier-frontier','kimi-frontier','mistral-standard','mistral-light','gemini-standard','gemini-light','deepseek-standard','deepseek-light'); and (b) a new modelCatalog.prices.nano entry with input:0 and output:0 (violating exclusiveMinimum:0) and missing the required 'cacheRead' property that every other price entry (claude-*, gemini-*, glm-*, gpt-*, k3.1-pro, mistral-*) defines. Helm rejects these values before rendering, so every upgrade attempt fails with 'values don't meet the specifications of the schema(s)'. The cause sits on the HelmRelease spec.values block (the committed chart values), specifically the newly-added 'mistral-nano' alias and 'nano' price object.** (88%) — change: flux Kustomization/model-gateway sync ..e85f9ac16252b95aa2a866702db96fb494faddbfe2c045d0b4a998eec40645c9 at 2026-12-26T10:47:25Z
2. **The new 'mistral-nano' public alias and 'nano' price entry map to a provider 'model-lab' (spec.values.providers.model-lab with host nano.model-lab.svc.cluster.local:8000, preset: custom, tls: false) and a model 'nano' that the maku-gateway@0.66.0 chart schema does not yet recognize — neither 'mistral-nano' is in the alias enum nor does the prices schema permit a zero-cost entry missing cacheRead. This indicates the values were written for a model/provider combination that the chart version 0.66.0 schema has not been updated to support (the schema's alias enum is closed and does not include 'mistral-nano', and the price schema requires cacheRead + positive input/output for every entry). The root cause is therefore a values/chart-version mismatch: the values declare a model the chart's schema cannot validate.** (50%)

## Resolution

- Fix the chart values committed in the HelmRelease spec.values (generation 2): either (1) remove the 'mistral-nano' alias from values.aliases.public and the 'nano' entry from values.modelCatalog.prices if the nano/model-lab model is not yet supported by chart 0.66.0's schema; OR (2) if nano must ship now, add 'mistral-nano' to the chart's alias-name enum (values.json schema) AND fix the nano price entry to include cacheRead and use input/output > 0 (e.g. a small positive value, since exclusiveMinimum:0 forbids zero). After fixing, run 'flux -n agent-gateway reconcile helmrelease model-gateway' (or push the corrected values through Git); because upgrade.remediation.retries=3 and remediateLastFailure=true are set, Flux will retry automatically once values validate, but a manual reconcile speeds recovery. No 'flux reconcile --reset' is needed — retries are not exhausted (status shows Progressing/Reconciling=True, not Stalled/RetriesExceeded). (reversible=true)
- Either bump the maku-gateway chart to a version whose schema supports the 'mistral-nano' alias and zero-cost/internal models (if such a version exists), OR keep chart 0.66.0 and remove the mistral-nano alias + nano price entry until the chart schema is updated to support a model-lab/nano tier. Coordinate with the chart maintainer: the schema needs (a) 'mistral-nano' added to the alias enum, and (b) the price schema relaxed to allow models without cacheRead (or cacheRead made optional / a default of 0) and to permit input/output >= 0 (exclusiveMinimum relaxed to minimum: 0) for internal/free models. (reversible=true)

## Unresolved

- Whether the 'mistral-nano' alias and 'nano' model are intended to ship now (requiring a chart schema update) or were committed prematurely and should simply be removed. This is a product/chart-owner decision: the values reference a model-lab/nano provider that exists in the cluster (host nano.model-lab.svc.cluster.local) but is not yet modeled by chart 0.66.0's schema.
- What the actual Git diff for the generation-2 commit (revision e85f9ac) contains beyond what the live HelmRelease spec shows — what_changed returned 'no GitOps object matched namespace agent-gateway' for the owning Kustomization, so I could not read the raw diff. The live spec.values confirms the offending fields are present, but the commit may also touch other files (e.g. the chart's values.schema.json in a sibling path) that I could not inspect.

## Citations

[1] flux Kustomization/model-gateway sync ..e85f9ac16252b95aa2a866702db96fb494faddbfe2c045d0b4a998eec40645c9 at 2026-12-26T10:47:25Z


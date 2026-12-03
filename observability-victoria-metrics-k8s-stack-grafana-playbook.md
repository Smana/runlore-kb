---
type: Playbook
title: victoria-metrics-k8s-stack Grafana unavailable — a plugin pin not in the Grafana.com catalog crash-loops the pod and stalls the HelmRelease
description: 'Grafana (victoria-metrics-k8s-stack-grafana) pods crash-loop at startup with exit code 1 because a pinned datasource plugin version is not published in the Grafana.com catalog; the Deployment never goes Ready, Helm --wait times out, and the HelmRelease goes UpgradeFailed — most often after a Renovate bump tracked from GitHub releases that the catalog has not published yet.'
resource: observability/victoria-metrics-k8s-stack-grafana
tags: [runlore, playbook, victoriametrics, victoria-metrics-k8s-stack, grafana, helmrelease, flux, crashloop, plugin, renovate, observability]
timestamp: "2026-12-03T12:00:00Z"
---

## Symptom

- The `victoria-metrics-k8s-stack-grafana` Deployment in `observability` has no available
  replica: pods sit in **CrashLoopBackOff**, exit code 1, accumulating restarts (18 → 42
  across the documented occurrences), `ready=2/3` — the container starts, fails, restarts on
  backoff.
- Pod logs carry the plugin installer's fatal error, then the module-cascade error:

  ```
  failed to install plugin victoriametrics-logs-datasource@0.34.0:
  [plugin.versionNotFound] victoriametrics-logs-datasource v0.34.0 was not returned
  by the Grafana.com catalog
  Error: ✗ invalid service state: Failed, expected: Terminated, failure: starting
  module plugin.backgroundinstaller: invalid service state: Failed, ...
  ```

- The `observability/victoria-metrics-k8s-stack` HelmRelease goes `Ready=False /
  UpgradeFailed` on `stalled resources: Deployment/observability/victoria-metrics-k8s-stack-grafana`
  (79 failed reconciles in the observed case), and the Kustomizations
  `observability-grafana-operator` → `observability` → `agent-observability` go `Ready=False`
  on the dependency, so nothing under them applies.
- Dashboards can still be served by the old ReplicaSet while the new one crash-loops — the
  user-facing outage is partial, which makes it easy to under-rate while the GitOps tree is
  fully stalled.
- The recent change is almost always a **Renovate PR bumping one of the pinned plugins** in
  `grafana.plugins` (`victoriametrics-metrics-datasource`, `victoriametrics-logs-datasource`)
  in `observability/base/victoria-metrics-k8s-stack/vm-common-helm-values-configmap.yaml`.
- CI on that PR passed: the checks render manifests and never install the plugin, so a
  catalog-only gap is invisible until the release is applied to the cluster.

## Cause

Most likely first. Each is grounded in the sources listed at the end.

1. **The bumped plugin pin is not published in the Grafana.com catalog (the dominant cause —
   every documented occurrence).** The pins in `grafana.plugins` are tracked by Renovate from
   **GitHub releases** (`renovate: datasource=github-releases …`), but they are installed from
   the **Grafana.com catalog**, and the two publish independently: a tag can exist on GitHub
   days before (or without ever) reaching the catalog. The values file itself records 0.32.0
   (cloud-native-ref #1959) and 0.34.0 merging that way; 0.34.0 is the fault behind this gap's
   occurrences (runlore-kb issues #169, #170, #171). The chart passes `grafana.plugins`
   straight to `GF_PLUGINS_PREINSTALL_SYNC` (comma-joined, `id@version` pins), so the
   preinstall runs **synchronously at startup and fails hard**: the
   `plugin.backgroundinstaller` service fails, cascades to all dependent Grafana modules, and
   the container exits 1 on every start.
2. **A malformed pin separator.** `GF_PLUGINS_PREINSTALL_SYNC` pins use `@` (`id@version`).
   An entry written with a space (`id version`) is split into two bare plugin ids: the version
   half becomes a bogus plugin id on the same fail-hard preinstall path, while the real plugin
   installs **unpinned**. Documented in the values file's own comment block.
3. **The release stalled, not the pod.** A write to `vm-common-helm-values` landing
   mid-upgrade cancels it with `context canceled`; without an in-place retry strategy that
   cancel has left the release at `RetriesExceeded` (2026-10-28) and every dependent
   Kustomization unhealthy while Grafana itself is fine. The HelmRelease now carries
   `install`/`upgrade` `RetryOnFailure` (2m) strategies for exactly this — so check the pods
   *before* blaming the chart: healthy pods + `UpgradeFailed` is this cause, not #1.
4. **The Grafana env Secret never materialised.** Grafana's admin credentials and env come
   from the `victoria-metrics-k8s-stack-grafana-envvars` Secret, owned by an ExternalSecret
   against the `openbao-platform` ClusterSecretStore. If OpenBao is unavailable
   (`OpenBaoRaftQuorumAtRisk` fires), the Secret is not synced and pods sit in
   `CreateContainerConfigError` — a different signature from the crash-loop above: the
   container never starts at all and logs show no plugin error.

## Resolution

Diagnose first — the two signatures (crash-loop vs never-starts) point at different causes:

```bash
kubectl -n observability get deploy victoria-metrics-k8s-stack-grafana
kubectl -n observability get pods -l app.kubernetes.io/name=grafana
kubectl -n observability logs deploy/victoria-metrics-k8s-stack-grafana --previous \
  | grep -iE 'plugin|versionNotFound|invalid service state'
flux -n observability get helmrelease victoria-metrics-k8s-stack
```

**If the log shows `[plugin.versionNotFound]` (cause 1 or 2):**

1. Confirm the catalog gap with the check the values file itself prescribes (the version
   Renovate bumped must appear in the list):

   ```bash
   curl -s https://grafana.com/api/plugins/victoriametrics-logs-datasource/versions \
     | jq -r '.items[].version'
   ```

2. Fix it in Git — revert or correct the pin in
   `observability/base/victoria-metrics-k8s-stack/vm-common-helm-values-configmap.yaml`
   (`grafana.plugins`) back to the last version the catalog actually lists. That is the
   applied fix for this exact fault: cloud-native-ref PR #2779 moved
   `victoriametrics-logs-datasource` from `0.34.0` back to `0.33.1`.
3. After the merge lands, reconcile — a plain force-reconcile suffices:

   ```bash
   flux -n observability reconcile helmrelease victoria-metrics-k8s-stack --force
   ```

   Do **not** reach for `helm uninstall` or `--reset`: this HelmRelease deliberately retries
   in place (`RetryOnFailure`, 2m) because the uninstall path is destructive for this chart,
   and the pods heal on their own once the values render a published plugin version.
4. Renovate will open the same bump again. Merge it only once the catalog lists the version
   (re-run the check in step 1), or the crash-loop returns with the next apply.

**If the pods are healthy and only the HelmRelease failed (cause 3):** apply the force
reconcile above; the in-place retry strategy then recovers the release without touching a
working Grafana.

**If the pods sit in `CreateContainerConfigError` (cause 4):** fix the secret chain, not
Grafana — `kubectl -n observability get externalsecret
victoria-metrics-k8s-stack-grafana-envvars` (condition `Ready=False` points at the
`openbao-platform` store), and resolve the OpenBao fault first.

Verify after the fix:

```bash
kubectl -n observability get pods -l app.kubernetes.io/name=grafana   # Running, ready
flux -n observability get helmrelease victoria-metrics-k8s-stack      # Ready=True
kubectl get kustomization -A \
  | grep -E 'observability|agent-observability'                        # Ready=True
```

and, in the metrics the platform's availability alerts query,
`kube_deployment_status_replicas_available{namespace="observability",deployment="victoria-metrics-k8s-stack-grafana"}`
returns to `> 0`.

## Sources

- <https://github.com/Smana/cloud-native-ref/blob/main/observability/base/victoria-metrics-k8s-stack/vm-common-helm-values-configmap.yaml> — the `grafana.plugins` pins (`GF_PLUGINS_PREINSTALL_SYNC`, `@` separator), the comment documenting the GitHub-release vs Grafana-catalog publish lag (0.32.0, 0.34.0) and the catalog check command, the `grafana.image.tag: 13.1.4` pin, and `grafana.admin.existingSecret` / `envFromSecret: victoria-metrics-k8s-stack-grafana-envvars`.
- <https://github.com/Smana/cloud-native-ref/blob/main/observability/base/victoria-metrics-k8s-stack/helmrelease-vmsingle.yaml> — the HelmRelease's chart version, `valuesFrom: vm-common-helm-values`, and the `RetryOnFailure` install/upgrade strategies with the 2026-10-28 `RetriesExceeded` note.
- <https://github.com/Smana/cloud-native-ref/blob/main/observability/base/victoria-metrics-k8s-stack/externalsecret-grafana-envvars.yaml> — Grafana's credentials ExternalSecret against the `openbao-platform` ClusterSecretStore.
- <https://github.com/Smana/cloud-native-ref/blob/main/observability/base/victoria-metrics-k8s-stack/httproute-grafana.yaml> — the `victoria-metrics-k8s-stack-grafana` Service is Grafana's exposure.
- <https://github.com/Smana/cloud-native-ref/blob/main/observability/base/victoria-metrics-k8s-stack/vmrules/openbao.yaml> — OpenBao raft-quorum alerts backing cause 4.
- <https://github.com/Smana/cloud-native-ref/blob/main/observability/aws-0/vmrule-runlore-kb-seed.yaml> — the platform's deployment-availability alert shape (`absent(kube_deployment_status_replicas_available{namespace=…,deployment=…} > 0)`).
- <https://github.com/Smana/cloud-native-ref/pull/2779> — the applied remediation for this fault: revert to 0.33.1, the observed crash-loop/`UpgradeFailed`/dependency-stall evidence, "the CI checks passed because they render manifests and never install the plugin", and `flux`/`kubectl` recovery.
- <https://github.com/Smana/runlore-kb/issues/169>, <https://github.com/Smana/runlore-kb/issues/170>, <https://github.com/Smana/runlore-kb/issues/171> — the incident occurrences (data): the `plugin.backgroundinstaller` cascade, `GF_PLUGINS_PREINSTALL_SYNC` content, and the `HelmRelease UpgradeFailed` chain.
- <https://github.com/VictoriaMetrics/helm-charts/blob/master/charts/victoria-metrics-k8s-stack/Chart.yaml> — the stack chart's `grafana` subchart dependency.
- <https://github.com/grafana-community/helm-charts/blob/main/charts/grafana/templates/_pod.tpl> — `.Values.plugins` renders as the `GF_PLUGINS_PREINSTALL_SYNC` env var.
- <https://github.com/grafana-community/helm-charts/blob/main/charts/grafana/templates/_config.tpl> — the plugins list is comma-joined into that env var's ConfigMap key.
- <https://github.com/grafana/grafana/blob/main/pkg/setting/setting_plugins.go> — `id@version` pin parsing for preinstall plugins.
- <https://github.com/grafana/grafana/blob/main/pkg/services/pluginsintegration/plugininstaller/service.go> — the `plugin.backgroundinstaller` service.
- <https://github.com/grafana/grafana/blob/main/docs/sources/administration/plugin-management/plugin-install.md> — plugin installation from the Grafana.com catalog and via `plugins.preinstall`.
- Existing entries in this checkout: [[helmrelease-upgrade-failure]] (the generic HelmRelease stall diagnosis this resource rides on) and [[helmrelease-terminal-failed-exhausted-retries]] (why not to jump to uninstall/`--reset` on this stack).

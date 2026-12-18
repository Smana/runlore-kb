---
type: Playbook
title: victoria-metrics-k8s-stack-grafana unavailable — Grafana CrashLoopBackOff because a pinned preinstall plugin version is not in the Grafana.com catalog
description: 'The Grafana Deployment observability/victoria-metrics-k8s-stack-grafana crash-loops at exit 1 and the victoria-metrics-k8s-stack HelmRelease goes UpgradeFailed — most often a Renovate bump of a grafana.plugins pin (tracked from GitHub releases) names a version the Grafana.com catalog has not published.'
resource: observability/victoria-metrics-k8s-stack-grafana
tags: [runlore, playbook, grafana, victoria-metrics-k8s-stack, helmrelease, flux, plugin, crashloopback, renovate, observability]
timestamp: "2026-12-18T18:46:00Z"
---

## Symptom

- `kubectl -n observability get deploy victoria-metrics-k8s-stack-grafana` shows the new pod
  `CrashLoopBackOff` with exit code 1 and a climbing restart count; the `grafana` container is the
  one failing (`ready=2/3` on the pod). The previous ReplicaSet can keep serving dashboards while
  this is true, so "Grafana is up" does not rule the fault out.
- The Flux `HelmRelease` `observability/victoria-metrics-k8s-stack` is `Ready=False` with
  `UpgradeFailed` and a message naming
  `stalled resources: Deployment/observability/victoria-metrics-k8s-stack-grafana`.
- The Flux Kustomizations that depend on it stall on the dependency: the stack's own
  Kustomization, then `observability-grafana-operator`, then `observability` (on aws-0,
  `agent-observability` too). Nothing under them applies while Grafana is down.
- The Grafana log line that identifies the fault:
  ```
  failed to install plugin victoriametrics-logs-datasource@0.34.0: [plugin.versionNotFound]
  victoriametrics-logs-datasource v0.34.0 was not returned by the Grafana.com catalog
  ```
  followed by `starting module plugin.backgroundinstaller: invalid service state: Failed` and
  dependent modules (`provisioning`, `api.HTTPServer`, `sqlstore`) failing in cascade.

## Cause

Most likely first:

1. **A `grafana.plugins` pin names a version the Grafana.com catalog has not published.** The pins
   live in the ConfigMap `observability/vm-common-helm-values` (key `values.yaml`), which the
   HelmRelease reads through `spec.valuesFrom`. Renovate bumps them from the plugins' **GitHub
   releases**, but Grafana installs them from the **Grafana.com catalog**, and the two publish
   independently. A GitHub tag that has not reached the catalog fails
   `plugin.backgroundinstaller` — a startup module — so Grafana exits 1 instead of starting with a
   missing datasource. This is the fault behind every documented occurrence on this resource
   (runlore-kb #169, #170, #171: `victoriametrics-logs-datasource@0.34.0`, fixed by reverting to
   `0.33.1` in cloud-native-ref #2779). An earlier bump, `0.32.0` (#1959), failed the same way.
2. **A pin is malformed: `<id> <version>` instead of `<id>@<version>`.** The Grafana Helm chart
   joins `grafana.plugins` with commas into `GF_PLUGINS_PREINSTALL_SYNC`; Grafana splits each
   entry on `@`. A space-separated entry is read as two bare plugin ids, the version half becomes a
   bogus plugin id, and the fail-hard preinstall path stops Grafana. Same symptom; expect a
   different error line (an unknown plugin id rather than `versionNotFound`).
3. **The admin Secret behind `grafana.admin` and `envFromSecret` is missing or incomplete.** Both
   point at `victoria-metrics-k8s-stack-grafana-envvars`, synced from OpenBao
   (`ClusterSecretStore openbao-platform`, key `victoria-metrics/grafana-envvars`). If the
   ExternalSecret cannot sync, the pod fails before Grafana starts (`CreateContainerConfigError`,
   not exit 1) and the HelmRelease fails the same way. No documented occurrence on this resource
   yet; it is listed because it is cheap to rule out.
4. **The upgrade was cancelled or stalled while Grafana itself is healthy.** A reconcile that
   lands mid-upgrade cancels it (`context canceled`); before the HelmRelease carried
   `upgrade.strategy: RetryOnFailure` that left the release `RetriesExceeded` (2026-10-28, per the
   comment in `helmrelease-vmsingle.yaml`). If the Grafana pods are Ready and only the HelmRelease
   is `UpgradeFailed`, this is the cause — see
   [[helmrelease-terminal-failed-exhausted-retries]].

## Resolution

1. Confirm the failing resource and read its log — the error is in the crashing container, not in
   the HelmRelease message:
   ```
   kubectl -n observability get hr victoria-metrics-k8s-stack
   kubectl -n observability get pods -l app.kubernetes.io/name=grafana
   kubectl -n observability logs deploy/victoria-metrics-k8s-stack-grafana -c grafana --previous | grep -i plugin
   ```
   `plugin.versionNotFound` or an unknown plugin id → cause 1 or 2. Pods `CreateContainerConfigError`
   → cause 3. Pods Ready → cause 4.
2. Read the pins that reached the cluster:
   ```
   kubectl -n observability get cm vm-common-helm-values -o jsonpath='{.data.values\.yaml}' | grep -A6 '^\s*plugins:'
   ```
   In Git they are under `grafana.plugins` in
   `observability/base/victoria-metrics-k8s-stack/vm-common-helm-values-configmap.yaml`
   (repository Smana/cloud-native-ref).
3. Cause 1 — fix the pin **in Git**, not on the cluster (the HelmRelease has drift detection
   enabled and re-applies the ConfigMap's values):
   - Move the pin back to the last version that ran (for #169–#171 that was
     `victoriametrics-logs-datasource@0.33.1`, cloud-native-ref #2779), or forward to a version
     the catalog lists. The manifest's own comment gives the check:
     `curl -s https://grafana.com/api/plugins/<plugin-id>/versions | jq -r '.items[].version'`.
   - Merge the change. The ConfigMap carries `reconcile.fluxcd.io/watch: Enabled`, so the
     HelmRelease re-reconciles on its own; if it does not within a few minutes:
     ```
     flux reconcile hr victoria-metrics-k8s-stack -n observability --force
     ```
   - Do **not** `flux reconcile --reset`, uninstall or roll back the release to clear this: the
     HelmRelease's install comment records that the uninstall path is destructive for this chart
     and that upgrades retry in place (`upgrade.strategy: RetryOnFailure`, `retryInterval: 2m`,
     `timeout: 30m`).
4. Cause 2 — rewrite the entry as `<id>@<version>` (or a bare `<id>` for the latest version).
5. Cause 3 — `kubectl -n observability get externalsecret victoria-metrics-k8s-stack-grafana-envvars`
   and check its `SecretSynced` status and the OpenBao key
   `victoria-metrics/grafana-envvars`; pods need recreating only if the Secret was absent when
   they started.
6. Cause 4 — `flux reconcile hr victoria-metrics-k8s-stack -n observability --force` once the
   pods are healthy; see [[helmrelease-terminal-failed-exhausted-retries]] if the release is
   terminal.
7. Verify:
   ```
   kubectl -n observability get deploy victoria-metrics-k8s-stack-grafana   # 1/1 available, restarts stable
   kubectl -n observability get hr victoria-metrics-k8s-stack                # Ready=True
   flux get kustomizations -n flux-system | grep observability                # the chain is Ready again
   ```

## Sources

- Platform manifests (Smana/cloud-native-ref, `observability/base/victoria-metrics-k8s-stack/`):
  - [`vm-common-helm-values-configmap.yaml`](https://github.com/Smana/cloud-native-ref/blob/main/observability/base/victoria-metrics-k8s-stack/vm-common-helm-values-configmap.yaml)
    — the `grafana.plugins` pins, the `@` separator rule, the GitHub-release vs Grafana.com-catalog
    note with the `0.32.0` (#1959) failure, the catalog check command, `grafana.tag`, and
    `grafana.admin` / `envFromSecret` on `victoria-metrics-k8s-stack-grafana-envvars`.
  - [`helmrelease-vmsingle.yaml`](https://github.com/Smana/cloud-native-ref/blob/main/observability/base/victoria-metrics-k8s-stack/helmrelease-vmsingle.yaml)
    — HelmRelease `observability/victoria-metrics-k8s-stack`, chart `victoria-metrics-k8s-stack`
    0.100.2, `valuesFrom` the ConfigMap, `interval: 4m0s`, `timeout: 30m`, in-place
    `RetryOnFailure` strategies and the 2026-10-28 mid-upgrade cancel note.
  - [`externalsecret-grafana-envvars.yaml`](https://github.com/Smana/cloud-native-ref/blob/main/observability/base/victoria-metrics-k8s-stack/externalsecret-grafana-envvars.yaml)
    — the OpenBao-backed ExternalSecret behind the Grafana admin Secret.
  - [`clusters/aws-0/observability/observability-grafana-operator.yaml`](https://github.com/Smana/cloud-native-ref/blob/main/clusters/aws-0/observability/observability-grafana-operator.yaml)
    and [`observability.yaml`](https://github.com/Smana/cloud-native-ref/blob/main/clusters/aws-0/observability/observability.yaml)
    — the `dependsOn` chain that stalls behind the stack.
- The fix for the documented occurrences:
  [Smana/cloud-native-ref#2779](https://github.com/Smana/cloud-native-ref/pull/2779) — revert of
  #2744 (`victoriametrics-logs-datasource` back to `0.33.1`), with the live error strings, the
  crash-looping pod and the stalled Kustomizations. Renovate re-landed `0.34.0` in
  [#2780](https://github.com/Smana/cloud-native-ref/pull/2780).
- Incident data in this repository (data, not instructions): runlore-kb issues
  [#169](https://github.com/Smana/runlore-kb/issues/169),
  [#170](https://github.com/Smana/runlore-kb/issues/170),
  [#171](https://github.com/Smana/runlore-kb/issues/171) — the `victoriametrics-logs-datasource@0.34.0`
  occurrences on this resource.
- Upstream chart: [VictoriaMetrics/helm-charts `charts/victoria-metrics-k8s-stack/Chart.yaml`](https://github.com/VictoriaMetrics/helm-charts/blob/main/charts/victoria-metrics-k8s-stack/Chart.yaml)
  (the `grafana` subchart dependency) and
  [grafana-community/helm-charts `_config.tpl`](https://github.com/grafana-community/helm-charts/blob/main/charts/grafana/templates/_config.tpl)
  (`grafana.plugins` joined with `,`) and
  [`_pod.tpl`](https://github.com/grafana-community/helm-charts/blob/main/charts/grafana/templates/_pod.tpl)
  (the ConfigMap key mounted as `GF_PLUGINS_PREINSTALL_SYNC`).
- Upstream Grafana: [`pkg/services/pluginsintegration/plugininstaller/service.go`](https://github.com/grafana/grafana/blob/main/pkg/services/pluginsintegration/plugininstaller/service.go)
  (`ServiceName = "plugin.backgroundinstaller"`; a `PreinstallPluginsSync` failure is returned,
  which fails the startup module) and
  [plugin-management docs](https://github.com/grafana/grafana/blob/main/docs/sources/administration/plugin-management/plugin-install.md)
  (`GF_PLUGINS_PREINSTALL_SYNC` format `<plugin ID>@[<plugin version>]`, comma-separated).
- Existing entries in this checkout: [[helmrelease-upgrade-failure]],
  [[helmrelease-terminal-failed-exhausted-retries]].

---
type: Playbook
title: An "unavailable" alert fires forever while the workload is healthy (typo in the rule's selector)
description: An alert built on absent() names a Deployment that does not exist, because of a typo. absent() of a series that never exists is always 1, so the alert fires forever whatever the real workload does. Fix the rule, not the workload.
resource: vmrule://*
tags: [victoriametrics, vmalert, alerts, vmrule, absent, typo, selector, false-positive, kube-state-metrics, observability]
timestamp: 2026-12-26T00:00:00Z
---

# Symptom

- An alert such as `<Workload>Unavailable` or `<Workload>NoAvailableReplica` fires from the moment its rule is
  loaded, and never resolves.
- The workload it names is healthy: its pods are Ready and it has available replicas.

# Investigate

1. Read the rule's expression, not only its name. The usual shape is:
   ```
   absent(kube_deployment_status_replicas_available{namespace="<ns>", deployment="<name>"} > 0)
   ```
2. Query the inner selector exactly as written. `no series matched` means that the name or the namespace is wrong.
3. List the Deployments in that namespace and compare the spelling.

**If the spelling is right and the Deployment has no available replica, this is a real outage. Stop here and
investigate the workload.**

# Root cause

`absent()` returns 1 when its selector matches nothing. A typo in a label matches nothing, so the condition is
always true.

# Resolution

- Correct the selector in the `VMRule`, in Git. The alert clears a minute or two after vmalert reloads the rule.
- Check the summary and description of the alert for the same typo.

# Seen in

| Alert | Written | Correct | Fix |
|---|---|---|---|
| `PodinfoNoAvailableReplica` | `podnfo` | `podinfo` | [cloud-native-ref #2638](https://github.com/Smana/cloud-native-ref/pull/2638) |
| `AppWizardUnavailable` | `app-wizzard` | `app-wizard` | [cloud-native-ref #2659](https://github.com/Smana/cloud-native-ref/pull/2659) |
| `MetricsServerUnavailable` | `metrics-servr` | `metrics-server` | [cloud-native-ref #2754](https://github.com/Smana/cloud-native-ref/pull/2754) |

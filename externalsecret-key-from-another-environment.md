---
type: Playbook
title: ExternalSecret "Secret does not exist" — the base manifest points at another environment's key
description: An ExternalSecret in a shared base references a secrets-manager key that exists only in one account, such as production. In every other environment the refresh fails and the application stays Degraded. Override the key in that environment's overlay.
resource: externalsecret://*
tags: [external-secrets, externalsecret, aws, secrets-manager, kustomize, overlay, argocd, flux, environment]
timestamp: 2026-06-26T14:30:00Z
---

# Symptom

- An application is synced but stays `Degraded`, or its pods wait for a Secret.
- The ExternalSecret reports, on every refresh:
  ```
  UpdateFailed: error processing spec.dataFrom[0].extract, err: Secret does not exist
  ```

# Investigate

1. Read `spec.dataFrom[].extract.key` (or `spec.data[].remoteRef.key`) on the live ExternalSecret.
2. Check whether that key exists in the account this cluster uses. A prefix that names another environment is the
   usual sign.
3. Look for an overlay patch that should have changed it.

# Root cause

The base manifest holds a key that is valid in one environment only. Failed volume mounts, pods that cannot start and
a degraded release are consequences.

# Resolution

Patch the key in the overlay of that environment:

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: <service>-database-admin-credentials
spec:
  dataFrom:
    - extract:
        key: <this-environment-prefix>/<service>/admin
```

Add the patch to the overlay's `kustomization.yaml`. The ExternalSecret then becomes `Ready=True`.

# Prevention

Render every overlay in CI, and fail when a key prefix belongs to another environment.

# Seen in

An Airflow application on a development cluster, 2026-06-26.

# [001] — CrashLoopBackOff — Missing Kubernetes Secret

**Category:** Pod Failure  
**Difficulty:** 🟡 Medium  
**Date:** 2026-12-01

---

## Symptom

Customer reported: *"Our app was working yesterday. This morning all pods are in CrashLoopBackOff and we didn't deploy anything."*

```bash
kubectl get pods -n production
```

```
NAME                          READY   STATUS             RESTARTS   AGE
api-deployment-7d9f8b-xk2p9   0/1     CrashLoopBackOff   8          22m
api-deployment-7d9f8b-mn4r1   0/1     CrashLoopBackOff   8          22m
api-deployment-7d9f8b-pq7s3   0/1     CrashLoopBackOff   7          22m
```

---

## Investigation

**Step 1 — Check previous container logs**

```bash
kubectl logs api-deployment-7d9f8b-xk2p9 -n production --previous
```

```
Error: ENOENT: no such file or directory
panic: runtime error: invalid memory address or nil pointer dereference
  Could not load config: environment variable DB_PASSWORD is not set
  exiting.
```

The app is crashing on startup because an environment variable is missing. Not a code bug — a config issue.

**Step 2 — Describe the pod to find where the env var comes from**

```bash
kubectl describe pod api-deployment-7d9f8b-xk2p9 -n production
```

```
Environment:
  DB_HOST:      db.internal.svc.cluster.local
  DB_USER:      admin
  DB_PASSWORD:  <set to the key 'password' in secret 'db-credentials'>  Optional: false

Events:
  Warning  Failed     20m   kubelet  Error: secret "db-credentials" not found
```

The pod references a Kubernetes Secret that doesn't exist in the namespace.

**Step 3 — Confirm the secret is missing**

```bash
kubectl get secret db-credentials -n production
```

```
Error from server (NotFound): secrets "db-credentials" not found
```

**Step 4 — Check other namespaces — was it accidentally deleted or created in the wrong place?**

```bash
kubectl get secret db-credentials -A
```

```
NAMESPACE   NAME             TYPE     DATA   AGE
staging     db-credentials   Opaque   2      45d
```

Found it. The secret exists in `staging` but not in `production`. Someone had rotated the secret in staging and forgotten to replicate it. The production secret was deleted during a cleanup sweep 3 days ago — it only surfaced now after a pod restart.

---

## What the Logs Showed

The app exited immediately on startup because `DB_PASSWORD` was never injected. The pod spec referenced a Secret that had been deleted from the `production` namespace. Kubernetes does not prevent a pod from being created with a reference to a non-existent secret — it only fails at mount/inject time, which is why the pod kept crashing.

---

## Root Cause

The Kubernetes Secret `db-credentials` was deleted from the `production` namespace during a manual cleanup. The pod spec still referenced it. Every restart attempt failed instantly because the environment variable could never be injected.

---

## Fix

**Option A — Recreate the secret from the existing staging values (if safe to reuse)**

```bash
# Get the base64 values from staging
kubectl get secret db-credentials -n staging -o jsonpath='{.data.password}'

# Create the secret in production
kubectl create secret generic db-credentials \
  --from-literal=password='<decoded-value>' \
  -n production
```

**Option B — Create from a secure vault or pipeline (preferred for production)**

```bash
# Example: from Azure Key Vault via CSI driver
# Ensure your SecretProviderClass is configured and sync is enabled
kubectl get secretproviderclass -n production
```

After the secret was recreated, pods recovered within 60 seconds on the next restart cycle.

---

## Prevention

- **Never manually delete secrets in production** without checking all pod specs that reference them first: `kubectl get pods -n production -o json | jq '.items[].spec.containers[].env[] | select(.valueFrom.secretKeyRef != null)'`
- **Use Azure Key Vault + CSI driver** for production secrets — the secret is sourced from Key Vault at mount time, so a namespace cleanup can't orphan it
- **Set up alerts** on `secret "X" not found` events in Azure Monitor or your SIEM
- **Tag secrets with the workloads that consume them** — a label like `app: api` makes it obvious what breaks if the secret is removed

---

## Tags

`#AKS` `#Kubernetes` `#Azure` `#PodFailure` `#Secrets` `#CrashLoopBackOff`

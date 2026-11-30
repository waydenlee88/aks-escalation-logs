# [005] — Service Has No Endpoints — Traffic Not Reaching Pods

**Category:** Networking  
**Difficulty:** 🟡 Medium  
**Date:** 2026-12-11

---

## Symptom

Customer reported: *"Our app was working fine yesterday. No deployments happened. This morning traffic just stopped. The pods look healthy but nothing gets through."*

```bash
kubectl get pods -n production
```

```
NAME                       READY   STATUS    RESTARTS   AGE
backend-5d9f7b-xmk29       1/1     Running   0          2d
backend-5d9f7b-pq4r1       1/1     Running   0          2d
backend-5d9f7b-ns8k3       1/1     Running   0          2d
```

Pods running. No restarts. But the app returns connection refused.

---

## Investigation

**Step 1 — Check the service**

```bash
kubectl get svc backend-svc -n production
```

```
NAME          TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
backend-svc   ClusterIP   10.0.154.231   <none>        8080/TCP   45d
```

Service exists. ClusterIP assigned. Ports look right.

**Step 2 — Check the endpoints — the most important step**

```bash
kubectl get endpoints backend-svc -n production
```

```
NAME          ENDPOINTS   AGE
backend-svc   <none>      45d
```

`<none>`. No endpoints. The service exists but has nothing to route traffic to. This is the problem.

**Step 3 — Why no endpoints? Compare service selector to pod labels**

```bash
# What selector does the service use?
kubectl get svc backend-svc -n production -o yaml | grep -A5 "selector:"
```

```yaml
selector:
  app: backend
  version: v2
```

```bash
# What labels do the pods actually have?
kubectl get pods -n production --show-labels
```

```
NAME                     READY   STATUS    LABELS
backend-5d9f7b-xmk29     1/1     Running   app=backend,version=v1,pod-template-hash=5d9f7b
backend-5d9f7b-pq4r1     1/1     Running   app=backend,version=v1,pod-template-hash=5d9f7b
backend-5d9f7b-ns8k3     1/1     Running   app=backend,version=v1,pod-template-hash=5d9f7b
```

The service selector requires `version: v2`. The pods have `version: v1`. Zero match. Zero endpoints.

**Step 4 — When did this change?**

```bash
kubectl describe svc backend-svc -n production | grep -i "events\|annotation"
```

Checked with the customer: a team member had manually edited the service selector to `v2` in preparation for a canary deployment that was later cancelled. The deployment spec was reverted but the service selector edit was missed.

---

## What the Logs Showed

No application errors — the pods were healthy. The break was entirely at the networking layer. The service selector was silently unmatched, which produces no warning, no error, and no event. `kubectl get endpoints` is the diagnostic that surfaces it immediately.

---

## Root Cause

A manual edit to the service's label selector (changing `version: v1` to `version: v2`) was made during canary prep and never reverted. All running pods had `version: v1` labels, so the service matched zero pods, resulting in an empty endpoint list and complete traffic blackout.

---

## Fix

**Option 1 — Revert selector to match running pods**

```bash
kubectl patch svc backend-svc -n production \
  -p '{"spec":{"selector":{"app":"backend","version":"v1"}}}'
```

Verify endpoints immediately populate:

```bash
kubectl get endpoints backend-svc -n production
```

```
NAME          ENDPOINTS                                                     AGE
backend-svc   10.244.1.14:8080,10.244.2.31:8080,10.244.3.9:8080   45d
```

**Option 2 — Remove the version label from selector entirely** (if versioned routing isn't needed)

```bash
kubectl patch svc backend-svc -n production \
  -p '{"spec":{"selector":{"app":"backend"}}}'
```

---

## Prevention

- **Never manually `kubectl edit` a service selector in production** without verifying it matches running pods immediately after
- **Validate endpoints post-deploy**: add `kubectl get endpoints <svc>` to your release checklist — it's one command and catches this instantly
- **Alert on empty endpoints**: Azure Monitor query: `KubeServiceEventTable | where Reason == "FailedToUpdateEndpoints"`
- **Use Helm or GitOps** (Flux/ArgoCD) for service changes so label selector changes are code-reviewed and tracked in git history

---

## Tags

`#AKS` `#Kubernetes` `#Azure` `#Networking` `#Service` `#Endpoints` `#LabelSelector`

# 🔌 Service Has No Endpoints — Traffic Not Reaching Pods

**Category:** Networking | **Difficulty:** 🟡 Medium

---

### 1) What You See

Pods are healthy. No restarts. But the app returns connection refused.

```bash
kubectl get pods -n production
```
```
NAME                       READY   STATUS    RESTARTS   AGE
backend-5d9f7b-xmk29       1/1     Running   0          2d
backend-5d9f7b-pq4r1       1/1     Running   0          2d
```

```bash
kubectl get svc backend-svc -n production
```
```
NAME          TYPE        CLUSTER-IP     PORT(S)    AGE
backend-svc   ClusterIP   10.0.154.231   8080/TCP   45d
```

Service exists. Pods running. Still broken.

---

### 2) What to Run

```bash
# Step 1 — check endpoints (this is the key command)
kubectl get endpoints backend-svc -n production
```
```
NAME          ENDPOINTS   AGE
backend-svc   <none>      45d
```

No endpoints. The service has nothing to route to.

```bash
# Step 2 — compare service selector vs pod labels
kubectl get svc backend-svc -n production -o yaml | grep -A5 selector
```
```yaml
selector:
  app: backend
  version: v2        ← requires v2
```

```bash
kubectl get pods -n production --show-labels
```
```
NAME                  LABELS
backend-5d9f7b-xmk29  app=backend,version=v1   ← pods are v1
```

Selector requires `v2`. Pods have `v1`. Zero match. Zero endpoints.

---

### 3) Root Cause

A team member edited the service selector to `version: v2` during canary prep. The deployment was cancelled but the selector edit was never reverted. The mismatch is silent — no warning, no event, no error. Just no traffic.

---

### Fix

```bash
# Revert selector to match running pods
kubectl patch svc backend-svc -n production \
  -p '{"spec":{"selector":{"app":"backend","version":"v1"}}}'

# Verify endpoints populate immediately
kubectl get endpoints backend-svc -n production
```
```
NAME          ENDPOINTS
backend-svc   10.244.1.14:8080,10.244.2.31:8080,10.244.3.9:8080
```

---

### Prevention

- **Always run `kubectl get endpoints <svc>` after any service change** — takes 2 seconds, catches this immediately
- Never manually `kubectl edit` a service selector in production without verifying endpoints right after
- Use GitOps (Flux/ArgoCD) so selector changes are code-reviewed before they hit the cluster

---

*Part of the [AKS Escalation Logs](https://github.com/waydenlee88/aks-escalation-logs) · @cloudwithwayden*

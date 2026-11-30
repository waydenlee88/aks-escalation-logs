# 💥 OOMKilled — Container Has No Memory Limit

**Category:** Resources | **Difficulty:** 🟡 Medium

---

### 1) What You See

```bash
kubectl get pods -n production
```
```
NAME                     READY   STATUS      RESTARTS   AGE
api-pod-7f9b4d-xk2p9     0/1     OOMKilled   14         6h
api-pod-7f9b4d-mn4r1     1/1     Running     9          6h
```

High restarts. Random timing. No pattern. Classic memory problem.

---

### 2) What to Run

```bash
# Step 1 — confirm OOMKilled and check for limits
kubectl describe pod api-pod-7f9b4d-xk2p9 -n production
```
```
Last State: Terminated
  Reason: OOMKilled
  Exit Code: 137
Limits:
  <none>
Requests:
  memory: 128Mi
```

Exit code 137 = OOMKilled. No limit set (`<none>`).

```bash
# Step 2 — see how much memory it's actually using
kubectl top pod -n production --containers
```
```
POD                      NAME   MEMORY(bytes)
api-pod-7f9b4d-mn4r1     api    891Mi
```

Request was 128Mi. Actual usage: 891Mi. 7x over — with no ceiling.

---

### 3) Root Cause

No memory limit set. App had a memory leak — usage grew from ~200Mi to ~1000Mi over several hours. With no limit, the pod consumed node memory freely until the kernel OOM killer terminated it. Node hit MemoryPressure, other pods started getting evicted.

---

### Fix

```bash
# Set limits based on observed usage (2-3x steady state)
resources:
  requests:
    memory: "512Mi"
  limits:
    memory: "1Gi"
```

```bash
kubectl set resources deployment api-deployment \
  --limits=memory=1Gi \
  --requests=memory=512Mi \
  -n production
```

With a limit set — OOMKilled becomes fast and contained. Pod restarts immediately at 1Gi instead of taking down the node.

---

### Prevention

- **Never deploy without memory limits** — set a LimitRange on the namespace to enforce a default
- Alert when memory approaches the limit: `container memory / limit > 85%`
- A pod OOMKilling with a limit set is the guardrail working. The incident is what happened before with no limit.

---

*Part of the [AKS Escalation Logs](https://github.com/waydenlee88/aks-escalation-logs) · @cloudwithwayden*

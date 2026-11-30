# 🔴 CrashLoopBackOff — Missing Secret in Production

**Category:** Runtime | **Difficulty:** 🟢 Beginner

---

### 1) What You See

```bash
kubectl get pods -n production
```
```
NAME                  READY   STATUS             RESTARTS   AGE
api-pod-7f9b4d-xk2p   0/1     CrashLoopBackOff   14         2h
```

---

### 2) What to Run

```bash
# Step 1 — read the last crash
kubectl logs <pod> --previous -n production

# Step 2 — check for missing env vars or volume mounts
kubectl describe pod <pod> -n production

# Step 3 — verify the secret exists in the right namespace
kubectl get secret -A | grep db-credentials
```

**Output that confirmed it:**
```
Error: required env DB_PASSWORD is not set
```
Secret existed in `staging`. Not in `production`.

---

### 3) Root Cause

A cleanup sweep deleted `db-credentials` from the production namespace. The app crashed on startup because the env var was empty. Kubernetes kept restarting it — exponential backoff — hence the 14 restarts.

---

### Fix

```bash
kubectl create secret generic db-credentials \
  --from-literal=password='your-password' \
  -n production
```

---

### Prevention

- Never delete secrets without running `kubectl get pods -A | grep <secret-name>` first
- Use **Azure Key Vault + CSI driver** — secrets live in Key Vault, pods mount them automatically, no manual management

---

*Part of the [AKS Escalation Logs](https://github.com/waydenlee88/aks-escalation-logs) · @cloudwithwayden*

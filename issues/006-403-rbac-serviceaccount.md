# 🔐 403 Forbidden — Pod Can't Call the Kubernetes API

**Category:** Security / RBAC | **Difficulty:** 🔴 Hard

---

### 1) What You See

```bash
kubectl logs operator-pod-7d4f9b-kx2m1 -n operators
```
```
level=error msg="Failed to list ConfigMaps"
error: configmaps is forbidden:
User "system:serviceaccount:operators:operator-sa"
cannot list resource "configmaps" in namespace "production"
```

The pod is hitting the Kubernetes API and getting 403. Not an external call — an internal one.

---

### 2) What to Run

```bash
# Step 1 — check what RBAC is bound to the ServiceAccount
kubectl get rolebindings -n operators -o wide | grep operator-sa
```
```
operator-binding   operator-role   10d   operator-sa
```

```bash
# Step 2 — what does that role actually cover?
kubectl describe role operator-role -n operators
```
```
Resources    Verbs
---------    -----
configmaps   [get list watch]   ← operators namespace only
deployments  [get list patch]
```

Role exists. But a Role is namespace-scoped — it only covers the `operators` namespace.

```bash
# Step 3 — confirm the cross-namespace gap
kubectl auth can-i list configmaps \
  --as=system:serviceaccount:operators:operator-sa \
  -n production
```
```
no
```

---

### 3) Root Cause

The operator manages resources across namespaces by design. It was given a `Role` (single namespace) instead of a `ClusterRole` (cluster-wide). After the operator was updated to work across namespaces, RBAC was never updated to match.

---

### Fix

```bash
# Option A — ClusterRole for cluster-wide access
kubectl create clusterrole operator-cluster-role \
  --verb=get,list,watch \
  --resource=configmaps

kubectl create clusterrolebinding operator-cluster-binding \
  --clusterrole=operator-cluster-role \
  --serviceaccount=operators:operator-sa

# Option B — RoleBinding in each target namespace (least privilege)
kubectl create rolebinding operator-production-binding \
  --role=operator-role \
  --serviceaccount=operators:operator-sa \
  -n production

# Verify
kubectl auth can-i list configmaps \
  --as=system:serviceaccount:operators:operator-sa \
  -n production
```
```
yes
```

---

### Prevention

- **Role = one namespace. ClusterRole = cluster-wide.** When a workload spans namespaces, it needs ClusterRole.
- Run `kubectl auth can-i` before deploying any pod that calls the Kubernetes API
- The default ServiceAccount has near-zero permissions by design — always create an explicit SA with explicit grants

---

*Part of the [AKS Escalation Logs](https://github.com/waydenlee88/aks-escalation-logs) · @cloudwithwayden*

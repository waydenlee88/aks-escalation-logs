# [006] — 403 Forbidden — Pod Can't Call Kubernetes API (RBAC / ServiceAccount)

**Category:** Security / RBAC  
**Difficulty:** 🔴 Hard  
**Date:** 2026-12-18

---

## Symptom

Customer reported: *"Our operator pod keeps failing. The app logs show 403 errors but it's trying to call an internal endpoint, not an external service."*

```bash
kubectl logs operator-pod-7d4f9b-kx2m1 -n operators
```

```
time="2026-12-18T14:22:04Z" level=error msg="Failed to list ConfigMaps"
error: configmaps is forbidden: User "system:serviceaccount:operators:operator-sa"
cannot list resource "configmaps" in API group "" in the namespace "production"
```

The pod is hitting the Kubernetes API server and getting 403 Forbidden. Not an external call — an internal one.

---

## Investigation

**Step 1 — Confirm what ServiceAccount the pod is running as**

```bash
kubectl get pod operator-pod-7d4f9b-kx2m1 -n operators -o jsonpath='{.spec.serviceAccountName}'
```

```
operator-sa
```

**Step 2 — Check what RBAC is bound to that ServiceAccount**

```bash
# Check RoleBindings in the operators namespace
kubectl get rolebindings -n operators -o wide | grep operator-sa
```

```
operator-binding   operator-role   10d   operator-sa
```

There is a RoleBinding. But which Role, and what does it cover?

**Step 3 — Inspect the Role**

```bash
kubectl describe role operator-role -n operators
```

```
Name:         operator-role
Namespace:    operators
PolicyRule:
  Resources          Non-Resource URLs  Resource Names  Verbs
  ---------          -----------------  --------------  -----
  configmaps         []                 []              [get list watch]
  deployments        []                 []              [get list patch]
```

The role grants `list configmaps` — but only in the `operators` namespace. The pod is trying to list ConfigMaps in `production`.

**Step 4 — Confirm the cross-namespace access problem**

```bash
# Simulate what the SA can do in production namespace
kubectl auth can-i list configmaps \
  --as=system:serviceaccount:operators:operator-sa \
  -n production
```

```
no
```

```bash
# Confirm it CAN do it in its own namespace
kubectl auth can-i list configmaps \
  --as=system:serviceaccount:operators:operator-sa \
  -n operators
```

```
yes
```

Role is namespace-scoped. The operator needs cross-namespace access but was given a Role instead of a ClusterRole + ClusterRoleBinding.

**Step 5 — Verify the operator actually needs production namespace access**

Checked with the customer: the operator manages deployments and config across all namespaces by design. It was recently migrated from a single-namespace setup and the RBAC was never updated.

---

## What the Logs Showed

The 403 error message from Kubernetes API server includes the exact SA, resource, verb, and namespace in its body. This is one of the most readable errors in Kubernetes — it tells you exactly what's missing. The gap was scope: a Role only covers one namespace; the operator needed cross-namespace coverage requiring a ClusterRole.

---

## Root Cause

The operator's ServiceAccount had a Role and RoleBinding scoped only to the `operators` namespace. After the operator was updated to manage resources across namespaces, no RBAC update was made. ClusterRole + ClusterRoleBinding (or multiple RoleBindings in each target namespace) is required for cross-namespace API access.

---

## Fix

**Option 1 — ClusterRole + ClusterRoleBinding (grants access cluster-wide)**

```bash
# Create a ClusterRole with the needed permissions
kubectl create clusterrole operator-cluster-role \
  --verb=get,list,watch \
  --resource=configmaps

kubectl create clusterrole operator-deploy-role \
  --verb=get,list,patch \
  --resource=deployments

# Bind both to the ServiceAccount
kubectl create clusterrolebinding operator-cluster-binding \
  --clusterrole=operator-cluster-role \
  --serviceaccount=operators:operator-sa

kubectl create clusterrolebinding operator-deploy-binding \
  --clusterrole=operator-deploy-role \
  --serviceaccount=operators:operator-sa
```

**Option 2 — RoleBinding in each target namespace (least privilege)**

```bash
# Bind the existing role in production namespace only
kubectl create rolebinding operator-production-binding \
  --role=operator-role \
  --serviceaccount=operators:operator-sa \
  -n production
```

Use Option 2 when the operator only needs access to specific namespaces and you want to maintain least-privilege.

**Verify**

```bash
kubectl auth can-i list configmaps \
  --as=system:serviceaccount:operators:operator-sa \
  -n production
```

```
yes
```

---

## Prevention

- **`kubectl auth can-i` is your RBAC debugger** — run it before deploying any operator or workload that calls the Kubernetes API
- **Role = single namespace. ClusterRole = cluster-wide.** When a workload spans namespaces, it needs ClusterRole + ClusterRoleBinding (or RoleBindings in each namespace)
- **Default ServiceAccount has near-zero permissions** — this is intentional. Any pod calling the API needs an explicit SA with explicit grants
- **Audit quarterly**: `kubectl get clusterrolebindings -o wide | grep serviceaccount` shows all SAs with cluster-wide access — trim anything that doesn't need it

---

## Tags

`#AKS` `#Kubernetes` `#Azure` `#RBAC` `#ServiceAccount` `#403` `#Security` `#ClusterRole`

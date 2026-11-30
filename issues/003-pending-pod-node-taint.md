# [003] — Pending Pod — Unmatched Node Taint

**Category:** Scheduling  
**Difficulty:** 🟢 Beginner  
**Date:** 2026-12-03

---

## Symptom

Customer reported: *"We added a new node pool for our GPU workloads. The old pods keep landing on the GPU nodes and the new GPU jobs are stuck Pending."*

```bash
kubectl get pods -n ml-jobs
```

```
NAME                  READY   STATUS    RESTARTS   AGE
gpu-job-a-5xk2p       0/1     Pending   0          15m
gpu-job-b-9mn3r       0/1     Pending   0          15m
standard-app-7rp1q    1/1     Running   0          3d
standard-app-2kx9s    1/1     Running   0          3d
```

GPU jobs pending. Standard apps running fine — but on the wrong nodes.

---

## Investigation

**Step 1 — Describe a pending pod**

```bash
kubectl describe pod gpu-job-a-5xk2p -n ml-jobs
```

```
Events:
  Warning  FailedScheduling  12m   default-scheduler
           0/5 nodes are available:
           2 node(s) had untolerated taint {gpu: "true": NoSchedule},
           3 node(s) didn't match Pod's node affinity/selector.
```

Two separate problems in one message:
1. GPU nodes have a taint — the GPU jobs don't have the matching toleration
2. GPU jobs have a node selector — the standard nodes don't match it

**Step 2 — Check the node taints**

```bash
kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints
```

```
NAME                              TAINTS
aks-gpupool-12345-vmss000000      [map[effect:NoSchedule key:gpu value:true]]
aks-gpupool-12345-vmss000001      [map[effect:NoSchedule key:gpu value:true]]
aks-nodepool-67890-vmss000000     <none>
aks-nodepool-67890-vmss000001     <none>
aks-nodepool-67890-vmss000002     <none>
```

GPU nodes have `gpu=true:NoSchedule`. Any pod without a matching toleration is rejected.

**Step 3 — Check the GPU job pod spec**

```bash
kubectl get pod gpu-job-a-5xk2p -n ml-jobs -o yaml | grep -A10 tolerations
```

```
tolerations: null
```

No tolerations defined. The GPU jobs can't land on GPU nodes.

**Step 4 — Check why standard apps are on GPU nodes (the second problem)**

```bash
kubectl get pod standard-app-7rp1q -o wide
```

```
NAME                 NODE
standard-app-7rp1q   aks-gpupool-12345-vmss000000
```

Standard apps scheduled before the taint was added. The taint only blocks new pods — it doesn't evict existing ones. Standard apps consumed the GPU node capacity, leaving no room for GPU jobs.

---

## What the Logs Showed

Two compounding issues: GPU jobs lacked tolerations to land on tainted GPU nodes, and standard apps had already filled those nodes before the taint was applied. Result: GPU jobs had nowhere valid to go.

---

## Root Cause

The GPU node pool was tainted **after** standard workloads were already running on it. Standard pods aren't evicted by adding a taint — they stay until restarted. GPU jobs were written without tolerations, so they couldn't schedule on the only nodes that matched their node selector.

---

## Fix

**Step 1 — Add the toleration to GPU job specs**

```yaml
spec:
  tolerations:
  - key: "gpu"
    operator: "Equal"
    value: "true"
    effect: "NoSchedule"
  nodeSelector:
    agentpool: gpupool
```

**Step 2 — Evict standard pods from GPU nodes so they reschedule on standard nodes**

```bash
# Cordon the GPU nodes first (stop new standard pods landing)
kubectl cordon aks-gpupool-12345-vmss000000
kubectl cordon aks-gpupool-12345-vmss000001

# Drain to evict existing pods (they'll reschedule on standard nodes)
kubectl drain aks-gpupool-12345-vmss000000 --ignore-daemonsets --delete-emptydir-data
kubectl drain aks-gpupool-12345-vmss000001 --ignore-daemonsets --delete-emptydir-data

# Uncordon after GPU jobs are scheduled
kubectl uncordon aks-gpupool-12345-vmss000000
kubectl uncordon aks-gpupool-12345-vmss000001
```

---

## Prevention

- **Apply taints at node pool creation time**, not after workloads are running: `az aks nodepool add --node-taints gpu=true:NoSchedule`
- **Always pair a taint with a toleration in the same PR** — if you add a taint to a node pool, update the workload specs that need those nodes in the same change
- **Use node affinity + taint/toleration together**: node affinity attracts the right pods, taint repels the wrong ones

---

## Tags

`#AKS` `#Kubernetes` `#Azure` `#Scheduling` `#Taints` `#Tolerations` `#NodePool`

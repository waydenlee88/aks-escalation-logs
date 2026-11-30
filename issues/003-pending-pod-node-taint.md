# ⏳ Pending — Pod Stuck, No Node Will Accept It

**Category:** Scheduling | **Difficulty:** 🟡 Medium

---

### 1) What You See

```bash
kubectl get pods -n gpu-workloads
```
```
NAME                 READY   STATUS    RESTARTS   AGE
gpu-job-7f9b-xk2p    0/1     Pending   0          18m
gpu-job-7f9b-mn4r    0/1     Pending   0          18m
```

18 minutes. No movement. No restarts — the pod never even started.

---

### 2) What to Run

```bash
# Step 1 — read the scheduler's reason
kubectl describe pod gpu-job-7f9b-xk2p -n gpu-workloads
```
```
Events:
  Warning  FailedScheduling  3m  default-scheduler
  0/4 nodes are available:
  2 node(s) had untolerated taint {gpu: "true": NoSchedule},
  2 node(s) had insufficient memory
```

```bash
# Step 2 — confirm which nodes have the taint
kubectl get nodes \
  -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints
```
```
NAME                          TAINTS
aks-gpupool-vmss000000        [map[effect:NoSchedule key:gpu value:true]]
aks-gpupool-vmss000001        [map[effect:NoSchedule key:gpu value:true]]
aks-nodepool-vmss000000       <none>
aks-nodepool-vmss000001       <none>
```

```bash
# Step 3 — check if the pod spec has a toleration
kubectl get pod gpu-job-7f9b-xk2p -o yaml | grep -A5 tolerations
```
```
tolerations: []
```

No toleration. Pod can't land on GPU nodes. Standard nodes are full.

---

### 3) Root Cause

GPU node pool was tainted **after** standard workloads were already running on it. When the GPU jobs were deployed, they had no toleration for the taint. Standard nodes were full. Result: stuck Pending with nowhere to go.

---

### Fix

```bash
# Add toleration to the GPU job spec
tolerations:
  - key: "gpu"
    operator: "Equal"
    value: "true"
    effect: "NoSchedule"
```

```bash
# Evict standard workloads from GPU nodes
kubectl cordon aks-gpupool-vmss000000
kubectl drain aks-gpupool-vmss000000 --ignore-daemonsets --delete-emptydir-data
```

---

### Prevention

- Apply taints at node pool creation time, not after:
```bash
az aks nodepool add --node-taints "gpu=true:NoSchedule"
```
- Always deploy taint + toleration together — never one without the other

---

*Part of the [AKS Escalation Logs](https://github.com/waydenlee88/aks-escalation-logs) · @cloudwithwayden*

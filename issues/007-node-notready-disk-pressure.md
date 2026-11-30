# 🖥️ Node NotReady — Disk Pressure Causing Pod Evictions

**Category:** Node Health | **Difficulty:** 🔴 Hard

---

### 1) What You See

```bash
kubectl get nodes
```
```
NAME                          STATUS     AGE
aks-nodepool-vmss000000       Ready      30d
aks-nodepool-vmss000001       NotReady   30d
aks-nodepool-vmss000002       Ready      30d
```

```bash
kubectl get events -n production --field-selector reason=Evicted
```
```
REASON    OBJECT              MESSAGE
Evicted   pod/api-pod-mn4r1   The node was low on resource: ephemeral-storage.
Evicted   pod/cache-pod-pq7s  The node was low on resource: ephemeral-storage.
```

Two nodes down. Random pods evicted across the cluster. Started at 2am.

---

### 2) What to Run

```bash
# Step 1 — read the node condition
kubectl describe node aks-nodepool-vmss000001 | grep -A8 Conditions
```
```
DiskPressure   True    KubeletHasDiskPressure
Ready          False   KubeletNotReady — disk pressure is True
```

```bash
# Step 2 — find what's consuming disk
kubectl debug node/aks-nodepool-vmss000001 -it \
  --image=mcr.microsoft.com/cbl-mariner/base/core:2.0

# Inside the debug pod:
df -h
```
```
Filesystem   Size  Used  Avail  Use%
/dev/sda1     30G   28G   1.4G   96%
```

```bash
du -sh /host/var/log/containers/* | sort -rh | head -5
```
```
4.2G   data-processor-pod_production_main-abc123.log
3.8G   data-processor-pod_production_main-def456.log
```

4.2GB single container log file. No rotation. Ran overnight.

---

### 3) Root Cause

A data processing pod had `LOG_LEVEL=DEBUG` enabled in production. Running overnight, it generated 4+ GB of container logs and filled the 30GB node OS disk. Once disk crossed the kubelet eviction threshold, pods were evicted and the node went NotReady.

---

### Fix

```bash
# Step 1 — free disk immediately
find /host/var/log/containers -name "*.log" -size +500M -delete

# Step 2 — fix the log level
kubectl set env deployment/data-processor LOG_LEVEL=INFO -n production

# Step 3 — set ephemeral storage limit to prevent recurrence
resources:
  limits:
    ephemeral-storage: "2Gi"
```

The node will auto-recover to Ready once disk pressure clears.

---

### Prevention

- **Never run DEBUG log level in production** without a log pipeline that handles volume
- **Set ephemeral storage limits** on long-running pods — same discipline as memory limits
- Alert on node disk at 70% and 85% — 96% leaves no reaction time
- `LOG_LEVEL=DEBUG` is fine in staging where jobs are short-lived. In production it's a time bomb.

---

*Part of the [AKS Escalation Logs](https://github.com/waydenlee88/aks-escalation-logs) · @cloudwithwayden*

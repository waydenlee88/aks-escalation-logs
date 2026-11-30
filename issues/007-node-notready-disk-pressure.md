# [007] — Node NotReady — Disk Pressure Causing Evictions

**Category:** Node Health  
**Difficulty:** 🔴 Hard  
**Date:** 2026-12-25

---

## Symptom

Customer reported: *"Random pods started getting evicted across the cluster. Some nodes went NotReady. We didn't change anything — this started around 2am."*

```bash
kubectl get nodes
```

```
NAME                                STATUS     ROLES   AGE   VERSION
aks-nodepool-28471-vmss000000       Ready      agent   30d   v1.29.4
aks-nodepool-28471-vmss000001       NotReady   agent   30d   v1.29.4
aks-nodepool-28471-vmss000002       Ready      agent   30d   v1.29.4
aks-nodepool-28471-vmss000003       NotReady   agent   30d   v1.29.4
```

Two nodes down. Pods being evicted across the cluster.

---

## Investigation

**Step 1 — Describe the NotReady node**

```bash
kubectl describe node aks-nodepool-28471-vmss000001
```

```
Conditions:
  Type             Status  Reason              Message
  ----             ------  ------              -------
  DiskPressure     True    KubeletHasDiskPressure   disk pressure is True
  MemoryPressure   False   KubeletHasNoDiskPressure
  PIDPressure      False   KubeletHasSufficientPID
  Ready            False   KubeletNotReady     disk pressure is True
```

DiskPressure = True. The kubelet hit its disk eviction threshold and went into pressure mode, triggering pod evictions.

**Step 2 — What's consuming disk?**

```bash
# SSH to the node or use kubectl debug
kubectl debug node/aks-nodepool-28471-vmss000001 -it --image=mcr.microsoft.com/cbl-mariner/base/core:2.0
```

```bash
# Inside the debug pod
df -h
```

```
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        30G   28G  1.4G  96% /
overlay          30G   28G  1.4G  96% /var/lib/kubelet/pods/...
```

96% disk used on root. Root disk is at 30GB (AKS default node OS disk).

**Step 3 — Find what's consuming space**

```bash
du -sh /var/log/containers/* | sort -rh | head -20
```

```
4.2G   /var/log/containers/data-processor-pod_production_main-abc123.log
3.8G   /var/log/containers/data-processor-pod_production_main-def456.log
1.1G   /var/log/containers/api-pod_production_api-ghi789.log
```

A data-processing pod was writing verbose debug logs. 4.2GB single container log file. No log rotation configured. Ran overnight and filled the disk.

**Step 4 — Confirm eviction events**

```bash
kubectl get events -n production --field-selector reason=Evicted --sort-by='.metadata.creationTimestamp'
```

```
LAST SEEN   REASON    OBJECT                          MESSAGE
2m          Evicted   pod/data-processor-7f9b-xk2p    The node was low on resource: ephemeral-storage.
2m          Evicted   pod/api-pod-5d4f-mn4r1          The node was low on resource: ephemeral-storage.
3m          Evicted   pod/cache-pod-2b8c-pq7s3        The node was low on resource: ephemeral-storage.
```

Kubelet evicted pods in priority order once disk hit the threshold (default: 10% free or 100Mi).

---

## What the Logs Showed

The data processor had `LOG_LEVEL=DEBUG` set in its environment, which was fine in staging (short-lived jobs) but catastrophic overnight in production (long-running). No ephemeral storage limit was set on the container, so it had no ceiling. The kubelet's disk pressure response was correct — the problem was the absent guardrails on log output.

---

## Root Cause

A long-running data processing pod had `LOG_LEVEL=DEBUG` enabled in production and no ephemeral storage limit set. It generated 4+ GB of container logs overnight, filling the 30GB node OS disk. Once disk usage crossed the kubelet eviction threshold, the node entered DiskPressure, pods were evicted, and the node went NotReady.

---

## Fix

**Step 1 — Immediate: free disk space**

```bash
# Clear old container logs on the node
kubectl debug node/aks-nodepool-28471-vmss000001 -it --image=mcr.microsoft.com/cbl-mariner/base/core:2.0

# Inside debug pod
find /host/var/log/containers -name "*.log" -size +500M -delete
```

**Step 2 — Remove DiskPressure taint (once disk is cleared, kubelet may auto-recover)**

```bash
# Monitor the node — kubelet should flip Ready once disk pressure clears
kubectl get node aks-nodepool-28471-vmss000001 -w
```

**Step 3 — Set ephemeral storage limit on the offending pod**

```yaml
resources:
  requests:
    ephemeral-storage: "1Gi"
  limits:
    ephemeral-storage: "2Gi"
```

**Step 4 — Fix the log level**

```bash
kubectl set env deployment/data-processor LOG_LEVEL=INFO -n production
```

**Step 5 — Increase node OS disk if needed (long-term)**

```bash
# At node pool creation or update
az aks nodepool update \
  --resource-group myRG \
  --cluster-name myAKS \
  --name nodepool1 \
  --node-osdisk-size 128
```

---

## Prevention

- **Set ephemeral storage limits** on any long-running pod that writes to disk — same discipline as memory limits
- **Never run DEBUG log level in production** without a log pipeline that handles volume (Azure Monitor, Elasticsearch, Loki)
- **Alert on node disk usage** at 70% and 85%: Azure Monitor alert on `node_filesystem_avail_bytes / node_filesystem_size_bytes < 0.15`
- **Use Azure Managed Disks for logs** instead of writing to ephemeral node storage for high-volume pipelines
- **AKS node OS disk default is 128GB on most skus** — verify your node pool isn't using a small custom size without matching workload expectations

---

## Tags

`#AKS` `#Kubernetes` `#Azure` `#NodeHealth` `#DiskPressure` `#NotReady` `#Eviction` `#EphemeralStorage`

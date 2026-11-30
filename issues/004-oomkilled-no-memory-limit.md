# [004] — OOMKilled — Container With No Memory Limit Set

**Category:** Resource  
**Difficulty:** 🟡 Medium  
**Date:** 2026-12-04

---

## Symptom

Customer reported: *"Our API pods keep dying randomly throughout the day. No pattern. Sometimes it's fine for hours, then three pods die at once."*

```bash
kubectl get pods -n production
```

```
NAME                     READY   STATUS      RESTARTS   AGE
api-pod-7f9b4d-xk2p9     0/1     OOMKilled   14         6h
api-pod-7f9b4d-mn4r1     1/1     Running     9          6h
api-pod-7f9b4d-pq7s3     0/1     OOMKilled   11         6h
```

High restart counts. Random timing. Classic memory pattern.

---

## Investigation

**Step 1 — Confirm it's OOM, not a crash**

```bash
kubectl describe pod api-pod-7f9b4d-xk2p9 -n production
```

```
Containers:
  api:
    State: Waiting
      Reason: CrashLoopBackOff
    Last State: Terminated
      Reason: OOMKilled
      Exit Code: 137
      Started: Mon, 30 Nov 2026 09:14:22 -0600
      Finished: Mon, 30 Nov 2026 09:14:51 -0600
    Ready: False
    Restart Count: 14
    Limits:
      <none>
    Requests:
      memory: 128Mi
```

Exit Code 137 = OOMKilled. No memory limit set (`<none>`). Request is 128Mi but no ceiling — the container can consume unlimited memory on the node.

**Step 2 — Check how much memory the pod is actually using**

```bash
kubectl top pod -n production --containers
```

```
POD                      NAME   CPU(cores)   MEMORY(bytes)
api-pod-7f9b4d-mn4r1     api    42m          891Mi
api-pod-7f9b4d-pq7s3     api    38m          1024Mi
```

Pods are consuming 891Mi–1024Mi. The request was 128Mi — the app was using 7x its stated request with no upper limit.

**Step 3 — Check node memory pressure**

```bash
kubectl describe node aks-nodepool-12345-vmss000002 | grep -A5 "Conditions:"
```

```
Conditions:
  MemoryPressure   True    Mon, 30 Nov 2026 09:14:00
```

Node hit MemoryPressure. The kubelet started evicting pods with the highest memory usage over their requests. With no limit set, every pod on that node was a candidate.

**Step 4 — Find if there's a memory leak pattern**

```bash
# Check memory growth over time via Azure Monitor
# Query: average memory working set by pod over 6h
# ContainerInsights: KubePodInventory | join KubeNodeInventory
```

Memory grew steadily from 200Mi → 1000Mi+ over 4–5 hours, then crashed. Repeating cycle. Classic leak.

---

## What the Logs Showed

No memory limit meant the container could grow until the node hit MemoryPressure, at which point the kubelet OOM-killed the highest consumers. With a 128Mi request and no limit, the scheduler placed too many pods on a single node — all competing for the same unguarded memory pool.

---

## Root Cause

The container had no memory limit set. The application had a memory leak that grew usage from ~200Mi to ~1000Mi over several hours. With no limit, the pod consumed node memory freely until the kernel OOM killer terminated it. No limit = no guardrail = node instability.

---

## Fix

**Step 1 — Set a memory limit based on actual observed usage**

```yaml
resources:
  requests:
    memory: "512Mi"
    cpu: "250m"
  limits:
    memory: "1Gi"
    cpu: "500m"
```

```bash
kubectl set resources deployment api-deployment \
  --limits=memory=1Gi,cpu=500m \
  --requests=memory=512Mi,cpu=250m \
  -n production
```

**Step 2 — With a limit set, OOMKilled becomes fast and contained**

The pod now restarts immediately when it hits 1Gi, rather than taking down the node. This converts a node-wide incident into a pod-level restart.

**Step 3 — Fix the leak (the real fix)**

```bash
# Enable heap profiling in the application
# Review memory allocation patterns in Azure Application Insights
# Common causes: unclosed DB connections, unbounded caches, event listener leaks
```

---

## Prevention

- **Never deploy without memory limits** — set a LimitRange on the namespace to enforce a default: `kubectl create -f limitrange.yaml`
- **Set limits at 2–3x the observed steady-state usage**, not at the request value
- **Alert on memory approaching limit** in Azure Monitor: `container_memory_working_set_bytes / container_spec_memory_limit_bytes > 0.85`
- **A pod restarting on OOMKilled with a limit set is not an incident** — it's the guardrail working. The incident is what it was doing before with no limit.

---

## Tags

`#AKS` `#Kubernetes` `#Azure` `#OOMKilled` `#Resources` `#MemoryLeak` `#NodeHealth`

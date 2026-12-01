# AKS Escalation Logs

**Real AKS troubleshooting scenarios — one per day.**

Built by [@cloudwithwayden](https://linkedin.com/in/waydenlee) — Sr AKS Escalation Engineer at Microsoft.  
Every issue here is based on patterns I see in real production escalations.

---

## What This Is

Each file in `/issues/` is a self-contained troubleshooting case:
- **Symptom** — what the customer sees
- **Investigation** — exact commands run, in order
- **What the logs showed** — real output patterns
- **Root cause** — the actual reason
- **Fix** — the solution applied
- **Prevention** — how to avoid it next time

No fluff. No "it depends." Just the signal.

---

## Issue Index

| # | Title | Category | Difficulty |
|---|-------|----------|------------|
| [001](issues/001-crashloopbackoff-missing-secret.md) | CrashLoopBackOff — Missing Kubernetes Secret | Pod Failure | 🟡 Medium |
| [002](issues/002-imagepullbackoff-acr-identity.md) | ImagePullBackOff — Kubelet Identity Missing AcrPull | Image Pull | 🟡 Medium |
| [003](issues/003-pending-pod-node-taint.md) | Pending Pod — Unmatched Node Taint | Scheduling | 🟢 Beginner |
| [004](issues/004-oomkilled-no-memory-limit.md) | OOMKilled — Container With No Memory Limit Set | Resource | 🟡 Medium |
| [005](issues/005-service-no-endpoints.md) | Service Returns 503 — Label Selector Mismatch | Networking | 🟡 Medium |
| [006](issues/006-403-rbac-serviceaccount.md) | 403 Forbidden — ServiceAccount Missing ClusterRole | RBAC | 🔴 Advanced |
| [007](issues/007-node-notready-disk-pressure.md) | Node NotReady — DiskPressure Evicting Pods | Node Health | 🔴 Advanced |

---

## Visuals

Interactive HTML guides — open in browser or embed in GitHub Pages:

- [AKS Pod States](visuals/pod-states.html) — What each pod failure state means and what to check first
- [pod-lifecycle.html](visuals/pod-lifecycle.html)  — Interactive AKS Pod Lifecycle diagram — click any state to see components, commands, and what to investigate

---

## Follow Along

New issue posted daily.  
📌 LinkedIn: [linkedin.com/in/waydenlee](https://linkedin.com/in/waydenlee)  
🐙 GitHub: [github.com/cloudwithwayden](https://github.com/cloudwithwayden)

---

> *"The status is a signal. Your job is to follow it to the source."*

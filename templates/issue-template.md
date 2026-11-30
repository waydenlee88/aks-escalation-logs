# [NNN] — [Short Title]

**Category:** Pod Failure / Networking / RBAC / Scheduling / Node Health  
**Difficulty:** 🟢 Beginner / 🟡 Medium / 🔴 Advanced  
**Date:** YYYY-MM-DD

---

## Symptom

> What the customer reported — in their words.

```
kubectl get pods -n <namespace>
```

```
NAME          READY   STATUS             RESTARTS   AGE
<pod-name>    0/1     <STATUS>           N          Xm
```

---

## Investigation

**Step 1 — Describe the pod**

```bash
kubectl describe pod <pod-name> -n <namespace>
```

```
# Paste relevant output here — Events section especially
```

**Step 2 — Check logs**

```bash
kubectl logs <pod-name> -n <namespace> --previous
```

```
# Paste relevant log output here
```

**Step 3 — [Next command]**

```bash
# command
```

```
# output
```

---

## What the Logs Showed

> Plain English: what the output revealed and why it matters.

---

## Root Cause

> One clear sentence: what actually caused this.

---

## Fix

```bash
# Exact commands applied to resolve
```

> Explain what the fix did and why it worked.

---

## Prevention

- Tip 1
- Tip 2
- Tip 3

---

## Tags

`#AKS` `#Kubernetes` `#Azure` `#<category>`

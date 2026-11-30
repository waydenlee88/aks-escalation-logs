# How to Push This Repo to GitHub

## One-time setup (run these in your terminal)

```bash
# 1. Create the repo on GitHub (do this in the browser or CLI)
# Browser: https://github.com/new
# Name it: aks-escalation-logs
# Description: Real AKS troubleshooting scenarios from Azure support escalations — @cloudwithwayden
# Set to Public. Do NOT initialize with README (you already have one).

# 2. Copy the repo files from Claude's workspace
# Claude already built everything at: /home/claude/aks-escalation-logs/

# 3. Init and push (run from the aks-escalation-logs directory)
cd /home/claude/aks-escalation-logs
git init
git add .
git commit -m "Initial commit — 7 AKS escalation scenarios

CrashLoopBackOff, ImagePullBackOff, Pending, OOMKilled,
Service no endpoints, 403 RBAC, Node NotReady disk pressure.

@cloudwithwayden"

git branch -M main
git remote add origin https://github.com/cloudwithwayden/aks-escalation-logs.git
git push -u origin main
```

## Enable GitHub Pages (optional — hosts the visual)

1. Go to repo → Settings → Pages
2. Source: Deploy from branch → `main` → `/visuals`
3. Your visual will be live at:
   `https://cloudwithwayden.github.io/aks-escalation-logs/pod-states.html`

## Daily posting workflow

```
1. Create a new issue file:
   issues/008-<short-name>.md

2. Follow the template in templates/issue-template.md

3. Add a row to the README.md issue index table

4. git add . && git commit -m "[008] Short title" && git push

5. Post on LinkedIn:
   - Screenshot of the kubectl command sequence
   - 3-5 bullet summary from the Root Cause + Fix
   - Link to the GitHub issue file
   - Tags: #AKS #Azure #Kubernetes #CloudWithWayden
```

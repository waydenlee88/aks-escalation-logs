# 🔴 ImagePullBackOff — kubelet Can't Pull from ACR

**Category:** Image | **Difficulty:** 🟡 Medium

---

### 1) What You See

```bash
kubectl get pods -n production
```
```
NAME                  READY   STATUS             RESTARTS   AGE
api-pod-5d4f9b-mn4r   0/1     ImagePullBackOff   0          4m
```

```bash
kubectl describe pod api-pod-5d4f9b-mn4r -n production
```
```
Events:
  Warning  Failed  2m  kubelet  Failed to pull image "myregistry.azurecr.io/api:v2.1":
  rpc error: code = Unknown desc = failed to pull and unpack image:
  unexpected status code 401 Unauthorized
```

---

### 2) What to Run

```bash
# Step 1 — get the kubelet managed identity
az aks show \
  --resource-group myRG \
  --name myAKS \
  --query identityProfile.kubeletidentity.objectId \
  -o tsv

# Step 2 — check if AcrPull is assigned on this ACR
az role assignment list \
  --assignee <kubelet-object-id> \
  --scope /subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.ContainerRegistry/registries/<acr-name> \
  -o table
```

**Output that confirmed it:**
```
(empty — no role assignments found)
```

New ACR. AcrPull role was never assigned to the kubelet identity.

---

### 3) Root Cause

The team spun up a new Azure Container Registry for the v2 images. The kubelet managed identity had AcrPull on the old registry — not the new one. The scheduler pulled from the new registry, kubelet had no auth, 401.

---

### Fix

```bash
ACR_ID=$(az acr show --name myregistry --query id -o tsv)

az role assignment create \
  --assignee <kubelet-object-id> \
  --role AcrPull \
  --scope $ACR_ID
```

Or use the AKS shorthand:
```bash
az aks update --attach-acr myregistry \
  --resource-group myRG \
  --name myAKS
```

---

### Prevention

- When creating a new ACR, assign AcrPull to the kubelet identity **before** deploying workloads
- Run `az role assignment list --assignee <objectId>` after any new registry to confirm scope is correct

---

*Part of the [AKS Escalation Logs](https://github.com/waydenlee88/aks-escalation-logs) · @cloudwithwayden*

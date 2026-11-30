# [002] — ImagePullBackOff — Kubelet Identity Missing AcrPull

**Category:** Image Pull  
**Difficulty:** 🟡 Medium  
**Date:** 2026-12-02

---

## Symptom

Customer reported: *"New deployment is stuck. Pods never start. We're using Azure Container Registry and this worked fine in our dev cluster."*

```bash
kubectl get pods -n apps
```

```
NAME                        READY   STATUS             RESTARTS   AGE
web-app-6b4f9d-tz8xk        0/1     ImagePullBackOff   0          8m
web-app-6b4f9d-rp2nw        0/1     ImagePullBackOff   0          8m
```

---

## Investigation

**Step 1 — Describe the pod — always start here for image pull issues**

```bash
kubectl describe pod web-app-6b4f9d-tz8xk -n apps
```

```
Events:
  Warning  Failed     6m    kubelet  Failed to pull image "myregistry.azurecr.io/web-app:v1.2.3":
                                     rpc error: code = Unknown desc = failed to pull and unpack image:
                                     failed to resolve reference "myregistry.azurecr.io/web-app:v1.2.3":
                                     unexpected status code 401 Unauthorized
  Warning  Failed     6m    kubelet  Error: ErrImagePull
  Normal   BackOff    5m    kubelet  Back-off pulling image "myregistry.azurecr.io/web-app:v1.2.3"
  Warning  Failed     5m    kubelet  Error: ImagePullBackOff
```

401 Unauthorized from ACR — authentication failure, not a missing image.

**Step 2 — Verify the image actually exists in ACR**

```bash
az acr repository show-tags --name myregistry --repository web-app --output table
```

```
Result
--------
v1.2.1
v1.2.2
v1.2.3
```

Image exists. This is purely an auth issue.

**Step 3 — Check how the cluster authenticates to ACR**

```bash
az aks show --name my-cluster --resource-group my-rg \
  --query "identityProfile.kubeletidentity.objectId" -o tsv
```

```
a1b2c3d4-e5f6-7890-abcd-ef1234567890
```

**Step 4 — Check if that identity has AcrPull on the registry**

```bash
az role assignment list \
  --assignee a1b2c3d4-e5f6-7890-abcd-ef1234567890 \
  --scope /subscriptions/<sub-id>/resourceGroups/my-rg/providers/Microsoft.ContainerRegistry/registries/myregistry \
  --output table
```

```
(empty — no results)
```

No role assignment. The kubelet identity exists but was never granted AcrPull on the new registry. The dev cluster used a different registry that already had the assignment.

---

## What the Logs Showed

401 from ACR always means the pulling identity — in this case the AKS kubelet managed identity — doesn't have permission on the registry. The image existed. The cluster existed. The link between them (the role assignment) was missing.

---

## Root Cause

The AKS cluster's kubelet managed identity was never granted the `AcrPull` role on `myregistry.azurecr.io`. The dev cluster used a different registry where the assignment already existed. When the new registry was created for production, the RBAC assignment was not replicated.

---

## Fix

```bash
# Get the ACR resource ID
ACR_ID=$(az acr show --name myregistry --resource-group my-rg --query id -o tsv)

# Assign AcrPull to the kubelet identity
az role assignment create \
  --assignee a1b2c3d4-e5f6-7890-abcd-ef1234567890 \
  --role AcrPull \
  --scope $ACR_ID
```

Role assignments propagate within 1–2 minutes. Pods recovered on the next pull attempt.

**Alternative — attach ACR directly to the cluster (simpler for single-registry setups)**

```bash
az aks update --name my-cluster --resource-group my-rg --attach-acr myregistry
```

---

## Prevention

- When creating a new ACR for an existing cluster, always run `az aks update --attach-acr <acr-name>` as part of the provisioning pipeline
- Use Infrastructure as Code (Bicep/Terraform) to codify the role assignment alongside the registry creation — never manual
- In Azure Policy, enforce that every ACR in a subscription requires an AcrPull assignment review before images can be pushed

---

## Tags

`#AKS` `#Kubernetes` `#Azure` `#ACR` `#ImagePullBackOff` `#ManagedIdentity` `#RBAC`

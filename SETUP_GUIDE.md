# 🚀 Kubernetes Microservices Setup Guide

This guide describes how to run the Kubernetes microservices environment locally using Docker and K3s.

## 📋 Prerequisites
- **Docker Desktop** (running on Mac)
- **kubectl** (installed via brew: `brew install kubectl`)
- **k9s** (optional, for visual management: `brew install k9s`)

---

## 🛠️ Step 1: Start the Cluster
We are using **K3s** running inside Docker containers defined in `docker-compose.yaml`.

```bash
# Start the cluster (run in background)
docker-compose up -d
```

Validating that the 2 nodes (server and agent) are up:
```bash
docker ps | grep k3s
```

---

## 🔌 Step 2: Configure kubectl Connection
By default, `kubectl` tries to connect to port 6443. Our Docker setup maps port **6444**. We need to point `kubectl` to our custom config.

**Option A: Permanent Fix (Recommended)**
Add the properly generated config path to your shell profile so it works in every terminal.

```bash
# 1. Add export to your ZSH profile
echo "export KUBECONFIG=$(pwd)/k8s/kubeconfig.yaml" >> ~/.zshrc

# 2. Refresh current session
source ~/.zshrc
```

**Option B: Temporary (Current Terminal Only)**
```bash
export KUBECONFIG=$(pwd)/k8s/kubeconfig.yaml
```

**Verify Connection:**
```bash
kubectl get nodes
# Should show 'k3s-server-1' and 'k3s-agent-1'
```

---

## 📦 Step 3: Build & Import Images
Since K3s is running **inside** Docker containers, it cannot see your local machine's Docker images. You must manually move them into the cluster nodes.

**1. Create a tarball of your images:**
```bash
# Tag images if needed or just save them
docker save \
  user-service:latest \
  product-service:latest \
  order-service:latest \
  -o images.tar
```

**2. Copy to Master Node:**
```bash
docker cp images.tar k3s-server-1:/images.tar
docker exec k3s-server-1 ctr -n k8s.io images import /images.tar
```

**3. Copy to Worker Node (Vital!):**
If you don't do this, pods scheduled on the worker node will fail with `ErrImagePull`.
```bash
docker cp images.tar k3s-agent-1:/images.tar
docker exec k3s-agent-1 ctr -n k8s.io images import /images.tar
```

**4. Cleanup:**
```bash
rm images.tar
```

---

## 🚀 Step 4: Deploy Applications
Apply all Kubernetes manifests from the `k8s/` directory.

```bash
# Create Namespace
kubectl apply -f k8s/namespace.yaml

# Deploy Database & Configs
kubectl apply -f k8s/mysql-deployment.yaml
kubectl apply -f k8s/prometheus-config.yaml

# Deploy Microservices
kubectl apply -f k8s/user-service-deployment.yaml
kubectl apply -f k8s/product-service-deployment.yaml
kubectl apply -f k8s/order-service-deployment.yaml
```

---
## 📊 Step 5: Verification & Monitoring
You can use **k9s** specifically with your config:

```bash
# If you set the Global Export in Step 2, just run:
k9s

# Otherwise force the config:
KUBECONFIG=k8s/kubeconfig.yaml k9s
```

### Common Issues Troubleshooting

**1. Pods stuck in `ImagePullBackOff` / `ErrImagePull`**
- **Cause:** The node running the pod doesn't have the image.
- **Fix:** Redo **Step 3**, ensuring you copy the image to **both** `k3s-server-1` (Master) AND `k3s-agent-1` (Worker).

**2. `%CPU` / `%MEM` says `n/a` in k9s**
- **Cause:** The deployment yaml is missing `resources.requests`.
- **Fix:** Add this block to your deployment container spec:
  ```yaml
  resources:
    requests:
      cpu: "100m"
      memory: "128Mi"
  ```

**3. Pods scaling up to 2 replicas immediately**
- **Cause:** `averageUtilization` in HPA is too low (e.g., 25%).
- **Fix:** Increase target in HPA yaml to 85% or 90%.

---

## 🐙 Step 6: Argo CD
Argo CD has been installed in the `argocd` namespace.

**1. Access the UI:**
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```
Now open [https://localhost:8080](https://localhost:8080) (Accept the self-signed certificate warning).

**2. Login Credentials:**
- **Username:** `admin`
- **Password:** Retrieve it with this command:
  ```bash
  kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
  ```

**3. Deploy the Application:**
For Argo CD to see your code, it must be pushed to your Git repository.
```bash
# 1. Push your changes
git add .
git commit -m "Add Argo CD app config"
git push origin feature/branch

# 2. Create the App in Argo CD
kubectl apply -f k8s/argocd-app.yaml
```
You should now see the "microservices-app" appearing in the Argo CD UI!


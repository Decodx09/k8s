# 🐙 Argo CD Quickstart Guide

## Step 1: Install Argo CD
```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

## Step 2: Get Initial Admin Password
```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d && echo ""
```
*Username is `admin`*

## Step 3: Access the UI
Run this in a separate terminal:
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```
> Open: https://localhost:8080

## Step 4: Define the Application
Create a file `k8s/argocd-app.yaml`:
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: microservices-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/Decodx09/k8s.git
    targetRevision: feature/branch
    path: k8s
  destination:
    server: https://kubernetes.default.svc
    namespace: microservices
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
    - CreateNamespace=true
```

## Step 5: Deploy & Sync
```bash
# Push any changes to Git first
git add .
git commit -m "Update k8s configs"
git push origin feature/branch

# Apply the application manifest
kubectl apply -f k8s/argocd-app.yaml
```

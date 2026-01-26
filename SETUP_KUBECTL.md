# Kubectl Global Configuration Setup

Currently, your `kubectl` commands fail or require `--kubeconfig` because your local machine tries to connect to the default Kubernetes port (6443), but your Docker-based K3s cluster is exposing port **6444**.

We have generated a working configuration file at `k8s/kubeconfig.yaml`. To make `kubectl` work globally (in any terminal window) without typing `--kubeconfig` every time, follow these steps.

## Option 1: Current Session Only (Temporary)
Run this command in your terminal. It will work until you close the window.

```bash
export KUBECONFIG=/Users/shivansh/Desktop/Kubernetes/k8s/kubeconfig.yaml
```

## Option 2: Permanent Fix (Recommended)
Add the configuration to your shell profile so it works automatically every time you open a new terminal.

Run the following commands in your terminal:

```bash
# 1. Add the environment variable to your zsh profile
echo "export KUBECONFIG=/Users/shivansh/Desktop/Kubernetes/k8s/kubeconfig.yaml" >> ~/.zshrc

# 2. Apply the changes immediately
source ~/.zshrc
```

## Verification
Once done, you can run commands from any directory:

```bash
kubectl get nodes
kubectl get pods -n microservices
```

# ⛵ Istio Service Mesh Quickstart

## Step 0: Setup Environment (Run once)
```bash
# Add istioctl to your path (run this in your current terminal)
export PATH=$PWD/istio-1.28.3/bin:$PATH
```

## Step 1: Install Istio CLI & Components
(Skipped if you just ran the setup above)

1. Download Istio:
   ```bash
   curl -L https://istio.io/downloadIstio | sh -
   cd istio-*
   export PATH=$PWD/bin:$PATH
   ```

2. Install into Cluster:
   ```bash
   istioctl install --set profile=demo -y
   ```
   *This installs the control plane (istiod) and ingress/egress gateways.*

## Step 2: Enable Sidecar Injection
Tell Istio to automatically inject sidecar proxies into your `microservices` namespace:

```bash
kubectl label namespace microservices istio-injection=enabled
```

## Step 3: Apply Changes (Inject Proxies)
Existing pods won't get the sidecar until they are restarted. Restart your deployments:

```bash
kubectl rollout restart deployment -n microservices
```

## Step 4: Verify Mesh
Check if pods now have 2 containers (App + Istio Proxy):

```bash
kubectl get pods -n microservices
```
*You should see `2/2` in the READY column.*

## Step 5: Visualize with Kiali (Optional)
Istio comes with Kiali for visualization.

1. Install Addons (Kiali, Prometheus, Grafana for Istio):
   ```bash
   kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.24/samples/addons/kiali.yaml
   kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.24/samples/addons/prometheus.yaml
   ```
   *(Adjust version number in URL if needed, or use the local sample files if available)*

2. Open Kiali Dashboard:
   ```bash
   istioctl dashboard kiali
   ```

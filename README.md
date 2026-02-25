# Solo.io Istio Ambient Multi-Cluster Workshop — OCI / OKE

This guide walks through installing **Istio Ambient Mesh in a multi-cluster environment** on Oracle Cloud Infrastructure (OCI) using Oracle Kubernetes Engine (OKE) with Kubernetes **1.31.10**. It covers secure cross-cluster service communication, Layer 7 traffic management via Waypoints, egress control, VM integration, and the optional Gloo Management Plane.

> **Client Environment**
> - Cloud: Oracle Cloud Infrastructure (OCI)
> - Kubernetes: OKE — v1.31.10
> - Cluster size: 3-node worker pool per cluster (2 clusters)
> - Istio version: 1.29.0 (Solo distribution)
> - Gloo Operator: 0.5.0
> - Gloo Platform: 2.7.x

---

## Table of Contents

1. [Environment Setup](#1-environment-setup)
2. [Deploy Bookinfo Sample to Both Clusters](#2-deploy-bookinfo-sample-to-both-clusters)
3. [Configure Trust — Issue Intermediate Certificates](#3-configure-trust--issue-intermediate-certificates)
4. [Install Istio Using Gloo Operator](#4-install-istio-using-gloo-operator)
5. [Peer the Clusters Together](#5-peer-the-clusters-together)
6. [Enable Ambient Mode for the Bookinfo Namespace](#6-enable-ambient-mode-for-the-bookinfo-namespace)
7. [Expose Productpage Using Istio Gateway](#7-expose-productpage-using-istio-gateway)
8. [Istio Waypoints for L7 Functionality](#8-istio-waypoints-for-l7-functionality)
9. [Egress Gateway](#9-egress-gateway)
10. [Bring VMs into the Mesh](#10-bring-vms-into-the-mesh)
11. [Gloo Management Plane (Optional)](#11-gloo-management-plane-optional)

---

## Prerequisites

Before starting, ensure you have the following:

| Tool | Version | Notes |
|------|---------|-------|
| `kubectl` | ≥ 1.30 | Must be within one minor version of your cluster |
| `helm` | ≥ 3.12 | Used for Gloo Operator and Gloo Platform |
| `istioctl` | 1.29.0-solo | Download steps below |
| `meshctl` | v2.7.x | Used for Gloo Management Plane |
| OCI CLI | latest | For kubeconfig setup |

**OCI-specific requirements:**
- Two OKE clusters created in OCI (same or peered VCNs)
- Clusters must have network connectivity on ports **15008** (HBONE), **15012** (xDS TLS), and **443** — open these in your VCN Security Lists or NSGs
- Each cluster needs a LoadBalancer-capable node pool (OCI CCM handles this automatically on OKE)
- A Solo.io Enterprise license key

---

## 1. Environment Setup

### 1.1 Configure OKE Kubectl Contexts

Use the OCI CLI to generate kubeconfig entries for both clusters. Replace `<cluster-ocid>` and `<region>` with your actual values.

```bash
# Cluster 1
oci ce cluster create-kubeconfig \
  --cluster-id <cluster1-ocid> \
  --file $HOME/.kube/config \
  --region <region1> \
  --token-version 2.0.0 \
  --kube-endpoint PUBLIC_ENDPOINT

# Cluster 2
oci ce cluster create-kubeconfig \
  --cluster-id <cluster2-ocid> \
  --file $HOME/.kube/config \
  --region <region2> \
  --token-version 2.0.0 \
  --kube-endpoint PUBLIC_ENDPOINT
```

List your contexts to find the auto-generated context names:

```bash
kubectl config get-contexts
```

OCI context names typically follow this format:
```
context-<cluster-ocid>
```

### 1.2 Set Environment Variables

Update these values with your actual OCI context names and license key:

```bash
# OCI cluster kubectl contexts (from kubectl config get-contexts)
export CLUSTER1=context-<cluster1-ocid>   # UPDATE THIS
export CLUSTER2=context-<cluster2-ocid>   # UPDATE THIS

# Human-readable cluster names (used for Istio mesh topology)
export CLUSTER1_NAME=cluster1
export CLUSTER2_NAME=cluster2

# Solo.io license key
export GLOO_MESH_LICENSE_KEY=<your-license-key>   # UPDATE THIS

# Istio version
export ISTIO_VERSION=1.29.0
export ISTIO_IMAGE=${ISTIO_VERSION}-solo
export REPO=us-docker.pkg.dev/soloio-img/istio
export HELM_REPO=us-docker.pkg.dev/soloio-img/istio-helm
```

### 1.3 Download Solo's istioctl Binary

```bash
OS=$(uname | tr '[:upper:]' '[:lower:]' | sed -E 's/darwin/osx/')
ARCH=$(uname -m | sed -E 's/aarch64/arm64/; s/x86_64/amd64/; s/armv7l/armv7/')

mkdir -p ~/.istioctl/bin
curl -sSL https://storage.googleapis.com/istio-binaries-e038d180f90a/${ISTIO_VERSION}-solo/istioctl-${ISTIO_VERSION}-solo-${OS}-${ARCH}.tar.gz \
  | tar xzf - -C ~/.istioctl/bin
chmod +x ~/.istioctl/bin/istioctl

export PATH=${HOME}/.istioctl/bin:${PATH}
```

Verify:

```bash
istioctl version
```

### 1.4 Install Gateway API CRDs

Install Gateway API CRDs on both clusters before deploying Istio:

```bash
for context in ${CLUSTER1} ${CLUSTER2}; do
  kubectl --context ${context} apply -f \
    https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.4.0/standard-install.yaml
done
```

### 1.5 Verify Cluster Connectivity

```bash
for context in ${CLUSTER1} ${CLUSTER2}; do
  echo "--- Cluster: ${context} ---"
  kubectl --context ${context} get nodes -o wide
done
```

Each cluster should show 3 Ready nodes running Kubernetes v1.31.10.

---

## 2. Deploy Bookinfo Sample to Both Clusters

Deploy the Istio Bookinfo sample application to both clusters. This will be used throughout the workshop to demonstrate multi-cluster service communication.

```bash
for context in ${CLUSTER1} ${CLUSTER2}; do
  kubectl --context ${context} create ns bookinfo
  kubectl --context ${context} apply -n bookinfo \
    -f https://raw.githubusercontent.com/istio/istio/release-1.24/samples/bookinfo/platform/kube/bookinfo.yaml
  kubectl --context ${context} apply -n bookinfo \
    -f https://raw.githubusercontent.com/istio/istio/release-1.24/samples/bookinfo/platform/kube/bookinfo-versions.yaml
done
```

Verify pods are running on both clusters:

```bash
for context in ${CLUSTER1} ${CLUSTER2}; do
  echo "--- Bookinfo pods on ${context} ---"
  kubectl --context ${context} get pods -n bookinfo
done
```

---

## 3. Configure Trust — Issue Intermediate Certificates

For multi-cluster mTLS to work, both clusters must share a **common root of trust**. Each cluster gets its own intermediate CA signed by the shared root.

> **OCI Note:** These certificates are self-signed and intended for non-production/lab use. For production, use your PKI or integrate with OCI Certificates Service.

### 3.1 Download Istio for Certificate Tools

```bash
curl -L https://istio.io/downloadIstio | ISTIO_VERSION=${ISTIO_VERSION} sh -
cd istio-${ISTIO_VERSION}
```

### 3.2 Generate Root CA and Per-Cluster Intermediate Certs

```bash
mkdir -p certs
pushd certs

# Generate the shared root CA
make -f ../tools/certs/Makefile.selfsigned.mk root-ca

# Helper function to create per-cluster intermediate CA and upload as a secret
function create_cacerts_secret() {
  local context=${1:?context required}
  local cluster=${2:?cluster name required}

  make -f ../tools/certs/Makefile.selfsigned.mk ${cluster}-cacerts

  kubectl --context=${context} create ns istio-system || true
  kubectl --context=${context} create secret generic cacerts \
    -n istio-system \
    --from-file=${cluster}/ca-cert.pem \
    --from-file=${cluster}/ca-key.pem \
    --from-file=${cluster}/root-cert.pem \
    --from-file=${cluster}/cert-chain.pem
}

# Create and upload certs for both clusters
create_cacerts_secret ${CLUSTER1} ${CLUSTER1_NAME}
create_cacerts_secret ${CLUSTER2} ${CLUSTER2_NAME}

popd
```

Verify the secrets were created:

```bash
for context in ${CLUSTER1} ${CLUSTER2}; do
  kubectl --context ${context} get secret cacerts -n istio-system
done
```

---

## 4. Install Istio Using Gloo Operator

The Gloo Operator manages the full Istio lifecycle. It installs and reconciles istiod, ztunnel, and istio-cni.

### 4.1 Install the Gloo Operator on Both Clusters

```bash
for context in ${CLUSTER1} ${CLUSTER2}; do
  helm upgrade -i \
    --kube-context=${context} \
    gloo-operator \
    oci://us-docker.pkg.dev/solo-public/gloo-operator-helm/gloo-operator \
    --version 0.5.0 \
    -n gloo-mesh \
    --create-namespace \
    --set manager.env.SOLO_ISTIO_LICENSE_KEY=${GLOO_MESH_LICENSE_KEY} &
done
wait
```

Verify the operator pods are running:

```bash
for context in ${CLUSTER1} ${CLUSTER2}; do
  echo "--- Gloo Operator on ${context} ---"
  kubectl --context ${context} get pods -n gloo-mesh -l app.kubernetes.io/name=gloo-operator
done
```

### 4.2 Deploy ServiceMeshController for Each Cluster

The `ServiceMeshController` CR tells the operator what Istio version and topology to install. Each cluster gets its own unique `cluster` and `network` name for east-west routing.

**Cluster 1:**

```bash
kubectl --context=${CLUSTER1} apply -n gloo-mesh -f - <<EOF
apiVersion: operator.gloo.solo.io/v1
kind: ServiceMeshController
metadata:
  name: managed-istio
  labels:
    app.kubernetes.io/name: managed-istio
spec:
  cluster: ${CLUSTER1_NAME}
  network: ${CLUSTER1_NAME}
  dataplaneMode: Ambient
  installNamespace: istio-system
  version: ${ISTIO_VERSION}
EOF
```

**Cluster 2:**

```bash
kubectl --context=${CLUSTER2} apply -n gloo-mesh -f - <<EOF
apiVersion: operator.gloo.solo.io/v1
kind: ServiceMeshController
metadata:
  name: managed-istio
  labels:
    app.kubernetes.io/name: managed-istio
spec:
  cluster: ${CLUSTER2_NAME}
  network: ${CLUSTER2_NAME}
  dataplaneMode: Ambient
  installNamespace: istio-system
  version: ${ISTIO_VERSION}
EOF
```

Monitor the installation progress (wait for `phase: SUCCEEDED`):

```bash
for context in ${CLUSTER1} ${CLUSTER2}; do
  echo "--- ServiceMeshController status on ${context} ---"
  kubectl --context ${context} describe servicemeshcontroller managed-istio -n gloo-mesh | grep -A 20 "Conditions:"
done
```

Verify all Istio components are running:

```bash
for context in ${CLUSTER1} ${CLUSTER2}; do
  echo "--- Istio pods on ${context} ---"
  kubectl --context ${context} get pods -n istio-system
done
```

Expected pods: `istiod-*`, `ztunnel-*` (DaemonSet — one per node), `istio-cni-node-*` (DaemonSet).

---

## 5. Peer the Clusters Together

Multi-cluster ambient mesh requires an **east-west gateway** on each cluster to handle cross-cluster HBONE traffic (port 15008) and xDS TLS (port 15012).

> **OCI Networking Note:** Before peering, ensure your OCI Security Lists or NSGs allow the following inbound traffic on worker nodes and LoadBalancers:
> - TCP **15008** (HBONE — ambient data plane)
> - TCP **15012** (xDS-TLS — control plane)

### 5.1 Create the East-West Gateway Namespace

```bash
for context in ${CLUSTER1} ${CLUSTER2}; do
  kubectl --context ${context} create namespace istio-eastwest
done
```

### 5.2 Deploy East-West Gateways

```bash
for context in ${CLUSTER1} ${CLUSTER2}; do
  istioctl --context=${context} multicluster expose \
    --namespace istio-eastwest \
    --wait
done
```

> **Alternative — Manual YAML:** If you prefer declarative configuration, see the YAML manifests in [ew-gateway-cluster1.yaml](ew-gateway-cluster1.yaml) and [ew-gateway-cluster2.yaml](ew-gateway-cluster2.yaml).

Wait for the LoadBalancer IPs to be assigned (OCI provisions load balancers automatically):

```bash
for context in ${CLUSTER1} ${CLUSTER2}; do
  echo "--- East-West Gateway IP on ${context} ---"
  kubectl --context ${context} get svc -n istio-eastwest
done
```

### 5.3 Link the Clusters Bi-Directionally

```bash
istioctl multicluster link \
  --contexts=${CLUSTER1},${CLUSTER2} \
  --namespace istio-eastwest
```

### 5.4 Verify the Peering

```bash
istioctl multicluster check \
  --contexts="${CLUSTER1},${CLUSTER2}"
```

Expected output: all checks green, both clusters listed as connected with shared trust.

---

## 6. Enable Ambient Mode for the Bookinfo Namespace

Label the `bookinfo` namespace on both clusters to enroll it in the ambient mesh. Istio will handle all traffic transparently via ztunnel — no sidecars needed.

```bash
for context in ${CLUSTER1} ${CLUSTER2}; do
  kubectl --context ${context} label namespace bookinfo istio.io/dataplane-mode=ambient
done
```

### 6.1 Enable Multi-Cluster Service Discovery for Productpage

Make `productpage` a global service so it can be reached across clusters. The `solo.io/service-scope=global` label registers it with Istio's multi-cluster service registry, and the `traffic-distribution=Any` annotation allows cross-cluster load balancing.

```bash
for context in ${CLUSTER1} ${CLUSTER2}; do
  kubectl --context ${context} -n bookinfo label service productpage \
    solo.io/service-scope=global

  kubectl --context ${context} -n bookinfo annotate service productpage \
    networking.istio.io/traffic-distribution=Any
done
```

Verify mTLS is active between services using ztunnel metrics (no sidecars required):

```bash
kubectl --context=${CLUSTER1} exec -n istio-system \
  $(kubectl --context=${CLUSTER1} get pod -n istio-system -l app=ztunnel -o jsonpath='{.items[0].metadata.name}') \
  -- curl -s localhost:15020/metrics | grep ztunnel_inbound
```

---

## 7. Expose Productpage Using Istio Gateway

Deploy an ingress Gateway and HTTPRoute on Cluster 1 to expose the Bookinfo productpage to external clients.

```bash
kubectl --context=${CLUSTER1} apply -f - <<EOF
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: bookinfo-gateway
  namespace: bookinfo
spec:
  gatewayClassName: istio
  listeners:
    - name: http
      port: 80
      protocol: HTTP
      allowedRoutes:
        namespaces:
          from: Same
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: bookinfo
  namespace: bookinfo
spec:
  parentRefs:
    - name: bookinfo-gateway
  rules:
    - matches:
        - path:
            type: Exact
            value: /productpage
        - path:
            type: PathPrefix
            value: /static
        - path:
            type: Exact
            value: /login
        - path:
            type: Exact
            value: /logout
        - path:
            type: PathPrefix
            value: /api/v1/products
      backendRefs:
        - kind: Hostname
          group: networking.istio.io
          name: productpage.bookinfo.mesh.internal
          port: 9080
EOF
```

Get the external IP assigned by OCI Load Balancer:

```bash
kubectl --context=${CLUSTER1} get svc -n bookinfo bookinfo-gateway-istio \
  -o jsonpath="{.status.loadBalancer.ingress[0]['hostname','ip']}"
```

Test access:

```bash
export GATEWAY_IP=$(kubectl --context=${CLUSTER1} get svc -n bookinfo \
  bookinfo-gateway-istio \
  -o jsonpath="{.status.loadBalancer.ingress[0]['hostname','ip']}")

curl http://${GATEWAY_IP}/productpage | grep -o "<title>.*</title>"
```

Expected output: `<title>Simple Bookstore App</title>`

To observe load balancing across clusters, refresh the page multiple times and watch the **reviews** service alternate between `v1`, `v2`, and `v3` (the version differs per cluster).

---

## 8. Istio Waypoints for L7 Functionality

Istio Waypoints enable **Layer 7 traffic management** in an Ambient Mesh — providing advanced routing, authorization policies, observability, and security without sidecars. Waypoints are per-namespace Envoy proxies deployed as Gateway API resources.

### 8.1 Deploy Waypoints on Both Clusters

```bash
for context in ${CLUSTER1} ${CLUSTER2}; do
  # Deploy the waypoint proxy for the bookinfo namespace
  istioctl --context=${context} waypoint apply -n bookinfo

  # Tell ztunnel to send L7 traffic through the waypoint
  kubectl --context=${context} label ns bookinfo istio.io/use-waypoint=waypoint
done
```

Verify the waypoint pod is running:

```bash
for context in ${CLUSTER1} ${CLUSTER2}; do
  kubectl --context ${context} get pods -n bookinfo -l gateway.istio.io/managed=istio.io-mesh-controller
done
```

### 8.2 Apply Traffic Routing Policy — Pin Reviews to v1

Apply the `VirtualService` to both clusters to pin the `reviews` service to v1 only, demonstrating L7 routing control via the waypoint.

```bash
for context in ${CLUSTER1} ${CLUSTER2}; do
  kubectl --context=${context} apply -f ./reviews-v1.yaml
done
```

> See [reviews-v1.yaml](reviews-v1.yaml) for the `VirtualService` definition.

Verify: Refresh the productpage — the **Book Reviews** section should now show only black stars (v1), regardless of which cluster handles the request.

---

## 9. Egress Gateway

The egress gateway controls and secures outbound traffic from the mesh to external services. Using a waypoint-based egress gateway, you can enforce `AuthorizationPolicy` on which workloads can reach external hosts.

### 9.1 Create the Egress Gateway

```bash
kubectl --context=${CLUSTER1} create namespace istio-egress

kubectl --context=${CLUSTER1} apply -f - <<EOF
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: egress-gateway
  namespace: istio-egress
spec:
  gatewayClassName: istio-waypoint
  listeners:
    - name: mesh
      port: 15008
      protocol: HBONE
      allowedRoutes:
        namespaces:
          from: All
EOF

kubectl --context=${CLUSTER1} label ns istio-egress istio.io/use-waypoint=egress-gateway
```

### 9.2 Define the External Service — httpbin.org

```bash
kubectl --context=${CLUSTER1} apply -f - <<EOF
apiVersion: networking.istio.io/v1
kind: ServiceEntry
metadata:
  name: httpbin.org
  namespace: bookinfo
  labels:
    istio.io/use-waypoint: egress-gateway
    istio.io/use-waypoint-namespace: istio-egress
spec:
  hosts:
    - httpbin.org
  ports:
    - number: 80
      name: http
      protocol: HTTP
      targetPort: 443
  resolution: DNS
---
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: httpbin.org-tls
  namespace: bookinfo
spec:
  host: httpbin.org
  trafficPolicy:
    tls:
      mode: SIMPLE
EOF
```

### 9.3 Enforce Authorization Policy on Egress

Only the `ratings` service account is allowed to reach `httpbin.org`:

```bash
kubectl --context=${CLUSTER1} apply -f - <<EOF
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: ratings-to-httpbin
  namespace: bookinfo
spec:
  targetRefs:
    - kind: ServiceEntry
      group: networking.istio.io
      name: httpbin.org
  action: ALLOW
  rules:
    - from:
        - source:
            principals: ["cluster.local/ns/bookinfo/sa/bookinfo-ratings"]
EOF
```

### 9.4 Test Egress Connectivity

From the `ratings` pod (should succeed):

```bash
kubectl --context=${CLUSTER1} exec -it \
  $(kubectl --context=${CLUSTER1} get pod -l app=ratings -n bookinfo \
    -o jsonpath='{.items[0].metadata.name}') \
  -n bookinfo -- curl -s httpbin.org/get | jq .origin
```

From the `productpage` pod (should be denied by AuthorizationPolicy):

```bash
kubectl --context=${CLUSTER1} exec -it \
  $(kubectl --context=${CLUSTER1} get pod -l app=productpage -n bookinfo \
    -o jsonpath='{.items[0].metadata.name}') \
  -n bookinfo -- curl -sv httpbin.org/get
```

---

## 10. Bring VMs into the Mesh

Istio Ambient supports extending the mesh to virtual machines running the `ztunnel` binary. This allows OCI Compute instances to communicate securely with in-mesh workloads.

### 10.1 Create a VM Namespace and Service Account

```bash
kubectl --context=${CLUSTER1} create namespace vm1
kubectl --context=${CLUSTER1} create serviceaccount vm1 -n vm1
kubectl --context=${CLUSTER1} label namespace vm1 istio.io/dataplane-mode=ambient
```

### 10.2 Generate Bootstrap Configuration

```bash
istioctl --context=${CLUSTER1} bootstrap \
  --namespace vm1 \
  --service-account vm1
```

Copy the `BOOTSTRAP_TOKEN` from the output.

### 10.3 Set the Bootstrap Token

```bash
export BOOTSTRAP_TOKEN=<token-from-previous-command>   # UPDATE THIS
```

### 10.4 Run ztunnel on the OCI Compute VM

SSH into your OCI Compute instance and run:

```bash
# On the OCI VM — requires Docker or Podman
docker run -d \
  -e BOOTSTRAP_TOKEN=${BOOTSTRAP_TOKEN} \
  --network=host \
  us-docker.pkg.dev/gloo-mesh/istio-e038d180f90a/ztunnel:${ISTIO_VERSION}-solo-distroless
```

> **OCI Note:** Ensure the OCI Compute instance's Security List / NSG allows outbound TCP to the cluster's east-west gateway IP on port 15008 and 15012.

### 10.5 Test Connectivity from the VM

```bash
# On the VM — use the SOCKS5 proxy exposed by ztunnel
export ALL_PROXY=socks5h://127.0.0.1:15080

# Reach in-mesh services by short name (within the cluster)
curl productpage.bookinfo:9080

# Reach global multi-cluster services
curl productpage.bookinfo.mesh.internal:9080
```

---

## 11. Gloo Management Plane (Optional)

The Gloo Management Plane provides a centralized UI, topology graph, policy management, and observability across all clusters.

### 11.1 Install meshctl CLI

```bash
curl -sL https://run.solo.io/meshctl/install | GLOO_MESH_VERSION=v2.7.2 sh -
export PATH=$HOME/.gloo-mesh/bin:$PATH
meshctl version
```

### 11.2 Deploy Gloo Platform on Cluster 1 (Management Cluster)

Add the Helm repo:

```bash
helm repo add gloo-platform https://storage.googleapis.com/gloo-platform/helm-charts
helm repo update
```

Install CRDs:

```bash
helm upgrade -i gloo-platform-crds gloo-platform/gloo-platform-crds \
  -n gloo-mesh \
  --create-namespace \
  --version=2.7.1 \
  --kube-context=${CLUSTER1}
```

Install Gloo Platform using the provided values file:

```bash
helm upgrade -i gloo-platform gloo-platform/gloo-platform \
  -n gloo-mesh \
  --version 2.7.1 \
  --kube-context=${CLUSTER1} \
  --values mgmt-values.yaml \
  --set licensing.glooMeshLicenseKey=${GLOO_MESH_LICENSE_KEY}
```

Verify pods are healthy:

```bash
kubectl --context=${CLUSTER1} get pods -n gloo-mesh
meshctl check --kubecontext ${CLUSTER1}
```

### 11.3 Register Cluster 2 as a Workload Cluster

Get the telemetry gateway address from Cluster 1:

```bash
export TELEMETRY_GATEWAY_ADDRESS=$(kubectl --context=${CLUSTER1} get svc \
  -n gloo-mesh gloo-telemetry-gateway \
  -o jsonpath="{.status.loadBalancer.ingress[0]['hostname','ip']}"):4317

echo "Telemetry gateway: ${TELEMETRY_GATEWAY_ADDRESS}"
```

Register Cluster 2:

```bash
meshctl cluster register ${CLUSTER2_NAME} \
  --kubecontext ${CLUSTER1} \
  --profiles gloo-mesh-agent \
  --remote-context ${CLUSTER2} \
  --telemetry-server-address ${TELEMETRY_GATEWAY_ADDRESS}
```

### 11.4 Launch the Gloo UI

```bash
meshctl dashboard --kubecontext ${CLUSTER1}
```

Open your browser at `http://localhost:8090` to view the topology graph showing both clusters, service traffic, and mesh health.

---

## Troubleshooting

### East-West Gateway Not Getting an IP

OCI Load Balancer provisioning can take 2–5 minutes. Check the load balancer status:

```bash
kubectl --context=${CLUSTER1} describe svc -n istio-eastwest
```

If it stays in `<pending>`, verify:
1. Your node pool has the correct IAM policies for OCI CCM
2. Your VCN subnet allows load balancer creation (check subnet's `Prohibit public IP addresses` setting)

### Clusters Cannot Peer

```bash
istioctl multicluster check --contexts="${CLUSTER1},${CLUSTER2}"
```

Common causes on OCI:
- Security List rules blocking port 15008 or 15012 on the east-west LB subnet
- Different root CAs on each cluster (re-run Step 3)
- Clusters on different VCNs without VCN Peering or DRG configured

### ztunnel Pod Crashlooping

```bash
kubectl --context=${CLUSTER1} logs -n istio-system \
  $(kubectl --context=${CLUSTER1} get pod -n istio-system -l app=ztunnel \
    -o jsonpath='{.items[0].metadata.name}')
```

On OKE 1.31, ensure the node pool OS image supports the required kernel modules for HBONE. Oracle Linux 8 and Ubuntu 22.04 both work.

### Waypoint Not Processing Traffic

Verify the namespace label is set correctly:

```bash
kubectl --context=${CLUSTER1} get ns bookinfo --show-labels
```

Must include both: `istio.io/dataplane-mode=ambient` and `istio.io/use-waypoint=waypoint`

---

## Architecture Overview

```
                          OCI Region / VCN
    ┌─────────────────────────────────────────────────────────┐
    │                                                         │
    │   OKE Cluster 1 (cluster1)    OKE Cluster 2 (cluster2) │
    │   ┌───────────────────────┐   ┌───────────────────────┐ │
    │   │  istiod               │   │  istiod               │ │
    │   │  ztunnel (per node)   │◄──►  ztunnel (per node)   │ │
    │   │  istio-cni            │   │  istio-cni            │ │
    │   │                       │   │                       │ │
    │   │  [bookinfo namespace] │   │  [bookinfo namespace] │ │
    │   │   productpage         │   │   productpage         │ │
    │   │   details             │   │   details             │ │
    │   │   reviews (v1,v2,v3)  │   │   reviews (v1,v2,v3)  │ │
    │   │   ratings             │   │   ratings             │ │
    │   │                       │   │                       │ │
    │   │  [waypoint]           │   │  [waypoint]           │ │
    │   │                       │   │                       │ │
    │   │  EW Gateway ◄─────────────────────► EW Gateway   │ │
    │   │  (OCI LB, port 15008) │   │  (OCI LB, port 15008) │ │
    │   └───────────────────────┘   └───────────────────────┘ │
    │                                                         │
    │   [Optional] Gloo Mgmt Plane on Cluster 1              │
    └─────────────────────────────────────────────────────────┘
```

---

## Additional Resources

- [Solo.io Gloo Mesh Documentation](https://docs.solo.io/gloo-mesh/main/)
- [Istio Ambient Mesh Overview](https://istio.io/latest/docs/ambient/)
- [OKE — Create Cluster Kubeconfig](https://docs.oracle.com/en-us/iaas/Content/ContEng/Tasks/contengdownloadkubeconfigfile.htm)
- [OCI Security Lists — Port Rules](https://docs.oracle.com/en-us/iaas/Content/Network/Concepts/securitylists.htm)
- [Gateway API v1.4.0 Reference](https://gateway-api.sigs.k8s.io/)

# Helm-Only Installation Path — Ambient Multicluster on OCI/OKE

This is an alternative to the Gloo Operator approach in [README.md](README.md). Use this if you prefer full Helm control over the Istio installation without the Gloo Operator managing the lifecycle.

> **Environment:** OCI OKE, Kubernetes 1.31.10, Istio 1.29.0 (Solo distribution)

---

## Prerequisites

Same as the main guide. Set environment variables first:

```bash
export CLUSTER1=context-<cluster1-ocid>
export CLUSTER2=context-<cluster2-ocid>
export CLUSTER1_NAME=cluster1
export CLUSTER2_NAME=cluster2
export GLOO_MESH_LICENSE_KEY=<your-license-key>
export ISTIO_VERSION=1.29.0
export ISTIO_IMAGE=${ISTIO_VERSION}-solo
export REPO=us-docker.pkg.dev/soloio-img/istio
export HELM_REPO=us-docker.pkg.dev/soloio-img/istio-helm
```

---

## Step 1 — Gateway API CRDs

```bash
for context in ${CLUSTER1} ${CLUSTER2}; do
  kubectl --context ${context} apply -f \
    https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.4.0/standard-install.yaml
done
```

---

## Step 2 — Shared Root of Trust (same as Operator path)

Follow **Step 3** from [README.md](README.md) to generate the shared root CA and upload the `cacerts` secret to both clusters.

---

## Step 3 — Install Istio Base Chart

```bash
for context in ${CLUSTER1} ${CLUSTER2}; do
  helm upgrade --install istio-base oci://${HELM_REPO}/base \
    --namespace istio-system \
    --create-namespace \
    --kube-context ${context} \
    --version ${ISTIO_IMAGE} \
    -f - <<EOF
defaultRevision: ""
profile: ambient
EOF
done
```

---

## Step 4 — Install istiod

Install on **Cluster 1**:

```bash
helm upgrade --install istiod oci://${HELM_REPO}/istiod \
  --namespace istio-system \
  --kube-context ${CLUSTER1} \
  --version ${ISTIO_IMAGE} \
  -f - <<EOF
global:
  hub: ${REPO}
  tag: ${ISTIO_IMAGE}
  multiCluster:
    clusterName: "${CLUSTER1_NAME}"
  network: ${CLUSTER1_NAME}
meshConfig:
  accessLogFile: /dev/stdout
  defaultConfig:
    proxyMetadata:
      ISTIO_META_DNS_AUTO_ALLOCATE: "true"
      ISTIO_META_DNS_CAPTURE: "true"
pilot:
  cni:
    namespace: istio-system
    enabled: true
profile: ambient
license:
  value: ${GLOO_MESH_LICENSE_KEY}
EOF
```

Install on **Cluster 2**:

```bash
helm upgrade --install istiod oci://${HELM_REPO}/istiod \
  --namespace istio-system \
  --kube-context ${CLUSTER2} \
  --version ${ISTIO_IMAGE} \
  -f - <<EOF
global:
  hub: ${REPO}
  tag: ${ISTIO_IMAGE}
  multiCluster:
    clusterName: "${CLUSTER2_NAME}"
  network: ${CLUSTER2_NAME}
meshConfig:
  accessLogFile: /dev/stdout
  defaultConfig:
    proxyMetadata:
      ISTIO_META_DNS_AUTO_ALLOCATE: "true"
      ISTIO_META_DNS_CAPTURE: "true"
pilot:
  cni:
    namespace: istio-system
    enabled: true
profile: ambient
license:
  value: ${GLOO_MESH_LICENSE_KEY}
EOF
```

---

## Step 5 — Install istio-cni

```bash
for context in ${CLUSTER1} ${CLUSTER2}; do
  helm upgrade --install istio-cni oci://${HELM_REPO}/cni \
    --namespace istio-system \
    --kube-context ${context} \
    --version ${ISTIO_IMAGE} \
    -f - <<EOF
ambient:
  dnsCapture: true
excludeNamespaces:
  - istio-system
  - kube-system
global:
  hub: ${REPO}
  tag: ${ISTIO_IMAGE}
profile: ambient
EOF
done
```

---

## Step 6 — Install ztunnel

Install on **Cluster 1**:

```bash
helm upgrade --install ztunnel oci://${HELM_REPO}/ztunnel \
  --namespace istio-system \
  --kube-context ${CLUSTER1} \
  --version ${ISTIO_IMAGE} \
  -f - <<EOF
configValidation: true
enabled: true
env:
  L7_ENABLED: "true"
hub: ${REPO}
istioNamespace: istio-system
multiCluster:
  clusterName: ${CLUSTER1_NAME}
namespace: istio-system
network: ${CLUSTER1_NAME}
profile: ambient
tag: ${ISTIO_IMAGE}
terminationGracePeriodSeconds: 29
variant: distroless
EOF
```

Install on **Cluster 2**:

```bash
helm upgrade --install ztunnel oci://${HELM_REPO}/ztunnel \
  --namespace istio-system \
  --kube-context ${CLUSTER2} \
  --version ${ISTIO_IMAGE} \
  -f - <<EOF
configValidation: true
enabled: true
env:
  L7_ENABLED: "true"
hub: ${REPO}
istioNamespace: istio-system
multiCluster:
  clusterName: ${CLUSTER2_NAME}
namespace: istio-system
network: ${CLUSTER2_NAME}
profile: ambient
tag: ${ISTIO_IMAGE}
terminationGracePeriodSeconds: 29
variant: distroless
EOF
```

---

## Step 7 — Label istio-system Namespace with Network Topology

```bash
kubectl --context=${CLUSTER1} label namespace istio-system \
  topology.istio.io/network=${CLUSTER1_NAME} --overwrite

kubectl --context=${CLUSTER2} label namespace istio-system \
  topology.istio.io/network=${CLUSTER2_NAME} --overwrite
```

---

## Step 8 — Deploy East-West Gateways

```bash
for context in ${CLUSTER1} ${CLUSTER2}; do
  kubectl --context ${context} create namespace istio-eastwest
  istioctl --context=${context} multicluster expose \
    --namespace istio-eastwest \
    --wait
done
```

---

## Step 9 — Link Clusters

```bash
istioctl multicluster link \
  --contexts=${CLUSTER1},${CLUSTER2} \
  --namespace istio-eastwest
```

Verify:

```bash
istioctl multicluster check --contexts="${CLUSTER1},${CLUSTER2}"
```

---

## Continuing the Workshop

From this point, Steps 2 (Deploy Bookinfo), 6 (Enable Ambient), 7 (Ingress Gateway), 8 (Waypoints), 9 (Egress), 10 (VMs), and 11 (Gloo Platform) in [README.md](README.md) are **identical** to the Helm path — continue from there.

---

## Upgrading Istio with Helm

To upgrade Istio components to a new patch version:

```bash
export NEW_ISTIO_VERSION=1.29.1
export NEW_ISTIO_IMAGE=${NEW_ISTIO_VERSION}-solo

# Re-run each helm upgrade command with the new --version value
# Start with istiod, then cni, then ztunnel
```

> Unlike the Gloo Operator path, Helm upgrades are manual. Use the Gloo Operator (`README.md`) if you want automated lifecycle management.

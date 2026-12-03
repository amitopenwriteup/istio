# Istio Ambient Mode: How It Works

The page you linked describes Istio's traffic management API (VirtualService, DestinationRule, Gateway, ServiceEntry, Sidecar). It is written around **Envoy sidecars**, so some parts of it work differently in ambient mode.

---

## 1. Sidecar vs ambient

| | Sidecar mode | Ambient mode |
|---|---|---|
| Proxy location | An Envoy container in **every pod** | **No sidecars**; proxies run outside your pods |
| L4 (mTLS, TCP auth, telemetry) | Sidecar | **ztunnel** (one per node) |
| L7 (HTTP routing, retries, timeouts) | Sidecar | **Waypoint proxy** (optional, Envoy) |
| Pod restart to join mesh | Yes | **No** |
| Resource cost | Per pod | Per node, plus waypoints only where needed |

---

## 2. The two layers

```
                 NODE A                                NODE B
        ┌──────────────────────┐              ┌──────────────────────┐
        │  [productpage pod]   │              │   [reviews pod]      │
        │         │            │              │         ▲            │
        │    ┌────▼─────┐      │              │    ┌────┴─────┐      │
        │    │ ztunnel  │──────┼── HBONE ─────┼───►│ ztunnel  │      │
        │    └──────────┘      │  (mTLS :15008)    └──────────┘      │
        └──────────────────────┘              └──────────────────────┘
                 Layer 4: always on once namespace is in ambient
```

With a waypoint, L7 traffic takes an extra hop:

```
productpage → ztunnel → [WAYPOINT (Envoy)] → ztunnel → reviews
                          ▲
                          └─ HTTPRoute / retries / timeouts / L7 authz applied here
```

### ztunnel (secure overlay, L4)
- A per-node DaemonSet.
- Gives every workload an identity (SPIFFE) and **automatic mTLS** using the HBONE tunnel protocol.
- Handles L4 authorization and TCP metrics.
- Does **not** understand HTTP, so no header routing and no traffic splitting.

### Waypoint proxy (L7)
- An **optional** Envoy deployment, created through the Kubernetes Gateway API.
- Provides the features from the page you linked: weighted routing, header matching, retries, timeouts, fault injection, and L7 authorization.
- It is deployed per namespace or per service, so you pay for L7 only where you need it.

---

## 3. Hands-on example (Bookinfo)

### Step 1: Add the namespace to the ambient mesh
```bash
kubectl label namespace default istio.io/dataplane-mode=ambient
```
You get mTLS immediately, with no pod restarts.

### Step 2: Verify ztunnel sees your workloads
```bash
istioctl ztunnel-config workloads
kubectl get pods -n istio-system -l app=ztunnel
```

### Step 3: Deploy a waypoint (needed for L7 features)
```bash
istioctl waypoint apply -n default --enroll-namespace
kubectl get gateway -n default        # waypoint should show PROGRAMMED=True
```
This is equivalent to the following resource, plus labeling the namespace with `istio.io/use-waypoint=waypoint`:
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: waypoint
  namespace: default
spec:
  gatewayClassName: istio-waypoint
  listeners:
  - name: mesh
    port: 15008
    protocol: HBONE
```

### Step 4: Traffic management at the waypoint (90/10 canary)

In ambient, the recommended approach is **Gateway API `HTTPRoute`** rather than VirtualService. Instead of DestinationRule subsets, use **one Kubernetes Service per version** (`reviews-v1`, `reviews-v2`):

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: reviews
  namespace: default
spec:
  parentRefs:
  - group: ""
    kind: Service
    name: reviews
    port: 9080
  rules:
  - backendRefs:
    - name: reviews-v1
      port: 9080
      weight: 90
    - name: reviews-v2
      port: 9080
      weight: 10
```

### Step 5: Add a timeout and retries
```yaml
  rules:
  - timeouts:
      request: 10s
    retry:
      attempts: 3
    backendRefs:
    - name: reviews-v1
      port: 9080
```

### Step 6: L7 authorization at the waypoint
```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: reviews-viewer
  namespace: default
spec:
  targetRefs:
  - kind: Service
    group: ""
    name: reviews
  action: ALLOW
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/default/sa/bookinfo-productpage"]
    to:
    - operation:
        methods: ["GET"]
```

---

## 4. How the page's concepts map to ambient

| Page concept | In ambient mode |
|---|---|
| **Virtual Service** | Works when targeting a service with a waypoint. `HTTPRoute` is preferred. |
| **Destination Rule** | Load balancing and connection settings apply at the waypoint. Subsets are usually replaced by per-version Services. |
| **Gateway** (ingress/egress) | Still works. An ingress gateway can send traffic into a waypoint. |
| **Service Entry** | Still supported. Egress can use a waypoint as an egress gateway. |
| **Sidecar resource** | **Not applicable**, because there are no sidecars. |
| **Timeouts / retries / circuit breaking / fault injection** | Enforced by the **waypoint**, not ztunnel. |
| **mTLS** | Handled by **ztunnel** automatically. |

---

## 5. Key gotcha

If you apply an L7 rule (HTTPRoute, VirtualService, or L7 AuthorizationPolicy) and nothing happens, you most likely **don't have a waypoint attached** to the destination. ztunnel only sees L4, so it silently ignores L7 config.

Check it with:
```bash
kubectl get svc reviews -o jsonpath='{.metadata.labels}' | grep use-waypoint
istioctl waypoint status
```

---

## 6. When to add a waypoint

- **Only need mTLS and L4 authorization/telemetry?** ztunnel alone is enough.
- **Need HTTP routing, canaries, retries, timeouts, fault injection, or L7 authorization?** Add a waypoint for those services or namespaces.

---

## Useful links
- [Ambient overview](https://istio.io/latest/docs/ambient/overview/)
- [Configure waypoint proxies](https://istio.io/latest/docs/ambient/usage/waypoint/)
- [Manage traffic in ambient](https://istio.io/latest/docs/ambient/getting-started/manage-traffic/)
- [Ambient data plane architecture](https://istio.io/latest/docs/ambient/architecture/data-plane/)
- [Troubleshoot waypoints](https://istio.io/latest/docs/ambient/usage/troubleshoot-waypoint/)

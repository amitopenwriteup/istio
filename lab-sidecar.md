# Istio Sidecar Mode: End-to-End Lab

A hands-on lab covering installation, sidecar injection, ingress, traffic routing, resilience, security, and observability using the **Bookinfo** sample app.

**Time:** ~90 minutes  **Level:** Beginner to Intermediate  **Istio version:** 1.32.x

---

## Lab Map

| # | Module | You will learn |
|---|--------|----------------|
| 0 | Prerequisites | Tools and cluster |
| 1 | Install Istio | `istioctl`, profiles, control plane |
| 2 | Sidecar injection | Namespace label, verify `istio-proxy` |
| 3 | Deploy Bookinfo | Sample microservices |
| 4 | Ingress Gateway | `Gateway` + `VirtualService` |
| 5 | Destination rules | Subsets (versions) |
| 6 | Request routing | Header-based routing |
| 7 | Traffic shifting | Weighted canary rollout |
| 8 | Timeouts and retries | Resilience |
| 9 | Fault injection | Delay and abort |
| 10 | Circuit breaking | Connection limits, outlier detection |
| 11 | Traffic mirroring | Shadow traffic |
| 12 | Security | mTLS STRICT, AuthorizationPolicy |
| 13 | Sidecar resource | Limit proxy config scope |
| 14 | Observability | Kiali, Prometheus, Grafana, access logs |
| 15 | Troubleshooting | `istioctl` diagnostics |
| 16 | Cleanup | Remove everything |

---

## Architecture

```
                       ┌────────────────────── Control Plane ──────────────────────┐
                       │                         istiod                              │
                       │   (service discovery, config push via xDS, CA for mTLS)     │
                       └───────────────▲────────────────────────▲────────────────────┘
                                       │ xDS                    │ xDS
   Client ──► [Ingress Gateway Envoy] ─┼──► [productpage pod] ──┼──► [reviews pod] ──► [ratings pod]
                                       │    ┌──────────────┐    │    ┌──────────────┐
                                       │    │ app │ envoy  │    │    │ app │ envoy  │
                                       │    └──────────────┘    │    └──────────────┘
                                       └──────── Data Plane: every pod has an Envoy sidecar ───────
```

- **istiod** is the control plane. It pushes routing config to every Envoy.
- **Sidecar (Envoy)** is injected into each pod. All inbound and outbound traffic passes through it.
- **Ingress Gateway** is a standalone Envoy at the mesh edge.

---

## Module 0: Prerequisites

### Tools
- Docker
- `kubectl`
- `kind` (or minikube / any Kubernetes 1.30+ cluster)
- `curl`, `bash`

### Create a cluster

```bash
cat <<EOF | kind create cluster --name istio-lab --config=-
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
- role: worker
EOF

kubectl cluster-info --context kind-istio-lab
kubectl get nodes
```

Expected: 3 nodes in `Ready` state.

---

## Module 1: Install Istio

### 1.1 Download istioctl

```bash
curl -L https://istio.io/downloadIstio | ISTIO_VERSION=1.32.1 sh -
cd istio-1.32.1
export PATH=$PWD/bin:$PATH
istioctl version --remote=false
```

### 1.2 Pre-flight check

```bash
istioctl x precheck
```

### 1.3 Install with the `demo` profile

The `demo` profile enables the ingress gateway, egress gateway, and access logging. It is meant for learning, not production.

```bash
istioctl install --set profile=demo -y
```

### 1.4 Verify

```bash
kubectl get pods -n istio-system
kubectl get svc  -n istio-system
```

Expected: `istiod`, `istio-ingressgateway`, and `istio-egressgateway` pods are `Running`.

---

## Module 2: Enable Sidecar Injection

Istio uses a mutating admission webhook. Label the namespace and every new pod gets an `istio-proxy` container.

```bash
kubectl label namespace default istio-injection=enabled
kubectl get namespace -L istio-injection
```

> Existing pods are **not** modified. They must be restarted to get a sidecar.

---

## Module 3: Deploy Bookinfo

```bash
kubectl apply -f samples/bookinfo/platform/kube/bookinfo.yaml
kubectl get pods -w      # Ctrl+C once all are Running
```

Expected: every pod shows **2/2** containers (the app plus `istio-proxy`).

```bash
kubectl get pods
# NAME                              READY   STATUS
# details-v1-xxxxx                  2/2     Running
# productpage-v1-xxxxx              2/2     Running
# ratings-v1-xxxxx                  2/2     Running
# reviews-v1-xxxxx                  2/2     Running
# reviews-v2-xxxxx                  2/2     Running
# reviews-v3-xxxxx                  2/2     Running
```

### Confirm the sidecar

```bash
kubectl get pod -l app=productpage -o jsonpath='{.items[0].spec.containers[*].name}'
# productpage istio-proxy
```

### Test from inside the mesh

```bash
kubectl exec "$(kubectl get pod -l app=ratings -o jsonpath='{.items[0].metadata.name}')" \
  -c ratings -- curl -sS productpage:9080/productpage | grep -o "<title>.*</title>"
```

Expected: `<title>Simple Bookstore App</title>`

### Bookinfo versions

| Service | Versions | Behavior |
|---------|----------|----------|
| productpage | v1 | Frontend |
| details | v1 | Book details |
| reviews | v1 / v2 / v3 | v1: no stars, v2: **black** stars, v3: **red** stars |
| ratings | v1 | Star ratings |

---

## Module 4: Ingress Gateway

### 4.1 Gateway and VirtualService

```bash
cat <<EOF | kubectl apply -f -
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: bookinfo-gateway
spec:
  selector:
    istio: ingressgateway
  servers:
  - port:
      number: 80
      name: http
      protocol: HTTP
    hosts:
    - "*"
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: bookinfo
spec:
  hosts:
  - "*"
  gateways:
  - bookinfo-gateway
  http:
  - match:
    - uri:
        exact: /productpage
    - uri:
        prefix: /static
    - uri:
        exact: /login
    - uri:
        exact: /logout
    - uri:
        prefix: /api/v1/products
    route:
    - destination:
        host: productpage
        port:
          number: 9080
EOF
```

- `Gateway` configures **L4-L6** (ports, TLS) on the edge Envoy.
- `VirtualService` bound via `gateways:` configures **L7** routing.

### 4.2 Reach the app

kind has no cloud load balancer, so use a port-forward:

```bash
kubectl port-forward -n istio-system svc/istio-ingressgateway 8080:80 > /dev/null 2>&1 &
sleep 2
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/productpage
```

Expected: `200`. You can also open <http://localhost:8080/productpage> in a browser.

### 4.3 Helper functions (used throughout the lab)

```bash
# Prints which reviews version served a request: v1, v2 or v3
version() {
  out=$(curl -s "$@" http://localhost:8080/productpage)
  if   echo "$out" | grep -q 'color="red"';   then echo v3
  elif echo "$out" | grep -q 'color="black"'; then echo v2
  else echo v1; fi
}

# Count versions over N requests: dist 30   or   dist 30 -H "end-user: jason"
dist() { n=$1; shift; for i in $(seq "$n"); do version "$@"; done | sort | uniq -c; }
```

Without any rules, traffic is spread across v1, v2, and v3:

```bash
dist 30
```

---

## Module 5: Destination Rules (Subsets)

Subsets group pods by label, so a `VirtualService` can route to a specific version.

```bash
cat <<EOF | kubectl apply -f -
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: productpage
spec:
  host: productpage
  subsets:
  - name: v1
    labels:
      version: v1
---
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews
spec:
  host: reviews
  subsets:
  - name: v1
    labels:
      version: v1
  - name: v2
    labels:
      version: v2
  - name: v3
    labels:
      version: v3
---
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: ratings
spec:
  host: ratings
  subsets:
  - name: v1
    labels:
      version: v1
---
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: details
spec:
  host: details
  subsets:
  - name: v1
    labels:
      version: v1
EOF

kubectl get destinationrules
```

---

## Module 6: Request Routing

### 6.1 Send all traffic to reviews v1

```bash
cat <<EOF | kubectl apply -f -
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts:
  - reviews
  http:
  - route:
    - destination:
        host: reviews
        subset: v1
EOF

dist 20
```

Expected: `20 v1`.

### 6.2 Route by user header

User `jason` goes to **v2**, everyone else to **v1**.

```bash
cat <<EOF | kubectl apply -f -
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts:
  - reviews
  http:
  - match:
    - headers:
        end-user:
          exact: jason
    route:
    - destination:
        host: reviews
        subset: v2
  - route:
    - destination:
        host: reviews
        subset: v1
EOF

dist 10 -H "end-user: jason"    # expect: 10 v2
dist 10                         # expect: 10 v1
```

> Rules are evaluated **top to bottom**. Always end with a default route that has no match condition.

---

## Module 7: Traffic Shifting (Canary)

### 7.1 50/50 split between v1 and v3

```bash
cat <<EOF | kubectl apply -f -
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts:
  - reviews
  http:
  - route:
    - destination:
        host: reviews
        subset: v1
      weight: 50
    - destination:
        host: reviews
        subset: v3
      weight: 50
EOF

dist 40
```

Expected: roughly 20 v1 and 20 v3.

### 7.2 Complete the rollout (100% to v3)

```bash
cat <<EOF | kubectl apply -f -
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts:
  - reviews
  http:
  - route:
    - destination:
        host: reviews
        subset: v3
EOF

dist 20     # expect: 20 v3
```

---

## Module 8: Timeouts and Retries

### 8.1 Reset routing to v1

```bash
cat <<EOF | kubectl apply -f -
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts:
  - reviews
  http:
  - route:
    - destination:
        host: reviews
        subset: v1
EOF
```

### 8.2 Add a 1-second timeout to ratings

Make `ratings` slow with a 2s delay, then set a timeout shorter than the delay. The fault and the timeout are on **different** VirtualServices, because they cannot be combined on the same one.

First, make **reviews v2** the target for jason, and add a short timeout on calls from reviews to ratings:

```bash
cat <<EOF | kubectl apply -f -
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts:
  - reviews
  http:
  - match:
    - headers:
        end-user:
          exact: jason
    route:
    - destination:
        host: reviews
        subset: v2
  - route:
    - destination:
        host: reviews
        subset: v1
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: ratings
spec:
  hosts:
  - ratings
  http:
  - route:
    - destination:
        host: ratings
        subset: v1
    timeout: 1s
    retries:
      attempts: 3
      perTryTimeout: 500ms
      retryOn: 5xx,connect-failure,reset
EOF
```

### 8.3 Explanation

| Setting | Meaning |
|---------|---------|
| `timeout: 1s` | Give up on the request after 1 second overall |
| `attempts: 3` | Up to 3 retries after the first failure |
| `perTryTimeout: 500ms` | Each attempt waits at most 500ms |
| `retryOn` | Which failures trigger a retry |

> Application-level timeouts and Istio timeouts work independently. The **shorter** one wins.

---

## Module 9: Fault Injection

> Fault injection cannot be combined with `retries` or `timeout` on the **same** VirtualService. Remove the `ratings` VirtualService from Module 8 first.

```bash
kubectl delete virtualservice ratings
```

### 9.1 Abort: HTTP 500 for user jason

```bash
cat <<EOF | kubectl apply -f -
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: ratings
spec:
  hosts:
  - ratings
  http:
  - match:
    - headers:
        end-user:
          exact: jason
    fault:
      abort:
        percentage:
          value: 100
        httpStatus: 500
    route:
    - destination:
        host: ratings
        subset: v1
  - route:
    - destination:
        host: ratings
        subset: v1
EOF
```

Test in the browser:
1. Open <http://localhost:8080/productpage> and click **Sign in** (user `jason`, any password).
2. The reviews section shows **"Ratings service is currently unavailable"**.
3. Sign out. Ratings work again.

### 9.2 Delay: 2 seconds for 50% of requests

```bash
cat <<EOF | kubectl apply -f -
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: ratings
spec:
  hosts:
  - ratings
  http:
  - fault:
      delay:
        percentage:
          value: 50
        fixedDelay: 2s
    route:
    - destination:
        host: ratings
        subset: v1
EOF
```

Measure the latency:

```bash
for i in $(seq 10); do
  curl -s -o /dev/null -w "%{time_total}s\n" -H "end-user: jason" http://localhost:8080/productpage
done
```

Expected: about half the responses take 2s or more.

### 9.3 Clean up the fault

```bash
kubectl delete virtualservice ratings
```

---

## Module 10: Circuit Breaking

### 10.1 Deploy httpbin and the Fortio load client

```bash
kubectl apply -f samples/httpbin/httpbin.yaml
kubectl apply -f samples/httpbin/sample-client/fortio-deploy.yaml
kubectl wait --for=condition=ready pod -l app=httpbin --timeout=120s
kubectl wait --for=condition=ready pod -l app=fortio  --timeout=120s
```

### 10.2 Apply a circuit breaker

```bash
cat <<EOF | kubectl apply -f -
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: httpbin
spec:
  host: httpbin
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 1
      http:
        http1MaxPendingRequests: 1
        maxRequestsPerConnection: 1
    outlierDetection:
      consecutive5xxErrors: 1
      interval: 1s
      baseEjectionTime: 3m
      maxEjectionPercent: 100
EOF
```

### 10.3 Generate load

```bash
FORTIO_POD=$(kubectl get pod -l app=fortio -o jsonpath='{.items[0].metadata.name}')

# Single connection: should succeed
kubectl exec "$FORTIO_POD" -c fortio -- \
  /usr/bin/fortio load -c 1 -qps 0 -n 20 -loglevel Warning http://httpbin:8000/get

# Two concurrent connections: some requests are rejected (503)
kubectl exec "$FORTIO_POD" -c fortio -- \
  /usr/bin/fortio load -c 2 -qps 0 -n 30 -loglevel Warning http://httpbin:8000/get
```

Look at the `Code` lines in the output. With `-c 2` you should see some `Code 503`, which means the breaker tripped.

### 10.4 Inspect proxy stats

```bash
kubectl exec "$FORTIO_POD" -c istio-proxy -- \
  pilot-agent request GET stats | grep httpbin | grep pending
```

`upstream_rq_pending_overflow` shows how many requests were rejected.

---

## Module 11: Traffic Mirroring

Send live traffic to v1 and **copy** it to v2. Mirrored responses are discarded.

```bash
cat <<EOF | kubectl apply -f -
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts:
  - reviews
  http:
  - route:
    - destination:
        host: reviews
        subset: v1
      weight: 100
    mirror:
      host: reviews
      subset: v2
    mirrorPercentage:
      value: 100.0
EOF

for i in $(seq 5); do curl -s -o /dev/null http://localhost:8080/productpage; done

# Both versions saw requests
kubectl logs deploy/reviews-v1 -c istio-proxy --tail=5
kubectl logs deploy/reviews-v2 -c istio-proxy --tail=5
```

The user still sees only v1, while `reviews-v2` logs show the mirrored requests.

---

## Module 12: Security

### 12.1 Verify mTLS is active (PERMISSIVE by default)

```bash
istioctl x describe pod "$(kubectl get pod -l app=productpage -o jsonpath='{.items[0].metadata.name}')"
```

### 12.2 Enforce STRICT mTLS

```bash
cat <<EOF | kubectl apply -f -
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: default
spec:
  mtls:
    mode: STRICT
EOF
```

### 12.3 Prove it: a pod outside the mesh is blocked

```bash
kubectl create namespace legacy        # no istio-injection label
kubectl run curl -n legacy --image=curlimages/curl --restart=Never --command -- sleep 3600
kubectl wait -n legacy --for=condition=ready pod/curl --timeout=90s

kubectl exec -n legacy curl -- curl -sS -m 5 productpage.default:9080/productpage
```

Expected: `Recv failure: Connection reset by peer` (plaintext rejected).

Now try from a pod **inside** the mesh. It works:

```bash
kubectl exec deploy/ratings-v1 -c ratings -- curl -sS productpage:9080/productpage | grep -o "<title>.*</title>"
```

### 12.4 AuthorizationPolicy: deny all, then allow specifically

Deny everything in the namespace:

```bash
cat <<EOF | kubectl apply -f -
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: deny-all
  namespace: default
spec: {}
EOF

curl -s http://localhost:8080/productpage
```

Expected: `RBAC: access denied`

Allow only the real call chain:

```bash
cat <<EOF | kubectl apply -f -
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: allow-ingress-to-productpage
  namespace: default
spec:
  selector:
    matchLabels:
      app: productpage
  action: ALLOW
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/istio-system/sa/istio-ingressgateway-service-account"]
---
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: allow-productpage-to-details
  namespace: default
spec:
  selector:
    matchLabels:
      app: details
  action: ALLOW
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/default/sa/bookinfo-productpage"]
    to:
    - operation:
        methods: ["GET"]
---
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: allow-productpage-to-reviews
  namespace: default
spec:
  selector:
    matchLabels:
      app: reviews
  action: ALLOW
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/default/sa/bookinfo-productpage"]
    to:
    - operation:
        methods: ["GET"]
---
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: allow-reviews-to-ratings
  namespace: default
spec:
  selector:
    matchLabels:
      app: ratings
  action: ALLOW
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/default/sa/bookinfo-reviews"]
    to:
    - operation:
        methods: ["GET"]
EOF

sleep 5
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/productpage
```

Expected: `200`, and the page shows details, reviews, and ratings again.

### 12.5 Prove the policy is enforced

Ratings should only be reachable from `reviews`, not from `productpage`:

```bash
kubectl exec deploy/productpage-v1 -c productpage -- curl -sS -m 5 ratings:9080/ratings/1
```

Expected: `RBAC: access denied`

### 12.6 Remove the policies

```bash
kubectl delete authorizationpolicy --all -n default
```

---

## Module 13: Sidecar Resource (Limit Proxy Scope)

By default each Envoy knows about **every** service in the mesh. In large meshes this wastes memory. The `Sidecar` resource limits what each proxy loads.

```bash
# Before: count of clusters in productpage's Envoy
istioctl proxy-config clusters deploy/productpage-v1 | wc -l

cat <<EOF | kubectl apply -f -
apiVersion: networking.istio.io/v1
kind: Sidecar
metadata:
  name: default
  namespace: default
spec:
  egress:
  - hosts:
    - "./*"
    - "istio-system/*"
EOF

# After: noticeably fewer clusters
istioctl proxy-config clusters deploy/productpage-v1 | wc -l
```

Note: the `Sidecar` resource **does not exist in ambient mode**. It only applies to sidecar proxies.

---

## Module 14: Observability

### 14.1 Install the addons

```bash
kubectl apply -f samples/addons
kubectl rollout status deployment/kiali -n istio-system
```

### 14.2 Generate traffic

```bash
while true; do curl -s -o /dev/null http://localhost:8080/productpage; sleep 0.5; done &
LOAD_PID=$!
```

### 14.3 Kiali (service graph)

```bash
istioctl dashboard kiali
```

Open **Graph**, choose namespace `default`, and enable *Traffic Animation* and *Security*. You will see the request flow and mTLS lock icons.

### 14.4 Grafana (metrics)

```bash
istioctl dashboard grafana
```

Open **Istio Service Dashboard** and select `productpage`.

### 14.5 Jaeger (tracing)

```bash
istioctl dashboard jaeger
```

> For traces to link up, the app must propagate headers (`x-request-id`, `traceparent`, `b3`, and so on). Bookinfo already does.

### 14.6 Envoy access logs

```bash
kubectl logs deploy/productpage-v1 -c istio-proxy --tail=5
```

### 14.7 Prometheus query

```bash
istioctl dashboard prometheus
```

Query: `sum(rate(istio_requests_total{destination_service_name="reviews"}[1m])) by (destination_version, response_code)`

Stop the load when done:

```bash
kill $LOAD_PID
```

---

## Module 15: Troubleshooting Toolkit

| Task | Command |
|------|---------|
| Is each proxy in sync with istiod? | `istioctl proxy-status` |
| Lint all Istio config | `istioctl analyze -A` |
| Describe routing for a pod | `istioctl x describe pod <pod>` |
| See Envoy listeners | `istioctl proxy-config listeners <pod>` |
| See Envoy routes | `istioctl proxy-config routes <pod>` |
| See Envoy clusters (upstreams) | `istioctl proxy-config clusters <pod>` |
| See endpoints | `istioctl proxy-config endpoints <pod>` |
| Check injection status | `istioctl x check-inject -n default` |
| Dump Envoy config | `istioctl proxy-config all <pod> -o json` |
| istiod logs | `kubectl logs -n istio-system deploy/istiod` |
| Sidecar logs | `kubectl logs <pod> -c istio-proxy` |
| Change proxy log level | `istioctl proxy-config log <pod> --level debug` |

### Common problems

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Pod shows `1/1`, not `2/2` | Namespace not labeled, or pod not restarted | Label namespace, then `kubectl rollout restart deploy` |
| Route rule has no effect | Host name mismatch, or missing `DestinationRule` subset | Run `istioctl analyze` |
| `503 UH` (no healthy upstream) | Subset labels match no pods | Compare `kubectl get pods --show-labels` against the DR |
| `503 NR` (no route) | VirtualService host or port wrong | Check `proxy-config routes` |
| `RBAC: access denied` | AuthorizationPolicy blocks the caller | Check the principals and service accounts |
| Fault injection ignored | Combined with `timeout`/`retries` on the same VS | Split into separate rules |
| Connection reset from non-mesh pod | STRICT mTLS | Expected; add the client to the mesh |

---

## Module 16: Cleanup

```bash
# App and Istio config
kubectl delete -f samples/bookinfo/platform/kube/bookinfo.yaml
kubectl delete -f samples/httpbin/httpbin.yaml
kubectl delete -f samples/httpbin/sample-client/fortio-deploy.yaml
kubectl delete gateway bookinfo-gateway
kubectl delete virtualservice --all
kubectl delete destinationrule --all
kubectl delete peerauthentication --all
kubectl delete sidecar --all
kubectl delete namespace legacy

# Addons and Istio
kubectl delete -f samples/addons
istioctl uninstall --purge -y
kubectl delete namespace istio-system
kubectl label namespace default istio-injection-

# Optional: remove the whole cluster
kind delete cluster --name istio-lab
```

---

## Quick Reference

### Resources

| Resource | Purpose |
|----------|---------|
| `VirtualService` | **How** to route traffic to a destination (match, weights, timeouts, retries, faults) |
| `DestinationRule` | **What happens** at the destination (subsets, load balancing, circuit breaking, mTLS) |
| `Gateway` | Edge listener (ports, TLS) |
| `ServiceEntry` | Add external services to the mesh registry |
| `Sidecar` | Limit what a proxy can reach |
| `PeerAuthentication` | mTLS mode |
| `AuthorizationPolicy` | Who can call what |

### Request path

```
Client → Ingress Gateway (Gateway + VirtualService)
       → productpage sidecar → [VirtualService rules] → [DestinationRule policy]
       → reviews sidecar     → [VirtualService rules] → [DestinationRule policy]
       → ratings sidecar
```

### Lab checklist

- [ ] Istio installed and `istiod` running
- [ ] All Bookinfo pods `2/2`
- [ ] App reachable through the ingress gateway
- [ ] Header-based routing works (`jason` gets v2)
- [ ] 50/50 canary verified
- [ ] Fault injection reproduced "Ratings unavailable"
- [ ] Circuit breaker returned 503s under load
- [ ] STRICT mTLS blocked a non-mesh pod
- [ ] Deny-all plus allow policies verified
- [ ] Service graph viewed in Kiali

---

## Going further

- Compare with **ambient mode**: same Bookinfo app, no sidecars (ztunnel plus waypoint).
- Replace `VirtualService` with Gateway API `HTTPRoute`.
- Add JWT validation with `RequestAuthentication`.
- Lock down egress with `ServiceEntry` and `outboundTrafficPolicy: REGISTRY_ONLY`.
- Try canary upgrades of the control plane using revisions.

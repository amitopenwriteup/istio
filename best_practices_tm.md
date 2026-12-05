# Lab: Istio Traffic Management Best Practices

**Environment:** GKE Standard cluster (3 nodes), Istio sidecar mode (v1.32.x)
**Source:** [Istio Traffic Management Best Practices](https://istio.io/latest/docs/ops/best-practices/traffic-management/)

---

## Learning objectives

By the end of this lab you will be able to:

1. Explain why every service needs a **default route** (`VirtualService`) and why subset-only `DestinationRule` policies are silently ignored without one.
2. Control configuration visibility across namespaces with **`exportTo`**, and predict where a `DestinationRule` is actually applied (the **lookup path**).
3. **Split** large `VirtualService` and `DestinationRule` resources into fragments, and know the caveats (ordering, catch-all rules, sidecar limitation).
4. Change subsets without downtime using the **make-before-break** process, and reproduce the 503 errors you get when you don't.

## Lab map

| # | Exercise | Best practice |
|---|----------|---------------|
| 0 | Setup | - |
| 1 | Default routes and the subset-policy trap | Set default routes for services |
| 2 | Export scope and DestinationRule lookup path | Control configuration sharing across namespaces |
| 3 | Fragmenting VirtualServices and DestinationRules | Split large resources |
| 4 | Make-before-break subset changes | Avoid 503 errors while reconfiguring routes |
| 5 | Cleanup and review | - |

## Architecture

```
 namespace: lab-tm                              namespace: lab-client
┌──────────────────────────────────────┐       ┌────────────────────┐
│ productpage ─► reviews (v1, v2, v3)  │       │ curl pod (client)  │
│                  └──► ratings        │◄──────│ calls reviews.lab-tm│
│ details                              │       └────────────────────┘
│ curl pod (client)                    │
└──────────────────────────────────────┘       namespace: lab-other
        ▲                                      (holds a stray DestinationRule)
        │ Gateway + VirtualService fragments
 istio-system: istio-ingressgateway
```

The sample app is **Bookinfo**. The `reviews` service has three versions, which is ideal for subset and routing experiments:

- `v1`: no stars
- `v2`: black stars
- `v3`: red stars

---

## Prerequisites

- `kubectl` and `istioctl` (1.32.x) installed locally
- Cluster-admin access to your GKE cluster
- Istio installed in **sidecar mode** (`istio-system` namespace, with `istio-ingressgateway`)

> **Important checks before you start**
>
> 1. If you previously installed Istio with `defaultServiceExportTo`, `defaultVirtualServiceExportTo` or `defaultDestinationRuleExportTo` set to `["."]`, this lab still works, because Exercise 2 sets visibility explicitly. Check what you have with:
>    ```bash
>    kubectl -n istio-system get cm istio -o yaml | grep -i exportTo
>    ```
> 2. Remove any mesh-wide `deny-all` `AuthorizationPolicy` from `istio-system` while doing this lab. Otherwise requests return `403` and mask the behaviours we are testing.
>    ```bash
>    kubectl get authorizationpolicy -A
>    ```

---

## Exercise 0: Setup

### 0.1 Get the Bookinfo samples

```bash
curl -L https://istio.io/downloadIstio | ISTIO_VERSION=1.32.1 sh -
cd istio-1.32.1
export PATH=$PWD/bin:$PATH
istioctl version
```

### 0.2 Create namespaces

```bash
kubectl create ns lab-tm
kubectl create ns lab-client
kubectl create ns lab-other

kubectl label ns lab-tm     istio-injection=enabled
kubectl label ns lab-client istio-injection=enabled
```

### 0.3 Deploy Bookinfo and test clients

```bash
kubectl -n lab-tm apply -f samples/bookinfo/platform/kube/bookinfo.yaml

kubectl -n lab-tm     run curl --image=curlimages/curl:8.10.1 --command -- sleep 86400
kubectl -n lab-client run curl --image=curlimages/curl:8.10.1 --command -- sleep 86400

kubectl -n lab-tm     wait --for=condition=ready pod --all --timeout=300s
kubectl -n lab-client wait --for=condition=ready pod --all --timeout=300s
kubectl -n lab-tm get pods
```

Every pod should show `2/2` (application plus `istio-proxy` sidecar).

### 0.4 Make the `reviews` Service visible everywhere

Exercise 2 depends on explicit visibility, so set it now regardless of mesh defaults:

```bash
kubectl -n lab-tm annotate svc reviews networking.istio.io/exportTo='*' --overwrite
```

### 0.5 Baseline: Istio's default behaviour

With no `VirtualService` or `DestinationRule`, traffic is spread across all versions:

Run this command **5 times**, one after another:

```bash
kubectl -n lab-tm exec curl -c curl -- curl -s http://reviews.lab-tm:9080/reviews/0 | grep -o 'reviews-v[0-9]'
```

**Expected:** across the 5 runs you see `reviews-v1`, `reviews-v2` and `reviews-v3` all appear.

> **Checkpoint:** Nothing guarantees this stays true. As soon as you deploy a new version, it immediately receives traffic. Exercise 1 explains how to prevent that.

---

## Exercise 1: Set default routes for services

**Concept:** Even with one version, create a `VirtualService` with a default route for every service from the start. Otherwise a new version gets traffic uncontrolled the moment it starts. There is also a subtle trap: Envoy first evaluates the route in the `VirtualService`, and only if a subset is routed to does it activate that subset's `DestinationRule` policy.

### 1.1 Create the trap: a subset-only policy and no VirtualService

```bash
kubectl -n lab-tm delete virtualservice,destinationrule,gateway --all --ignore-not-found

kubectl apply -n lab-tm -f - <<'EOF'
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
    trafficPolicy:
      connectionPool:
        tcp:
          maxConnections: 100
  - name: v2
    labels:
      version: v2
  - name: v3
    labels:
      version: v3
EOF
```

The intent: "limit `v1` to 100 connections".

### 1.2 Inspect what Envoy actually does

**Which cluster do requests go to?**

```bash
istioctl proxy-config routes deploy/productpage-v1 -n lab-tm --name 9080 -o json | grep -o 'outbound|9080|[a-z0-9]*|reviews[^"]*'
```

**Expected:** `outbound|9080||reviews.lab-tm.svc.cluster.local`, the default cluster **with no subset**.

**Which clusters carry the 100-connection limit?**

```bash
istioctl proxy-config cluster deploy/productpage-v1 -n lab-tm --fqdn reviews.lab-tm.svc.cluster.local -o json | grep -E '"name": "outbound|maxConnections'
```

**Expected (shape):** each cluster name is followed by its `maxConnections` value:

```
"name": "outbound|9080||reviews.lab-tm.svc.cluster.local",     <- default cluster
"maxConnections": 4294967295,                                  <- unlimited
"name": "outbound|9080|v1|reviews.lab-tm.svc.cluster.local",
"maxConnections": 100,                                         <- policy exists here...
"name": "outbound|9080|v2|reviews.lab-tm.svc.cluster.local",
"maxConnections": 4294967295,
"name": "outbound|9080|v3|reviews.lab-tm.svc.cluster.local",
"maxConnections": 4294967295,
```

`4294967295` means "no limit set". If a cluster has no `maxConnections` line at all, that also means no limit.

The policy exists on the `v1` cluster, but traffic goes to the default cluster, so **the policy is never used**. Confirm traffic is still spread over all versions. Run it 5 times:

```bash
kubectl -n lab-tm exec curl -c curl -- curl -s http://reviews.lab-tm:9080/reviews/0 | grep -o 'reviews-v[0-9]'
```

> **Question 1:** Why does `v1` receiving some of the traffic not mean the policy applies?
> *Answer: Round-robin picks `v1` pods through the default cluster, not through the `v1` subset cluster. Only an explicit route to the subset activates its policy.*

### 1.3 Fix option A: move the policy to the top level

```bash
kubectl apply -n lab-tm -f - <<'EOF'
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews
spec:
  host: reviews
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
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
EOF

istioctl proxy-config cluster deploy/productpage-v1 -n lab-tm --fqdn reviews.lab-tm.svc.cluster.local -o json | grep -E '"name": "outbound|maxConnections'
```

**Expected:** every cluster, including the default one, shows `100`. The policy now applies to any version.

### 1.4 Fix option B (recommended): add a default route

```bash
kubectl apply -n lab-tm -f - <<'EOF'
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

istioctl proxy-config routes deploy/productpage-v1 -n lab-tm --name 9080 -o json | grep -o 'outbound|9080|[a-z0-9]*|reviews[^"]*'
kubectl -n lab-tm exec curl -c curl -- curl -s http://reviews.lab-tm:9080/reviews/0 | grep -o 'reviews-v[0-9]'        # run 5 times
```

**Expected:**
- the route command prints `outbound|9080|v1|reviews.lab-tm.svc.cluster.local`
- every request returns `reviews-v1`

### 1.5 Prove the value: a new version cannot leak traffic

Simulate "deploying a new version". `reviews-v2` and `reviews-v3` are already running, but with the default route nobody reaches them. Confirm:

```bash
kubectl -n lab-tm exec curl -c curl -- curl -s http://reviews.lab-tm:9080/reviews/0 | grep -o 'reviews-v[0-9]'        # run 5 times: always reviews-v1
```

Now consider the alternative world with no `VirtualService`. Remove it and look again:

```bash
kubectl -n lab-tm delete virtualservice reviews
kubectl -n lab-tm exec curl -c curl -- curl -s http://reviews.lab-tm:9080/reviews/0 | grep -o 'reviews-v[0-9]'        # run 5 times: v1, v2 and v3 all appear again
```

### 1.6 Task: apply default routes for the whole app

Use the shipped samples (they define subsets and default `v1` routes for every Bookinfo service):

```bash
kubectl -n lab-tm apply -f samples/bookinfo/networking/destination-rule-all.yaml
kubectl -n lab-tm apply -f samples/bookinfo/networking/virtual-service-all-v1.yaml
kubectl -n lab-tm get virtualservice,destinationrule
```

### Exercise 1 summary

| Situation | Result |
|-----------|--------|
| No VirtualService | Traffic goes to all versions; subset policies are **ignored** |
| Policy at top level of the DestinationRule | Applies to all versions |
| Default route to a subset in a VirtualService | Subset policy is activated and new versions are safe |

---

## Exercise 2: Control configuration sharing across namespaces

**Concept:** Istio exports traffic-management resources to all namespaces by default. Use `exportTo` to narrow visibility. For `DestinationRule`s, being **visible** is not enough. The rule must also be on the **lookup path**:

1. the **client** namespace
2. the **service** namespace
3. the **root namespace** (`istio-system`)

In this lab the client is in `lab-client` and the service (`reviews`) is in `lab-tm`.

### 2.1 Reset and make a baseline

```bash
kubectl -n lab-tm delete virtualservice,destinationrule,gateway --all --ignore-not-found
istioctl proxy-config cluster curl -n lab-client --fqdn reviews.lab-tm.svc.cluster.local -o json | grep -E '"name": "outbound|maxConnections'
```

**Expected:** a single cluster with no limit (`maxConnections` is `4294967295`, or the line is absent).

### 2.2 Placement 1: DestinationRule in an unrelated namespace

```bash
kubectl apply -n lab-other -f - <<'EOF'
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews-stray
spec:
  host: reviews.lab-tm.svc.cluster.local
  exportTo: ["*"]            # visible everywhere...
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 7
EOF

sleep 5
istioctl proxy-config cluster curl -n lab-client --fqdn reviews.lab-tm.svc.cluster.local -o json | grep -E '"name": "outbound|maxConnections'
```

**Expected:** limit is **not** 7. The rule is exported to `lab-client`, but `lab-other` is not on the lookup path (client ns, service ns, root ns), so it is ignored.

> **Why Istio works this way:** it stops a team in some unrelated namespace from overriding the behaviour of another team's service.

```bash
kubectl -n lab-other delete destinationrule reviews-stray
```

### 2.3 Placement 2: DestinationRule in the client namespace

```bash
kubectl apply -n lab-client -f - <<'EOF'
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews-client-side
spec:
  host: reviews.lab-tm.svc.cluster.local
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 8
EOF

sleep 5
# Client in lab-client:
istioctl proxy-config cluster curl -n lab-client --fqdn reviews.lab-tm.svc.cluster.local -o json | grep -E '"name": "outbound|maxConnections'

# productpage in lab-tm:
istioctl proxy-config cluster deploy/productpage-v1 -n lab-tm --fqdn reviews.lab-tm.svc.cluster.local -o json | grep -E '"name": "outbound|maxConnections'
```

**Expected:**
- `lab-client` client sees **8** (client namespace is first on the path)
- `productpage` in `lab-tm` is **unaffected** (no limit)

### 2.4 Placement 3: DestinationRule in the service namespace

```bash
kubectl apply -n lab-tm -f - <<'EOF'
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews-service-side
spec:
  host: reviews.lab-tm.svc.cluster.local
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 9
EOF

sleep 5
# Client in lab-client:
istioctl proxy-config cluster curl -n lab-client --fqdn reviews.lab-tm.svc.cluster.local -o json | grep -E '"name": "outbound|maxConnections'

# productpage in lab-tm:
istioctl proxy-config cluster deploy/productpage-v1 -n lab-tm --fqdn reviews.lab-tm.svc.cluster.local -o json | grep -E '"name": "outbound|maxConnections'
```

**Expected:**
- `lab-client` still sees **8**, because the client namespace takes precedence over the service namespace
- `productpage` now sees **9**

Delete the client-side rule:

```bash
kubectl -n lab-client delete destinationrule reviews-client-side
sleep 5
istioctl proxy-config cluster curl -n lab-client --fqdn reviews.lab-tm.svc.cluster.local -o json | grep -E '"name": "outbound|maxConnections'
```

**Expected:** now **9**. This is the recommended pattern: put the `DestinationRule` in the **same namespace as the service**, so it applies to clients in every namespace.

> **Question 2:** When would you put a `DestinationRule` in `istio-system`?
> *Answer: Only for genuinely global configuration that applies to all namespaces. It needs administrator permissions and is generally not recommended.*

### 2.5 Restrict a VirtualService with `exportTo: ["."]`

```bash
kubectl -n lab-tm delete virtualservice,destinationrule,gateway --all --ignore-not-found

kubectl apply -n lab-tm -f - <<'EOF'
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews
spec:
  host: reviews.lab-tm.svc.cluster.local
  subsets:
  - {name: v1, labels: {version: v1}}
  - {name: v2, labels: {version: v2}}
  - {name: v3, labels: {version: v3}}
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews-private
spec:
  hosts:
  - reviews.lab-tm.svc.cluster.local
  exportTo:
  - "."                     # only visible in lab-tm
  http:
  - route:
    - destination:
        host: reviews.lab-tm.svc.cluster.local
        subset: v3
EOF

sleep 5
# Client in lab-tm (same namespace). Run 5 times:
kubectl -n lab-tm exec curl -c curl -- curl -s http://reviews.lab-tm:9080/reviews/0 | grep -o 'reviews-v[0-9]'

# Client in lab-client (other namespace). Run 5 times:
kubectl -n lab-client exec curl -c curl -- curl -s http://reviews.lab-tm:9080/reviews/0 | grep -o 'reviews-v[0-9]'
```

**Expected:**
- `lab-tm` client: **only `reviews-v3`**. The route applies.
- `lab-client` client: **v1, v2, v3 mixed** across the 5 runs. The `VirtualService` is not exported there, so default routing applies.

Now widen the export:

```bash
kubectl -n lab-tm patch virtualservice reviews-private --type=merge -p '{"spec":{"exportTo":["*"]}}'
sleep 5
kubectl -n lab-client exec curl -c curl -- curl -s http://reviews.lab-tm:9080/reviews/0 | grep -o 'reviews-v[0-9]'        # run 5 times
```

**Expected:** `lab-client` now sees **only `reviews-v3`**.

### 2.6 Hide a whole Service with the annotation

```bash
kubectl -n lab-tm annotate svc reviews networking.istio.io/exportTo='.' --overwrite
sleep 5
istioctl proxy-config cluster curl -n lab-client --fqdn reviews.lab-tm.svc.cluster.local
```

**Expected:** no output. The service is no longer known to the `lab-client` sidecar.

Restore it:

```bash
kubectl -n lab-tm annotate svc reviews networking.istio.io/exportTo='*' --overwrite
```

> **Note:** Kubernetes DNS may still resolve the name. Whether such a call works depends on your `outboundTrafficPolicy`. Hiding a service from Istio configuration is **not** a security control. Use `AuthorizationPolicy` for access control.

### Exercise 2 summary

| Resource | Default visibility | Narrow with | Extra rule |
|----------|--------------------|-------------|------------|
| VirtualService | all namespaces | `exportTo` | none |
| Service | all namespaces | `networking.istio.io/exportTo` annotation | none |
| DestinationRule | all namespaces | `exportTo` | Must be in client ns, service ns, or root ns to apply |

---

## Exercise 3: Split large VirtualServices and DestinationRules

**Concept:** When many teams share one hostname, split the configuration into fragments, one per backend, so each team owns its own resource. The control plane merges them, with caveats.

### 3.1 Expose the app through the ingress gateway

```bash
kubectl -n lab-tm delete virtualservice,destinationrule,gateway --all --ignore-not-found

kubectl apply -n lab-tm -f - <<'EOF'
apiVersion: networking.istio.io/v1
kind: Gateway
metadata:
  name: myapp-gateway
spec:
  selector:
    istio: ingressgateway
  servers:
  - port:
      number: 80
      name: http
      protocol: HTTP
    hosts:
    - myapp.example.com
EOF
```

In a **second terminal**, start a port-forward (keep it running):

```bash
kubectl -n istio-system port-forward svc/istio-ingressgateway 8080:80
```

### 3.2 Create one VirtualService fragment per backend

```bash
kubectl apply -n lab-tm -f - <<'EOF'
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: myapp-productpage
spec:
  hosts:
  - myapp.example.com
  gateways:
  - myapp-gateway
  http:
  - match:
    - uri: {prefix: /productpage}
    - uri: {prefix: /static}
    - uri: {prefix: /api/v1/products}
    route:
    - destination:
        host: productpage.lab-tm.svc.cluster.local
        port: {number: 9080}
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: myapp-reviews
spec:
  hosts:
  - myapp.example.com
  gateways:
  - myapp-gateway
  http:
  - match:
    - uri: {prefix: /reviews}
    route:
    - destination:
        host: reviews.lab-tm.svc.cluster.local
        port: {number: 9080}
EOF
```

Test both through the same host:

```bash
curl -s -H 'Host: myapp.example.com' localhost:8080/productpage | grep -o '<title>.*</title>'
curl -s -H 'Host: myapp.example.com' localhost:8080/reviews/0
```

**Expected:** the first prints the Bookinfo page title; the second prints reviews JSON.

### 3.3 Add a new fragment owned by another team

Add a `details` team fragment **without touching the other two files**:

```bash
kubectl apply -n lab-tm -f - <<'EOF'
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: myapp-details
spec:
  hosts:
  - myapp.example.com
  gateways:
  - myapp-gateway
  http:
  - match:
    - uri: {prefix: /details}
    route:
    - destination:
        host: details.lab-tm.svc.cluster.local
        port: {number: 9080}
EOF

curl -s -H 'Host: myapp.example.com' localhost:8080/details/0
```

**Expected:** JSON with book details. Look at the merged route table on the gateway:

```bash
istioctl proxy-config routes deploy/istio-ingressgateway -n istio-system --name http.80 | grep myapp.example.com
```

**Expected:** one line per match rule (shown in the `MATCH` column), each pointing to its own `VirtualService`, all listed together for `myapp.example.com`.

### 3.4 Caveat 1: only one catch-all rule

Add two fragments that each contain a rule with **no `match`** (catch-all):

```bash
kubectl apply -n lab-tm -f - <<'EOF'
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: catch-a
spec:
  hosts: [myapp.example.com]
  gateways: [myapp-gateway]
  http:
  - route:
    - destination: {host: productpage.lab-tm.svc.cluster.local, port: {number: 9080}}
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: catch-b
spec:
  hosts: [myapp.example.com]
  gateways: [myapp-gateway]
  http:
  - route:
    - destination: {host: details.lab-tm.svc.cluster.local, port: {number: 9080}}
EOF

sleep 5
istioctl proxy-config routes deploy/istio-ingressgateway -n istio-system --name http.80 | grep myapp.example.com

curl -s -o /dev/null -w '%{http_code}\n' -H 'Host: myapp.example.com' localhost:8080/
curl -s -H 'Host: myapp.example.com' localhost:8080/ | head -c 150
```

**Expected:** both catch-alls (`/`) are moved to the end of the list. Whichever is first handles all unmatched requests and makes the other **unreachable**. Note which backend answers `/`.

Clean up the catch-alls:

```bash
kubectl -n lab-tm delete virtualservice catch-a catch-b
```

> **Rule:** at most **one** catch-all across all fragments of a host.

### 3.5 Caveat 2: ordering across fragments is undefined

Order within a single fragment is preserved, but **across** fragments it is not guaranteed. If two fragments could both match a request (for example `/reviews` and `/reviews/special`), the winner is unpredictable.

> **Task:** Look at your three fragments. Could any request match more than one? (They use disjoint prefixes, so merging is predictable.) Design rule: **fragments must not overlap**.

### 3.6 Caveat 3: VirtualService fragmentation does NOT work for sidecars

Host merging only works for `VirtualService`s bound to a gateway. Create two mesh-internal `VirtualService`s for the same host:

```bash
kubectl apply -n lab-tm -f - <<'EOF'
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews
spec:
  host: reviews
  subsets:
  - {name: v1, labels: {version: v1}}
  - {name: v2, labels: {version: v2}}
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews-jason
spec:
  hosts: [reviews]
  http:
  - match:
    - headers:
        end-user: {exact: jason}
    route:
    - destination: {host: reviews, subset: v2}
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews-default
spec:
  hosts: [reviews]
  http:
  - route:
    - destination: {host: reviews, subset: v1}
EOF

istioctl analyze -n lab-tm
```

**Expected:** a finding about conflicting mesh VirtualService hosts (`IST0109 ConflictingMeshGatewayVirtualServiceHosts`).

Test the behaviour:

```bash
# Run each of these 5 times:
kubectl -n lab-tm exec curl -c curl -- curl -s -H 'end-user: jason' http://reviews.lab-tm:9080/reviews/0 | grep -o 'reviews-v[0-9]'
kubectl -n lab-tm exec curl -c curl -- curl -s http://reviews.lab-tm:9080/reviews/0 | grep -o 'reviews-v[0-9]'
```

**Expected:** the two rule sets are **not merged**. Only one `VirtualService` is honoured, so the `jason` header either never reaches `v2` or everyone gets `v2`.

**Fix:** combine them into a single `VirtualService`:

```bash
kubectl -n lab-tm delete virtualservice reviews-jason reviews-default

kubectl apply -n lab-tm -f - <<'EOF'
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts: [reviews]
  http:
  - match:
    - headers:
        end-user: {exact: jason}
    route:
    - destination: {host: reviews, subset: v2}
  - route:
    - destination: {host: reviews, subset: v1}
EOF

sleep 5
kubectl -n lab-tm exec curl -c curl -- curl -s -H 'end-user: jason' http://reviews.lab-tm:9080/reviews/0 | grep -o 'reviews-v[0-9]'    # run 5 times: v2 only
kubectl -n lab-tm exec curl -c curl -- curl -s http://reviews.lab-tm:9080/reviews/0 | grep -o 'reviews-v[0-9]'                         # run 5 times: v1 only
istioctl analyze -n lab-tm          # clean
```

### 3.7 DestinationRule fragments (these DO merge in sidecars)

```bash
kubectl -n lab-tm delete destinationrule reviews virtualservice reviews

kubectl apply -n lab-tm -f - <<'EOF'
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews-a
spec:
  host: reviews.lab-tm.svc.cluster.local
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
  subsets:
  - {name: v1, labels: {version: v1}}
---
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews-b
spec:
  host: reviews.lab-tm.svc.cluster.local
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 50
  subsets:
  - {name: v2, labels: {version: v2}}
EOF

sleep 5
istioctl proxy-config cluster deploy/productpage-v1 -n lab-tm --fqdn reviews.lab-tm.svc.cluster.local -o json | grep -E '"name": "outbound|maxConnections'
```

**Expected:**
- Subsets `v1` **and** `v2` both exist, so the subsets were merged
- All clusters share a **single** `maxConnections` value (100 or 50). Only the first top-level `trafficPolicy` processed is kept and the other is silently discarded.

**Rules for DestinationRule fragments:**

| Element | Rule |
|---------|------|
| Subsets | Define each subset name **once** across fragments. Duplicates: first wins, no content merging |
| Top-level `trafficPolicy` | **One** per host. Extras are discarded |
| Works in | Sidecars **and** gateways |

### Exercise 3 summary

| Resource | Merge supported? | Caveats |
|----------|------------------|---------|
| VirtualService bound to a gateway | Yes | Cross-fragment order undefined; one catch-all only |
| VirtualService for sidecars (mesh) | **No** | Combine into one resource |
| DestinationRule | Yes (sidecar and gateway) | One subset definition; one top-level policy |

---

## Exercise 4: Avoid 503 errors while reconfiguring routes

**Concept:** Kubernetes propagates resources to `istiod` in an eventually consistent way. If a `VirtualService` that references a subset arrives **before** the `DestinationRule` defining it, Envoy gets a route to a non-existent upstream and returns **503**. Even one `kubectl apply -f` containing both resources is not enough protection. Use **make-before-break**.

### 4.1 Prepare a stable starting point

Stop the port-forward from Exercise 3 (press `Ctrl+C` in that terminal), then run:

```bash
kubectl -n lab-tm delete virtualservice,destinationrule,gateway --all --ignore-not-found

kubectl apply -n lab-tm -f - <<'EOF'
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews
spec:
  host: reviews
  subsets:
  - {name: v1, labels: {version: v1}}
  - {name: v2, labels: {version: v2}}
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts: [reviews]
  http:
  - route:
    - destination: {host: reviews, subset: v1}
EOF

sleep 5
kubectl -n lab-tm exec curl -c curl -- curl -s http://reviews.lab-tm:9080/reviews/0 | grep -o 'reviews-v[0-9]'     # run 5 times: only reviews-v1
kubectl -n lab-tm exec curl -c curl -- curl -s -o /dev/null -w "%{http_code}\n" http://reviews.lab-tm:9080/reviews/0     # run 5 times
```

**Expected:** `200` every time.

### 4.2 Break it on purpose: route to a subset that does not exist yet

`v3` is **not** defined in the `DestinationRule`:

```bash
kubectl apply -n lab-tm -f - <<'EOF'
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts: [reviews]
  http:
  - route:
    - destination: {host: reviews, subset: v3}
EOF

sleep 3
kubectl -n lab-tm exec curl -c curl -- curl -s -o /dev/null -w "%{http_code}\n" http://reviews.lab-tm:9080/reviews/0        # run 5 times
istioctl analyze -n lab-tm
```

**Expected:**
- the status code is **503**
- `istioctl analyze` reports a missing referenced subset (`IST0101 ReferencedResourceNotFound`)

Recover by adding the subset:

```bash
kubectl apply -n lab-tm -f - <<'EOF'
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews
spec:
  host: reviews
  subsets:
  - {name: v1, labels: {version: v1}}
  - {name: v2, labels: {version: v2}}
  - {name: v3, labels: {version: v3}}
EOF

sleep 5
kubectl -n lab-tm exec curl -c curl -- curl -s -o /dev/null -w "%{http_code}\n" http://reviews.lab-tm:9080/reviews/0        # run 5 times: 200 again
```

Reset to `v1` for the next test:

```bash
kubectl apply -n lab-tm -f - <<'EOF'
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts: [reviews]
  http:
  - route:
    - destination: {host: reviews, subset: v1}
EOF
```

### 4.3 Make-before-break: ADDING a subset

First remove `v3` from the `DestinationRule` (the `VirtualService` already points to `v1`, so this is safe), then add it back using the safe order. Send the status-code request after each step to confirm you never get a non-200 response.

**Step 0: remove v3 (nothing routes to it)**

```bash
kubectl apply -n lab-tm -f - <<'EOF'
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews
spec:
  host: reviews
  subsets:
  - {name: v1, labels: {version: v1}}
  - {name: v2, labels: {version: v2}}
EOF

sleep 5
kubectl -n lab-tm exec curl -c curl -- curl -s -o /dev/null -w "%{http_code}\n" http://reviews.lab-tm:9080/reviews/0
```

**Step 1: add the NEW subset to the DestinationRule first**

```bash
kubectl apply -n lab-tm -f - <<'EOF'
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews
spec:
  host: reviews
  subsets:
  - {name: v1, labels: {version: v1}}
  - {name: v2, labels: {version: v2}}
  - {name: v3, labels: {version: v3}}
EOF

kubectl -n lab-tm exec curl -c curl -- curl -s -o /dev/null -w "%{http_code}\n" http://reviews.lab-tm:9080/reviews/0
```

**Step 2: wait for propagation to the sidecars**

```bash
sleep 10
kubectl -n lab-tm exec curl -c curl -- curl -s -o /dev/null -w "%{http_code}\n" http://reviews.lab-tm:9080/reviews/0
```

**Step 3: only now point the VirtualService at the new subset**

```bash
kubectl apply -n lab-tm -f - <<'EOF'
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts: [reviews]
  http:
  - route:
    - destination: {host: reviews, subset: v3}
EOF

sleep 5
kubectl -n lab-tm exec curl -c curl -- curl -s http://reviews.lab-tm:9080/reviews/0 | grep -o 'reviews-v[0-9]'        # run 5 times: only reviews-v3
kubectl -n lab-tm exec curl -c curl -- curl -s -o /dev/null -w "%{http_code}\n" http://reviews.lab-tm:9080/reviews/0        # run 5 times
```

**Expected:** `200` after every step, never `503`.

### 4.4 Make-before-break: REMOVING a subset

The order reverses: **VirtualService first, then DestinationRule.**

**Step 1: stop routing to v3**

```bash
kubectl apply -n lab-tm -f - <<'EOF'
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: reviews
spec:
  hosts: [reviews]
  http:
  - route:
    - destination: {host: reviews, subset: v1}
EOF

kubectl -n lab-tm exec curl -c curl -- curl -s -o /dev/null -w "%{http_code}\n" http://reviews.lab-tm:9080/reviews/0
```

**Step 2: wait for propagation**

```bash
sleep 10
kubectl -n lab-tm exec curl -c curl -- curl -s -o /dev/null -w "%{http_code}\n" http://reviews.lab-tm:9080/reviews/0
```

**Step 3: now remove the unused subset**

```bash
kubectl apply -n lab-tm -f - <<'EOF'
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: reviews
spec:
  host: reviews
  subsets:
  - {name: v1, labels: {version: v1}}
  - {name: v2, labels: {version: v2}}
EOF

sleep 5
kubectl -n lab-tm exec curl -c curl -- curl -s http://reviews.lab-tm:9080/reviews/0 | grep -o 'reviews-v[0-9]'        # run 5 times: only reviews-v1
kubectl -n lab-tm exec curl -c curl -- curl -s -o /dev/null -w "%{http_code}\n" http://reviews.lab-tm:9080/reviews/0        # run 5 times
```

**Expected:** `200` after every step, never `503`.

### 4.5 The rules to remember

| Change | Order |
|--------|-------|
| **Add** a subset | 1. `DestinationRule` (add subset), 2. wait a few seconds, 3. `VirtualService` (use it) |
| **Remove** a subset | 1. `VirtualService` (stop using it), 2. wait a few seconds, 3. `DestinationRule` (remove it) |

In CI/CD, put an explicit wait or readiness check between the steps. A single combined `kubectl apply -f` is **not** safe.

---

## Exercise 5: Cleanup and review

### 5.1 Cleanup

```bash
kubectl delete ns lab-tm lab-client lab-other
```

Stop the port-forward from Exercise 3 if it is still running.

### 5.2 Review questions

1. You deploy `reviews-v4` without any `VirtualService` for `reviews`. What happens to traffic, and how would a default route have prevented it?
2. A `DestinationRule` with `exportTo: ["*"]` lives in namespace `team-x`. A client in `team-y` calls a service in `team-z`. Is the rule applied? Why or why not?
3. Where should you place a `DestinationRule` so it applies to clients in all namespaces without administrator rights over `istio-system`?
4. Two teams each own a `VirtualService` for the in-mesh (sidecar) host `payments`. What is wrong, and what is the fix?
5. Why can one `kubectl apply -f` of a `VirtualService` plus `DestinationRule` still cause 503s?
6. In what order do you remove subset `v2`?

<details>
<summary>Answers</summary>

1. All versions get traffic round-robin immediately, including the new one. A default route to the stable subset keeps the new version unreachable until you deliberately shift traffic.
2. No. `team-x` is not on the lookup path (client ns, service ns, root ns), so exporting does not make the rule applicable.
3. In the **service's own namespace**.
4. Host merging is not supported for sidecars. Only one is honoured. Merge them into one `VirtualService`, or bind to a gateway if it is edge traffic.
5. Resources propagate to `istiod` and then to proxies in an eventually consistent way. The `VirtualService` can arrive first and reference a subset that does not exist yet.
6. Update the `VirtualService` to stop using `v2`, wait, then remove the subset from the `DestinationRule`.

</details>

### 5.3 Quick reference

```bash
# What cluster does a route use?
istioctl proxy-config routes <pod> -n <ns> --name <port> -o json

# What policies are active on a cluster?
istioctl proxy-config cluster <pod> -n <ns> --fqdn <host> -o json

# Validate configuration (catches IST0101, IST0109 and others)
istioctl analyze -A

# Is every proxy in sync with istiod?
istioctl proxy-status
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Pods show `1/1`, no sidecar | Namespace not labelled, or pods created before the label | Label the namespace, then `kubectl rollout restart` (for `kubectl run` pods: delete and recreate) |
| `403 RBAC: access denied` | A `deny-all` AuthorizationPolicy is active | Remove it for this lab, or add allow rules |
| The version request prints nothing | Curl pod not ready, or service not visible to that namespace | Check `kubectl get pods`, and that `reviews` is annotated `exportTo: "*"` |
| Config change has no effect | Propagation delay | Wait 5 to 10 seconds and check `istioctl proxy-status` |
| Gateway test returns 404 | Wrong `Host` header, or port-forward not running | Use `-H 'Host: myapp.example.com'` and keep the port-forward terminal open |
| Injection hangs on a private GKE cluster | Firewall blocks the control plane to port 15017 | Open TCP 15017 from the control plane CIDR to the nodes |

## Further reading

- [Traffic Management Best Practices](https://istio.io/latest/docs/ops/best-practices/traffic-management/)
- [Virtual Service reference](https://istio.io/latest/docs/reference/config/networking/virtual-service/)
- [Destination Rule reference](https://istio.io/latest/docs/reference/config/networking/destination-rule/)
- [Common traffic management problems](https://istio.io/latest/docs/ops/common-problems/network-issues/)
- [Configuration scoping](https://istio.io/latest/docs/ops/configuration/mesh/configuration-scoping/)

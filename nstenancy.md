The page describes namespace tenancy conceptually. A cluster can be shared across multiple teams, each using a different namespace, and by default services from multiple namespaces can communicate with each other. You increase isolation by choosing which services to expose to other namespaces and restricting callers with authorization policies. The node count doesn't matter here, because tenancy is enforced by namespaces, RBAC and Istio policy, not by nodes.

Below is a practical setup for one GKE cluster, one Istio mesh and one control plane. I'll use `team-a` and `team-b` as example tenants.

## 1. Install Istio (single cluster, single mesh)

```bash
istioctl install --set profile=default -y
```

Make namespaces private by default with these mesh settings:

```yaml
# mesh-config.yaml
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
spec:
  meshConfig:
    defaultServiceExportTo: ["."]
    defaultVirtualServiceExportTo: ["."]
    defaultDestinationRuleExportTo: ["."]
```

```bash
istioctl install -f mesh-config.yaml -y
```

`"."` means a Service, VirtualService or DestinationRule is visible only inside its own namespace unless the owner explicitly exports it.

**GKE notes:**
- If the cluster is **private**, open firewall port **15017** from the control plane to the nodes, or sidecar injection will fail.
- On **Autopilot**, install the Istio CNI plugin.

## 2. Create tenant namespaces

```bash
kubectl create ns team-a
kubectl create ns team-b
kubectl label ns team-a istio-injection=enabled
kubectl label ns team-b istio-injection=enabled
```

Alternatively, use ambient mode with `istio.io/dataplane-mode=ambient`.

## 3. Enforce strict mTLS mesh-wide

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system   # root namespace = mesh-wide
spec:
  mtls:
    mode: STRICT
```

## 4. Default-deny, then allow within each namespace

An empty `spec` in the root namespace denies all traffic:

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: deny-all
  namespace: istio-system
spec: {}
```

Then allow traffic inside each tenant namespace (repeat for `team-b`):

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: allow-same-namespace
  namespace: team-a
spec:
  action: ALLOW
  rules:
  - from:
    - source:
        namespaces: ["team-a"]
```

## 5. Expose only selected services across namespaces

Say `team-b` wants to let `team-a` call its `api` service.

```yaml
# Make the Service visible to other namespaces
apiVersion: v1
kind: Service
metadata:
  name: api
  namespace: team-b
  annotations:
    networking.istio.io/exportTo: "*"   # or "team-a" in recent versions
spec:
  selector: { app: api }
  ports: [{ name: http, port: 80 }]
---
# Allow only team-a to call it
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: allow-team-a-to-api
  namespace: team-b
spec:
  selector:
    matchLabels: { app: api }
  action: ALLOW
  rules:
  - from:
    - source:
        namespaces: ["team-a"]
```

Check `exportTo` support for your Istio version. Some versions support it on Services only via the annotation.

## 6. Limit what each namespace's proxies can see

This reduces proxy memory and config push time, and it adds isolation. It is useful on a small 3-node cluster.

```yaml
apiVersion: networking.istio.io/v1
kind: Sidecar
metadata:
  name: default
  namespace: team-a
spec:
  egress:
  - hosts:
    - "./*"             # own namespace
    - "istio-system/*"  # gateways, telemetry
    - "team-b/api.team-b.svc.cluster.local"  # explicitly exposed service
```

## 7. Restrict teams with Kubernetes RBAC

Give each team rights only in its own namespace, including Istio resources:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: team-admin
  namespace: team-a
rules:
- apiGroups: ["", "apps", "networking.istio.io", "security.istio.io"]
  resources: ["*"]
  verbs: ["*"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: team-a-admins
  namespace: team-a
subjects:
- kind: Group
  name: team-a@yourcompany.com   # Google Group via GKE RBAC for Groups
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: team-admin
  apiGroup: rbac.authorization.k8s.io
```

Don't give tenants any access to `istio-system`. Because `AuthorizationPolicy` and `PeerAuthentication` in `istio-system` are mesh-wide, the platform team alone should control that namespace.

## 8. Add capacity and cost isolation

The page lists capacity, cost and performance as isolation goals, and Istio doesn't handle those, so use Kubernetes features. On 3 nodes this matters a lot, since one noisy tenant can starve the rest.

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-a-quota
  namespace: team-a
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
    pods: "50"
```

Also add a `LimitRange` for default container requests, and don't forget the sidecar's own CPU and memory requests.

Optionally, add a Kubernetes `NetworkPolicy` for L3/L4 defense in depth. On GKE this requires Dataplane V2 or network policy enforcement enabled.

## 9. Verify

```bash
# team-a -> team-b api (should work)
kubectl exec -n team-a deploy/client -- curl -s api.team-b/

# team-a -> another team-b service (should get 403 or fail DNS/route)
kubectl exec -n team-a deploy/client -- curl -s other.team-b/

istioctl analyze -A
```

## Limitations

- **This is soft multi-tenancy.** All tenants share the control plane, and a Kubernetes or Istio vulnerability could cross boundaries. The page also describes cluster tenancy and mesh tenancy for harder isolation.
- **Ingress gateways are shared.** Use the Gateway API with per-namespace `Gateway`/`HTTPRoute` resources, or one gateway per team, so teams can't take over each other's hostnames.
- **Namespace sameness.** If you later add a second cluster, namespaces with the same name are treated as the same namespace, so keep naming consistent.

If you tell me whether you use sidecar or ambient mode, and whether the cluster is Standard or Autopilot, I can tailor the install and policies.

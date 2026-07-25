# Amazon EKS — End-to-End Notes

**Contents:** 1. Architecture · 2. Objects · 3. Networking · 4. Security · 5. Volumes & Storage · 6. Access Management · 7. High Availability · 8. Fault Tolerance · 9. Scheduling · 10. Cost Saving · 11. Monitoring, Logging & Auditing · 12. Secret Management · 13. Disaster Recovery · 14. CRDs & Operators · 15. Operating · 16. Workload Management · 17. Upgrades · 18. Add-ons · 19. GitOps & Continuous Delivery · 20. Policy & Governance · 21. Service Mesh & Advanced Traffic Management · 22. Troubleshooting Runbook · 23. Interview Questions

---

# 1. EKS Architecture

## 1.1 The Shared Responsibility Split

EKS is "Kubernetes with the control plane rented from AWS":

- **AWS manages the control plane** — kube-apiserver, etcd, kube-scheduler, kube-controller-manager, cloud-controller-manager. You never see these instances, can't SSH into them, and don't pay per-instance for them (flat ~$0.10/hr per cluster). AWS runs the control plane **across 3 Availability Zones** in an **AWS-owned VPC**, with automatic scaling of the API server, multi-AZ etcd replication, automated backups, and single-tenant isolation (your control plane is not shared with other customers).
- **You manage the data plane** — worker nodes (EC2 / Fargate), the pods on them, networking config, add-on versions, and everything you deploy.

```
Control Plane (AWS-managed):        Worker Nodes (yours):
  kube-apiserver                      kubelet
  etcd (multi-AZ, cluster state)      kube-proxy
  kube-scheduler                      container runtime (containerd)
  kube-controller-manager             aws-node (VPC CNI)
  cloud-controller-manager            pod-identity-agent (optional)
```

**Why this matters in practice:**
- You cannot tune etcd, see control-plane metrics beyond what AWS exposes (CloudWatch + control plane logs), or restore etcd yourself. DR therefore means *recreating clusters and re-applying manifests* (GitOps!), not etcd snapshots.
- Control-plane upgrades are a managed API call; node upgrades are your job.

## 1.2 Control Plane ↔ Node Communication

- Control plane lives in an AWS-managed VPC; nodes live in **your customer VPC**.
- AWS places **cross-account Elastic Network Interfaces (ENIs)** into your subnets. The kubelet talks to the API server through these ENIs (or a public endpoint), and the API server reaches into your VPC (for `kubectl exec/logs`, webhooks) through the same ENIs.
- **Cluster endpoint access modes:**
  - **Public** (default): API server reachable from internet (protected by IAM + TLS). Can restrict by CIDR.
  - **Private**: API server only reachable inside the VPC (via the ENIs + Route53 private hosted zone).
  - **Public + Private**: nodes talk privately; admins can still reach it externally. Common production choice; *private-only* is the most secure.

## 1.3 Data Plane Options (Node Types)

| Type | Who manages what | Use case |
|------|------------------|----------|
| **Managed Node Groups (MNG)** | AWS provisions EC2 via an ASG, handles AMI updates, drains nodes on update, labels/taints support | Default choice for most workloads |
| **Self-managed nodes** | You build the ASG, AMI, bootstrap script (`bootstrap.sh`), lifecycle | Custom AMIs, exotic configs, Windows edge cases |
| **Fargate profiles** | No nodes at all — each pod runs in its own micro-VM | Spiky/batch workloads, strong isolation, no node ops. Limitations: no DaemonSets, no EBS (EFS only), no GPUs, no privileged pods |
| **Karpenter-provisioned** | Karpenter creates right-sized EC2 instances just-in-time (no ASG) | Best cost/speed; heterogeneous instance types; Spot |
| **EKS Auto Mode** | AWS manages nodes end-to-end (built-in Karpenter, built-in add-ons) | Minimal-ops clusters (newer offering) |

## 1.4 What Makes EKS Different from Vanilla Kubernetes

1. **Networking = AWS VPC CNI**: pods get *real VPC IPs* (routable secondary private IPs), not overlay IPs. CoreDNS and kube-proxy ship as managed add-ons.
2. **Identity = IAM**: humans authenticate with IAM (mapped to RBAC via **Access Entries**, the modern replacement for the `aws-auth` ConfigMap); pods get AWS permissions via **IRSA** or **EKS Pod Identity** — no static keys.
3. **Storage = CSI drivers**: EBS CSI (block, ReadWriteOnce), EFS CSI (shared NFS, ReadWriteMany), FSx CSI.
4. **Scaling = Cluster Autoscaler or Karpenter** for nodes, plus standard HPA/VPA for pods.
5. **Load balancing = AWS Load Balancer Controller**: Service type LoadBalancer → NLB; Ingress → ALB.

## 1.5 Architectural Blueprint

```
AWS-Managed Control Plane (hidden VPC, spread across 3 AZs)
┌────────────────────────────────────────────────────────────────────┐
│  kube-apiserver │ etcd (multi-AZ) │ scheduler │ controller-manager │
└───────────────────────────────┬────────────────────────────────────┘
                                │ Cross-account ENIs / private endpoint
Customer VPC                    ▼
┌────────────────────────────────────────────────────────────────────┐
│ Data Plane                                                         │
│ ┌──────────────────────────┐   ┌─────────────────────────────────┐ │
│ │ Managed Node Group (EC2) │   │ AWS Fargate (serverless)        │ │
│ │  [kubelet] [kube-proxy]  │   │  [micro-VM per pod]             │ │
│ │  [aws-node (VPC CNI)]    │   │  (VPC CNI under the hood)       │ │
│ │  [pod-identity-agent]    │   │                                 │ │
│ └──────────────────────────┘   └─────────────────────────────────┘ │
└────────────────────────────────────────────────────────────────────┘
```

---

# 2. Objects (Kubernetes Core, EKS Context)

## 2.1 Pod

The smallest deployable unit. All containers in a pod share the **network namespace** (one IP, talk over localhost) and can share **volumes**. Pods are ephemeral: on EKS with the VPC CNI, each pod consumes a real VPC IP, which is why IP planning matters (see §3).

```yaml
spec:
  containers:
  - name: app
    image: myapp:v1
    resources:
      requests: { cpu: "100m", memory: "128Mi" }   # scheduler placement + QoS
      limits:   { cpu: "500m", memory: "512Mi" }   # runtime hard cap
    readinessProbe:                                # gate traffic
      httpGet: { path: /health, port: 3000 }
      initialDelaySeconds: 5
    livenessProbe:                                 # restart if hung
      httpGet: { path: /health, port: 3000 }
      failureThreshold: 3
```

**Pod lifecycle:** `Pending → Running → Succeeded/Failed`. `restartPolicy: Always | OnFailure | Never`.

## 2.2 ReplicaSet & Deployment

- **ReplicaSet** keeps N identical pods alive. You almost never write one directly.
- **Deployment** manages ReplicaSets and gives you **rolling updates + rollbacks**. Each new pod template hash = a new ReplicaSet; old ones are kept for `revisionHistoryLimit` revisions so `rollout undo` works.

```yaml
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1          # 1 extra pod allowed above desired count
      maxUnavailable: 0    # never dip below desired count → zero-downtime
  selector:
    matchLabels: { app: myapp }
  template:
    metadata:
      labels: { app: myapp }
```

`maxUnavailable: 0, maxSurge: 1` = safest (needs spare capacity). `maxUnavailable: 1, maxSurge: 0` = no extra capacity needed but drops one replica during rollout.

```bash
kubectl rollout status deployment/myapp
kubectl rollout history deployment/myapp
kubectl rollout undo deployment/myapp --to-revision=2
```

## 2.3 Stateless vs Stateful, StatefulSet

**Stateless apps** keep no data between requests (state lives in RDS/ElastiCache/S3). Any replica can serve any request; pods are interchangeable; scaling is trivial; a restarted pod gets a new name/IP and nothing is lost.

**Stateful apps** (databases, Kafka, Elasticsearch) need:
- **Stable identity**: StatefulSet pods are named `db-0, db-1, db-2`, created/deleted **in order**, and keep their name across restarts.
- **Stable storage**: `volumeClaimTemplates` creates one PVC *per pod* (`data-db-0`, `data-db-1`…); the PVC (and its EBS volume) survives pod deletion and re-attaches to the replacement pod.
- **Stable DNS**: requires a **headless Service** (`clusterIP: None`) → `db-0.db-svc.ns.svc.cluster.local`.

```yaml
kind: StatefulSet
spec:
  serviceName: db-svc            # the headless service
  replicas: 3
  volumeClaimTemplates:
  - metadata: { name: data }
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: gp3
      resources: { requests: { storage: 20Gi } }
```

**EKS gotcha:** EBS volumes are **zonal**. A StatefulSet pod whose PVC lives in `ap-south-1a` can only be rescheduled onto nodes in `1a`. Use `WaitForFirstConsumer` binding and spread replicas deliberately.

## 2.4 DaemonSet

One pod per node (or per matching node via nodeSelector/affinity). New node joins → DaemonSet pod automatically lands on it. EKS itself uses DaemonSets: `aws-node` (VPC CNI), `kube-proxy`, `pod-identity-agent`. You'll add: Fluent Bit (logs), node-exporter (metrics), security agents. DaemonSets **don't run on Fargate** (no node to own).

## 2.5 Init Containers

Run **sequentially, each to completion, before** app containers start. If one fails, the pod restarts (per restartPolicy). Uses: wait for a dependency, run DB migrations, fetch config/certs, set kernel params.

```yaml
initContainers:
- name: wait-for-db
  image: busybox
  command: ['sh', '-c', 'until nc -z db 5432; do sleep 2; done']
```

## 2.6 Sidecar Containers

Run **alongside** the main container for the pod's whole life: log shippers, TLS/SSL termination, proxies (Envoy in Istio), config reloaders, adapters that reshape output (app logs → Prometheus format). Since K8s 1.28+, **native sidecars** = init containers with `restartPolicy: Always` — they start before the app, restart independently, and terminate after the app (fixes the classic "Job never completes because the sidecar is still running" problem).

## 2.7 Services

A Service gives a **stable virtual IP + DNS name** in front of an ever-changing set of pod IPs, selected by labels. Matching pods are tracked in **EndpointSlices**; kube-proxy programs iptables/IPVS so the VIP load-balances to pod IPs. Only pods passing their **readinessProbe** are in the endpoints.

| Type | Reach | EKS implementation |
|------|-------|--------------------|
| **ClusterIP** | Internal only (default) | Virtual IP inside cluster |
| **NodePort** | `<NodeIP>:30000–32767` | Rarely used directly; building block |
| **LoadBalancer** | Internet/VPC via cloud LB | AWS LB Controller provisions an **NLB** |
| **ExternalName** | DNS CNAME to external name | e.g. point `db` at an RDS endpoint |
| **Headless** (`clusterIP: None`) | DNS returns pod IPs directly | StatefulSets, client-side LB |

```yaml
spec:
  type: ClusterIP
  selector: { app: myapp }
  ports:
  - port: 80          # service port
    targetPort: 3000  # container port
```

## 2.8 Ingress

An **Ingress resource** declares L7 routing (host/path → Service); an **Ingress controller** implements it. On EKS the **AWS Load Balancer Controller** turns Ingress into an **ALB** (host/path routing, TLS via ACM, WAF integration). nginx-ingress is the common cloud-agnostic alternative (one NLB in front of nginx pods).

```yaml
metadata:
  annotations:
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip        # ALB → pod IPs directly (VPC CNI!)
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:...
spec:
  ingressClassName: alb
  rules:
  - host: myapp.example.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service: { name: api-svc, port: { number: 80 } }
  tls:
  - hosts: [myapp.example.com]
    secretName: myapp-tls          # or use ACM via annotation
```

`target-type: ip` is an EKS superpower: because pods have real VPC IPs, the ALB can target pods **directly**, skipping the NodePort hop.

## 2.9 ConfigMaps & Secrets (summary — details in §12)

```yaml
envFrom:
- configMapRef: { name: app-config }
- secretRef:    { name: app-secrets }
volumes:
- name: config
  configMap: { name: app-config }
volumeMounts:
- name: config
  mountPath: /etc/app
  readOnly: true
```

Env vars are frozen at container start (restart to pick up changes); mounted files auto-update (~1 min delay) but the app must re-read them.

## 2.10 Namespaces, Labels, Annotations

- **Namespaces**: logical isolation boundary — scope for names, RBAC, quotas, NetworkPolicies. Typical layout: per environment (`dev`/`staging`/`prod` — better as separate clusters for prod), per team, or per customer (multi-tenancy).
- **Labels**: identifying key/values used by selectors (Services, ReplicaSets, NetworkPolicies, affinity all match on labels).
- **Annotations**: non-identifying metadata; on EKS heavily used to configure controllers (ALB annotations, IRSA role ARN on ServiceAccounts, topology hints).

## 2.11 Jobs & CronJobs

- **Job**: run pods to completion. `completions` (total successes needed), `parallelism` (concurrent pods), `backoffLimit` (retries), `activeDeadlineSeconds` (timeout), `ttlSecondsAfterFinished` (auto-cleanup). `restartPolicy` must be `OnFailure` or `Never`.
- **CronJob**: Jobs on a schedule. `schedule: "0 2 * * *"`, `concurrencyPolicy: Allow|Forbid|Replace`, `startingDeadlineSeconds`, history limits. Great fit for Fargate (pay only while running).

---

# 3. EKS Networking

## 3.1 Overlay Networks vs AWS VPC CNI

**Traditional overlay/bridge networking** (Flannel, Calico overlay — what most self-managed clusters use):
- Pods get virtual IPs from an internal range (e.g. `10.244.0.0/16`) via a bridge (`cbr0`).
- Cross-node traffic is **encapsulated** (VXLAN/Geneve): pod packet wrapped inside a node-to-node packet, unwrapped on arrival.
- Traffic leaving the cluster is **SNAT-ed** to the node IP — external systems (RDS, on-prem) only ever see node IPs.
- Drawbacks: encapsulation/decapsulation costs CPU and adds latency; pod IPs aren't routable from outside; security groups can't see individual pods.

**AWS VPC CNI (`aws-node` DaemonSet)** — the EKS default:
- **No overlay.** Every pod gets a **real, routable secondary private IP from your VPC subnet**. Pods are first-class VPC citizens.
- How it works: `aws-node` attaches **secondary ENIs** to the EC2 instance, allocates **secondary private IPs** on those ENIs, and assigns them to pod **veth pairs**.
- Benefits: native VPC routing speed (zero encapsulation), direct pod↔RDS/ElastiCache connectivity without SNAT, VPC Flow Logs see pod IPs, **Security Groups for Pods**, ALB `target-type: ip`.
- Cost of this design: **pods consume VPC IPs** → IP exhaustion is a real operational problem.

## 3.2 IP Exhaustion — Why It Happens and How to Fix It

**Why it happens:**
1. **Direct VPC allocation**: every pod takes a subnet IP. Many small pods on small CIDRs → depletion. Pods stuck **Pending** with "failed to assign an IP address".
2. **ENI/instance limits**: max pods per node = `(#ENIs × (IPs per ENI − 1)) + 2`, both bounded by instance type. A `t3.medium` (3 ENIs × 6 IPs) caps at 17 pods; an `m5.large` at 29.
3. **Warm pools**: the CNI's IPAM pre-allocates warm ENIs/IPs (`WARM_ENI_TARGET=1` default = a whole spare ENI's worth of IPs held per node) so pods start fast — burning subnet IPs before any pod needs them.

**Fixes (in order of preference):**

1. **Prefix Delegation** (`ENABLE_PREFIX_DELEGATION=true`): each ENI slot holds a **/28 prefix (16 IPs)** instead of 1 IP → ~16× pod density per node, dramatically fewer ENI operations. Modern default recommendation (Nitro instances).
2. **Custom Networking** (secondary CIDR) — pods draw IPs from a *different* CIDR than nodes:
   - Associate a **secondary CIDR** to the VPC (commonly `100.64.0.0/16` — CG-NAT space, huge and non-conflicting).
   - Create **pod subnets** per AZ in that CIDR; wire route tables/NAT.
   - Set `AWS_VPC_K8S_CNI_CUSTOM_NETWORK_CFG=true` on `aws-node`.
   - Create **ENIConfig CRDs** (one per AZ) naming the pod subnet + security groups; set `ENI_CONFIG_LABEL_DEF=topology.kubernetes.io/zone` so nodes auto-pick their AZ's config.
   - **Recycle nodes** to apply. New pods get `100.64.x.x` while nodes stay on the primary CIDR.
3. **Tune warm targets**: `WARM_IP_TARGET=5` / `MINIMUM_IP_TARGET` instead of a full warm ENI (trades pod-start latency for IP savings).
4. **Right-size subnets up front**: dedicate large private subnets to EKS (a /19 per AZ is not extravagant).
5. **IPv6 clusters**: effectively unlimited pod IPs (new clusters only; ecosystem caveats).

## 3.3 Security Groups for Pods

Normally the node's security group applies to all its pods. With the VPC CNI you can attach **security groups to individual pods** via a `SecurityGroupPolicy` CRD (pods matching a label selector get dedicated branch ENIs with their own SGs). Use case: only the `payments` pods may open 5432 to the RDS SG — not everything on the node.

## 3.4 Network Policies

- Default Kubernetes behavior: **all pods can talk to all pods**.
- A **NetworkPolicy** is a pod-level firewall. The moment *any* policy selects a pod, that pod becomes **default-deny for the covered direction** (Ingress and/or Egress) — only explicitly allowed traffic flows.
- Policies are **additive** (multiple policies union together); there's no "deny" rule — you deny by not allowing.
- **Needs an engine to enforce**: the VPC CNI has native NetworkPolicy support (enable `enableNetworkPolicy: true` on the add-on), or run **Calico/Cilium** in policy-only mode. Without an engine, policies are silently ignored.

```yaml
kind: NetworkPolicy
metadata: { name: api-allow-frontend }
spec:
  podSelector:
    matchLabels: { app: api }
  policyTypes: [Ingress, Egress]
  ingress:
  - from:
    - podSelector: { matchLabels: { app: frontend } }        # same-ns pods
    - namespaceSelector: { matchLabels: { name: monitoring } } # other-ns pods
    ports:
    - { protocol: TCP, port: 3000 }
  egress:
  - to:
    - podSelector: { matchLabels: { app: db } }
    ports: [{ protocol: TCP, port: 5432 }]
  - to: []                                   # allow DNS
    ports: [{ protocol: UDP, port: 53 }]
```

**Gotcha:** when you add Egress policies, remember to allow **DNS (53/UDP to CoreDNS)** or everything breaks mysteriously.

**Common baseline:** a default-deny policy per namespace, then allow-lists per app:
```yaml
kind: NetworkPolicy
metadata: { name: default-deny-all }
spec:
  podSelector: {}          # all pods in namespace
  policyTypes: [Ingress, Egress]
```

## 3.5 DNS (CoreDNS) and Service Discovery

- **CoreDNS** (managed add-on, runs as a Deployment) answers `<svc>.<ns>.svc.cluster.local` → ClusterIP; StatefulSet pods get `<pod>.<headless-svc>.<ns>.svc.cluster.local`.
- Same-namespace pods can use just `<svc>`.
- Scale CoreDNS with cluster size (or enable the **cluster-proportional-autoscaler**); DNS throttling shows up as intermittent `getaddrinfo` timeouts. **NodeLocal DNSCache** is the standard fix for heavy-DNS clusters.

## 3.6 Exposing Traffic: NLB, ALB, and Topology

- `Service type: LoadBalancer` + AWS LB Controller → **NLB** (L4, static IPs possible, preserves source IP with `target-type: ip`).
- `Ingress` + AWS LB Controller → **ALB** (L7: host/path routing, ACM TLS, WAF, OIDC auth, weighted target groups for canary).
- **Topology Aware Routing** keeps traffic within the same AZ (saves cross-AZ data charges, cuts latency) for chatty east-west services:

```yaml
kind: Service
metadata:
  name: service-b
  annotations:
    service.kubernetes.io/topology-mode: Auto   # prefer same-zone endpoints
```

Requires enough endpoints per zone to be safe; otherwise it falls back to cluster-wide.

---

# 4. Security

Think of EKS security in four layers: **cluster access (AuthN/AuthZ)** → **pod-to-AWS permissions** → **runtime/pod security** → **network security** (§3.4).

## 4.1 The API Request Pipeline

Every request to the API server passes: **Authentication** (who are you? — IAM on EKS) → **Authorization** (RBAC: may you do this?) → **Admission controllers** (mutate/validate the object before etcd).

## 4.2 Cluster Authentication: IAM → RBAC

- **EKS Access Entries** (modern) map IAM principals to Kubernetes identities and can attach **EKS Access Policies** (AmazonEKSClusterAdminPolicy, AmazonEKSViewPolicy, …) or hand off to RBAC groups. Replaces the old, easy-to-break `aws-auth` ConfigMap (lock yourself out by mangling it — a classic incident).
- Flow: `kubectl` → `aws eks get-token` (SigV4-signed STS token) → API server validates the IAM identity → maps to a user/groups → RBAC evaluates.

```bash
aws eks create-access-entry --cluster-name my-cluster \
  --principal-arn arn:aws:iam::111122223333:role/DevRole
aws eks associate-access-policy --cluster-name my-cluster \
  --principal-arn arn:aws:iam::111122223333:role/DevRole \
  --policy-arn arn:aws:eks::aws:cluster-access-policy/AmazonEKSViewPolicy \
  --access-scope type=namespace,namespaces=dev
```

## 4.3 RBAC

| Object | Scope | Grants |
|--------|-------|--------|
| **Role** | one namespace | verbs on resources in that namespace |
| **ClusterRole** | cluster-wide | cluster resources (nodes, PVs) or reusable rule sets |
| **RoleBinding** | one namespace | binds Role *or* ClusterRole to subjects in that ns |
| **ClusterRoleBinding** | cluster-wide | binds ClusterRole everywhere |

```yaml
kind: Role
metadata: { name: pod-reader, namespace: dev }
rules:
- apiGroups: [""]                      # "" = core API group
  resources: ["pods", "pods/log"]
  verbs: ["get", "list", "watch"]
---
kind: RoleBinding
metadata: { name: read-pods, namespace: dev }
subjects:
- { kind: ServiceAccount, name: ci-runner, namespace: ci }
roleRef:
  { kind: Role, name: pod-reader, apiGroup: rbac.authorization.k8s.io }
```

- RBAC is **allow-only**: no deny rules; everything not granted is denied.
- Debug with `kubectl auth can-i delete pods --as system:serviceaccount:ci:ci-runner -n dev`.
- Principle of least privilege: avoid `cluster-admin` bindings, avoid `*` verbs/resources, prefer namespace-scoped Roles.

## 4.4 ServiceAccounts

Identity for **pods** (humans use IAM). Every namespace has a `default` SA; pods mount a projected, expiring token for talking to the K8s API. Best practices: one SA per app, `automountServiceAccountToken: false` when the app doesn't call the K8s API, bind minimal RBAC. On EKS the SA is also the anchor for **IRSA** (§6).

## 4.5 SecurityContext (runtime hardening)

```yaml
spec:
  securityContext:                    # pod-level
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 2000                     # volume file ownership
    seccompProfile: { type: RuntimeDefault }
  containers:
  - name: app
    securityContext:                  # container-level (overrides pod)
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities: { drop: ["ALL"] }
```

`privileged: true` ≈ root on the node — never in app workloads.

## 4.6 Pod Security Standards (PSS)

PodSecurityPolicy was removed (v1.25); replaced by the built-in **Pod Security Admission** controller driven by **namespace labels**:

- Profiles: `privileged` (no restrictions) / `baseline` (blocks known escalations) / `restricted` (hardened: non-root, dropped caps, seccomp).
- Modes: `enforce` (reject), `audit` (log), `warn` (client warning).

```bash
kubectl label ns prod \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/warn=restricted
```

For richer, custom rules use policy engines (§20).

## 4.7 Image & Supply Chain Security

- Private registry (**ECR**) + `imagePullSecrets` handled automatically via node IAM role for ECR.
- **Scan images**: ECR enhanced scanning (Inspector) or Trivy in CI; block criticals.
- Minimal/distroless base images; pin **digests** not mutable tags; sign images (cosign) and verify at admission.
- **ECR pull-through cache** for Docker Hub rate limits.

## 4.8 Node & Control Plane Hardening

- Nodes: **Bottlerocket** (minimal, security-focused OS) or regularly rotated EKS-optimized AMIs; no SSH — use **SSM Session Manager**; **IMDSv2 required** with hop limit 1 (so pods can't steal the node role via metadata).
- Control plane: private endpoint where possible, enable **audit logs** (§11), **envelope encryption of secrets with KMS** (§12).

---

# 5. Volumes & Storage

## 5.1 The Storage Object Model

- **Volume** (pod-level): lives and dies with the pod (`emptyDir`) or references something external.
- **PersistentVolume (PV)**: a cluster-wide record of an actual piece of storage (an EBS volume, EFS access point…).
- **PersistentVolumeClaim (PVC)**: a namespaced *request* ("10Gi, ReadWriteOnce, class gp3"). Pods mount **PVCs**, never PVs directly — this decouples "what the app needs" from "how it's provided".
- **StorageClass**: a template describing *how* to provision (which CSI driver, disk type, encryption, IOPS). PVC references a class → the CSI driver creates the PV **dynamically**.

```
Pod → PVC (request) → StorageClass (how) → CSI driver → PV (the actual EBS/EFS) 
```

## 5.2 Pod-level Volumes

- `emptyDir`: scratch space shared by the pod's containers; deleted with the pod. (`medium: Memory` = tmpfs.)
- `hostPath`: node filesystem — avoid in apps (ties pod to a node; security risk); fine for DaemonSets reading `/var/log`.
- `configMap` / `secret` / `downwardAPI` / `projected`: config-as-files.

## 5.3 EBS CSI Driver (block storage)

- **ReadWriteOnce**, attached to a single node. The default for databases/StatefulSets.
- **Zonal!** An EBS volume in `ap-south-1a` can only mount on nodes in `1a`.
- Managed add-on; needs an IAM role (IRSA/Pod Identity) to call EC2 APIs.

```yaml
kind: StorageClass
metadata: { name: gp3 }
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  encrypted: "true"
  # iops: "6000"  throughput: "250"
volumeBindingMode: WaitForFirstConsumer     # create the volume in the AZ where the pod lands
allowVolumeExpansion: true
reclaimPolicy: Delete                       # or Retain for keep-after-PVC-delete
---
kind: PersistentVolumeClaim
metadata: { name: data-pvc }
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: gp3
  resources: { requests: { storage: 20Gi } }
```

- **`WaitForFirstConsumer`** matters: with the default `Immediate`, the volume might be created in an AZ where the pod can't schedule.
- **Expansion**: edit the PVC size upward (with `allowVolumeExpansion: true`); no shrink.
- **Snapshots**: `VolumeSnapshotClass` + `VolumeSnapshot` CRDs → EBS snapshots (backup path, see §13).

## 5.4 EFS CSI Driver (shared file storage)

- **ReadWriteMany** — many pods across nodes **and AZs** mount the same filesystem (NFS).
- Use: shared content (CMS uploads), ML training data, **the only persistent storage for Fargate pods**.
- Slower and pricier per GB than EBS; not for databases.
- Pattern: one EFS filesystem, **access points** per app, static or dynamic provisioning.

## 5.5 Choosing Storage

| Need | Choice |
|------|--------|
| Database / single-writer | EBS (gp3) via StatefulSet |
| Shared across pods/AZs | EFS |
| High-perf HPC / Lustre | FSx CSI |
| Scratch | emptyDir |
| Object data | S3 from the app (or Mountpoint S3 CSI) |

**Reclaim policy** — `Delete`: PV + EBS volume destroyed when PVC is deleted (default for dynamic). `Retain`: PV kept (`Released`) for manual recovery — safer for production data.

---

# 6. Access Management (IAM ↔ Kubernetes)

Two distinct problems: **humans/CI getting into the cluster** (§4.2 Access Entries) and **pods getting AWS permissions** — covered here.

## 6.1 The Anti-pattern: Node Instance Profile

Attaching S3/DynamoDB policies to the **node role** gives *every pod on the node* those permissions. No least privilege, no auditability per app. Only baseline node permissions belong there (ECR pull, CNI, CloudWatch agent).

## 6.2 IRSA — IAM Roles for Service Accounts (OIDC federation)

Pods assume a dedicated IAM role via the cluster's OIDC identity provider:

1. Cluster gets an **OIDC provider** registered in IAM.
2. An IAM role's **trust policy** says: "tokens from this OIDC provider whose `sub` equals `system:serviceaccount:<ns>:<sa>` may assume me."
3. The ServiceAccount is annotated with the role ARN; EKS's webhook injects a **projected, auto-rotating web identity token** + env vars into pods using that SA.
4. AWS SDKs automatically exchange the token via **STS AssumeRoleWithWebIdentity** for temporary credentials.

```bash
eksctl utils associate-iam-oidc-provider --cluster my-cluster --approve
eksctl create iamserviceaccount \
  --cluster my-cluster --namespace myapp --name myapp-sa \
  --attach-policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess \
  --approve
```

Trust policy condition (auto-created):
```json
{ "Condition": { "StringEquals": {
    "oidc.eks.<region>.amazonaws.com/id/XXXX:sub": "system:serviceaccount:myapp:myapp-sa"
} } }
```

```yaml
# Pod side — just use the SA:
spec:
  serviceAccountName: myapp-sa
```

**Answer to "give one pod S3 access without giving all pods access":** IRSA/Pod Identity on that pod's ServiceAccount, nothing on the node role.

## 6.3 EKS Pod Identity (newer, simpler)

- Install the **eks-pod-identity-agent** add-on; create **pod identity associations** (`aws eks create-pod-identity-association --cluster ... --namespace myapp --service-account myapp-sa --role-arn ...`).
- Trust policy is a simple `pods.eks.amazonaws.com` principal — **no per-cluster OIDC provider**, roles are reusable across clusters, associations manageable via API.
- Prefer Pod Identity for new setups; IRSA remains for Fargate (Pod Identity agent is a DaemonSet) and cross-account edge cases.

| | IRSA | Pod Identity |
|--|------|--------------|
| Mechanism | OIDC federation + STS AssumeRoleWithWebIdentity | Node agent + EKS Auth API |
| Setup | OIDC provider per cluster + trust policy per role | One add-on + association API |
| Role reuse across clusters | Painful (trust policy per cluster) | Easy |
| Fargate | ✅ | ❌ |

---

# 7. High Availability

HA = the cluster keeps serving during *component* failures. Layered approach:

## 7.1 Control Plane
Already HA: AWS runs it across **3 AZs** with multi-AZ etcd. Nothing for you to do except not depend on a single API endpoint IP (use the DNS name).

## 7.2 Node/Zone Layer
- Node groups spanning **≥3 AZs** (or one MNG per AZ for EBS-heavy workloads so ASG rebalancing doesn't strand volumes).
- **Karpenter** or CAS to replace failed capacity automatically.

## 7.3 Workload Layer
- **replicas ≥ 2** (obviously) and spread them:

```yaml
# Prefer: Topology Spread Constraints (even distribution across AZs and nodes)
topologySpreadConstraints:
- maxSkew: 1
  topologyKey: topology.kubernetes.io/zone
  whenUnsatisfiable: DoNotSchedule        # hard rule for zones
  labelSelector: { matchLabels: { app: myapp } }
- maxSkew: 1
  topologyKey: kubernetes.io/hostname
  whenUnsatisfiable: ScheduleAnyway       # soft rule for nodes
  labelSelector: { matchLabels: { app: myapp } }
```

```yaml
# Or: pod anti-affinity (never two replicas on one node)
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
    - labelSelector: { matchLabels: { app: myapp } }
      topologyKey: kubernetes.io/hostname
```

- **PodDisruptionBudget** so maintenance can't take too many replicas down at once (§8.2).
- **Readiness probes** so only healthy pods receive traffic; **graceful shutdown** (`preStop` sleep + handle SIGTERM + `terminationGracePeriodSeconds`) so rollouts don't drop in-flight requests.

## 7.4 Traffic Layer
- ALB/NLB are inherently multi-AZ; enable **cross-zone load balancing** where appropriate.
- ExternalDNS + Route53 health checks for multi-cluster/multi-region routing (§13).

## 7.5 Dependencies
- CoreDNS: ≥2 replicas, spread across AZs (it's a single point of failure otherwise).
- Data tier: Multi-AZ RDS/Aurora, ElastiCache with replicas — HA of stateful backends usually belongs in managed services, not in-cluster.

---

# 8. Fault Tolerance

Fault tolerance = the system absorbs failures *gracefully*. Kubernetes gives you the machinery; you configure the guardrails.

## 8.1 Self-Healing Machinery (automatic)
- **Liveness probe fails** → container restarted.
- **Readiness probe fails** → pod pulled from Service endpoints (no traffic) until healthy — also your overload pressure valve.
- **Startup probe** → holds off liveness/readiness for slow-boot apps (JVMs) so they aren't killed mid-startup.
- **Node fails** → node controller marks it NotReady; after ~5 min tolerations expire, pods are evicted and rescheduled elsewhere. (EBS pods must wait for volume detach.)
- **Deployment controller** keeps replicas at desired count forever.

## 8.2 PodDisruptionBudget (voluntary disruptions)

Protects availability during **voluntary** disruptions — node drains, upgrades, Karpenter consolidation:

```yaml
kind: PodDisruptionBudget
spec:
  minAvailable: 2            # or maxUnavailable: 1 / percentages
  selector:
    matchLabels: { app: myapp }
```

- `kubectl drain` and the Eviction API **respect PDBs**; they'll wait rather than violate them. Involuntary failures (AZ outage, OOM) do **not** respect PDBs — that's what topology spread is for.
- Guardrail between app owners and platform ops: upgrades proceed only as fast as PDBs allow.
- **Anti-pattern**: PDB `minAvailable: 1` on a 1-replica app = drains block forever.

## 8.3 QoS Classes & Eviction (node under pressure)

When a node runs out of memory, kubelet evicts in this order:
1. **BestEffort** (no requests/limits) — first to die
2. **Burstable** (requests < limits) — by how far over request they are
3. **Guaranteed** (requests == limits for all containers, CPU & memory) — last

So: critical services → Guaranteed; normal apps → Burstable with honest requests; nothing important as BestEffort.

## 8.4 PriorityClass & Preemption (cluster out of capacity)

QoS decides eviction on a *single node under OOM*; **PriorityClass decides preemption at scheduling time across the cluster**. If a high-priority pod can't schedule, the scheduler **evicts lower-priority pods** to make room (respecting PDBs where possible; ties broken by QoS — BestEffort before Burstable).

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata: { name: high-priority-app }
value: 1000000                  # higher integer = higher priority
globalDefault: false
description: "Mission-critical payment pods"
---
kind: Pod
spec:
  priorityClassName: high-priority-app
```

Also the mechanism behind Spot strategies: batch jobs get low priority and are sacrificed first.

## 8.5 Topology Spread (involuntary disruptions)

PDBs guard **voluntary** disruption; **topologySpreadConstraints** guard **involuntary** ones (a whole AZ dies) by ensuring replicas are evenly spread across failure domains (`topology.kubernetes.io/zone`) — an AZ outage takes out 1/3 of replicas, not all of them. (YAML in §7.3.)

## 8.6 Application-level Patterns
Retries with backoff + jitter, timeouts, circuit breakers, idempotency, graceful SIGTERM handling. A service mesh (§21) can supply retries/timeouts/outlier detection without code changes.

---

# 9. Scheduling

The scheduler answers "which node?" in two phases: **Filter** (feasible nodes: enough resources? tolerations? affinity satisfied? volume AZ?) → **Score** (rank feasible nodes) → bind. Levers, from a pod's perspective:

```
                ┌─────────────────────────────────────────┐
                │      Pod Scheduling & Placement         │
                └────────────────────┬────────────────────┘
     ┌───────────────────┬───────────┴───────────────┬───────────────────┐
     ▼                   ▼                           ▼                   ▼
Node Affinity      Taints & Tolerations      Resource Requests     Dynamic Scaling
& Anti-Affinity    (node-driven exclusion)   & Limits (QoS)        (HPA, VPA, Karpenter)
(pod-driven attraction)
```

## 9.1 Resource Requests & Limits

- **request** = guaranteed minimum; what the scheduler subtracts from node capacity to place the pod.
- **limit** = runtime cap: CPU over limit → **throttled**; memory over limit → **OOMKilled**.
- Requests too low → noisy-neighbor OOMs; too high → wasted nodes (cost!). Use VPA-in-recommend-mode / Goldilocks to right-size.

## 9.2 nodeSelector & Node Affinity (pull toward nodes)

```yaml
nodeSelector: { disktype: ssd }               # simple equality

affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:      # HARD filter
      nodeSelectorTerms:
      - matchExpressions:
        - { key: node-type, operator: In, values: [gpu] }
    preferredDuringSchedulingIgnoredDuringExecution:     # SOFT preference
    - weight: 80
      preference:
        matchExpressions:
        - { key: topology.kubernetes.io/zone, operator: In, values: [ap-south-1a] }
```

"IgnoredDuringExecution" = rules apply at scheduling time only; already-running pods aren't moved if labels change.

## 9.3 Pod Affinity / Anti-Affinity (relative to other pods)

- **Affinity**: co-locate (cache next to app, `topologyKey: kubernetes.io/hostname`).
- **Anti-affinity**: separate (replicas across nodes/zones for HA — §7.3).
- More expensive for the scheduler than topology spread; prefer spread constraints for plain HA spreading.

## 9.4 Taints & Tolerations (push away from nodes)

- **Taint on a node repels** all pods that don't **tolerate** it. Affinity pulls pods in; taints keep pods out. Dedicated nodes need **both** (taint to keep others off + affinity/selector so the right pods land there).
- Effects: `NoSchedule` (block new), `PreferNoSchedule` (soft), `NoExecute` (block + **evict running** non-tolerating pods).

```bash
kubectl taint nodes gpu-node-1 gpu=true:NoSchedule
```
```yaml
tolerations:
- { key: gpu, operator: Equal, value: "true", effect: NoSchedule }
```

- Kubernetes itself uses NoExecute taints for node failure (`node.kubernetes.io/not-ready`, auto-tolerated for `tolerationSeconds: 300` — the ~5-min failover delay).
- EKS examples: GPU nodes, Spot node taints, Karpenter NodePool taints, `CriticalAddonsOnly`.

## 9.5 PriorityClass & Preemption — see §8.4

## 9.6 PDB and Topology Spread — see §8.2 / §8.5 (they constrain *de*-scheduling and placement)

## 9.7 Node Lifecycle Ops

```bash
kubectl cordon node1       # unschedulable, existing pods stay
kubectl drain node1 --ignore-daemonsets --delete-emptydir-data   # evict (respects PDBs)
kubectl uncordon node1
```

---

# 10. Cost Saving

## 10.1 Compute Purchasing
- **Spot instances**: up to ~90% off; 2-min interruption notice. Perfect for stateless, batch, CI. Karpenter handles Spot diversity + interruption gracefully (with SQS interruption queue). Keep critical singletons on On-Demand (`karpenter.sh/capacity-type` selectors / taints).
- **Savings Plans / RIs** for the steady-state On-Demand baseline.
- **Graviton (ARM)**: ~20–40% better price/perf — multi-arch images + Karpenter `kubernetes.io/arch: arm64`.
- **Fargate** for spiky/rare workloads (pay per pod-second, no idle nodes).

## 10.2 Bin-Packing & Node Efficiency
- **Karpenter consolidation** (`consolidationPolicy: WhenEmptyOrUnderutilized`): actively replaces underused nodes with fewer/cheaper ones — usually the single biggest saving.
- **Right-size requests** (the silent killer: requested-but-unused CPU/memory reserves node capacity you pay for). Tools: VPA recommend mode, Goldilocks, Kubecost.
- Fewer, larger nodes → better packing and fewer per-node daemons (but bigger blast radius — balance).

## 10.3 Autoscaling as Cost Control
- HPA scale-down, **scale to zero** for dev/off-hours (CronJob or KEDA cron scaler), CAS/Karpenter removing empty nodes.

## 10.4 Network & Storage Costs
- **Cross-AZ data transfer** is billed both directions — Topology Aware Routing (§3.6) for chatty services.
- **NAT Gateway** processing fees: VPC endpoints (S3/ECR/STS/CloudWatch) so cluster traffic to AWS APIs skips NAT.
- gp2 → **gp3** migration (cheaper + tunable IOPS); delete orphaned EBS volumes (Retain PVs pile up); ECR lifecycle policies.

## 10.5 Visibility
- **Kubecost / OpenCost** for per-namespace/team/label cost allocation; AWS **split cost allocation data** in CUR for pod-level costs; tag everything.

---

# 11. Monitoring, Logging & Auditing

## 11.1 Metrics
- **metrics-server** (add-on): live CPU/mem for `kubectl top` and **HPA** — no history.
- **Prometheus stack** (kube-prometheus-stack Helm chart or **Amazon Managed Prometheus (AMP)**):
  - **kube-state-metrics** — object states (deployment replicas, pod phases, PVC status)
  - **node-exporter** (DaemonSet) — node OS metrics
  - **cAdvisor** (in kubelet) — per-container usage
  - App metrics via `/metrics` endpoints + ServiceMonitor CRDs
- **Grafana / Amazon Managed Grafana** dashboards; **Alertmanager** → Slack/PagerDuty.
- **CloudWatch Container Insights** — the AWS-native alternative (agent or ADOT collector).
- Golden signals to alert on: pod restarts/CrashLoopBackOff, pending pods, node NotReady, HPA at max, PVC near full, API server latency, cert expiry.

## 11.2 Logging
- Containers write to **stdout/stderr** → kubelet stores on node (`/var/log/containers/*.log`) → logs **vanish with the pod** → ship them:
  - **Fluent Bit DaemonSet** → CloudWatch Logs / S3 / OpenSearch / **Loki** (+ Grafana).
  - Fargate: built-in Fluent Bit router (no DaemonSets possible).
- `kubectl logs -f pod [-c container] [--previous]` for live debugging (`--previous` = the crashed container's logs — key for CrashLoopBackOff).

## 11.3 Control Plane Logs & Auditing
- Enable **EKS control plane logging** → CloudWatch: `api`, **`audit`**, `authenticator`, `controllerManager`, `scheduler`.
- **Audit logs** answer "who did what, when": every API request with user, verb, object, source IP. Feed to CloudWatch Insights / SIEM; alert on exec-into-pod, secret reads, RBAC changes.
- **CloudTrail** covers the AWS side (eks:*, ec2:*, iam:* calls) — the two together give the full story.
- **Kubernetes Events** (`kubectl get events --sort-by=.lastTimestamp`) — scheduling failures, probe kills, image pulls; retained only ~1h, ship them if you need history (kubernetes-event-exporter).
- Runtime threat detection: **GuardDuty EKS Protection** (audit-log + runtime monitoring) or Falco.

## 11.4 Tracing
- **OpenTelemetry (ADOT)** → X-Ray / Jaeger / Tempo for request-level latency across microservices.

---

# 12. Secret Management

## 12.1 Native Secrets — What They Are (and Aren't)
- `kind: Secret` values are **base64-encoded, NOT encrypted** — anyone with `get secrets` RBAC (or etcd access) reads them.
- Baseline hardening:
  1. **KMS envelope encryption** for EKS secrets (encrypts them at rest *inside etcd* with your CMK) — enable at/after cluster creation.
  2. **RBAC**: tightly restrict `get/list secrets`; audit access (§11.3).
  3. Don't commit Secret manifests to git.

```bash
kubectl create secret generic db-cred \
  --from-literal=username=app --from-literal=password='S3cret!'
```

Consumed as env vars (`secretRef`) or mounted files (files preferred: not visible in `kubectl describe`, can rotate).

## 12.2 External Secret Stores (production pattern)
Keep the source of truth in **AWS Secrets Manager / SSM Parameter Store / Vault**, sync into the cluster:

- **External Secrets Operator (ESO)**: CRD-driven — a `SecretStore` (auth via IRSA) + `ExternalSecret` (which keys to fetch) → ESO creates/refreshes a native K8s Secret on an interval. Most popular pattern.

```yaml
kind: ExternalSecret
spec:
  refreshInterval: 1h
  secretStoreRef: { name: aws-sm, kind: ClusterSecretStore }
  target: { name: db-cred }                    # resulting k8s Secret
  data:
  - secretKey: password
    remoteRef: { key: prod/db, property: password }
```

- **Secrets Store CSI Driver + AWS provider**: mounts secrets **directly as files** into the pod (optionally never creating a K8s Secret at all) — strongest confidentiality, app reads files.
- **Sealed Secrets** (Bitnami): encrypt secrets so the *ciphertext* can live in git (GitOps-friendly); controller decrypts in-cluster.
- **Rotation**: Secrets Manager rotation + ESO refresh + app re-reading mounted files (or Reloader to bounce deployments on change).

**Rule of thumb:** source of truth in Secrets Manager/Vault; ESO or CSI to deliver; KMS + RBAC + audit as backstops; never in images, env-baked files, or plain git.

---

# 13. Disaster Recovery

DR = surviving *cluster/region-level* loss. Because AWS owns etcd, **you cannot snapshot/restore etcd** — EKS DR is built on *recreating from declarative sources + restoring data*.

## 13.1 The Strategy
1. **Cluster as code**: Terraform/eksctl/CDK defines the cluster; can be re-stood-up in any region.
2. **Workloads in git (GitOps)**: Argo CD/Flux re-applies everything to a fresh cluster automatically — your manifests *are* the backup of cluster state.
3. **Data**:
   - **Velero**: backs up K8s objects + PV data (EBS snapshots / restic) to S3 on schedule; restores namespaces or whole clusters. The standard K8s backup tool.
   - EBS snapshots (also via VolumeSnapshot CRDs), EFS AWS Backup, and DB-native backups (RDS automated backups/replicas) for the real data tier.
4. **Images**: ECR **cross-region replication** so a DR region can pull.
5. **Secrets**: Secrets Manager multi-region replication (another reason for §12.2).

## 13.2 DR Topologies (by RTO/RPO vs cost)
| Pattern | RTO | Cost | How |
|---|---|---|---|
| **Backup & restore** | hours | $ | Velero/state in S3; rebuild cluster on demand |
| **Pilot light** | tens of min | $$ | Minimal standby cluster in region B; scale on failover |
| **Warm standby** | minutes | $$$ | Scaled-down but fully running copy; Route53 failover |
| **Active-active** | ~0 | $$$$ | Both regions serve traffic (Route53 weighted/latency, Global Accelerator); data layer is the hard part |

## 13.3 Practicals
- Route53 **health-check failover** records / Global Accelerator in front of per-region ALBs.
- Test restores regularly (an untested backup is a hope, not a plan); game days.
- Watch for hidden single-region dependencies (KMS keys, IRSA OIDC ARNs, hardcoded region strings).

---

# 14. Custom Resource Definitions (CRDs) & Operators

## 14.1 CRDs
A **CRD extends the Kubernetes API** with your own types. After applying a CRD, `kubectl get certificates` or `kubectl get externalsecrets` works like built-ins — stored in etcd, secured by RBAC, watchable by controllers.

```yaml
kind: CustomResourceDefinition
metadata: { name: crontabs.example.com }
spec:
  group: example.com
  names: { kind: CronTab, plural: crontabs, shortNames: [ct] }
  scope: Namespaced
  versions:
  - name: v1
    served: true
    storage: true
    schema: { openAPIV3Schema: { ... } }     # validation schema
```

A CRD alone is just a schema — inert data. The behavior comes from a **controller**.

## 14.2 Operators = CRDs + Controller + Domain Knowledge
An operator watches its custom resources and runs a **reconciliation loop** encoding *human operational knowledge* — install, upgrade, backup, failover — of a complex app.

EKS clusters are full of operators you already rely on:
- **AWS Load Balancer Controller** (watches Ingress/Service → ALB/NLB)
- **Karpenter** (NodePool/NodeClaim CRDs → EC2)
- **External Secrets Operator**, **cert-manager** (Certificate CRD → ACME certs), **Prometheus Operator** (ServiceMonitor), **Argo CD** (Application CRD), **Crossplane** (AWS resources as CRDs)
- Database operators: CloudNativePG, Strimzi (Kafka), OpenSearch operator

Build your own with **Kubebuilder / Operator SDK** when you find yourself writing runbooks that a controller could execute.

## 14.3 Admission Webhooks (how many operators hook in)
- **Mutating** webhooks modify objects on the way in (Istio injecting sidecars, IRSA webhook injecting env/token).
- **Validating** webhooks accept/reject (policy engines, §20).

---

# 15. Operating (Day-2 Operations)

## 15.1 kubeconfig & Contexts
```bash
aws eks update-kubeconfig --name my-cluster --region ap-south-1
aws eks update-kubeconfig --name my-cluster --alias dev-cluster   # multi-cluster
kubectl config get-contexts
kubectl config use-context dev-cluster
kubectl config set-context --current --namespace=myapp
```

## 15.2 Everyday kubectl
```bash
kubectl get pods -n myns -o wide
kubectl describe pod mypod                       # Events section = debugging goldmine
kubectl logs mypod -c mycontainer --previous     # crashed container's logs
kubectl exec -it mypod -- sh
kubectl apply -f manifest.yaml --dry-run=client  # validate without applying
kubectl diff -f manifest.yaml                    # what would change
kubectl rollout status|history|undo deployment/myapp
kubectl scale deployment myapp --replicas=5
kubectl top pods --sort-by=memory ; kubectl top nodes
kubectl get events --sort-by=.lastTimestamp
kubectl port-forward svc/myapp 8080:80
kubectl explain deployment.spec.strategy         # inline API docs
kubectl debug -it mypod --image=busybox --target=app   # ephemeral debug container
kubectl api-resources
```

## 15.3 eksctl / node ops
```bash
eksctl get cluster
eksctl get nodegroup --cluster my-cluster
eksctl scale nodegroup --cluster my-cluster --name general --nodes 5
kubectl get nodes -o wide
kubectl describe node <node>          # capacity, allocatable, taints, conditions, pods
kubectl cordon <node> ; kubectl drain <node> --ignore-daemonsets --delete-emptydir-data ; kubectl uncordon <node>
```

## 15.4 Node Auto-Repair & Rotation
- MNG health checks replace failed nodes; **node auto-repair** (newer MNG feature) reacts to kubelet/NotReady conditions.
- AMI rotation: MNG rolling update (respects PDBs) or Karpenter **drift** replacement; Bottlerocket for minimal patch surface.
- Handle **Spot interruptions**: Karpenter interruption queue or AWS Node Termination Handler drains on the 2-min warning.

## 15.5 Multi-Environment / Multi-Tenancy
- Prod in its **own cluster**; dev/staging can share a cluster with namespace isolation (quotas + NetworkPolicies + RBAC).
- Per-customer environments: namespace + Helm release per customer (see FDE scenario §22.4).

---

# 16. Workload Management

## 16.1 Choosing the Controller
| Workload | Controller |
|---|---|
| Stateless service/API | Deployment |
| Database / broker / needs identity+storage | StatefulSet |
| Per-node agent | DaemonSet |
| Run-to-completion | Job |
| Scheduled task | CronJob |
| Event-driven / scale-to-zero | Deployment + KEDA (or Knative) |

## 16.2 Deployment Strategies
- **RollingUpdate** (default): gradual; tune `maxSurge`/`maxUnavailable`; readiness gates each step; instant `rollout undo`.
- **Recreate**: kill all, then start new — downtime; for apps where versions can't coexist (schema locks, singleton writers).
- **Blue-Green** (pattern): full green stack alongside blue → flip Service selector or ALB weighted target groups → instant cutover/rollback; 2× cost during switch.
- **Canary** (pattern): small % of traffic to v2, watch metrics, ramp. Implemented with a second Deployment + ALB weights, or automated by **Argo Rollouts / Flagger** (progressive delivery with metric-driven auto-rollback).

## 16.3 Dynamic Pod Scaling

### HPA — Horizontal Pod Autoscaler (more replicas)
```
                    ┌───────────────────────────┐
                    │   HPA Trigger Metrics     │
                    └─────────────┬─────────────┘
      ┌─────────────────────────┼─────────────────────────┐
      ▼                         ▼                         ▼
 Resource Metrics          Custom Metrics            External Metrics
 (CPU & memory via         (app metrics via          (infra metrics, e.g.
  metrics-server)          Prometheus Adapter)        SQS queue depth)
```
- Loop: every 15s, compute `desired = ceil(current × currentMetric / targetMetric)`.
- Non-CPU metrics worth scaling on: **RPS**, p95 latency, 5xx rate, **queue depth / Kafka consumer lag**, DB connection pool usage.
- v2 supports **multiple metrics** (scales to whichever demands most) and `behavior` (stabilization windows / rate policies to stop flapping).

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: web-app }
  minReplicas: 2
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: memory
      target: { type: Utilization, averageUtilization: 80 }
  - type: Pods
    pods:
      metric: { name: http_requests_per_second }
      target: { type: AverageValue, averageValue: "1000m" }   # 1 req/s per pod
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
```

### VPA — Vertical Pod Autoscaler (bigger pods)
Adjusts **requests/limits**; modes `Off` (recommendations only — safest, great for right-sizing), `Initial`, `Auto` (recreates pods). Don't pair VPA(Auto) with HPA on the *same* CPU/mem metric.

### KEDA — event-driven
Scalers for SQS, Kafka, Prometheus, cron, and ~70 more; **scale to zero**; generates HPAs under the hood.

## 16.4 Node Scaling: Cluster Autoscaler vs Karpenter

| | Cluster Autoscaler | Karpenter |
|--|-------------------|-----------|
| Mechanism | Scales existing **ASGs/node groups** | Calls EC2 directly, **no ASGs** |
| Speed | ~2–3 min | ~60s |
| Instance selection | Fixed per node group | Any type matching pod needs (right-sized JIT) |
| Spot | Basic | First-class (diversity + interruption handling) |
| Cost efficiency | Moderate | High (**consolidation** repacks nodes) |
| Config | ASG tags/config | `NodePool` / `EC2NodeClass` CRDs |

```yaml
kind: NodePool
spec:
  template:
    spec:
      requirements:
      - { key: karpenter.sh/capacity-type, operator: In, values: [spot, on-demand] }
      - { key: kubernetes.io/arch, operator: In, values: [amd64, arm64] }
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
  limits: { cpu: "1000" }
```

Flow: unschedulable Pending pods → Karpenter computes the cheapest instance(s) that fit them → launches → later consolidates.

---

# 17. Upgrades

## 17.1 Facts
- Kubernetes releases ~3/yr; EKS supports each minor ~14 months of **standard support**, then **extended support (extra cost)**.
- **One minor version at a time** (1.29 → 1.30 → 1.31); control plane upgrades are **not reversible**.
- Version skew: nodes may lag the API server by up to **3 minor versions**, but keep them close.

## 17.2 Zero-Downtime Upgrade Runbook
1. **Read release notes / check API deprecations** — `kubectl` + tools like **Pluto/kubent** to find removed APIs in your manifests; **EKS upgrade insights** flags issues.
2. **Upgrade control plane** (console / `aws eks update-cluster-version` / `eksctl upgrade cluster`) — AWS rolls it in-place across AZs; API server stays available (brief connection blips possible).
3. **Upgrade add-ons** to versions compatible with the new control plane (VPC CNI, CoreDNS, kube-proxy, EBS CSI — order per AWS docs).
4. **Upgrade nodes**:
   - **MNG rolling update**: new-AMI nodes come up → old nodes **cordoned & drained respecting PDBs** → terminated. `maxUnavailable` per node group controls pace.
   - **Karpenter**: bump AMI in EC2NodeClass → **drift** replaces nodes gradually.
   - Blue-green node groups (create new group, drain old) for extra caution.
5. **Validate**: workloads healthy, HPA working, no Pending pods, smoke tests.
6. Upgrade `kubectl`/`eksctl` clients.

**Prerequisites that make this safe:** PDBs on everything important (§8.2), ≥2 replicas, graceful shutdown, and topology spread — upgrades are just controlled drains.

---

# 18. Add-ons

**EKS managed add-ons** = AWS-curated, versioned, upgradable-via-API cluster components (vs self-managing Helm installs). Each can bind its own IAM role (IRSA/Pod Identity) — least privilege per component.

```bash
aws eks create-addon --cluster-name my-cluster --addon-name vpc-cni
aws eks create-addon --cluster-name my-cluster --addon-name aws-ebs-csi-driver \
  --service-account-role-arn arn:aws:iam::...:role/ebs-csi-role
aws eks describe-addon-versions --addon-name vpc-cni
aws eks update-addon --cluster-name my-cluster --addon-name coredns --addon-version v1.11.x
```

Core set: **vpc-cni**, **coredns**, **kube-proxy**, **aws-ebs-csi-driver**, **aws-efs-csi-driver**, **eks-pod-identity-agent**, snapshot-controller, ADOT, GuardDuty agent.

Commonly installed *non-managed* (Helm): AWS Load Balancer Controller, Karpenter, metrics-server, ExternalDNS, cert-manager, External Secrets Operator.

Config conflicts: add-ons support `--configuration-values` (e.g. CNI env vars) and `resolveConflicts: OVERWRITE|PRESERVE` on update.

---

# 19. GitOps & Continuous Delivery

## 19.1 The GitOps Model
- **Git is the single source of truth** for desired cluster state (manifests/Helm/Kustomize).
- An in-cluster agent (**Argo CD** or **Flux**) continuously **pulls** the repo and reconciles the cluster to match — the same reconciliation philosophy Kubernetes itself uses, one level up.
- **Pull > push**: no cluster credentials in CI; **drift detection** (manual `kubectl edit` gets reverted or flagged); rollback = `git revert`; the repo is an audit log; and DR becomes "point the agent at a fresh cluster" (§13).

## 19.2 Argo CD vs Flux
| | Argo CD | Flux |
|--|---------|------|
| UI | Rich web UI (sync status, diffs, resource tree) | CLI-first (+ Weave GitOps UI) |
| Model | `Application` CRD; app-centric | `Kustomization`/`HelmRelease` CRDs; toolkit-style |
| Multi-cluster | Hub-and-spoke from one Argo | Per-cluster agents |
| Extras | ApplicationSets (fan-out per cluster/env), sync waves/hooks | Native Helm controller, image automation |

```yaml
# Argo CD Application
kind: Application
spec:
  source:
    repoURL: https://github.com/org/deployments
    path: apps/myapp/overlays/prod
    targetRevision: main
  destination: { server: https://kubernetes.default.svc, namespace: myapp }
  syncPolicy:
    automated: { prune: true, selfHeal: true }
```

## 19.3 CI/CD Pipeline Shape
1. **CI** (GitHub Actions/GitLab/CodeBuild): test → build image → scan → push to **ECR** with immutable tag (git SHA).
2. CI commits the new tag to the **deployment repo** (Kustomize `newTag` / Helm values) — often via PR for prod.
3. **Argo CD/Flux syncs** the change to the cluster.
4. **Argo Rollouts / Flagger** optionally runs the canary analysis + auto-rollback (§16.2).

App repo (code) and deployment repo (manifests) are usually **separate**; environments = overlays/folders/branches per env.

## 19.4 Templating: Helm & Kustomize
- **Helm**: charts (templates + `values.yaml`), releases, rollbacks — the package manager (`helm upgrade --install myapp ./chart -f values-prod.yaml`).
- **Kustomize**: template-free base + per-env overlay patches, built into kubectl (`kubectl apply -k overlays/prod`).
- Common combo: third-party software via Helm, your own apps via Kustomize — both driven by Argo/Flux.

---

# 20. Policy & Governance

## 20.1 Why
RBAC says *who* can create objects; policy engines say *what those objects must look like* (no `latest` tags, must have limits, no privileged pods, required labels). Plus namespace-level guardrails so one tenant can't starve others.

## 20.2 Resource Governance
- **ResourceQuota** (per namespace): caps aggregate CPU/memory requests & limits, object counts (pods, services, PVCs, LoadBalancers).
- **LimitRange** (per namespace): default/min/max requests & limits per container — gives un-specified pods sane defaults and blocks node-hogging singles.

```yaml
kind: ResourceQuota
spec:
  hard: { requests.cpu: "20", requests.memory: 40Gi, limits.cpu: "40", pods: "50" }
---
kind: LimitRange
spec:
  limits:
  - type: Container
    default:        { cpu: 500m, memory: 512Mi }   # applied limit if unset
    defaultRequest: { cpu: 100m, memory: 128Mi }   # applied request if unset
    max:            { cpu: "2",  memory: 2Gi }
```

## 20.3 Policy Engines (admission webhooks)
- **Kyverno** (policies as YAML CRDs — easiest): validate ("every pod must set requests/limits"), **mutate** (add default securityContext), **generate** (auto-create default NetworkPolicy per new namespace), verify image signatures.
- **OPA Gatekeeper**: policies in Rego; ConstraintTemplates; powerful but steeper curve.
- Modes: warn/audit first, then enforce. Plus built-in **Pod Security Admission** (§4.6) for the standard profiles.

```yaml
# Kyverno flavor
kind: ClusterPolicy
spec:
  validationFailureAction: Enforce
  rules:
  - name: require-limits
    match: { resources: { kinds: [Pod] } }
    validate:
      message: "CPU/memory requests and limits are required"
      pattern:
        spec:
          containers:
          - resources:
              requests: { memory: "?*", cpu: "?*" }
              limits:   { memory: "?*", cpu: "?*" }
```

## 20.4 Blast Radius Control (putting it together)
```
                ┌─────────────────────────────────────────┐
                │ Infrastructure & Blast Radius Control   │
                └────────────────────┬────────────────────┘
     ┌───────────────────┬───────────┴───────────────┬───────────────────┐
     ▼                   ▼                           ▼                   ▼
 Namespaces         NetworkPolicies              RBAC &            ResourceQuotas &
 (logical           (traffic limits)             ServiceAccounts   LimitRanges
  boundary)                                      (permission caps)  (usage caps)
```
Namespaces isolate; NetworkPolicies contain lateral movement; RBAC/SAs contain permissions; quotas contain resource abuse; PDBs + node drain policies contain maintenance damage; PSS/Kyverno contain what can even be created. Multi-account (separate AWS accounts per env) is the outermost blast-radius ring.

---

# 21. Service Mesh & Advanced Traffic Management

## 21.1 What a Mesh Adds
A service mesh moves network concerns out of app code into infrastructure — classically an **Envoy sidecar** per pod (injected by a mutating webhook), all sidecars programmed by a control plane:

- **mTLS everywhere**: automatic cert issuance/rotation; encrypted + mutually authenticated pod-to-pod traffic; identity-based **authorization policies** ("only `frontend` may call `payments` POST /charge") — NetworkPolicy is L3/4, mesh policy is L7.
- **Traffic management**: fine-grained **canary weights** (1% → 5% → 50%), header-based routing, mirroring/shadowing, retries, timeouts, **circuit breaking / outlier detection**, fault injection for chaos tests.
- **Observability**: uniform L7 metrics (RPS, p50/p99, error rate per route), distributed traces, service graph — without touching app code.

## 21.2 Options on EKS
| Mesh | Notes |
|------|-------|
| **Istio** | Most featureful; sidecar or **ambient** (sidecar-less) mode; VirtualService/DestinationRule/AuthorizationPolicy CRDs |
| **Linkerd** | Lightweight, simplest ops, Rust micro-proxy; great "mTLS + retries + metrics" starter |
| **Cilium Service Mesh** | eBPF/kernel-level, sidecar-free; doubles as CNI + NetworkPolicy engine |
| ~~AWS App Mesh~~ | **Deprecated (EOL Sept 2026)** — don't start new work on it |

Costs: extra latency per hop (small), sidecar CPU/mem per pod, operational complexity, upgrade coupling. **Adopt when** you have many services + real mTLS/canary/L7-authz needs; skip for small clusters (ALB + NetworkPolicies + Argo Rollouts covers a lot).

## 21.3 Istio Traffic Split (canary example)
```yaml
kind: VirtualService
spec:
  hosts: [reviews]
  http:
  - route:
    - { destination: { host: reviews, subset: v1 }, weight: 90 }
    - { destination: { host: reviews, subset: v2 }, weight: 10 }
```

## 21.4 Gateway API (where traffic mgmt is heading)
The successor to Ingress: role-separated **GatewayClass / Gateway / HTTPRoute** with native weighted routing, header matching, cross-namespace delegation. Implemented by Istio, Cilium, NGINX, and AWS (via controller); meshes are converging on it for east-west too (GAMMA).

---

# 22. Troubleshooting Runbook (FDE Scenarios)

## 22.1 CrashLoopBackOff
```bash
kubectl describe pod <pod> -n myapp        # Events + Last State (exit code, OOMKilled?)
kubectl logs <pod> -n myapp --previous     # the crashed container's output
```
Common causes: bad env var (DB_URL typo), missing Secret/ConfigMap key, app crash on startup, too-aggressive liveness probe (add startupProbe), OOMKilled (raise memory limit), wrong command/entrypoint.
Exit codes: `1` app error · `137` = OOMKilled/SIGKILL · `139` segfault · `143` SIGTERM.

## 22.2 Pending Pods
```bash
kubectl describe pod <pod> -n myapp        # the Events tell you exactly why
```
Reads like: `Insufficient cpu/memory` (cluster full → autoscaler should react; check Karpenter logs), `didn't match node affinity/selector`, `had untolerated taint`, `volume node affinity conflict` (EBS in another AZ), `too many pods` (ENI/IP limit → §3.2), unbound PVC.

## 22.3 Quick Update / Rollback
```bash
kubectl set image deployment/backend backend=ghcr.io/org/backend:<sha> -n myapp
kubectl rollout status deployment/backend -n myapp
kubectl rollout undo deployment/backend -n myapp
```
(In GitOps shops: change the tag in git instead; Argo syncs it.)

## 22.4 New Customer Environment
```bash
kubectl create namespace customer-xyz
helm upgrade --install myapp ./charts/myapp -n customer-xyz -f values-xyz.yaml
```
Add: ResourceQuota + LimitRange + default-deny NetworkPolicy + RBAC scoped to the namespace.

## 22.5 Service Unreachable
Check in order: `kubectl get endpoints <svc>` empty? → selector/label mismatch or readiness failing → `describe svc` + `get pods --show-labels` → targetPort matches containerPort? → NetworkPolicy blocking? → (external) ALB target group health + security groups.

## 22.6 DNS Issues
Intermittent `getaddrinfo`/timeouts → CoreDNS overloaded (scale replicas / NodeLocal DNSCache), or Egress NetworkPolicy missing the port-53 allowance.

---

# 23. Interview Questions

**EKS-specific**
1. What is IRSA and why is it better than instance profiles for pod-level AWS access? *(per-pod least privilege via OIDC/STS vs every-pod-shares-node-role — §6)*
2. Managed vs self-managed node groups? *(AWS handles AMI/lifecycle/drain vs full control — §1.3)*
3. What is the VPC CNI and how does it differ from overlay networking? *(real VPC IPs, no encapsulation, direct AWS-service connectivity; costs subnet IPs — §3.1)*
4. How does IP exhaustion happen in EKS and how do you solve it? *(direct allocation + ENI limits + warm pools → prefix delegation, custom networking/secondary CIDR, warm tuning — §3.2)*
5. How do you upgrade EKS with zero downtime? *(deprecation check → control plane → add-ons → rolling node update honoring PDBs — §17)*
6. Karpenter vs Cluster Autoscaler? *(JIT right-sized instances, no ASGs, ~60s, consolidation, Spot diversity — §16.4)*
7. Give one pod S3 access without giving all pods access? *(IRSA/Pod Identity on its ServiceAccount — §6.2)*
8. What happens when you drain a node? *(cordon + evict respecting PDBs; DaemonSets stay; pods reschedule — §9.7)*

**Kubernetes core**
9. Delete a pod vs delete a deployment? *(pod → ReplicaSet recreates it; deployment → RS + pods garbage-collected)*
10. Liveness vs readiness probes? *(restart vs remove-from-endpoints; readiness failures don't restart — §8.1)*
11. Walk through pod scheduling. *(API server → scheduler filter (resources/taints/affinity/volumes) → score → bind → kubelet runs — §9)*
12. Taints & tolerations — real use case? *(GPU/dedicated/Spot nodes; taints repel, affinity attracts; use both — §9.4)*
13. HPA with custom metrics? *(metrics adapter e.g. Prometheus Adapter or KEDA exposes custom/external metrics API; HPA v2 targets them — §16.3)*
14. Init containers — two real examples? *(wait-for-DB with nc loop; run schema migrations before app — §2.5)*
15. NetworkPolicy default behavior? *(no policy = all allowed; first matching policy = default-deny for that direction — §3.4)*
16. Role vs ClusterRole? *(namespace-scoped vs cluster-scoped; RoleBinding can grant a ClusterRole within one ns — §4.3)*
17. Debug CrashLoopBackOff? *(describe → Last State/exit code; logs --previous; probe config; OOM — §22.1)*
18. Requests vs limits? *(scheduling guarantee vs runtime cap; CPU throttled, memory OOMKilled; QoS classes — §8.3, §9.1)*

**References**
- EKS Auto Mode node pools: https://docs.aws.amazon.com/eks/latest/userguide/create-node-pool.html
- Sample app for practice: https://github.com/aws-containers/retail-store-sample-app
- EKS Best Practices Guide: https://docs.aws.amazon.com/eks/latest/best-practices/



## Extras

    Genuinely important production gotchas (worth adding):

    Graceful shutdown & ALB connection draining — the #1 cause of "we get 502s during every deploy." The full sequence: pod gets SIGTERM → it's simultaneously being removed from endpoints/ALB targets (race condition!) → the fix is a preStop sleep (5–15s) + app handling SIGTERM + terminationGracePeriodSeconds > drain time. Related: ALB Pod Readiness Gates — with target-type: ip, a rolling update can outpace ALB target registration; readiness gates make Kubernetes wait until the ALB says the new pod is healthy before killing the old one. This is an EKS-specific must-know.
    The ndots:5 DNS gotcha — every external DNS lookup from a pod tries ~5 cluster suffixes first (myapi.com.myns.svc.cluster.local, etc.) before resolving the real name. Causes mysterious latency and CoreDNS load. Fix via dnsConfig ndots:2 or trailing-dot FQDNs. Classic senior-level interview question.
    Node allocatable & kube/system-reserved — why a 8GiB node doesn't give you 8GiB for pods (kubelet reserves for system daemons + eviction threshold). Explains "my pods don't fit" math.
    StatefulSet update strategies — RollingUpdate with partition (canary a stateful app) and OnDelete; plus what StatefulSets don't do (no PVC resize/deletion management pre-1.27, ordered rollbacks are tricky).
    Pod lifecycle hooks — postStart/preStop weren't explicitly covered (only used implicitly in #1).
    externalTrafficPolicy: Local vs Cluster — source IP preservation and the extra hop for NodePort/NLB traffic.

    Worth a short section:

    GPU / AI workloads on EKS — NVIDIA device plugin, nvidia.com/gpu resource requests, GPU node taints, time-slicing/MIG, Karpenter GPU NodePools. Increasingly asked about.
    Job patterns — Indexed Jobs, work-queue pattern, and Argo Workflows for DAG-style batch.
    Multi-cluster & fleet thinking — EKS Blueprints (Terraform), when to split clusters (prod isolation, region, tenant), Argo CD ApplicationSets fan-out.
    Local dev & testing — kind/minikube, kubectl kustomize/helm template in CI, kubeconform for manifest validation.

    Fine to skip for now: EKS Anywhere/Outposts/hybrid nodes, Windows containers, kube-proxy IPVS vs iptables internals, descheduler, vCluster-style hard multi-tenancy — these are niche unless your job specifically touches them.

# EKS & Kubernetes Learning Checklist

An interactive, comprehensive study roadmap for mastering Amazon EKS and Core Kubernetes concepts.

---

## 📊 Progress Tracker
- [ ] Overall Completion Status

---

## 1. EKS Architecture
- [ ] 1.1 The Shared Responsibility Split
- [ ] 1.2 Control Plane ↔ Node Communication
- [ ] 1.3 Data Plane Options (MNG, Self-managed, Fargate, Karpenter, Auto Mode)
- [ ] 1.4 EKS vs. Vanilla Kubernetes (Networking, Identity, Storage, Scaling, LB)
- [ ] 1.5 Architectural Blueprint

## 2. Objects
- [ ] 2.1 Pod Lifecycle & Basics
- [ ] 2.2 ReplicaSet & Deployment (Rolling Updates/Rollbacks)
- [ ] 2.3 Stateless vs. Stateful (StatefulSets, Headless Services)
- [ ] 2.4 DaemonSet
- [ ] 2.5 Init Containers
- [ ] 2.6 Sidecar Containers (Standard & Native)
- [ ] 2.7 Services (ClusterIP, NodePort, LoadBalancer, ExternalName, Headless)
- [ ] 2.8 Ingress (ALB/L7 Routing)
- [ ] 2.9 ConfigMaps & Secrets
- [ ] 2.10 Namespaces, Labels, & Annotations
- [ ] 2.11 Jobs & CronJobs

## 3. EKS Networking
- [ ] 3.1 Overlay Networks vs. AWS VPC CNI
- [ ] 3.2 IP Exhaustion: Causes & Fixes (Prefix Delegation, Custom Networking)
- [ ] 3.3 Security Groups for Pods
- [ ] 3.4 Network Policies
- [ ] 3.5 DNS (CoreDNS) & Service Discovery
- [ ] 3.6 Exposing Traffic (NLB, ALB, & Topology Aware Routing)

## 4. Security
- [ ] 4.1 The API Request Pipeline
- [ ] 4.2 Cluster Authentication: IAM to RBAC
- [ ] 4.3 RBAC (Roles, ClusterRoles, Bindings)
- [ ] 4.4 ServiceAccounts
- [ ] 4.5 SecurityContext
- [ ] 4.6 Pod Security Standards (PSS)
- [ ] 4.7 Image & Supply Chain Security
- [ ] 4.8 Node & Control Plane Hardening

## 5. Volumes & Storage
- [ ] 5.1 Storage Object Model (PV, PVC, StorageClass)
- [ ] 5.2 Pod-level Volumes (emptyDir, hostPath)
- [ ] 5.3 EBS CSI Driver (Block Storage)
- [ ] 5.4 EFS CSI Driver (Shared Storage)
- [ ] 5.5 Choosing the Right Storage

## 6. Access Management (IAM ↔ Kubernetes)
- [ ] 6.1 The Anti-pattern: Node Instance Profile
- [ ] 6.2 IRSA: IAM Roles for Service Accounts
- [ ] 6.3 EKS Pod Identity (Newer Mechanism)

## 7. High Availability
- [ ] 7.1 Control Plane HA
- [ ] 7.2 Node/Zone Layer HA
- [ ] 7.3 Workload Layer (Replicas, PDBs, Probes)
- [ ] 7.4 Traffic Layer (Cross-zone LB)
- [ ] 7.5 Dependency HA (CoreDNS, Data Tier)

## 8. Fault Tolerance
- [ ] 8.1 Self-Healing Machinery (Probes, Evictions)
- [ ] 8.2 PodDisruptionBudget (PDB)
- [ ] 8.3 QoS Classes & Eviction Priority
- [ ] 8.4 PriorityClass & Preemption
- [ ] 8.5 Topology Spread Constraints
- [ ] 8.6 Application-level Patterns (Retries, Circuit Breakers)

## 9. Scheduling
- [ ] 9.1 Resource Requests & Limits
- [ ] 9.2 nodeSelector & Node Affinity
- [ ] 9.3 Pod Affinity & Anti-Affinity
- [ ] 9.4 Taints & Tolerations
- [ ] 9.5 PriorityClass, Preemption, & Topology Spread (Review)

## 10. Cost Saving
- [ ] 10.1 Compute Purchasing (Spot, Savings Plans, Graviton)
- [ ] 10.2 Bin-Packing & Node Efficiency (Karpenter Consolidation)
- [ ] 10.3 Autoscaling as Cost Control
- [ ] 10.4 Network & Storage Cost Management
- [ ] 10.5 Cost Visibility Tools

## 11. Monitoring, Logging & Auditing
- [ ] 11.1 Metrics (Prometheus, AMP, CloudWatch)
- [ ] 11.2 Logging (Fluent Bit, CloudWatch, Loki)
- [ ] 11.3 Control Plane Logs & Auditing
- [ ] 11.4 Tracing (OpenTelemetry/ADOT)

## 12. Secret Management
- [ ] 12.1 Native Secrets & Baseline Hardening
- [ ] 12.2 External Secret Stores (ESO, Secrets Store CSI)

## 13. Disaster Recovery
- [ ] 13.1 DR Strategy (Cluster as Code, Velero)
- [ ] 13.2 DR Topologies (Backup/Restore, Pilot Light, Active-Active)
- [ ] 13.3 Practical DR Steps (Route53 Failover, Game Days)

## 14. CRDs & Operators
- [ ] 14.1 Custom Resource Definitions (CRDs)
- [ ] 14.2 Operators & Reconciliation Loops
- [ ] 14.3 Admission Webhooks (Mutating/Validating)

## 15. Operating (Day-2 Operations)
- [ ] 15.1 kubeconfig & Contexts
- [ ] 15.2 Everyday kubectl commands
- [ ] 15.3 eksctl & Node Operations
- [ ] 15.4 Node Auto-Repair & Rotation
- [ ] 15.5 Multi-Environment / Multi-Tenancy Isolation

## 16. Workload Management
- [ ] 16.1 Choosing the Right Controller
- [ ] 16.2 Deployment Strategies (Rolling, Blue-Green, Canary)
- [ ] 16.3 Dynamic Pod Scaling (HPA, VPA, KEDA)
- [ ] 16.4 Node Scaling: Cluster Autoscaler vs. Karpenter

## 17. Upgrades
- [ ] 17.1 Upgrade Facts & Version Skew
- [ ] 17.2 Zero-Downtime Upgrade Runbook

## 18. Add-ons
- [ ] 18.1 EKS Managed vs. Non-managed Add-ons

## 19. GitOps & Continuous Delivery
- [ ] 19.1 The GitOps Model (Pull vs. Push)
- [ ] 19.2 Argo CD vs. Flux
- [ ] 19.3 CI/CD Pipeline Architecture
- [ ] 19.4 Templating: Helm & Kustomize

## 20. Policy & Governance
- [ ] 20.1 Purpose of Policy Governance
- [ ] 20.2 Resource Governance (Quotas, LimitRanges)
- [ ] 20.3 Policy Engines (Kyverno, OPA Gatekeeper)
- [ ] 20.4 Blast Radius Control Strategies

## 21. Service Mesh & Advanced Traffic Management
- [ ] 21.1 Benefits of a Service Mesh
- [ ] 21.2 Mesh Options on EKS (Istio, Linkerd, Cilium)
- [ ] 21.3 Istio Traffic Split Canary Examples
- [ ] 21.4 Gateway API: The Successor to Ingress

## 22. Troubleshooting Runbook
- [ ] 22.1 CrashLoopBackOff
- [ ] 22.2 Pending Pods
- [ ] 22.3 Quick Update / Rollback
- [ ] 22.4 Setting up New Customer Environments
- [ ] 22.5 Service Unreachable Troubleshooting
- [ ] 22.6 DNS Issue Diagnosis

## 23. Interview Questions
- [ ] 23.1 EKS-Specific Questions
- [ ] 23.2 Kubernetes Core Questions

# OVHcloud Container Services - Complete Knowledge Base

> Auto-generated. Contains MKS + MPR + MRS knowledge packs combined.
> Run `python3 build-knowledge.py` to regenerate.

================================================================================

# MKS - Managed Kubernetes Service - Knowledge Base

> Auto-generated from reference files. Do not edit manually.
> Run `python3 build-knowledge.py mks` to regenerate.

---

# OVHcloud Managed Kubernetes (MKS) — Architecture Overview

Source: [Understanding MKS architecture](https://help.ovhcloud.com/csm/en-gb-public-cloud-kubernetes-understanding-mks-architecture?id=kb_article_view)

## Overview

OVHcloud Managed Kubernetes Service is a **CNCF-certified** Kubernetes offering. OVHcloud fully manages the control plane while customers control their worker nodes and workloads.

## Control Plane (Managed by OVHcloud)

The control plane includes:
- **API Server**: Front-end for all API requests
- **etcd**: Distributed key-value store for cluster state
- **Controller Manager**: Runs controller processes (node, replication, etc.)
- **Scheduler**: Assigns pods to nodes based on resource requirements

### What OVHcloud manages

| Component | OVHcloud responsibility |
|-----------|------------------------|
| API Server | Deployment, scaling, high availability, security patches |
| etcd | Backups, encryption at rest, cluster health |
| Controller Manager | Updates, configuration, monitoring |
| Scheduler | Updates, configuration |
| Kubernetes versions | New minor versions availability, security patches |

### Free vs Standard control plane

| Feature | Free Plan | Standard Plan |
|---------|-----------|---------------|
| Control Plane | Managed, single-zone | Managed, cross-AZ resilient |
| Availability | 99.5% SLO | 99.99% SLA (at GA) |
| etcd storage | Shared, up to 400MB | Dedicated, up to 8GB, across 3 AZs |
| Max cluster size | 100 nodes | 500 nodes |
| Regional availability | Single-zone | 3 Availability Zones |
| CNI | Canal (Flannel + Calico) | Cilium (eBPF) |

Free plan: ~43 min downtime/month max. Standard plan: ~4 min/month max.

## Worker Nodes

Worker nodes are **OVHcloud Public Cloud instances**. When a node pool is created:
1. OVHcloud provisions instances with the chosen flavor
2. Instances are auto-configured with Kubernetes components
3. Nodes register with the control plane via Konnectivity

### Node components by plan

- **Free plan**: kubelet, kube-proxy, containerd, Canal CNI (Flannel + Calico)
- **Standard plan**: kubelet, kube-proxy, containerd, Cilium CNI (eBPF)
- **OS**: Ubuntu 22.04 LTS on both

### Node pools

Nodes are organized into pools sharing the same configuration:
- **Flavor**: Instance type (b3-8, b3-16, t1-45 for GPU, etc.)
- **Autoscaling**: Min/max nodes, scale-down thresholds
- **Anti-affinity**: Max 5 nodes per anti-affinity group
- **Billing**: Hourly or monthly (gen2), Saving Plans (gen3+)
- **Labels and taints**: For workload scheduling

### Node lifecycle

- **Installing** → **Ready** → **Draining** → **Terminated**
- If **NotReady** for >10 min → **Auto-healing** triggered
  - Free plan: node reinstalled in-place
  - Standard plan: node deleted and new one created
- GPU nodes (t1, t2 flavors): may take >1 hour to reach Ready

### Node upgrades

Two strategies:

| Aspect | In-place upgrade | Rolling upgrade |
|--------|-----------------|-----------------|
| Availability | Free & Standard | Standard only |
| Extra instances | No | Yes (temporary) |
| Speed | Slower (sequential) | Faster |
| Instance identity | Preserved | New instances |
| Public IPs | Preserved | Changed |

### Reserved resources per node

| Resource | Formula |
|----------|---------|
| CPU | 15% of 1 CPU + 0.5% of all CPU cores |
| RAM | Fixed 1590 MB |
| Storage | log10(total GB) * 10 + 10% of total |

## Networking

### Internet access options

| Option | Direction | Use case |
|--------|-----------|----------|
| **Load Balancer (Octavia)** | Inbound | Recommended for exposing services |
| **Node Floating IPs** | Inbound & Outbound | Direct node access, source IP preservation |
| **Gateway (SNAT)** | Outbound only | Default outbound, shared IP |

### CNI

| Plan | CNI | Description |
|------|-----|-------------|
| Free | Canal (Flannel + Calico) | Flannel for overlay, Calico for network policies |
| Standard | Cilium | eBPF-based, high performance, advanced observability |

### Reserved subnets (DO NOT use in private networks)

**Free plan**: `10.2.0.0/16` (pods), `10.3.0.0/16` (services), `172.17.0.0/16` (Docker)
**Standard plan**: `10.240.0.0/13` (pods), `10.3.0.0/16` (services)

### Service exposure

- **ClusterIP**: Internal only
- **NodePort**: Port range 30000-32767 on all nodes
- **LoadBalancer**: Creates OVHcloud Public Cloud Load Balancer (Octavia). For K8s >= 1.31, Octavia is default (no annotation needed)
- **Ingress**: L7 routing via Ingress Controller (nginx, etc.)

### Private networking

1. **Public Cloud Private Network** (without vRack): connects OVHcloud Public Cloud services within the same region
2. **vRack**: cross-region, cross-product connectivity (Bare Metal, Hosted Private Cloud, MKS clusters in different regions)

> Important: Do not change private network name or subnet name — the Cloud Controller Manager relies on them. Changing them prevents new nodes from deploying correctly.

### Required ports (Free plan)

Ingress from public: 22 (SSH/OVHcloud), 30000-32767 (NodePort/LB), 111 (NFS)
Egress to public: 443, 80 (metadata), 25000-31999 (TLS tunnel), 8090, 123/UDP (NTP), 53 (DNS), 4443 (metrics)
Between workers: 8472/UDP (Flannel), 4789/UDP (K8s DNS), 10250 (kubelet)

## Storage

### Cinder CSI

MKS uses OpenStack Cinder CSI driver for persistent storage (block storage, **RWO only**).

| Storage Class | Description | IOPS |
|--------------|-------------|------|
| `csi-cinder-high-speed` (default) | Fixed performance SSD | Up to 3,000 |
| `csi-cinder-high-speed-gen2` | Progressive NVMe | 30 IOPS/GB (max 20k) |
| `csi-cinder-classic` | Spinning disks | 200 guaranteed |
| `*-luks` variants | Encrypted versions | Same as base |

**Limits**: Max 100 Cinder PVs per node. PVs can only be attached to a single node (RWO).

### Multi-attach (RWX)

For ReadWriteMany, use NFS-based solutions:
- **Enterprise File Storage** (NFS)
- **NAS-HA** (NFS)
- **Cloud Disk Array** (CephFS)

### Multi-AZ storage

PVCs provisioned in a given zone are only accessible from nodes in that same zone. Classic multi-attach (`csi-cinder-classic-multiattach`) is NOT supported for multi-AZ clusters.

## Security model

### Shared responsibility

**OVHcloud manages**: control plane security/updates, node OS patches, etcd encryption, infrastructure/physical security, node provisioning, auto-healing, K8s version availability, force-upgrade EOL versions.

**Customer manages**: application security, container images, RBAC configuration, network policies, secrets management, workload isolation, data backup, application updates, K8s upgrade trigger, access management.

### Access control

1. **kubeconfig**: Downloaded from Control Panel, provides admin access
2. **OIDC integration**: Connect identity provider for SSO
3. **API server IP restrictions**: Limit to specific IP ranges
4. **RBAC**: Fine-grained role-based permissions

### Security features

- Free plan: Network policies via Calico
- Standard plan: Network policies via Cilium (eBPF)
- Secrets encryption in transit and at rest
- Audit logs available in Control Panel

## Component versions (latest)

| Component | Free Plan | Standard Plan |
|-----------|-----------|---------------|
| OS | Ubuntu 22.04 LTS | Ubuntu 22.04 LTS |
| Container runtime | containerd 2.1.4 | containerd 2.1.4 |
| CNI | Canal (Calico v3.30.1 + Flannel v0.24.4) | Cilium |
| CSI | Cinder CSI v1.29.0 | Cinder CSI v1.29.0 |
| CoreDNS | v1.12.4 | v1.12.4 |
| Metrics Server | v0.8.0 | v0.8.0 |

---

# OVHcloud Managed Kubernetes (MKS) — Documentation Index

## URL patterns

**Official documentation (for source links in answers):**
- FR: `https://help.ovhcloud.com/csm/fr-<full_slug>?id=kb_article_view`
- EN: `https://help.ovhcloud.com/csm/en-gb-<full_slug>?id=kb_article_view`

**Raw content fetch (for reading guide content via WebFetch):**
- `https://raw.githubusercontent.com/ovh/docs/develop/pages/public_cloud/containers_orchestration/managed_kubernetes/<dir>/guide.en-gb.md`

---

## Key Concepts

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| Understanding MKS architecture | `understanding-mks-architecture` | `public-cloud-kubernetes-understanding-mks-architecture` | Control plane, worker nodes, networking, storage |
| Known limits | `known-limits` | `public-cloud-kubernetes-known-limits` | Max nodes, pods, etcd, ports, security groups |
| Choosing the right plan: Free or Standard | `mks_plans` | `public-cloud-kubernetes-mks-plans` | Plan comparison |
| Responsibility model | `responsibility-model` | `public-cloud-kubernetes-responsibility-model` | RACI matrix |
| Datacenters, nodes and storage flavors | `datacenters-nodes-storage-flavors` | `public-cloud-kubernetes-datacenters-nodes-storage-flavors` | Regional availability, flavors |
| EOS/EOL policies | `eos-eol-policies` | `public-cloud-kubernetes-eos-eol-policies` | End-of-life policies |
| Software versions & reserved resources | `software-versions-reserved-resources` | `public-cloud-kubernetes-plugins-software-versions-reserved-resources` | CNI, CRI, CSI versions |
| Features and roadmap | `available-upcoming-features` | `public-cloud-kubernetes-available-upcoming-features` | Available and upcoming features |
| Exposed APIs & feature gates | `exposed-apis` | `public-cloud-kubernetes-exposed-apis-feature-gates` | API configuration |
| Recommended external resources | `recommended-external-resources` | `public-cloud-kubernetes-recommended-external-resources` | Learning resources |
| Managed Kubernetes objects | `managed-kubernetes-objects` | `public-cloud-kubernetes-objects` | Services, deployments, pods |

## Getting Started

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| Creating a cluster | `creating-a-cluster` | `public-cloud-kubernetes-create-cluster` | Control Panel, Terraform, Pulumi, CDK |
| Deploying Hello World | `deploying-hello-world` | `public-cloud-kubernetes-deploy-hello-world` | Quickstart guide |
| Configuring kubectl | `configuring-kubectl-on-an-ovh-managed-kubernetes-cluster` | `public-cloud-kubernetes-configure-kubectl` | Kubeconfig setup |
| Installing Helm | `installing-helm` | `public-cloud-kubernetes-install-helm` | Helm package manager |
| Installing Kubernetes Dashboard | `installing-kubernetes-dashboard` | `public-cloud-kubernetes-install-kubernetes-dashboard` | Dashboard setup |
| Deploying an application | `deploying-an-application` | `public-cloud-kubernetes-deploy-application` | General deployment guide |

## Node & Node Pool Management

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| Managing nodes and node pools | `managing-nodes` | `public-cloud-kubernetes-managing-nodes` | Control Panel, API, NodePools CRD |
| Label and node affinity | `label-nodeaffinity-node-pools` | `public-cloud-kubernetes-label-nodeaffinity-node-pools` | Workload placement |
| Adding labels & taints on node pool | `automatically-label-taint-node-pool` | `public-cloud-kubernetes-automatically-label-taint-node-pool` | Node pool template |
| Taint, cordon and drain | `taint-drain-node-pools` | `public-cloud-kubernetes-taint-drain-node-pools` | Node maintenance |
| Configuring cluster autoscaler | `configuring-cluster-autoscaler` | `public-cloud-kubernetes-configure-cluster-autoscaler` | Autoscaler setup |
| Using cluster autoscaler | `using-cluster-autoscaler` | `public-cloud-kubernetes-using-cluster-autoscaler` | Dynamic resizing |
| Cluster autoscaler example | `cluster-autoscaler-example` | `public-cloud-kubernetes-cluster-autoscaler-example` | Practical example |

## Storage & Persistence

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| Persistent Volumes | `setting-up-a-persistent-volume` | `public-cloud-kubernetes-set-up-persistent-volume` | PV setup |
| Resizing PVs | `resizing-persistent-volumes` | `public-cloud-kubernetes-resize-persistent-volumes` | PV expansion |
| PV permission errors | `fix-persistent-volumes-permissions` | `public-cloud-kubernetes-persistentvolumes-permission-errors` | Fix non-root container issues |
| Backup/restore PV with snapshots | `backup-restore-pv-volume-snapshot` | `public-cloud-kubernetes-backup-restore-pv-volume-snapshot` | Volume snapshots |
| Multi-attach PV: Cloud Disk Array | `configuring-multi-attach-persistent-volumes-with-ovh-cloud-disk-array` | `public-cloud-kubernetes-configure-multi-attach-persistent-volumes-cloud-disk-array` | CephFS |
| Multi-attach PV: Enterprise File Storage | `configuring-multi-attach-persistent-volumes-with-ovh-efs` | `public-cloud-kubernetes-configure-multi-attach-persistent-volumes-enterprise-file-storage` | NFS/EFS |
| Multi-attach PV: NAS-HA | `configuring-multi-attach-persistent-volumes-with-ovh-nas-ha` | `public-cloud-kubernetes-configure-multi-attach-persistent-volumes-nas-ha` | NFS/NAS-HA |
| Formatting NVMe disks | `formating-nvme-disks-on-iops-nodes` | `public-cloud-kubernetes-formating-nvme-disk-iops-nodes` | IOPS nodes |

## Networking & Load Balancing

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| Using vRack Private Network | `using-vrack` | `public-cloud-kubernetes-using-vrack` | vRack integration |
| vRack between private networks | `using-vrack-between-private-networks` | `public-cloud-kubernetes-using-vrack-between-private-networks` | Multi-network |
| vRack example: private networks | `vrack-example-between-private-networks` | `public-cloud-kubernetes-vrack-example-between-private-networks` | Practical example |
| vRack example: K8s and PCI | `vrack-example-k8s-and-pci` | `public-cloud-kubernetes-vrack-example-k8s-pci` | K8s + PCI instances |
| Custom gateway | `vrack-k8s-custom-gateway` | `public-cloud-kubernetes-vrack-custom-gateway` | Custom gateway |
| Expose apps using Load Balancer | `expose_your_applications_using_a_load_balancer` | `public-cloud-kubernetes-expose-applications-using-load-balancer` | Octavia LB |
| Expose app on MKS | `using-lb` | `public-cloud-kubernetes-using-lb` | Basic LB exposure |
| Source IP behind LB | `getting-source-ip-behind-loadbalancer` | `public-cloud-kubernetes-getting-source-ip-behind-loadbalancer` | Source IP preservation |
| Migrate IOLB to Octavia | `migrate-loadbalancer-iolb-to-octavia` | `public-cloud-kubernetes-migrate-iolb-to-public-cloud-loadbalancer` | LB migration |
| Add IP restrictions | `add-ip-restrictions` | `public-cloud-kubernetes-add-ip-restrictions` | API server allowlist |

## Ingress & Traffic Management

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| Installing Nginx Ingress | `installing-nginx-ingress` | `public-cloud-kubernetes-install-nginx-ingress` | Nginx Ingress Controller |
| Securing Nginx with cert-manager | `securing-nginx-ingress-cert-manager` | `public-cloud-kubernetes-secure-nginx-ingress-cert-manager` | HTTPS/TLS |
| Sticky sessions (Nginx) | `sticky-session-nginx-ingress` | `public-cloud-kubernetes-sticky-session-nginx-ingress` | Session affinity |
| Installing cert-manager | `installing-cert-manager` | `public-cloud-kubernetes-install-cert-manager` | Certificate automation |
| Traffic management with Istio | `traffic-management-with-istio` | `public-cloud-kubernetes-traffic-management-istio` | Istio traffic |
| Installing Istio | `installing-istio` | `public-cloud-kubernetes-install-istio` | Service mesh |

## Security & Access Control

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| RBAC and custom kubeconfig | `rbac-custom-kubeconfig-limited-access` | `public-cloud-kubernetes-rbac-custom-kubeconfig-limited-access` | RBAC setup |
| Configuring OIDC provider | `configuring-oidc-provider-config` | `public-cloud-kubernetes-configure-oidc-provider` | OIDC auth |
| Installing Keycloak | `installing-keycloak` | `public-cloud-kubernetes-install-keycloak` | Keycloak OIDC |
| Encrypt secrets with Kubeseal | `encrypt-secret-with-kubeseal` | `public-cloud-kubernetes-encrypt-secret-sealed-secrets-kubeseal` | Sealed Secrets |
| Runtime security with Falco | `runtime-security-falco` | `public-cloud-kubernetes-runtime-security-falco` | Threat detection |

## Cluster Configuration & Customization

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| API server flags | `apiserver-flags-configuration` | `public-cloud-kubernetes-apiserver-flags-configuration` | API server config |
| Sysctl parameters | `configuring-sysctl-parameters-on-nodes` | `public-cloud-kubernetes-adapt-inotify-parameters-deployments` | Inotify params |
| Customizing CoreDNS | `customizing-coredns` | `public-cloud-kubernetes-customizing-coredns` | CoreDNS config |
| Customizing Cilium | `customizing-cilium` | `public-cloud-kubernetes-customizing-cilium` | Cilium config |
| Customizing Kube-proxy | `customizing-kubeproxy` | `public-cloud-kubernetes-customizing-kubeproxy` | Kube-proxy config |
| Changing security update policy | `change-security-update` | `public-cloud-kubernetes-change-security-update` | Security updates |
| Resetting a cluster | `resetting-a-cluster` | `public-cloud-kubernetes-reset-cluster` | Cluster reset |
| Upgrading Kubernetes version | `upgrading-kubernetes-version` | `public-cloud-kubernetes-upgrading-version` | Version upgrade |

## Backup & Disaster Recovery

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| Backup with Velero | `backing-up-cluster-with-velero` | `public-cloud-kubernetes-backing-up-cluster-velero` | Velero backup |
| Backup PVs with Stash | `backing-up-volumes-using-stash` | `public-cloud-kubernetes-backing-up-volumes-stash` | Stash backup |
| Backup with TrilioVault | `backup-and-restore-cluster-namespace-and-applications-with-trilio` | `public-cloud-kubernetes-backup-restore-cluster-trilio` | TrilioVault |
| Backup with CloudCasa | `backup-and-restore-cluster-using-cloudcasa` | `public-cloud-kubernetes-backup-restore-cluster-cloudcasa` | CloudCasa |

## Monitoring & Observability

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| Prometheus and Grafana | `monitoring-apps-grafana-prometheus` | `public-cloud-kubernetes-monitoring-apps-prometheus-grafana` | Monitoring stack |
| Monitoring GPU apps | `monitoring-gpu-application` | `public-cloud-kubernetes-monitoring-gpu-application` | GPU monitoring |
| Monitoring PCI instances | `monitoring-pci-instances-prometheus` | `public-cloud-kubernetes-monitoring-instances-prometheus-grafana` | PCI metrics |
| Audit logs forwarding | `forwarding-audit-logs-to-logs-data-platform` | `public-cloud-kubernetes-forwarding-audit-logs` | LDP integration |
| Tracing with Jaeger | `tracing-jaeger` | `public-cloud-kubernetes-tracing-jaeger` | Distributed tracing |

## Specialized Deployments

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| GPU applications | `deploying-gpu-application` | `public-cloud-kubernetes-deploy-gpu-application` | GPU workloads |
| Agones | `installing-agones` | `public-cloud-kubernetes-install-agones` | Game servers |
| Knative | `installing-knative` | `public-cloud-kubernetes-install-knative` | Serverless |
| OpenFaaS | `installing-openfaas` | `public-cloud-kubernetes-install-openfaas` | Serverless |
| Jenkins | `installing-jenkins` | `public-cloud-kubernetes-install-jenkins` | CI/CD |
| Artifactory | `installing-artifactory` | `public-cloud-kubernetes-install-artifactory` | Artifact repo |
| WordPress | `installing-wordpress` | `public-cloud-kubernetes-install-wordpress` | CMS deployment |
| Apache Pulsar | `installing-pulsar-with-streamnative` | `public-cloud-kubernetes-installing-pulsar` | Streaming |

## Kubernetes Operators

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| Go Operator | `installing-go-operator` | `public-cloud-kubernetes-deploy-go-operator` | Go-based operator |
| Helm Operator | `installing-helm-operator` | `public-cloud-kubernetes-deploy-helm-operator` | Helm-based operator |

## Policy & Security Scanning

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| Kyverno | `installing-kyverno` | `public-cloud-kubernetes-install-kyverno` | Policy management |
| Popeye | `installing-popeye` | `public-cloud-kubernetes-install-popeye` | Cluster sanitization |
| Trivy | `installing-trivy` | `public-cloud-kubernetes-install-trivy` | Vulnerability scanning |

## CI/CD

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| Codefresh | `using-codefresh` | `public-cloud-kubernetes-using-codefresh` | CI/CD integration |

## Migration

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| Migration to OVHcloud | `migration-to-ovhcloud` | `public-cloud-kubernetes-migration-to-ovhcloud` | From other providers |
| Free to Standard migration | `migration-from-free-to-standard` | `public-cloud-kubernetes-migration-from-free-to-standard` | Plan migration |

## Troubleshooting

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| ETCD quotas & troubleshooting | `etcd-quota-error` | `public-cloud-kubernetes-etcd-quota-error` | etcd quota errors |
| PV permission errors | `fix-persistent-volumes-permissions` | `public-cloud-kubernetes-persistentvolumes-permission-errors` | PV permissions |

---

# OVHcloud Managed Kubernetes (MKS) — Plans & Known Limits

Sources:
- [Choosing the right plan: Free or Standard](https://help.ovhcloud.com/csm/en-gb-public-cloud-kubernetes-mks-plans?id=kb_article_view)
- [Known limits](https://help.ovhcloud.com/csm/en-gb-public-cloud-kubernetes-known-limits?id=kb_article_view)

## Plan comparison

| Feature | Free Plan | Standard Plan |
|---------|-----------|---------------|
| Control Plane | Managed, single-zone | Managed, cross-AZ resilient |
| Availability | 99.5% SLO (~43 min downtime/month) | 99.99% SLA at GA (~4 min/month) |
| etcd | Shared, up to 400MB | Dedicated, up to 8GB |
| Max cluster size | 100 nodes | 500 nodes |
| Regional availability | Single-zone | 3 Availability Zones |
| CNI | Canal (Flannel + Calico) | Cilium (eBPF) |
| Upgrade strategies | In-place only | In-place + Rolling |

## Known limits

### Nodes, pods and etcd

| Plan | Max nodes/cluster | Max pods/node | Max nodes/anti-affinity group | etcd max size |
|------|-------------------|---------------|-------------------------------|---------------|
| Free | 100 | 110 | 5 | 400MB |
| Standard | 500 | 110 | 5 | 8GB |

- These are tested limits, not hard limits. Higher configs may work but are not recommended.
- Control plane load depends on the combination of pods, custom resources, and other objects — not just node count.
- The 110 pods/node includes OVHcloud management components (CNI, agents, Konnectivity), reducing usable capacity.
- Management components consume node resources → overloaded nodes may OOMKill user pods (`Exit Code: 137`).

### etcd quota formula (Free plan)

```
Quota = 10MB + (25MB per node), capped at 400MB
```

Example: 3 nodes = 85MB quota. Quota increases with nodes but never decreases.

### SSH access

**No SSH access** to nodes. Use `kubectl debug` for node-level debugging.

### Storage limits

- Max **100 Cinder PVs** per node
- PVs can only expand, not shrink
- PVCs in a given AZ are only accessible from nodes in that same AZ
- Multi-attach (`csi-cinder-classic-multiattach`) NOT supported for multi-AZ clusters

### Cluster quota

- Default: **20 Free plan clusters per project** (OpenStack tenant)
- MKS resource quota relies on project's Public Cloud quota

### Patches, upgrades & maintenance

- Graceful draining respects **PDB for max 10 minutes**, then force-drains
- Upgrades are **in-place** (nodes reinstalled one by one) or **rolling** (Standard only)
- Worker nodes ready within a few minutes; **GPU nodes (t1, t2) may take >1 hour**
- Auto-healing: nodes in NotReady state >10 min are automatically reinstalled (Free) or replaced (Standard)

### Data persistence

- Always use **Persistent Volumes** for stateful workloads (not node-local storage)
- Node-local data (including NVMe) is lost on node reinstallation/replacement

### Kubernetes version policy

- OVHcloud makes new minor versions available
- **Customer controls** when to upgrade
- **Exception**: EOL versions are force-upgraded to next supported version after notification

### Private network constraints

- Do NOT change private network name or subnet name (Cloud Controller Manager depends on them)
- Reserved subnets (Free): `10.2.0.0/16`, `10.3.0.0/16`, `172.17.0.0/16`
- Reserved subnets (Standard): `10.240.0.0/13`, `10.3.0.0/16`
- Keep DHCP running on private network
- Worker nodes cannot use provided subnet DNS nameservers (Free plan)

### Node naming

All OpenStack instances in the tenant (including MKS nodes and standalone instances) must have **unique names**.

### Resource management

Do NOT manually manipulate MKS resources in the Public Cloud Control Panel (modifying ports, renaming, deleting, resizing). Auto-healing may recreate or duplicate them.

### Cluster health

`kubectl get componentstatus` reports scheduler, controller manager, and etcd as unhealthy — this is expected due to control plane implementation (endpoints are not accessible).

### Required ports

Critical ports must remain open. Blocking them causes cluster malfunction. See the known-limits guide for the full port matrix.

---

# OVHcloud Managed Kubernetes (MKS) — Product Roadmap

Public roadmap board: https://github.com/orgs/ovh/projects/16/views/1?sliceBy%5Bvalue%5D=Managed+Kubernetes+Service
Repository: https://github.com/ovh/public-cloud-roadmap

> **Important**: Always fetch the live roadmap board for up-to-date information. Do NOT rely on cached data for roadmap questions.

## How to get live roadmap data

1. **Full board**: Fetch `https://github.com/orgs/ovh/projects/16/views/1?sliceBy%5Bvalue%5D=Managed+Kubernetes+Service` and extract all MKS items with their status
2. **Individual issue**: Fetch `https://github.com/ovh/public-cloud-roadmap/issues/<number>` for details on a specific feature

## Status definitions

| Status | Meaning |
|--------|---------|
| **Acknowledged** | Feature request received and acknowledged by the team, not yet scheduled |
| **Prioritized** | Feature has been prioritized for development, timeline not yet confirmed |
| **Planned** | Feature is actively planned with a defined scope, development upcoming |
| **In Progress** | Feature is currently being developed |
| **Partially Released** | Feature is available in limited form (beta, API-only, specific regions) |
| **Released** | Feature is generally available |

---

# OVHcloud Managed Kubernetes (MKS) — Troubleshooting Guide

## etcd quota exceeded

**Symptoms**:
```
rpc error: code = Unknown desc = ETCD storage quota exceeded
rpc error: code = Unknown desc = quota computation: etcdserver: not capable
rpc error: code = Unknown desc = The OVHcloud storage quota has been reached
```

**Diagnosis**:
1. Check etcd usage via OVHcloud API: `GET /cloud/project/{serviceName}/kube/{kubeID}/metrics/etcdUsage`
2. Quota formula (Free plan): `10MB + (25MB * nodes)`, capped at 400MB. Standard plan: up to 8GB dedicated.

**Most common cause**: Misconfigured **cert-manager** continuously creating `certificaterequest` resources.

```bash
kubectl get certificaterequest.cert-manager.io -A | wc -l
kubectl get order.acme.cert-manager.io -A | wc -l
```

**Resolution**:
1. Stop cert-manager: `kubectl -n <namespace> scale deployment --replicas 0 cert-manager`
2. Flush resources: `kubectl delete certificaterequest.cert-manager.io -A --all && kubectl delete order.acme.cert-manager.io -A --all`
3. Update cert-manager and fix configuration
4. Restart cert-manager

**Other known causes**: Velero backups, excessive ingress resources, Kyverno reports, Trivy vulnerability reports. Use `kubectl-count` to audit all resources.

Source: [etcd-quota-error](https://help.ovhcloud.com/csm/en-gb-public-cloud-kubernetes-etcd-quota-error?id=kb_article_view)

---

## Persistent Volume permission errors

**Symptoms**: Pods in `CrashLoopBackOff` due to write permission errors on persistent volumes. Common with Helm charts using non-root containers with `SecurityContext`.

**Cause**: Default StorageClass did not support modifying volume filesystem ownership.

**Resolution**:
1. Delete the default StorageClass: `kubectl delete storageclasses.storage.k8s.io csi-cinder-high-speed`
2. Apply fixed StorageClass: `kubectl apply -f https://raw.githubusercontent.com/ovh/docs/develop/pages/public_cloud/containers_orchestration/managed_kubernetes/fix-persistent-volumes-permissions/files/fixed-cinder-high-speed-storage-class.yaml`
3. Delete affected PVCs and PVs, then reinstall the Helm chart

Source: [fix-persistent-volumes-permissions](https://help.ovhcloud.com/csm/en-gb-public-cloud-kubernetes-persistentvolumes-permission-errors?id=kb_article_view)

---

## Pods OOMKilled (Exit Code 137)

**Symptoms**: Pods terminated with `Reason: OOMKilled` and `Exit Code: 137`.

**Cause**: OVHcloud deploys management components on every node (CNI, agents, Konnectivity). These consume memory and are "cluster mandatory". When user workloads don't have proper resource limits, the node becomes overloaded.

**Resolution**:
1. Set proper resource requests and limits on all workloads
2. Use `kubectl top nodes` to check node resource usage
3. Consider scaling up node flavor or adding more nodes
4. For intensive workloads, use the Standard plan for higher/dedicated control plane resources

---

## LoadBalancer not working / Migration from IOLB to Octavia

**Symptoms**: LoadBalancer services not being provisioned, or legacy IOLB no longer working.

**Context**: MKS has migrated from the legacy internal Load Balancer (IOLB) to OpenStack Octavia. For K8s >= 1.31, Octavia is the default.

**Resolution**:
- For K8s < 1.31: Add annotation `loadbalancer.ovhcloud.com/class: octavia`
- For migration: Follow the IOLB to Octavia migration guide

Source: [migrate-loadbalancer-iolb-to-octavia](https://help.ovhcloud.com/csm/en-gb-public-cloud-kubernetes-migrate-iolb-to-public-cloud-loadbalancer?id=kb_article_view)

---

## vRack / Private network issues

**Common problems**:

1. **Nodes stuck with `uninitialized=true:NoSchedule` taint**: Likely caused by renaming the private network or subnet. The Cloud Controller Manager depends on these names. DO NOT rename them.

2. **Network conflicts**: Using reserved subnets in your private network:
   - Free: `10.2.0.0/16`, `10.3.0.0/16`, `172.17.0.0/16`
   - Standard: `10.240.0.0/13`, `10.3.0.0/16`

3. **DHCP disabled**: Keep DHCP running on your private network to prevent network conflicts.

4. **DNS issues (Free plan)**: Worker nodes cannot use provided subnet DNS nameservers.

Sources:
- [using-vrack](https://help.ovhcloud.com/csm/en-gb-public-cloud-kubernetes-using-vrack?id=kb_article_view)
- [vrack-k8s-custom-gateway](https://help.ovhcloud.com/csm/en-gb-public-cloud-kubernetes-vrack-custom-gateway?id=kb_article_view)

---

## Cluster upgrade failures

**Pre-upgrade checklist**:
1. Check your PodDisruptionBudgets — draining respects PDBs for max 10 minutes, then force-drains
2. Ensure remaining nodes have enough capacity to absorb evicted pods
3. Verify no pods are stuck in Terminating/Pending state
4. Back up critical data and cluster state (e.g., with Velero)
5. Review release notes for the target Kubernetes version
6. Check that your workloads are compatible with the new version

**If upgrade fails**: Contact OVHcloud support. Do not manually manipulate nodes in the Public Cloud panel.

Source: [upgrading-kubernetes-version](https://help.ovhcloud.com/csm/en-gb-public-cloud-kubernetes-upgrading-version?id=kb_article_view)

---

## Node pool scaling issues

**Autoscaler not scaling up**:
- Check autoscaler is enabled on the node pool
- Verify min/max settings allow scaling
- Check if pending pods have unsatisfiable node selectors or resource requests
- Review cluster autoscaler logs

**Autoscaler not scaling down**:
- Pods with `PodDisruptionBudget` preventing eviction
- Pods with local storage (emptyDir with data)
- Pods not managed by a controller (standalone pods)
- System pods preventing node removal

Source: [configuring-cluster-autoscaler](https://help.ovhcloud.com/csm/en-gb-public-cloud-kubernetes-configure-cluster-autoscaler?id=kb_article_view)

---

## `kubectl get componentstatus` shows unhealthy

**Symptoms**: scheduler, controller-manager, and etcd show as `Unhealthy`.

**This is expected behavior**. The health check endpoints are not exposed due to the managed control plane architecture. This does not indicate an actual problem with your cluster.

---

## Nodes show public IP even on private network

**This is expected behavior**. Even with a private network, worker nodes show a public IPv4. This IP is NOT reachable from the Internet and is used exclusively for node administration and control plane communication.

---

## ICMP (ping) response goes through ens3 instead of ens4 on private network

**Symptoms**: When pinging a node from another instance via the private network, tcpdump shows the ping arrives on ens4 (private interface) but the response is sent via ens3 (public interface). Ping fails unless ens3 is brought down.

**This is expected behavior**. OVHcloud intentionally redirects all ICMP requests to the ens3 interface for monitoring purposes, even if they arrive on ens4.

**Warning**: Do NOT disable ens3 to work around this. The ens3 interface is required for the node to reach the API Server. Disabling it will break your node's connectivity to the control plane.

---

## Floating IP not attaching to nodes

A **Gateway (OpenStack router)** must be configured on the private network subnet. Without it, Floating IPs cannot be associated with instances in that subnet.


================================================================================

# MPR - Managed Private Registry - Knowledge Base

> Auto-generated from reference files. Do not edit manually.
> Run `python3 build-knowledge.py mpr` to regenerate.

---

# OVHcloud Managed Private Registry (MPR) - Architecture Overview

Sources:
- [Creating a Managed Private Registry](https://help.ovhcloud.com/csm/en-gb-public-cloud-private-registry-create?id=kb_article_view)
- [MPR FAQ](https://help.ovhcloud.com/csm/en-public-cloud-private-registry-faq?id=kb_article_view&sysparm_article=KB0050360)
- [Responsibility Model](https://help.ovhcloud.com/csm/en-gb-public-cloud-private-registry-responsibility-model?id=kb_article_view)

## Overview

OVHcloud Managed Private Registry (MPR) is a fully managed container registry built on **Harbor** (currently version 2.14.2). It provides an authenticated Docker registry for securely storing container images, Helm charts, and OCI artifacts without public exposure. OVHcloud handles installation, maintenance, upgrades, security patches, and infrastructure.

## Core Components

| Component | Description |
|-----------|-------------|
| **Harbor Core** | Central management engine for the registry |
| **Docker Registry API** | Standard Docker V2 API for push/pull operations |
| **Harbor UI** | Web interface for managing projects, users, repositories, and settings |
| **Harbor API** | REST API for programmatic registry management |
| **Trivy** | Vulnerability scanner (included on M and L plans, maintained by OVHcloud) |
| **Notary** | Artifact signing (being deprecated in favor of Cosign) |
| **Job Service** | Background task processing (replication, garbage collection, scanning) |

## Deployment Architecture

### Single Availability Zone (1-AZ regions)

All service components are hosted within a single Availability Zone. Uses S3 Standard storage for artifacts.

Regions: BHS (Canada), DE (Germany), GRA (France), AP-SOUTH-MUM (India)

### Multi-AZ (3-AZ regions)

Service replicates across up to 3 Availability Zones. Storage leverages S3 Standard 3AZ for resilience.

- **M and L plans**: Active-active mode across minimum 2 zones with load balancing
- **S plan**: Active-passive mode across 2 zones

Regions: EU-SOUTH-MIL (Milan), EU-WEST-PAR (Paris)

## Regional Availability

| Region | Location | Availability Zones |
|--------|----------|--------------------|
| AP-SOUTH-MUM | Mumbai, India | 1 |
| BHS | Beauharnois, Canada | 1 |
| DE | Frankfurt, Germany | 1 |
| EU-SOUTH-MIL | Milan, Italy | 3 |
| EU-WEST-PAR | Paris, France | 3 |
| GRA | Gravelines, France | 1 |

## Service Dependencies

MPR relies on OVHcloud Public Cloud compute resources and Object Storage (Standard class). These dependencies are neither visible nor billed separately to the customer.

## Responsibility Model (RACI)

| Area | OVHcloud | Customer |
|------|----------|----------|
| Infrastructure (compute, storage, networking) | Manages and maintains | N/A |
| Harbor software and Trivy updates | Installs, patches, upgrades | N/A |
| Registry creation and plan selection | Provides options | Selects region and plan (S, M, L) |
| Project and repository management | Provides Harbor UI/API | Creates projects, manages access |
| Image policies and retention | Provides tooling | Defines and configures policies |
| Vulnerability scanning | Maintains scanner (M/L plans) | Plans scans, manages alerts |
| Data backup and sustainability | Device maintenance | Manages registry content, implements backup strategy |
| Access control (users, OIDC, IAM) | Provides mechanisms | Configures authentication and authorization |
| Service deletion | Destroys database and project data | Initiates deletion |

## Authentication Methods

MPR supports multiple authentication mechanisms:

1. **Local Harbor credentials** - Generated via OVHcloud Control Panel; default method
2. **OVHcloud IAM SSO** - Centralized access with OVHcloud credentials and predefined roles (admin, standard)
3. **OIDC providers** - External identity providers (Keycloak, Dex, Okta) for federated authentication
4. **Robot accounts** - Service accounts for CI/CD automation (managed within Harbor)

## Key Characteristics

- **Compatibility**: Works with any container runtime or orchestration tool, not limited to OVHcloud Kubernetes
- **Traffic**: Unlimited bandwidth included, free in both directions regardless of destination
- **Plan upgrades**: Upgradeable within seconds, no data loss
- **Storage**: Up to 5 TB depending on plan
- **Billing**: Hourly usage-based pricing
- **Artifacts supported**: Docker images, Helm charts, OCI artifacts, Cosign signatures

---

# OVHcloud Managed Private Registry (MPR) - Documentation Index

## URL Patterns

**Official documentation (for source links in answers):**
- EN: `https://help.ovhcloud.com/csm/en-gb-<full_slug>?id=kb_article_view`
- FR: `https://help.ovhcloud.com/csm/fr-<full_slug>?id=kb_article_view`

**Raw content fetch (for reading guide content via WebFetch):**
- `https://raw.githubusercontent.com/ovh/docs/develop/pages/public_cloud/containers_orchestration/managed_private_registry/<dir>/guide.en-gb.md`

---

## Getting Started

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| Creating a Managed Private Registry | `creating-a-private-registry` | `public-cloud-private-registry-create` | Create a registry via the OVHcloud Control Panel |
| Connecting to the Harbor UI | `connecting-to-the-ui` | `public-cloud-private-registry-connect-ui` | Access the Harbor web interface |
| Managing users and projects | `managing-users-and-projects` | `public-cloud-private-registry-manage-users-projects` | Create projects, add users, assign roles |
| Creating and using a private image | `creating-and-using-a-private-image` | `public-cloud-private-registry-create-use-image` | Build, tag, push, and pull Docker images |

## Infrastructure as Code

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| Creating a registry with Terraform | `creating-a-private-registry-through-terraform` | `public-cloud-private-registry-create-terraform` | Provision MPR using Terraform and OVH provider |
| Creating a registry with Pulumi | `creating-a-private-registry-with-pulumi` | `public-cloud-private-registry-create-pulumi` | Provision MPR using Pulumi |

## Kubernetes Integration

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| Using MPR with Kubernetes | `using-private-registry-with-kubernetes` | `public-cloud-private-registry-use-with-kubernetes` | Create image pull secrets, deploy from private registry |
| Deploy Helm chart from registry | `deploy-chart-from-registry-in-kubernetes` | `public-cloud-private-registry-deploy-chart-kubernetes` | Install Helm charts stored in MPR to a K8s cluster |

## Helm Charts

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| Managing Helm charts | `using-helm-charts` | `public-cloud-private-registry-helm-charts` | Push, pull, install Helm charts via OCI protocol |
| Migrate from Chartmuseum to OCI | `migrate-helm-charts-from-chartmuseum-to-oci` | `public-cloud-private-registry-migrate-chartmuseum-oci` | Migration tool and OCI workflow for Helm 3.8+ |

## Security

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| Vulnerability scanning | `scan-docker-images-vulnerabilities` | `public-cloud-private-registry-scan-vulnerabilities` | Enable Trivy scanner (M/L plans), manual and scheduled scans |
| IP restrictions | `add-ip-restrictions` | `public-cloud-private-registry-ip-restrictions` | Restrict access by IP on management and registry endpoints |
| Sign artifacts with Cosign | `sign-artifacts-with-cosign` | `public-cloud-private-registry-cosign` | OCI artifact signing using Sigstore Cosign |

## Authentication

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| OIDC provider authentication | `configure-oidc-provider-authentication` | `public-cloud-private-registry-oidc` | Configure Keycloak, Dex, or Okta as OIDC provider |
| IAM authentication | `managing-iam-authentication` | `public-cloud-private-registry-iam` | Enable OVHcloud IAM SSO with role-based access |

## Advanced Features

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| Proxy cache configuration | `configure-proxy-cache` | `public-cloud-private-registry-proxy-cache` | Mirror and cache images from Docker Hub and other registries |

## Reference

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| FAQ | `managed-private-registry-faq` | `public-cloud-private-registry-faq` | Plans, regions, architecture, Harbor version, billing |
| Responsibility model | `responsibility-model` | `public-cloud-private-registry-responsibility-model` | RACI matrix for OVHcloud vs. customer responsibilities |

---

## OVHcloud API Endpoints (key ones for MPR)

| Operation | Method | Path |
|-----------|--------|------|
| List registries | GET | `/cloud/project/{serviceName}/containerRegistry` |
| Get registry details | GET | `/cloud/project/{serviceName}/containerRegistry/{registryID}` |
| Create registry | POST | `/cloud/project/{serviceName}/containerRegistry` |
| Delete registry | DELETE | `/cloud/project/{serviceName}/containerRegistry/{registryID}` |
| Get management IP restrictions | GET | `/cloud/project/{serviceName}/containerRegistry/{registryID}/ipRestrictions/management` |
| Set management IP restrictions | PUT | `/cloud/project/{serviceName}/containerRegistry/{registryID}/ipRestrictions/management` |
| Get registry IP restrictions | GET | `/cloud/project/{serviceName}/containerRegistry/{registryID}/ipRestrictions/registry` |
| Set registry IP restrictions | PUT | `/cloud/project/{serviceName}/containerRegistry/{registryID}/ipRestrictions/registry` |
| Enable OIDC | POST | `/cloud/project/{serviceName}/containerRegistry/{registryID}/openIdConnect` |
| Get OIDC config | GET | `/cloud/project/{serviceName}/containerRegistry/{registryID}/openIdConnect` |
| Update OIDC config | PUT | `/cloud/project/{serviceName}/containerRegistry/{registryID}/openIdConnect` |
| Delete OIDC config | DELETE | `/cloud/project/{serviceName}/containerRegistry/{registryID}/openIdConnect` |
| Enable IAM | POST | `/cloud/project/{serviceName}/containerRegistry/{registryID}/iam` |
| Disable IAM | DELETE | `/cloud/project/{serviceName}/containerRegistry/{registryID}/iam` |

---

# OVHcloud Managed Private Registry (MPR) - Plans & Known Limits

Sources:
- [OVHcloud Public Cloud Prices](https://us.ovhcloud.com/public-cloud/prices/)
- [MPR FAQ](https://help.ovhcloud.com/csm/en-public-cloud-private-registry-faq?id=kb_article_view&sysparm_article=KB0050360)
- [MPR SLA](https://us.ovhcloud.com/legal/sla/managed-private-registry/)

## Plan Comparison

| Feature | S (Small) | M (Medium) | L (Large) |
|---------|-----------|------------|-----------|
| Storage | 200 GB | 600 GB | 5 TB |
| Concurrent connections | 15 (3x5) | 45 (9x5) | 90 (18x5) |
| Vulnerability scanner (Trivy) | No | Yes (managed by OVHcloud) | Yes (managed by OVHcloud) |
| Public network | Included | Included | Included |
| Multi-AZ (where available) | Active-passive (2 zones) | Active-active (2+ zones) | Active-active (2+ zones) |
| Hourly price (US) | $0.0317/hr | $0.0721/hr | $0.34/hr |

**Connection notation**: Most Docker/OCI clients use 5 simultaneous HTTP connections per session. The "3x5" notation means 3 concurrent client sessions, each using 5 connections.

## SLA Commitments

### Essential Components (Docker Registry API, Harbor Core, Notary)

| Plan | Monthly Availability |
|------|---------------------|
| S | 99.90% |
| M | 99.95% |
| L | 99.95% |

### Other Harbor Components (Job Service, Trivy/Clair, Harbor UI, Harbor API)

| Plan | Monthly Availability |
|------|---------------------|
| S | Not covered by SLA |
| M | 99.90% |
| L | 99.90% |

### Data Resilience

All plans (S, M, L): **100%** monthly data resilience for stored registry content.

### Unavailability Definition

Measured as response times exceeding **30 seconds** for HTTP calls to image resources (excluding transfer times), determined through OVHcloud monitoring systems.

### Service Credits

- 5% of monthly cost per 1 hour of unavailability beyond SLA commitment
- Capped at 100% of monthly charges
- Data resilience breach: 100% of monthly cost as credits

## Known Limits and Quotas

### Storage

- S plan: 200 GB maximum
- M plan: 600 GB maximum
- L plan: 5 TB maximum
- Storage usage counts all artifacts: images, Helm charts, OCI artifacts, and their layers

### Concurrent Connections

- S plan: 15 simultaneous connections (3 client sessions)
- M plan: 45 simultaneous connections (9 client sessions)
- L plan: 90 simultaneous connections (18 client sessions)

### Vulnerability Scanning

- Only available on M and L plans
- OVHcloud installs and maintains the scanner (Trivy for Harbor 2.x)
- On S plan, you can manually add a scanner, but OVHcloud will not maintain it
- Scanning frequency options: hourly, daily, weekly, or custom cron schedule

### IP Restrictions

- Can be configured independently for management (Harbor UI) and registry (Docker push/pull) endpoints
- Configured via OVHcloud API using CIDR notation
- Each PUT request replaces the entire IP restriction list (not additive)
- Propagation time: approximately 30 seconds after configuration

### Plan Changes

- Upgrades are possible at any time, take effect within seconds, no data loss
- Billing is hourly, so mid-month plan changes are prorated
- Downgrades: not explicitly documented; contact support if storage usage exceeds target plan limits

### Traffic

- Unlimited bandwidth in both directions
- No additional traffic costs regardless of destination

### Harbor Version

- Currently Harbor 2.14.2
- OVHcloud applies regular security and performance patches
- Chartmuseum deprecated from Harbor 2.6, removed in Harbor 2.8 (migrate to OCI)

## Terraform Resource Names

When provisioning via Terraform, use these plan names:
- `SMALL` for S plan
- `MEDIUM` for M plan (inferred)
- `LARGE` for L plan (inferred)

Resource types:
- `ovh_cloud_project_containerregistry` - the registry itself
- `ovh_cloud_project_containerregistry_user` - a registry user

---

# OVHcloud Managed Private Registry (MPR) - Product Roadmap

Public roadmap board: https://github.com/orgs/ovh/projects/16/views/1?sliceBy%5Bvalue%5D=Managed+Private+Registry
Repository: https://github.com/ovh/public-cloud-roadmap

> Always fetch the live roadmap board for up-to-date information. The data below is a snapshot.

## Status definitions

| Status | Meaning |
|--------|---------|
| **Acknowledged** | Feature request received and acknowledged by the team, not yet scheduled |
| **Prioritized** | Feature has been prioritized for development, timeline not yet confirmed |
| **Planned** | Feature is actively planned with a defined scope, development upcoming |
| **In Progress** | Feature is currently being developed |
| **Partially Released** | Feature is available in limited form (beta, API-only, specific regions) |
| **Released** | Feature is generally available |

## Current roadmap items

### Acknowledged

| # | Title |
|---|-------|
| #298 | Managed Registry in RBX |
| #541 | Managed Private Registry to be exposed privately |
| #242 | Better UX when Registry plan quota is about to be hit |
| #697 | Upgrade manually my registry when a new version is available |
| #901 | Managed Private Registry audit & access logs to LDP |
| #913 | Managed Private Registry: Create user with password supplied via API |

### Prioritized

| # | Title |
|---|-------|
| #96 | Choose my own domain name for "managed private registry" |
| #237 | Managed Registry in SBG |
| #439 | Managed Registry - Allow access to metrics endpoint |
| #578 | Managed Private Registry - Granular Storage Billing and New Tier |

### Partially Released

| # | Title |
|---|-------|
| #83 | Managed Registry allow to plug external authentication |
| #469 | Managed Private Registry uIAM integration |
| #1054 | Upgrade to Harbor 2.14 |

---

# OVHcloud Managed Private Registry (MPR) - Troubleshooting Guide

Sources:
- [IP Restrictions](https://help.ovhcloud.com/csm/en-gb-public-cloud-private-registry-ip-restrictions?id=kb_article_view)
- [Vulnerability Scanning](https://help.ovhcloud.com/csm/en-gb-public-cloud-private-registry-scan-vulnerabilities?id=kb_article_view)
- [Using MPR with Kubernetes](https://help.ovhcloud.com/csm/en-gb-public-cloud-private-registry-use-with-kubernetes?id=kb_article_view)
- [OIDC Authentication](https://help.ovhcloud.com/csm/en-gb-public-cloud-private-registry-oidc?id=kb_article_view)
- [IAM Authentication](https://help.ovhcloud.com/csm/en-gb-public-cloud-private-registry-iam?id=kb_article_view)

---

## Cannot access Harbor UI - "UNAUTHENTICATED" error

**Symptoms**: Attempting to access the Harbor web interface returns an "UNAUTHENTICATED" error notification.

**Cause**: IP restrictions are configured on the management endpoint, and your IP address is not in the allowed list.

**Resolution**:
1. Check current management IP restrictions via the OVHcloud API:
   `GET /cloud/project/{serviceName}/containerRegistry/{registryID}/ipRestrictions/management`
2. Add your IP address using a PUT request with the full list of allowed IPs (CIDR notation)
3. Wait approximately 30 seconds for propagation

**Important**: PUT requests replace the entire IP list. Always include all required IPs in each request.

---

## Docker push/pull returns HTTP 403

**Symptoms**: Docker CLI operations fail with HTTP 403 response parsing errors or "403 Forbidden" messages.

**Cause**: IP restrictions are configured on the registry endpoint, blocking your client IP.

**Resolution**:
1. Check current registry IP restrictions via the OVHcloud API:
   `GET /cloud/project/{serviceName}/containerRegistry/{registryID}/ipRestrictions/registry`
2. Add your IP address using a PUT request
3. Single IP addresses automatically receive a "/32" suffix

---

## Helm CLI returns "403 Forbidden"

**Symptoms**: Helm push, pull, or install commands return "403 Forbidden" errors.

**Cause**: Either IP restrictions on the registry endpoint, or insufficient user permissions on the target project.

**Resolution**:
1. Verify IP restrictions on the registry endpoint (see above)
2. Verify the user has at least "Developer" role on the target project in Harbor UI
3. Ensure you are authenticated: `helm registry login <registry-url>`

---

## Kubernetes cannot pull images - ImagePullBackOff

**Symptoms**: Pods stuck in `ImagePullBackOff` or `ErrImagePull` status when using private registry images.

**Cause**: Missing or incorrect Kubernetes image pull secret.

**Resolution**:

Option 1 - Create secret from Docker config:
```bash
docker login [YOUR_PRIVATE_REGISTRY_URL]
kubectl create secret generic regcred \
    --from-file=.dockerconfigjson=<path/to/.docker/config.json> \
    --type=kubernetes.io/dockerconfigjson
```

Option 2 - Create secret directly:
```bash
kubectl create secret docker-registry regcred \
    --docker-server=<your-registry-server> \
    --docker-username=<your-username> \
    --docker-password=<your-password>
```

Then reference it in your pod/deployment spec:
```yaml
spec:
  imagePullSecrets:
  - name: regcred
```

**Common mistakes**:
- Forgetting to include `imagePullSecrets` in the pod spec
- Secret created in a different namespace than the pod
- Using the Harbor API URL with "https://" prefix in the image path (remove it)
- Credentials expired or regenerated without updating the secret

---

## Vulnerability scanner not available

**Symptoms**: No scanner appears under "Interrogation Services" in Harbor UI, or scan button is missing.

**Cause**: The S (Small) plan does not include the managed Trivy vulnerability scanner.

**Resolution**:
1. Upgrade to M or L plan (takes effect within seconds, no data loss)
2. Alternatively, manually add a scanner via Harbor UI ("New Scanner"), but OVHcloud will not maintain or update it

---

## OIDC authentication fails - "existing users must be deleted"

**Symptoms**: Error when configuring OIDC provider indicating existing users must be deleted first.

**Cause**: The `deleteUsers` flag was not set to `true` when enabling OIDC authentication via the API.

**Resolution**:
1. Re-execute the POST request to `/cloud/project/{serviceName}/containerRegistry/{registryID}/openIdConnect`
2. Set `deleteUsers: true` in the request body
3. This removes all existing local users before enabling OIDC

**Warning**: This permanently removes local Harbor users. Robot accounts continue functioning.

---

## IAM authentication removes all Harbor users

**Symptoms**: After enabling OVHcloud IAM authentication, all previously created Harbor users are gone.

**Cause**: This is expected behavior. When IAM is activated, all existing Harbor users are removed. The system exclusively manages permissions through IAM roles.

**Resolution**:
- This is by design; robot accounts continue to work
- Users must now authenticate via OVHcloud IAM SSO
- Assign IAM roles: "Admin" for full access, "Standard" for limited access
- Note: Members of the Default group automatically receive admin-level privileges regardless of assigned role

---

## Chartmuseum Helm charts not visible in repository tab

**Symptoms**: Helm charts stored via Chartmuseum appear under the "Helm Charts" tab but not in the "Repository" tab alongside Docker images.

**Cause**: Charts stored in the deprecated Chartmuseum backend use a different storage mechanism than OCI-based artifacts.

**Resolution**:
Migrate charts from Chartmuseum to OCI format:
```bash
git clone https://github.com/goharbor/chartmuseum-migration-tools.git
cd chartmuseum-migration-tools/chartmuseum2oci
docker build -t goharbor/chartmuseum2oci .
docker run -ti --rm goharbor/chartmuseum2oci \
    --url $HARBOR_URL \
    --username $HARBOR_USER \
    --password $HARBOR_PASSWORD
```

**Important**: The migration tool copies charts but does not delete them from Chartmuseum. After migration, update all references to use OCI URLs. Requires Helm 3.8+.

---

## Proxy cache not working - rate limited by Docker Hub

**Symptoms**: Pulling images through the proxy cache project fails or is slow due to Docker Hub rate limits.

**Cause**: Unauthenticated Docker Hub access is limited to 10 pulls per hour per IPv4 address.

**Resolution**:
1. In Harbor Admin, go to Administration > Registries
2. Edit your Docker Hub endpoint
3. Add Docker Hub authentication credentials (even a free account works)
4. This significantly increases the pull rate limit

---

## Cannot log in after OIDC/IAM is disabled

**Symptoms**: After removing OIDC configuration or disabling IAM, cannot log in to Harbor.

**Cause**: Disabling OIDC or IAM removes all users, requiring credential regeneration.

**Resolution**:
1. Go to the OVHcloud Control Panel
2. Navigate to the Managed Private Registry section
3. Use the menu to regenerate Harbor credentials
4. Log in with the new credentials


================================================================================

# MRS - Managed Rancher Service - Knowledge Base

> Auto-generated from reference files. Do not edit manually.
> Run `python3 build-knowledge.py mrs` to regenerate.

---

# OVHcloud Managed Rancher Service (MRS) - Architecture Overview

Source: [Getting Started with MRS](https://help.ovhcloud.com/csm/en-public-cloud-managed-rancher-service-getting-started?id=kb_article_view)

## Overview

OVHcloud Managed Rancher Service (MRS) is a fully managed multi-cluster Kubernetes management platform built on SUSE Rancher. It enables users to deploy, manage, and monitor multiple Kubernetes clusters from a single control plane - across OVHcloud infrastructure, other cloud providers, or on-premises environments.

MRS differs from OVHcloud Managed Kubernetes Service (MKS): MKS manages containerized applications within a single cluster, while MRS provides multi-cluster, hybrid, and multi-cloud orchestration. The two services are complementary but neither requires the other.

## How MRS Works

OVHcloud deploys and maintains a dedicated Rancher instance for each customer. OVHcloud handles:

- Rancher deployment and infrastructure
- Security updates and patches
- Version upgrades (with customer control over timing)
- Platform availability (99.9% SLA)

Customers retain full control of:

- Cluster creation and configuration
- User and project management
- Application deployment
- Monitoring and alerting
- Backup and restore operations

## Plans

| Feature | OVHcloud Edition | Standard |
|---------|-----------------|----------|
| Target use case | Managing OVHcloud-hosted Kubernetes | Multi-cloud and hybrid workloads |
| Pricing model | Per vCPU/hour (downstream clusters) | Per vCPU/hour (downstream clusters) |
| Rate (USD) | $0.0076/vCPU/hour | $0.019/vCPU/hour |
| Minimum billing | 20 vCPUs | 20 vCPUs |
| SLA | 99.9% availability | 99.9% availability |
| Rancher features | All SUSE Rancher features | All SUSE Rancher features |

Both plans are pay-as-you-go. Billing is based on the total number of vCPUs used across all downstream clusters, with a minimum of 20 vCPUs charged regardless of actual usage.

## Supported Kubernetes Distributions

MRS supports creating clusters using:

- **RKE2** - Recommended for production deployments
- **K3s** - Lightweight Kubernetes distribution
- **OVHcloud MKS** - Via the hosted Kubernetes provider driver

Existing clusters (any Kubernetes distribution) can also be imported and managed.

## Cluster Creation Methods

### 1. Hosted Provider - OVHcloud MKS

Creates an OVHcloud Managed Kubernetes cluster directly from the Rancher UI. Requires OVHcloud API credentials (Application Key, Secret, Consumer Key) and a Public Cloud project ID. Supports configuration of region, Kubernetes version, update policy, private networking, and node pools with autoscaling.

### 2. Infrastructure Provider - OVHcloud Public Cloud Compute

Provisions RKE2 or K3s clusters on OVHcloud Public Cloud instances using OpenStack credentials. Requires a private network with a Gateway. Machine pools define node roles (etcd, Control Plane, Worker) with specifications for flavor, image, SSH access, security groups, and networking.

**Recommended architecture for infrastructure-provisioned clusters:**

| Role | Minimum count | Notes |
|------|--------------|-------|
| etcd | 3 (5 for large deployments) | Fault tolerance for cluster state |
| Control Plane | 2 | High availability |
| Worker | 2 | Workload resilience |

etcd and Control Plane roles can coexist on the same nodes. Avoid combining Worker with etcd or Control Plane roles.

### 3. Custom Driver - Existing Machines

Deploys RKE2 or K3s clusters on any SSH-accessible machines (bare-metal, VMs, any infrastructure). Uses registration commands with unique tokens to join nodes to the cluster.

### 4. Import Existing Clusters

Registers any existing Kubernetes cluster (OVHcloud MKS, third-party, self-managed) into MRS using a kubectl apply command. Creates cluster roles, bindings, namespaces, and the cattle-cluster-agent for Rancher communication.

## Networking

- Default container networking: Calico (configurable during cluster creation)
- Private network support for OVHcloud Public Cloud provisioned clusters
- Public and private network options for MKS clusters

## Access and Authentication

### Access Methods

1. **Rancher UI** - Web-based dashboard for cluster management
2. **Rancher CLI** - Command-line tool for programmatic access
3. **kubectl** - Via Rancher's integrated terminal or direct kubeconfig

### Authentication Options

1. **Local users** - Created directly in Rancher with username/password
2. **OVHcloud IAM** - Single Sign-On using OVHcloud credentials with predefined roles

### OVHcloud IAM Roles

| Role | Permissions |
|------|------------|
| Base | Login only, no additional permissions |
| Standard | Create and manage clusters/projects the user can access |
| OvhRestrictedAdmin | Full downstream cluster control, excluding local cluster access |

IAM is enabled via the OVHcloud API by setting `iamAuthEnabled: true`. Local users remain functional when IAM is active.

## Monitoring

MRS includes built-in monitoring capabilities through the rancher-monitoring operator, powered by:

- **Prometheus** - Metrics collection and alerting rules
- **Grafana** - Visualization dashboards
- **Alertmanager** - Alert routing (Email, Slack, PagerDuty)
- **Prometheus Adapter** - Custom Metrics API integration for HPA

The monitoring stack is installed per-cluster from the Rancher UI.

## Backup and Restore

MRS supports etcd backup and restore for RKE2/K3s clusters:

- **Automated backups** - Cron-scheduled etcd snapshots to S3-compatible Object Storage
- **On-demand snapshots** - Manual snapshots before major operations
- **Restore options** - etcd only, etcd with Kubernetes version, or full cluster configuration
- **Storage** - OVHcloud Object Storage (S3-compatible), endpoint format: `s3.[region].io.cloud.ovh.net`

Snapshot naming convention: `<name>-<node>-<timestamp>`

## Component Hierarchy

```
Managed Rancher Service Instance
  |
  +-- Cluster 1 (MKS, RKE2, K3s, or Imported)
  |     +-- Project A
  |     |     +-- Namespace 1
  |     |     +-- Namespace 2
  |     +-- Project B
  |           +-- Namespace 3
  |
  +-- Cluster 2
        +-- Project C
              +-- Namespace 4
```

Projects are groups of Kubernetes namespaces, enabling multi-tenancy and access control separation within a cluster.

---

# OVHcloud Managed Rancher Service (MRS) - Documentation Index

## URL Patterns

**Official documentation (for source links in answers):**
- EN: `https://help.ovhcloud.com/csm/en-<full_slug>?id=kb_article_view`
- EN-GB: `https://help.ovhcloud.com/csm/en-gb-<full_slug>?id=kb_article_view`

**Raw content fetch (for reading guide content via WebFetch):**
- `https://raw.githubusercontent.com/ovh/docs/develop/pages/public_cloud/containers_orchestration/managed_rancher_service/<dir>/guide.en-gb.md`

---

## Getting Started

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| Getting Started with MRS | `getting-started` | `public-cloud-managed-rancher-service-getting-started` | Overview, prerequisites, first steps, plans |
| Creating, updating and accessing MRS | `create-update-rancher` | `public-cloud-managed-rancher-service-creation` | Service creation, updates, access credentials |

## Cluster Creation

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| Creating an MKS cluster in MRS | `creating-mks-kubernetes-cluster` | `public-cloud-managed-rancher-service-creating-mks-kubernetes-cluster` | OVHcloud MKS via hosted provider driver |
| Creating a K8s cluster with OVHcloud Compute | `creating-kubernetes-pci-compute-instances` | `public-cloud-managed-rancher-service-creating-kubernetes-pci-compute-instances` | RKE2/K3s on OVHcloud Public Cloud instances |
| Creating a K8s cluster with Custom nodes | `creating-kubernetes-custom-nodes` | `public-cloud-managed-rancher-service-creating-kubernetes-custom-nodes` | RKE2/K3s on bare-metal or VMs via Custom driver |
| Importing an existing Kubernetes cluster | `import-existing-kubernetes` | `public-cloud-managed-rancher-service-import-existing-kubernetes` | Register any existing K8s cluster into MRS |

## Cluster Management

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| Editing cluster configuration | `edit-config-kubernetes-cluster` | `public-cloud-managed-rancher-service-edit-config-kubernetes-cluster` | Modify cluster name, members, node pools, version |

## User & Access Management

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| Managing users and projects | `managing-users-and-projects` | `public-cloud-managed-rancher-service-managing-users-and-projects` | User creation, projects, namespaces, RBAC |
| Managing IAM authentication | `managing-iam-authentication` | `public-cloud-managed-rancher-service-managing-iam-authentication` | OVHcloud IAM SSO, predefined roles, policies |

## Monitoring & Observability

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| Deploy monitoring with Prometheus and Grafana | `deploy-monitoring-prometheus-grafana-metrics` | `public-cloud-managed-rancher-service-deploy-monitoring-prometheus-grafana-metrics` | rancher-monitoring operator, dashboards, alerts |

## Backup & Restore

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| Backup and restore etcd to S3 | `backup-restore-etcd-s3` | `public-cloud-managed-rancher-service-backup-restore-etcd-s3` | Automated and on-demand etcd snapshots to Object Storage |

## CLI & Tooling

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| Using Rancher CLI | `using-rancher-cli` | `public-cloud-managed-rancher-service-using-rancher-cli` | CLI installation, API keys, kubectl via Rancher |

## Lifecycle & Versions

| Guide | Dir | Slug | Description |
|-------|-----|------|-------------|
| Supported versions and lifecycle policy | `lifecycle-policy` | `public-cloud-managed-rancher-service-lifecycle-policy` | Version support windows, EoS/EoL dates, MKS compatibility |

---

# OVHcloud Managed Rancher Service (MRS) - Plans & Known Limits

Sources:
- [MRS Product Page](https://www.ovhcloud.com/en/public-cloud/managed-rancher-service/)
- [Getting Started with MRS](https://help.ovhcloud.com/csm/en-public-cloud-managed-rancher-service-getting-started?id=kb_article_view)
- [MRS Lifecycle Policy](https://help.ovhcloud.com/csm/en-public-cloud-managed-rancher-service-lifecycle-policy?id=kb_article_view)

## Plan Comparison

| Feature | OVHcloud Edition | Standard |
|---------|-----------------|----------|
| Target use case | OVHcloud-hosted Kubernetes management | Multi-cloud, hybrid, edge workloads |
| Pricing (USD) | $0.0076/vCPU/hour | $0.019/vCPU/hour |
| Pricing (GBP) | GBP 0.0061/vCPU/hour | GBP 0.0153/vCPU/hour |
| Minimum billing | 20 vCPUs | 20 vCPUs |
| SLA | 99.9% availability | 99.9% availability |
| Rancher features | All SUSE Rancher features | All SUSE Rancher features |
| Kubernetes distributions | RKE2, K3s, MKS, imported clusters | RKE2, K3s, MKS, imported clusters |
| Billing basis | Pay-as-you-go | Pay-as-you-go |

### Billing Details

- Billing is calculated on the total number of vCPUs across all downstream clusters managed by the MRS instance
- A minimum of 20 vCPUs is always billed, even if actual usage is lower
- Savings of up to 30% are available with subscription contracts (1 to 36 months)

## Supported Versions and Lifecycle

OVHcloud supports Rancher minor versions for 12 months after their upstream release date.

### Currently Supported Versions

| Version | MRS Release Date | End of Support | End of Life |
|---------|-----------------|----------------|-------------|
| Rancher 2.13 | March 23, 2026 | November 2026 | February 2027 |
| Rancher 2.12 | December 18, 2025 | August 2026 | November 2026 |
| Rancher 2.11 | August 14, 2025 | April 2026 | June 2026 |

### Lifecycle Definitions

- **End of Support (EoS)**: OVHcloud ceases official support coverage and blocks new installations. Minor-version upgrades remain available for unsupported versions. OVHcloud may force updates if security risks emerge.
- **End of Life (EoL)**: Triggers automatic upgrades to the next supported version. Typically 3 months after EoS.

### MKS Kubernetes Version Compatibility

| Rancher Version | Supported MKS Versions |
|----------------|----------------------|
| 2.11.x | MKS 1.30 - 1.32 |
| 2.12.x | MKS 1.31 - 1.33 |
| 2.13.x | MKS 1.32 - 1.34 |

## Known Limits and Constraints

### Scale

- Infrastructure is built to support over 1,000 clusters per MRS instance
- Actual cluster limits depend on cluster complexity and vCPU usage

### Cluster Management

- Modifications to MKS clusters created via Rancher should be done exclusively through the Rancher UI, not through the OVHcloud API or Control Panel directly, to prevent synchronization issues
- Imported clusters require kubectl access and a supported Kubernetes version

### Infrastructure-Provisioned Clusters (RKE2/K3s on OVHcloud Compute)

- Require a private network with a Gateway configured in the OVHcloud project
- OpenStack credentials are needed for provisioning
- Machine pools must be configured with appropriate flavors, images, and security groups

### MKS Clusters Created via Rancher

- Require OVHcloud API credentials (Application Key, Secret, Consumer Key)
- Kubernetes version selection is limited to Rancher-supported versions (see compatibility table)
- Node pool billing follows standard OVHcloud Public Cloud pricing (in addition to MRS vCPU billing)

### IAM Authentication

- IAM configuration is only available via the OVHcloud API (not through the Rancher UI)
- Regenerating the admin password while IAM is active may prevent root user access via IAM
- Local users remain functional after IAM enablement

### Backup and Restore

- etcd backup/restore is available for RKE2 and K3s clusters only (not for MKS or imported clusters)
- Object Storage endpoint region must be typed in lowercase
- The https:// scheme must be removed from the endpoint URL to avoid "Access Denied" errors
- Restore options: etcd only, etcd with Kubernetes version, or full cluster configuration

### Monitoring

- The rancher-monitoring operator requires sufficient CPU resources; if installation fails with CPU core warnings, add nodes before retrying
- Monitoring is deployed per-cluster, not globally across the MRS instance

### Networking

- Default container networking for custom/infrastructure clusters: Calico
- Private network connectivity required for OVHcloud Compute-provisioned clusters

---

# OVHcloud Managed Rancher Service (MRS) - Product Roadmap

Public roadmap board: https://github.com/orgs/ovh/projects/16/views/1?sliceBy%5Bvalue%5D=Managed+Rancher+Service
Repository: https://github.com/ovh/public-cloud-roadmap

> Always fetch the live roadmap board for up-to-date information. The data below is a snapshot.

## Status definitions

| Status | Meaning |
|--------|---------|
| **Acknowledged** | Feature request received and acknowledged by the team, not yet scheduled |
| **Prioritized** | Feature has been prioritized for development, timeline not yet confirmed |
| **Planned** | Feature is actively planned with a defined scope, development upcoming |
| **In Progress** | Feature is currently being developed |
| **Partially Released** | Feature is available in limited form (beta, API-only, specific regions) |
| **Released** | Feature is generally available |

## Current roadmap items

### Acknowledged

| # | Title |
|---|-------|
| #512 | Managed Rancher Service in US regions |
| #639 | Publish Managed Kubernetes Service (MKS) hosted Kubernetes provider driver publicly |
| #870 | Provide a MKS import driver |

### Prioritized

| # | Title |
|---|-------|
| #514 | Managed Rancher Service (MRS) to access OVHcloud resources on private network (vRack Endpoint compatibility) |

### Partially Released

| # | Title |
|---|-------|
| #592 | Managed Rancher uIAM integration |

---

# OVHcloud Managed Rancher Service (MRS) - Troubleshooting Guide

## Cluster creation fails or stays in Provisioning state

**Symptoms**: Cluster remains in "Provisioning" status and never reaches "Active".

**Possible causes and resolutions**:

1. **Invalid API credentials (MKS clusters)**: Verify the Application Key, Secret, and Consumer Key are correct. Ensure the associated OVHcloud account has sufficient permissions for the target Public Cloud project.

2. **Invalid OpenStack credentials (infrastructure-provisioned clusters)**: Confirm username, password, and project are correct. Use the "Get projects list" function to verify connectivity.

3. **Missing private network or Gateway (OVHcloud Compute clusters)**: RKE2/K3s clusters provisioned on OVHcloud Public Cloud instances require a private network with a Gateway configured. Verify this exists in your project before cluster creation.

4. **Insufficient quota**: Ensure the Public Cloud project has sufficient compute quota for the requested instance flavors and count.

5. **Node registration timeout (Custom driver)**: Verify SSH access to the target machines. Confirm the registration command was executed correctly and network connectivity to the Rancher server URL is available.

Source: [Creating a K8s cluster with OVHcloud Compute](https://help.ovhcloud.com/csm/en-public-cloud-managed-rancher-service-creating-kubernetes-pci-compute-instances?id=kb_article_view)

---

## etcd backup "Access Denied" error

**Symptoms**: Configuring S3-compatible etcd backups returns "Access Denied" when attempting to store snapshots.

**Cause**: The Object Storage endpoint URL includes the `https://` scheme prefix, which is not expected.

**Resolution**:
1. Remove `https://` from the endpoint URL
2. Use the format: `s3.[region].io.cloud.ovh.net` (without scheme prefix)
3. Ensure the region is typed in lowercase (e.g., `gra` not `GRA`)

Source: [Backup and Restore etcd to S3](https://help.ovhcloud.com/csm/en-public-cloud-managed-rancher-service-backup-restore-etcd-s3?id=kb_article_view)

---

## Monitoring stack installation fails with CPU warning

**Symptoms**: Installing the rancher-monitoring operator (Prometheus/Grafana) fails with a CPU core warning message.

**Cause**: Insufficient CPU resources available in the cluster to run the monitoring stack components.

**Resolution**:
1. Add additional worker nodes to the cluster
2. Retry the monitoring stack installation after nodes are ready
3. Alternatively, adjust resource requests in the Helm values during installation

Source: [Deploy monitoring with Prometheus and Grafana](https://help.ovhcloud.com/csm/en-public-cloud-managed-rancher-service-deploy-monitoring-prometheus-grafana-metrics?id=kb_article_view)

---

## MKS cluster configuration drift

**Symptoms**: Cluster state in Rancher does not match actual state in OVHcloud. Node pools appear inconsistent. Changes made in Rancher are reverted or ignored.

**Cause**: Modifications were made directly through the OVHcloud API or Control Panel instead of through the Rancher UI.

**Resolution**:
1. Always manage MKS clusters created via Rancher exclusively through the Rancher interface
2. Do not modify cluster settings, node pools, or network configuration through the OVHcloud Control Panel or API
3. If drift has already occurred, check the cluster configuration in both Rancher and the OVHcloud Control Panel and reconcile manually if needed

Source: [Creating an MKS cluster in MRS](https://help.ovhcloud.com/csm/en-public-cloud-managed-rancher-service-creating-mks-kubernetes-cluster?id=kb_article_view)

---

## IAM login not working after enabling IAM authentication

**Symptoms**: Users cannot log in via OVHcloud IAM Single Sign-On after IAM has been enabled on the MRS instance.

**Possible causes and resolutions**:

1. **IAM not properly enabled**: IAM is configured via the OVHcloud API only. Verify the PUT request was successful and `iamAuthEnabled` is set to `true`.

2. **No IAM policy assigned**: Create an IAM policy in the OVHcloud Control Panel under Identity, Security & Operations. Assign users or groups to the "Public Cloud / Managed Rancher Service (MRS) project" resource with the appropriate role (Base, Standard, or OvhRestrictedAdmin).

3. **Admin password regenerated while IAM active**: Regenerating the local admin password while IAM is enabled may prevent root user access via IAM. If this has occurred, contact OVHcloud support.

Source: [Managing IAM Authentication](https://help.ovhcloud.com/csm/en-public-cloud-managed-rancher-service-managing-iam-authentication?id=kb_article_view)

---

## Imported cluster shows Pending or Waiting status

**Symptoms**: After running the kubectl apply import command, the cluster does not transition to "Active" in the Rancher UI.

**Possible causes and resolutions**:

1. **kubectl command not executed**: Ensure the provided kubectl apply command was run against the correct cluster context.

2. **Network connectivity**: The target cluster must have outbound network access to the MRS Rancher URL for the cattle-cluster-agent to communicate.

3. **RBAC permissions**: The user running the kubectl command must have cluster-admin permissions on the target cluster.

4. **Incompatible Kubernetes version**: Verify the target cluster runs a Kubernetes version supported by the installed Rancher version (see the version compatibility table in the lifecycle policy).

Source: [Import an existing Kubernetes cluster](https://help.ovhcloud.com/csm/en-public-cloud-managed-rancher-service-import-existing-kubernetes?id=kb_article_view)

---

## Rancher CLI login fails

**Symptoms**: `rancher login` command fails with authentication or connection errors.

**Possible causes and resolutions**:

1. **Invalid Bearer Token**: Generate a new API key from the Rancher UI (User Avatar > Account & API Keys > Create API Key). Use the Bearer Token value for CLI login.

2. **Expired API key**: API keys have configurable expiration. Create a new key if the existing one has expired.

3. **Incorrect MRS URL**: Verify you are using the correct Rancher URL from your MRS instance.

4. **Network connectivity**: Ensure the machine running the CLI has network access to the MRS URL.

Source: [Using Rancher CLI](https://help.ovhcloud.com/csm/en-public-cloud-managed-rancher-service-using-rancher-cli?id=kb_article_view)

---

## Cluster update or Rancher version upgrade issues

**Symptoms**: Update appears available but fails to apply, or cluster enters an error state after update.

**Resolutions**:

1. Review the changelog before updating (available via "View the changelog" button in the Rancher UI)
2. Take an etcd snapshot before upgrading (for RKE2/K3s clusters)
3. Verify the target Rancher version supports your downstream cluster Kubernetes versions (see MKS compatibility table)
4. If a cluster is stuck after update, use the restore capability to roll back to the pre-upgrade etcd snapshot

Source: [Creating, updating and accessing MRS](https://help.ovhcloud.com/csm/en-public-cloud-managed-rancher-service-creation?id=kb_article_view)

---

## First login password change required

**Symptoms**: After generating access credentials for a new MRS instance, the first login prompts for a password change.

**This is expected behavior**. On first login to the Rancher dashboard, you must change the auto-generated password. Save the new password securely as it cannot be recovered (only regenerated).


# OVHcloud Container Services - Complete Knowledge Base

> Auto-generated. Contains MKS + MPR + MRS knowledge packs combined.
> Run `python3 build-knowledge.py` to regenerate.

================================================================================

# MKS - Managed Kubernetes Service - Knowledge Base

> Auto-generated from reference files. Do not edit manually.
> Run `python3 build-knowledge.py mks` to regenerate.

---

# OVHcloud Managed Kubernetes (MKS) — Architecture Overview

Source: [Understanding MKS architecture](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-kubernetes/understanding-mks-architecture)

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
| Control Plane | Managed, single-zone | Managed, cross-AZ resilient in 3-AZ regions |
| Availability | 99.5% SLO (no service credit) | 99.9% SLA in 1-AZ regions, 99.99% SLA in 3-AZ regions |
| etcd storage | Shared, up to 400MB | Dedicated, up to 8GB (across 3 AZs in 3-AZ regions) |
| Max cluster size | 100 nodes | 500 nodes |
| Regional availability | Single-zone regions | 1-AZ and 3-AZ regions |
| CNI | Canal (Flannel + Calico) | Cilium (eBPF) |

SLA figures and service credits are defined in the Public Cloud special conditions (see the plans section).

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
- `https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-kubernetes/<slug>` (replace `/en/` with `/fr/`, `/de/`, `/es/`, `/it/`, `/pl/` or `/pt/` to match the user's language)

**Content fetch (for reading a guide as Markdown):**
- `https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-kubernetes/<slug>.md`
- Source file: `https://raw.githubusercontent.com/ovh/ovhcloud-docs/develop/docs/en/guides/public-cloud/containers-orchestration/managed-kubernetes/<slug>.mdx`

Guides list generated from [github.com/ovh/ovhcloud-docs](https://github.com/ovh/ovhcloud-docs) (branch `develop`, commit `cff2e2fe7`). The live list of every guide is `https://docs.ovhcloud.com/en/llms.txt`.

---

## Guides

| Guide | Slug | Description |
|-------|------|-------------|
| Adapt your Inotify parameters for your Managed Kubernetes Service deployments | `adapt-inotify-parameters-deployments` | Adapt your Inotify parameters for your deployments which need specific Inotify parameters |
| Add IP restrictions on an OVHcloud Managed Kubernetes cluster | `add-ip-restrictions` | Find out how to add IP restrictions/manage access to the API server of an OVHcloud Managed Kubernetes cluster |
| Configuring the API server flags on an OVHcloud Managed Kubernetes cluster | `apiserver-flags-configuration` | Find out how to configure the managed components of your Kubernetes: CoreDNS, IPVS, and even API server admission plugins on an OVHcloud Managed Kubernetes cluster |
| Managing labels and taints on Nodes and Node Pools | `automatically-label-taint-node-pool` | Find out how to add labels, annotations and taints via Node Pool templates, and target Nodes in a Node Pool with kubectl on OVHcloud Managed Kubernetes Service |
| OVHcloud Managed Kubernetes - Features and roadmap | `available-upcoming-features` | Find out how to review the latest product and feature updates for OVHcloud Managed Kubernetes and other Cloud services |
| Backing-up an OVHcloud Managed Kubernetes cluster using Velero | `backing-up-cluster-velero` | Find out how to back-up an OVHcloud Managed Kubernetes cluster using Velero, including Persistent Volumes |
| Backing-up Persistent Volumes using Stash | `backing-up-volumes-stash` | Backing-up Persistent Volumes using Stash |
| Backing-up an OVHcloud Managed Kubernetes cluster using CloudCasa | `backup-restore-cluster-cloudcasa` | Find out how to back-up an OVHcloud Managed Kubernetes cluster using CloudCasa |
| Backup and Restore OVHcloud Managed Kubernetes Cluster, Namespace and Applications using TrilioVault for Kubernetes | `backup-restore-cluster-trilio` | Backup and Restore Cluster, Namespace and Applications using TVK |
| Backing up and restoring your Persistent Volume with Volume Snapshots on OVHcloud Managed Kubernetes | `backup-restore-pv-volume-snapshot` | Find out how to back up and restore your Persistent Volume with Volume Snapshots on OVHcloud Managed Kubernetes |
| Changing the security update policy on an OVHcloud Managed Kubernetes cluster | `change-security-update` | Find out how to change the security update policy on an OVHcloud Managed Kubernetes cluster |
| Cluster autoscaler example | `cluster-autoscaler-example` |  |
| Configuring the cluster autoscaler | `configure-cluster-autoscaler` |  |
| Configuring kubectl on an OVHcloud Managed Kubernetes cluster | `configure-kubectl` | Find out how to retrieve the kubectl configuration file to interact with an OVHcloud Managed Kubernetes cluster. |
| Configuring multi-attach persistent volumes with OVHcloud Cloud Disk Array | `configure-multi-attach-persistent-volumes-cloud-disk-array` | Find out how to configure a multi-attach persistent volume using OVHcloud Cloud Disk Array |
| Configuring multi-attach persistent volumes with Enterprise File Storage | `configure-multi-attach-persistent-volumes-enterprise-file-storage` | Find out how to configure a multi-attach persistent volume using our Enterprise File Storage solution |
| Configuring multi-attach persistent volumes with OVHcloud NAS-HA | `configure-multi-attach-persistent-volumes-nas-ha` | Find out how to configure a multi-attach persistent volume using OVHcloud NAS-HA |
| Getting started with NFS Subdir External Provisioner and OVHcloud File Storage Service | `configure-nfs-subdir-external-provisioner-file-storage-service` | Find out how to use the NFS Subdir External Provisioner to provision Kubernetes persistent volumes from an OVHcloud File Storage Service NFS share. |
| Configuring the OIDC provider on an OVHcloud Managed Kubernetes cluster | `configure-oidc-provider` | Find out how to configure the OIDC provider of an OVHcloud Managed Kubernetes cluster |
| Customising IP allocation on an OVHcloud Managed Kubernetes cluster | `configure-pods-services-ip-allocation-policy` | Find out how to configure the IP allocation policy for your pods and services on an OVHcloud Managed Kubernetes cluster with Standard plan |
| Creating a cluster | `create-cluster` | Find out how to create a Kubernetes cluster managed by OVHcloud using the OVHcloud Console, API, CLI, Terraform, Pulumi or CDK for Terraform |
| Customising Cilium on an OVHcloud Managed Kubernetes cluster | `customizing-cilium` | Find out how to customise Cilium on an OVHcloud Managed Kubernetes cluster |
| Customizing CoreDNS on an OVHcloud Managed Kubernetes cluster | `customizing-coredns` | Find out how to customize CoreDNS on an OVHcloud Managed Kubernetes cluster |
| Customizing Kube-proxy on an OVHcloud Managed Kubernetes cluster | `customizing-kubeproxy` | Find out how to customize the Kube-proxy configuration on an OVHcloud Managed Kubernetes cluster |
| Available datacenters, worker nodes and persistent storage flavors | `datacenters-nodes-storage-flavors` |  |
| Deploying an application | `deploy-application` | Find out how to deploy a \"Hello World\" application on an OVHcloud Managed Kubernetes cluster |
| Deploying a Kubernetes Operator written in Golang on OVHcloud Managed Kubernetes | `deploy-go-operator` | Learn how to deploy Kubernetes operator written in Golang on OVHcloud Managed Kubernetes and the Operator SDK |
| Deploying a GPU application on OVHcloud Managed Kubernetes Service | `deploy-gpu-application` | Find out how to deploy a GPU application on OVHcloud Managed Kubernetes |
| Deploying a Hello World application | `deploy-hello-world` | Find out how to deploy a Hello World application with the OVHcloud Console and the OVHcloud API |
| Deploying a Kubernetes Operator based on Helm on OVHcloud Managed Kubernetes | `deploy-helm-operator` | Learn how to deploy Kubernetes operator on OVHcloud Managed Kubernetes with Helm and the Operator SDK |
| Encrypt your Secret for OVHcloud Managed Kubernetes with Sealed Secrets (Kubeseal) | `encrypt-secret-sealed-secrets-kubeseal` | Find out how to encrypt your Kubernetes Secrets in order to store them in Git with Sealed Secrets (Kubeseal) |
| Managed Kubernetes End-of-Sale, End-of-Service and End-of-Life policies | `eos-eol-policies` |  |
| ETCD Quotas, usage, troubleshooting and error | `etcd-quota-error` | Find out how to view ETCD quotas, usage and fix errors |
| Expose your applications using OVHcloud Public Cloud Load Balancer | `expose-applications-using-load-balancer` | How to expose your applications hosted on Managed Kubernetes Service using the OVHcloud Public Cloud Load Balancer |
| Exposed APIs, Kubernetes configuration and Feature gates | `exposed-apis-feature-gates` |  |
| Formatting NVMe disks on IOPS nodes | `formating-nvme-disk-iops-nodes` | Find out how to partition and format NVMe disks on OVHcloud Managed Kubernetes IOPS nodes |
| Managed Kubernetes Service Audit Logs Forwarding | `forwarding-audit-logs` | Find out how to forward Audit logs from an OVHcloud Managed Kubernetes Service cluster to Logs Data Platform |
| Getting the source IP behind the LoadBalancer | `getting-source-ip-behind-loadbalancer` | Find out how to get the source IP behind the LoadBalancer on OVHcloud Managed Kubernetes |
| Installing Agones on OVHcloud Managed Kubernetes | `install-agones` | Find out how to install Agones on OVHcloud Managed Kubernetes |
| Deploying Artifactory on an OVHcloud Managed Kubernetes cluster | `install-artifactory` | Find out how to install JFrog Artifactory on an OVHcloud Managed Kubernetes cluster |
| Installing cert-manager on OVHcloud Managed Kubernetes | `install-cert-manager` | Find out how to install cert-manager on OVHcloud Managed Kubernetes |
| Installing and using Helm on OVHcloud Managed Kubernetes | `install-helm` | Find out how to install and use Helm on OVHcloud Managed Kubernetes |
| Installing Istio on OVHcloud Managed Kubernetes | `install-istio` | Find out how to install Istio service mesh on an OVHcloud Managed Kubernetes cluster, deploy the Bookinfo sample app, and visualise traffic with Kiali |
| Installing Jenkins on OVHcloud Managed Kubernetes | `install-jenkins` | Find out how to install Jenkins on OVHcloud Managed Kubernetes |
| Installing Keycloak, an OIDC Provider, on OVHcloud Managed Kubernetes | `install-keycloak` | Secure Your OVHcloud Managed Kubernetes Cluster with Keycloak, an OpenID Connect provider (OIDC) and RBAC. |
| Run Serverless containers on OVHcloud Managed Kubernetes with Knative | `install-knative` | Find out how to install Knative on OVHcloud Managed Kubernetes and deploy your first serverless containers |
| Installing the Kubernetes Dashboard on OVHcloud Managed Kubernetes | `install-kubernetes-dashboard` | Find out how to install the Kubernetes Dashboard on your OVHcloud Managed Kubernetes Service |
| Enforcing policy management on OVHcloud Managed Kubernetes with Kyverno | `install-kyverno` | Find out how to secure your OVHcloud Managed Kubernetes and deploy Kyverno for policy management |
| How to install OpenFaaS CE on OVHcloud Managed Kubernetes using OpenFaaS | `install-openfaas` | Find out how to install OpenFaaS CE on OVHcloud Managed Kubernetes using OpenFaaS |
| Sanitize your OVHcloud Managed Kubernetes with Popeye | `install-popeye` | Find out how to sanitize your OVHcloud Managed Kubernetes with Popeye and export the generated report on an OVHcloud Object Storage container |
| Installing Traefik on OVHcloud Managed Kubernetes | `install-traefik` | Find out how to install Traefik as an Ingress Controller on OVHcloud Managed Kubernetes |
| Scan for vulnerabilities and misconfigurations of your OVHcloud Managed Kubernetes with Trivy | `install-trivy` | Find out how to scan for vulnerabilities and misconfigurations of your OVHcloud Managed Kubernetes with Trivy |
| Installing WordPress on OVHcloud Managed Kubernetes | `install-wordpress` | Find out how to install WordPress on OVHcloud Managed Kubernetes |
| Deploying Apache Pulsar on an OVHcloud Managed Kubernetes cluster | `installing-pulsar` | Explore how to install Apache Pulsar on an OVHcloud Managed Kubernetes cluster |
| Known limits | `known-limits` | Requirements and limits to respect |
| Deploy applications to specific Nodes and Nodes Pools | `label-nodeaffinity-node-pools` | Find out how to deploy applications to specific Nodes and Nodes Pools, with labels and NodeAffinity, on OVHcloud Managed Kubernetes |
| How to manage nodes and node pools on an OVHcloud Managed Kubernetes cluster | `managing-nodes` | Learn how to manage nodes and node pools using the OVHcloud Console, the OVHcloud API, and the NodePools Custom Resource Definition (CRD) |
| How to migrate from Load Balancer for MKS (IOLB) to Public Cloud Load Balancer (Octavia) | `migrate-iolb-to-public-cloud-loadbalancer` | The purpose of this guide is to help OVHcloud Managed Kubernetes Service (MKS) users to migrate from an existing Load Balancer for Managed Kubernetes to a Public Cloud Load Balancer |
| Migrating from NGINX Ingress Controller to Traefik on OVHcloud Managed Kubernetes | `migrating-nginx-to-traefik` | Find out how to migrate from NGINX Ingress Controller to Traefik on your OVHcloud MKS cluster with zero downtime |
| MKS Free to Standard Migration Guide | `migration-from-free-to-standard` | Learn how to migrate your OVHcloud MKS cluster from Free to Standard offer, understand plan differences, and follow best practices for a secure and smooth transition. |
| Migration Guide – Moving Your Kubernetes cluster to OVHcloud | `migration-to-ovhcloud` | Learn how to effectively migrate your Kubernetes cluster from an external provider to OVHcloud, leveraging its features and flexibility. |
| Choosing the right OVHcloud Managed Kubernetes Plan: Free or Standard | `mks-plans` | Explore OVHcloud Managed Kubernetes plans: Free and Standard. Discover which plan suits your cloud projects and get started quickly. |
| Monitoring apps with Prometheus and Grafana on an OVHcloud Managed Kubernetes Service | `monitoring-apps-prometheus-grafana` | Find out how to monitor and visualize metrics with Prometheus and Grafana on an OVHcloud Managed Kubernetes Service |
| Monitoring GPU usage on OVHcloud Managed Kubernetes Service | `monitoring-gpu-application` | Find out how to expose, visualize and monitor GPU metrics on OVHcloud Managed Kubernetes Service |
| Collect metrics from Public Cloud instances with Prometheus on an OVHcloud Managed Kubernetes Service | `monitoring-instances-prometheus-grafana` | Find out how to collect metrics from VPS, Public Cloud instances or baremetal servers with Prometheus on an OVHcloud Managed Kubernetes Service |
| Managed Kubernetes objects (services, deployments, pods, etc.) | `objects` |  |
| Managed Kubernetes Service (MKS) | `overview` | Deploy, scale, and operate Kubernetes clusters on OVHcloud Managed Kubernetes Service (MKS) - node pools, networking, storage, and upgrades. |
| Troubleshooting permission errors when enabling persistence | `persistentvolumes-permission-errors` |  |
| Kubernetes Plugins (CNI, CRI, CSI, etc.) & software versions and reserved resources | `plugins-software-versions-reserved-resources` |  |
| Using RBAC to handle limited access to an OVHcloud Managed Kubernetes cluster | `rbac-custom-kubeconfig-limited-access` | Find out how to use the power of RBAC to generate customized kubeconfig file with limited access to an OVHcloud Managed Kubernetes cluster |
| Recommended external resources for Kubernetes | `recommended-external-resources` |  |
| Resetting an OVHcloud Managed Kubernetes cluster | `reset-cluster` | Find out how to reset an OVHcloud Managed Kubernetes cluster |
| Resizing Persistent Volumes | `resize-persistent-volumes` | Find out how to resize Persistent Volumes on OVHcloud Managed Kubernetes |
| Managed Kubernetes - Responsibility model | `responsibility-model` | Shared responsibilities between OVHcloud and the customer |
| Near real-time threats detection with Falco on OVHcloud Managed Kubernetes | `runtime-security-falco` | Find out how to secure your OVHcloud Managed Kubernetes with Falco, a runtime security tool |
| Secure a Nginx Ingress with cert-manager on OVHcloud Managed Kubernetes | `secure-nginx-ingress-cert-manager` | Find out how to secure a Nginx Ingress with cert-manager on OVHcloud Managed Kubernetes |
| Persistent Volumes on OVHcloud Managed Kubernetes Service | `set-up-persistent-volume` | Learn how to create Persistent Volume Claims (PVCs) and Persistent Volumes (PVs), attach a Pod to a PVC, modify the PV reclaim policy, and delete the created objects. |
| Sticky sessions/Session Affinity based on Nginx Ingress on OVHcloud Managed Kubernetes | `sticky-session-nginx-ingress` | Find out how to set-up and configure sticky sessions/session Affinity based on Nginx Ingress on OVHcloud Managed Kubernetes |
| Distributed tracing with Jaeger on an OVHcloud Managed Kubernetes Service | `tracing-jaeger` | Find out how to set up distributed tracing on OVHcloud Managed Kubernetes Service with Jaeger. |
| Traffic management with Istio on OVHcloud Managed Kubernetes | `traffic-management-istio` | Find out how to manage traffic with Istio on OVHcloud Managed Kubernetes |
| Understanding OVHcloud Managed Kubernetes architecture | `understanding-mks-architecture` | Learn how OVHcloud Managed Kubernetes Service works under the hood: control plane, worker nodes, networking, and storage |
| Upgrading Kubernetes version on an OVHcloud Managed Kubernetes cluster | `upgrading-version` | Find out how to upgrade the Kubernetes version on an OVHcloud Managed Kubernetes cluster |
| Dynamically resizing a cluster with the cluster autoscaler | `using-cluster-autoscaler` |  |
| Using Codefresh with OVHcloud Managed Kubernetes cluster | `using-codefresh` | Find out how to use Codefresh CI/CD with an OVHcloud Managed Kubernetes cluster |
| Using Floating IPs on Managed Kubernetes Service | `using-floating-ips` | Find out how to enable and manage Floating IPs on worker nodes for Managed Kubernetes Service clusters |
| Expose your app deployed on an OVHcloud Managed Kubernetes Service | `using-lb` | Find out how to use and expose your app deployed on an OVHcloud Managed Kubernetes Service |
| Using vRack - Communicating between different private networks | `using-vrack-between-private-networks` |  |
| Using vRack Private Network | `using-vrack` | Find out how to integrate an OVHcloud Managed Kubernetes cluster into a vRack private network |
| Using a custom gateway on an OVHcloud Managed Kubernetes cluster | `vrack-custom-gateway` | Find out how to use a custom gateway on OVHcloud Managed Kubernetes, with your own router or firewall (Standard plan) or a vRack gateway (Free plan) |
| Working with vRack example - Communicating between different private networks | `vrack-example-between-private-networks` |  |
| Working with vRack example - Managed Kubernetes and Public Cloud instances | `vrack-example-k8s-pci` |  |


# OVHcloud Managed Kubernetes (MKS) — Plans & Known Limits

Sources:
- [Choosing the right plan: Free or Standard](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-kubernetes/mks-plans)
- [Known limits](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-kubernetes/known-limits)

## Plan comparison

| Feature | Free Plan | Standard Plan |
|---------|-----------|---------------|
| Control Plane | Managed, single-zone | Managed, cross-AZ resilient in 3-AZ regions |
| Availability | 99.5% SLO (no service credit) | 99.9% SLA in 1-AZ regions, 99.99% SLA in 3-AZ regions |
| etcd | Shared, up to 400MB | Dedicated, up to 8GB |
| Max cluster size | 100 nodes | 500 nodes |
| Regional availability | Single-zone regions | 1-AZ and 3-AZ regions |
| CNI | Canal (Flannel + Calico) | Cilium (eBPF) |
| Upgrade strategies | In-place only | In-place + Rolling |

### SLA

- **Free**: 99.5% availability objective (SLO), with no service credit.
- **Standard**: 99.9% in 1-AZ regions and 99.99% in 3-AZ regions, measured on access to the API server; service credit of 5% per hour of unavailability.
- The Public Cloud special conditions (Conditions particulières, linked in the footer of ovhcloud.com) prevail over any product page for SLA figures and credits.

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

Source: [etcd-quota-error](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-kubernetes/etcd-quota-error)

---

## Persistent Volume permission errors

**Symptoms**: Pods in `CrashLoopBackOff` due to write permission errors on persistent volumes. Common with Helm charts using non-root containers with `SecurityContext`.

**Cause**: Default StorageClass did not support modifying volume filesystem ownership.

**Resolution**:
1. Delete the default StorageClass: `kubectl delete storageclasses.storage.k8s.io csi-cinder-high-speed`
2. Apply fixed StorageClass: `kubectl apply -f https://raw.githubusercontent.com/ovh/docs/develop/pages/public_cloud/containers_orchestration/managed_kubernetes/fix-persistent-volumes-permissions/files/fixed-cinder-high-speed-storage-class.yaml`
3. Delete affected PVCs and PVs, then reinstall the Helm chart

Source: [fix-persistent-volumes-permissions](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-kubernetes/persistentvolumes-permission-errors)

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

Source: [migrate-loadbalancer-iolb-to-octavia](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-kubernetes/migrate-iolb-to-public-cloud-loadbalancer)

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
- [using-vrack](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-kubernetes/using-vrack)
- [vrack-k8s-custom-gateway](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-kubernetes/vrack-custom-gateway)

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

Source: [upgrading-kubernetes-version](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-kubernetes/upgrading-version)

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

Source: [configuring-cluster-autoscaler](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-kubernetes/configure-cluster-autoscaler)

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
- [Creating a Managed Private Registry](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-private-registry/creation)
- [MPR FAQ](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-private-registry/managed-private-registry-faq)
- [Responsibility Model](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-private-registry/responsibility-model)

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

## URL patterns

**Official documentation (for source links in answers):**
- `https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-private-registry/<slug>` (replace `/en/` with `/fr/`, `/de/`, `/es/`, `/it/`, `/pl/` or `/pt/` to match the user's language)

**Content fetch (for reading a guide as Markdown):**
- `https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-private-registry/<slug>.md`
- Source file: `https://raw.githubusercontent.com/ovh/ovhcloud-docs/develop/docs/en/guides/public-cloud/containers-orchestration/managed-private-registry/<slug>.mdx`

Guides list generated from [github.com/ovh/ovhcloud-docs](https://github.com/ovh/ovhcloud-docs) (branch `develop`, commit `cff2e2fe7`). The live list of every guide is `https://docs.ovhcloud.com/en/llms.txt`.

---

## Guides

| Guide | Slug | Description |
|-------|------|-------------|
| Adding IP restrictions on an OVHcloud Managed Private Registry | `add-ip-restrictions` | Find out how to add IP restrictions and manage access to the HMI/API & registry of an OVHcloud Managed Private Registry |
| Configure the authentication via an OIDC provider on an OVHcloud Managed Private Registry | `configure-oidc-provider-authentication` | Find out how to configure the authentication via an OIDC provider on an OVHcloud Managed Private Registry |
| Configuring Proxy Cache on an OVHcloud Managed Private Registry | `configure-proxy-cache` | Find out how to configure Proxy Cache on an OVHcloud Managed Private Registry |
| Replicating an OVHcloud Managed Private Registry to another region | `configure-replication` | Find out how to replicate images and artifacts between two OVHcloud Managed Private Registries located in different regions |
| Connecting to the UI | `connect-to-ui` | Find out how to connect to the Harbor interface to operate your OVHcloud Managed Private Registry |
| Creating and using a Docker image stored in an OVHcloud Managed Private Registry | `create-private-image` | Find out how to create and use an image stored in an OVHcloud Managed Private Registry |
| Creating a private registry | `creation` | Create an OVHcloud Managed Private Registry using the OVHcloud Console, OVHcloud CLI, Terraform, or Pulumi |
| Deploying a Helm chart from your private registry in Kubernetes | `deploy-chart-from-kubernetes-registry` | Find out how to deploy a Helm chart from your OVHcloud Private Registry in a Kubernetes cluster |
| Managing Helm charts in the OVHcloud Managed Private Registry | `helm-charts` | Find out how to manage Helm charts in the OVHcloud Managed Private Registry |
| Using Private Registry with OVHcloud Managed Kubernetes | `kubernetes` | Find out how to use images from OVHcloud Managed Private Registry service on OVHcloud Managed Kubernetes clusters |
| FAQ Managed Private Registry (MPR) | `managed-private-registry-faq` | Answers to the most frequently asked questions about OVHcloud Managed Private Registry (MPR) |
| Configure access control using OVHcloud IAM on an OVHcloud Managed Private Registry | `managed-private-registry-iam-authentication` | Learn how to enable and manage OVHcloud IAM authentication to control access to your Managed Private Registry (MPR) using centralized identities and roles. |
| Managing users and projects | `managing-users-projects` | Find out how to manage users and projects in your OVHcloud Managed Private Registry (MPR). |
| Migrate Helm Charts from Chartmuseum to OCI | `migrate-helm-charts` | Find out how to migrate Helm Charts from Chartmuseum (Harbor < 2.8) to OCI |
| Managed Private Registry (MPR) | `overview` | Host and manage container images privately on OVHcloud Managed Private Registry (MPR) - Harbor-based registry, projects, robots, and security policies. |
| Managed Private Registry - Responsibility model | `responsibility-model` | Shared responsibilities between OVHcloud and the customer |
| Scanning Docker images for vulnerabilities with OVHcloud Managed Private Registry | `scan-docker-images-vulnerabilities` | Find out how to scan Docker images for vulnerabilities with OVHcloud Managed Private Registry |
| Sign OCI artifacts with Cosign on OVHcloud Managed Private Registry | `sign-artifacts-with-cosign` | Find out how to sign OCI artifacts with Cosign OVHcloud Managed Private Registry |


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
- [MPR FAQ](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-private-registry/managed-private-registry-faq)
- Public Cloud special conditions (Conditions particulières, linked in the footer of ovhcloud.com): they prevail for SLA figures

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

| Plan | Monthly Availability (1-AZ regions) | Monthly Availability (3-AZ regions) |
|------|---------------------|---------------------|
| S | 99.90% | 99.90% |
| M | 99.95% | 99.99% |
| L | 99.95% | 99.99% |

### Other Harbor Components (Job Service, Trivy/Clair, Harbor UI, Harbor API)

| Plan | Monthly Availability (1-AZ regions) | Monthly Availability (3-AZ regions) |
|------|---------------------|---------------------|
| S | Not covered by SLA | Not covered by SLA |
| M | 99.90% | 99.99% |
| L | 99.90% | 99.99% |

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
- [IP Restrictions](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-private-registry/add-ip-restrictions)
- [Vulnerability Scanning](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-private-registry/scan-docker-images-vulnerabilities)
- [Using MPR with Kubernetes](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-private-registry/kubernetes)
- [OIDC Authentication](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-private-registry/configure-oidc-provider-authentication)
- [IAM Authentication](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-private-registry/managed-private-registry-iam-authentication)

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

Source: [Getting Started with MRS](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-rancher-service/getting-started)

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

## URL patterns

**Official documentation (for source links in answers):**
- `https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-rancher-service/<slug>` (replace `/en/` with `/fr/`, `/de/`, `/es/`, `/it/`, `/pl/` or `/pt/` to match the user's language)

**Content fetch (for reading a guide as Markdown):**
- `https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-rancher-service/<slug>.md`
- Source file: `https://raw.githubusercontent.com/ovh/ovhcloud-docs/develop/docs/en/guides/public-cloud/containers-orchestration/managed-rancher-service/<slug>.mdx`

Guides list generated from [github.com/ovh/ovhcloud-docs](https://github.com/ovh/ovhcloud-docs) (branch `develop`, commit `cff2e2fe7`). The live list of every guide is `https://docs.ovhcloud.com/en/llms.txt`.

---

## Guides

| Guide | Slug | Description |
|-------|------|-------------|
| Backing up and restoring a Kubernetes cluster in Managed Rancher Service | `backup-restore-etcd-s3` | Find out how to backup and restore a Kubernetes cluster and configure recurring etcd backups to an OVHcloud Object Storage on a Managed Rancher Service |
| Creating a Kubernetes cluster based on OVHcloud Public Cloud Compute Instances in MRS | `create-kubernetes-compute-instances` | Find out how to create a Kubernetes cluster based on OVHcloud Public Cloud Compute Instances (PCI) on a Managed Rancher Service |
| Creating a Kubernetes cluster with existing nodes (Generic) in MRS | `create-kubernetes-custom-nodes` | Find out how to create a RKE2/K3s Kubernetes cluster with existing nodes on a Managed Rancher Service |
| Creating a Managed Kubernetes Service (MKS) cluster in MRS | `creating-mks` | Find out how to create a Managed Kubernetes Service (MKS) cluster on a Managed Rancher Service |
| Creating, updating and accessing a Managed Rancher Service | `creation` | Find out how to create, update and use a Managed Rancher Service on OVHcloud |
| Deploying a monitoring stack (Prometheus & Grafana) in a Kubernetes cluster in MRS | `deploy-monitoring-prometheus-grafana-metrics` | Find out how to deploy monitoring applications (Prometheus & Grafana) in a Kubernetes cluster and display metrics and dashboards on a Managed Rancher Service |
| Editing the configuration of a Kubernetes cluster in Managed Rancher Service | `edit-kubernetes-cluster` | Find out how to edit the configuration of a Kubernetes cluster on a Managed Rancher Service |
| Getting Started with Managed Rancher Service | `getting-started` | Find out how to start using Managed Rancher Service on OVHcloud |
| Importing an existing Kubernetes cluster in MRS | `import-kubernetes` | Find out how to import an existing Kubernetes on a Managed Rancher Service |
| Managed Rancher Service supported versions and lifecycle policy | `lifecycle-policy` | A complete guide including lifecycle policy, release calendar, and supported versions for OVHcloud Managed Rancher Service |
| Configure access control using OVHcloud IAM on an OVHcloud Managed Rancher Service | `managed-rancher-service-iam-authentication` | Learn how to enable and manage OVHcloud IAM authentication to control access to your Managed Rancher Service (MRS) using centralized identities and roles |
| Managing users and projects in Managed Rancher Service | `managing-users-projects` | Find out how to manage users and projects in your OVHcloud Managed Rancher Service |
| Managed Rancher Service (MRS) | `overview` | Manage Kubernetes clusters from a single pane of glass with OVHcloud Managed Rancher Service (MRS) - installation, cluster import, and operations. |
| How to use Rancher CLI | `using-rancher-cli` | Find out how to use the Rancher CLI to handle a Managed Rancher Service |


# OVHcloud Managed Rancher Service (MRS) - Plans & Known Limits

Sources:
- [MRS Product Page](https://www.ovhcloud.com/en/public-cloud/managed-rancher-service/)
- [Getting Started with MRS](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-rancher-service/getting-started)
- [MRS Lifecycle Policy](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-rancher-service/lifecycle-policy)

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

Source: [Creating a K8s cluster with OVHcloud Compute](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-rancher-service/create-kubernetes-compute-instances)

---

## etcd backup "Access Denied" error

**Symptoms**: Configuring S3-compatible etcd backups returns "Access Denied" when attempting to store snapshots.

**Cause**: The Object Storage endpoint URL includes the `https://` scheme prefix, which is not expected.

**Resolution**:
1. Remove `https://` from the endpoint URL
2. Use the format: `s3.[region].io.cloud.ovh.net` (without scheme prefix)
3. Ensure the region is typed in lowercase (e.g., `gra` not `GRA`)

Source: [Backup and Restore etcd to S3](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-rancher-service/backup-restore-etcd-s3)

---

## Monitoring stack installation fails with CPU warning

**Symptoms**: Installing the rancher-monitoring operator (Prometheus/Grafana) fails with a CPU core warning message.

**Cause**: Insufficient CPU resources available in the cluster to run the monitoring stack components.

**Resolution**:
1. Add additional worker nodes to the cluster
2. Retry the monitoring stack installation after nodes are ready
3. Alternatively, adjust resource requests in the Helm values during installation

Source: [Deploy monitoring with Prometheus and Grafana](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-rancher-service/deploy-monitoring-prometheus-grafana-metrics)

---

## MKS cluster configuration drift

**Symptoms**: Cluster state in Rancher does not match actual state in OVHcloud. Node pools appear inconsistent. Changes made in Rancher are reverted or ignored.

**Cause**: Modifications were made directly through the OVHcloud API or Control Panel instead of through the Rancher UI.

**Resolution**:
1. Always manage MKS clusters created via Rancher exclusively through the Rancher interface
2. Do not modify cluster settings, node pools, or network configuration through the OVHcloud Control Panel or API
3. If drift has already occurred, check the cluster configuration in both Rancher and the OVHcloud Control Panel and reconcile manually if needed

Source: [Creating an MKS cluster in MRS](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-rancher-service/creating-mks)

---

## IAM login not working after enabling IAM authentication

**Symptoms**: Users cannot log in via OVHcloud IAM Single Sign-On after IAM has been enabled on the MRS instance.

**Possible causes and resolutions**:

1. **IAM not properly enabled**: IAM is configured via the OVHcloud API only. Verify the PUT request was successful and `iamAuthEnabled` is set to `true`.

2. **No IAM policy assigned**: Create an IAM policy in the OVHcloud Control Panel under Identity, Security & Operations. Assign users or groups to the "Public Cloud / Managed Rancher Service (MRS) project" resource with the appropriate role (Base, Standard, or OvhRestrictedAdmin).

3. **Admin password regenerated while IAM active**: Regenerating the local admin password while IAM is enabled may prevent root user access via IAM. If this has occurred, contact OVHcloud support.

Source: [Managing IAM Authentication](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-rancher-service/managed-rancher-service-iam-authentication)

---

## Imported cluster shows Pending or Waiting status

**Symptoms**: After running the kubectl apply import command, the cluster does not transition to "Active" in the Rancher UI.

**Possible causes and resolutions**:

1. **kubectl command not executed**: Ensure the provided kubectl apply command was run against the correct cluster context.

2. **Network connectivity**: The target cluster must have outbound network access to the MRS Rancher URL for the cattle-cluster-agent to communicate.

3. **RBAC permissions**: The user running the kubectl command must have cluster-admin permissions on the target cluster.

4. **Incompatible Kubernetes version**: Verify the target cluster runs a Kubernetes version supported by the installed Rancher version (see the version compatibility table in the lifecycle policy).

Source: [Import an existing Kubernetes cluster](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-rancher-service/import-kubernetes)

---

## Rancher CLI login fails

**Symptoms**: `rancher login` command fails with authentication or connection errors.

**Possible causes and resolutions**:

1. **Invalid Bearer Token**: Generate a new API key from the Rancher UI (User Avatar > Account & API Keys > Create API Key). Use the Bearer Token value for CLI login.

2. **Expired API key**: API keys have configurable expiration. Create a new key if the existing one has expired.

3. **Incorrect MRS URL**: Verify you are using the correct Rancher URL from your MRS instance.

4. **Network connectivity**: Ensure the machine running the CLI has network access to the MRS URL.

Source: [Using Rancher CLI](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-rancher-service/using-rancher-cli)

---

## Cluster update or Rancher version upgrade issues

**Symptoms**: Update appears available but fails to apply, or cluster enters an error state after update.

**Resolutions**:

1. Review the changelog before updating (available via "View the changelog" button in the Rancher UI)
2. Take an etcd snapshot before upgrading (for RKE2/K3s clusters)
3. Verify the target Rancher version supports your downstream cluster Kubernetes versions (see MKS compatibility table)
4. If a cluster is stuck after update, use the restore capability to roll back to the pre-upgrade etcd snapshot

Source: [Creating, updating and accessing MRS](https://docs.ovhcloud.com/en/guides/public-cloud/containers-orchestration/managed-rancher-service/creation)

---

## First login password change required

**Symptoms**: After generating access credentials for a new MRS instance, the first login prompts for a password change.

**This is expected behavior**. On first login to the Rancher dashboard, you must change the auto-generated password. Save the new password securely as it cannot be recovered (only regenerated).


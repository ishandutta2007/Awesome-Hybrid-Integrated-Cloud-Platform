# Awesome-Hybrid-Integrated-Cloud-Platform

# Top Hybrid & Integrated Cloud Platform Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Multi-Cluster Kubernetes Management, Hybrid IaaS/PaaS Orchestration, Edge-to-Cloud Control Planes, KubeVirt VM+Container Convergence & GitOps Fleet Governance*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms / proprietary enterprise cloud suites** and **open-source projects** for **Hybrid & Integrated Cloud Platforms**. These systems unify compute, storage, networking, and application orchestration across public clouds, on-premises data centers, and edge locations—providing a consistent control plane for Kubernetes clusters, virtual machines, multi-cluster GitOps, unified IAM/RBAC, and cloud-native developer workflows.

**Examples** include Oracle Integrated Cloud (OCI Dedicated Region / Alloy / Compute Cloud@Customer), Red Hat OpenShift, VMware Tanzu, Microsoft Azure Arc, Google Cloud Anthos (GKE Enterprise), AWS Outposts, Nutanix Cloud Platform, HPE GreenLake, IBM Cloud Satellite, and Dell APEX (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for open-source enterprise Kubernetes & hybrid distributions (`OKD`, `Rancher`, `Talos Linux`, `K3s`, `Harvester HCI`), multi-cluster & hybrid control planes (`Open Cluster Management (OCM)`, `Karmada`, `Cluster API`, `Crossplane`, `KubeFed`), private cloud IaaS engines (`OpenStack`, `Apache CloudStack`, `Proxmox VE`, `OpenNebula`), and unified VM + container runtimes (`KubeVirt`) — ideal for cloud architects, platform engineers, SREs, and infrastructure builders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Integrated Cloud (OCI Dedicated Region & Compute Cloud@Customer)](https://oracle.com)**  
  Full-stack hybrid cloud infrastructure deploying 100+ OCI cloud services, Autonomous Database, and Oracle Kubernetes Engine (OKE) inside customer data centers with unified cloud governance.

- **[Red Hat OpenShift (ROSA / ARO / OpenShift Platform Plus)](https://redhat.com)**  
  Enterprise hybrid cloud Kubernetes platform delivering a consistent developer and operations experience across AWS, Azure, Google Cloud, bare metal, and edge clusters.

- **[VMware Tanzu (Broadcom)](https://vmware.com)**  
  Enterprise application and multi-cloud Kubernetes platform uniting Tanzu Kubernetes Grid, Spring runtime governance, and automated lifecycle management across vSphere and public clouds.

- **[Microsoft Azure Arc](https://microsoft.com)**  
  Hybrid and multi-cloud management control plane extending Azure Resource Manager, Azure Policy, Defender, and Azure Kubernetes Service (AKS) to on-premises servers and edge clusters.

- **[Google Cloud Anthos (GKE Enterprise)](https://google.com)**  
  Hybrid and multi-cloud application modernization platform enabling consistent Kubernetes fleet management, Anthos Config Management, and service mesh across GCP, AWS, and VMware.

- **[AWS Outposts & AWS EKS Anywhere](https://amazon.com)**  
  Fully managed AWS infrastructure racks and hybrid Kubernetes software bringing native AWS APIs, EC2, EBS, RDS, and EKS into on-premises facilities for low-latency workloads.

- **[Nutanix Cloud Platform (NCP)](https://nutanix.com)**  
  Hybrid multicloud platform unifying hyperconverged compute/storage (AHV), Nutanix Kubernetes Platform (NKP), and unified data services across on-premises and public clouds.

- **[HPE GreenLake](https://hpe.com)**  
  Edge-to-cloud hybrid infrastructure platform delivering pay-per-use private cloud compute, storage, HPE Ezmeral containers, and centralized cloud operations.

- **[IBM Cloud Satellite](https://ibm.com)**  
  Distributed cloud solution extending IBM Cloud managed services, Red Hat OpenShift clusters, and unified security/observability to any on-premises or edge environment.

- **[Dell APEX Cloud Platforms](https://dell.com)**  
  Turnkey hybrid and multicloud infrastructure portfolio integrating Dell compute and storage with Red Hat OpenShift, Microsoft Azure, and VMware ecosystems.

## Open-Source GitHub Projects

- **[OKD (`okd-project/okd`)](https://github.com)**  
  Apache-2.0 community distribution of Kubernetes powering Red Hat OpenShift, bundling integrated CI/CD, developer consoles, OVN-Kubernetes networking, and Fedora/CentOS Stream CoreOS.

- **[SUSE Rancher (`rancher/rancher`)](https://github.com)**  
  Apache-2.0 industry-standard multi-cluster Kubernetes management platform providing centralized RBAC, SSO, Helm app catalogs, and lifecycle provisioning across EKS, AKS, GKE, and on-prem clusters.

- **[OpenStack (`openstack/openstack`)](https://github.com)**  
  Apache-2.0 leading open-source cloud operating system controlling large pools of compute (Nova), storage (Cinder/Swift), and networking (Neutron) resources across private and hybrid data centers.

- **[Apache CloudStack (`apache/cloudstack`)](https://github.com)**  
  Apache-2.0 turnkey Infrastructure-as-a-Service (IaaS) cloud computing platform orchestrating KVM, VMware, XCP-ng, and Kubernetes clusters with multi-tenant VPCs and S3-compatible storage.

- **[Harvester (`harvester/harvester`)](https://github.com)**  
  Apache-2.0 modern open-source Hyperconverged Infrastructure (HCI) solution built on Kubernetes, KubeVirt, and Longhorn unifying VM and container orchestration on bare metal.

- **[KubeVirt (`kubevirt/kubevirt`)](https://github.com)**  
  CNCF incubating Apache-2.0 virtualization add-on for Kubernetes enabling teams to run and manage traditional virtual machines side-by-side with containers using standard `kubectl` workflows.

- **[Open Cluster Management - OCM (`open-cluster-management-io/ocm`)](https://github.com)**  
  CNCF sandbox Apache-2.0 modular platform for multi-cluster Kubernetes orchestration, cross-cluster workload placement, policy distribution, and hub-spoke fleet governance.

- **[Karmada (`karmada-io/karmada`)](https://github.com)**  
  CNCF incubating Apache-2.0 open multi-cloud, multi-cluster Kubernetes orchestration engine allowing users to run cloud-native applications across multiple clusters without modifying YAML specs.

- **[Kubernetes Cluster API (`kubernetes-sigs/cluster-api`)](https://github.com)**  
  Apache-2.0 Kubernetes SIGs project bringing declarative, Kubernetes-style APIs to automate cluster creation, upgrades, and scaling across AWS, Azure, GCP, OpenStack, vSphere, and bare metal.

- **[Crossplane (`crossplane/crossplane`)](https://github.com)**  
  CNCF incubating Apache-2.0 cloud-native control plane framework uniting public cloud managed services and on-premises infrastructure behind custom Kubernetes APIs.

- **[Talos Linux (`siderolabs/talos`)](https://github.com)**  
  MPL-2.0 modern, immutable, API-driven Linux distribution engineered specifically for running Kubernetes securely across bare metal, edge, and cloud environments with zero SSH.

- **[K3s (`k3s-io/k3s`)](https://github.com)**  
  CNCF sandbox Apache-2.0 lightweight, production-grade certified Kubernetes distribution packaged as a single <100 MB binary ideal for hybrid edge, branch, and IoT clusters.

- **[Proxmox VE (`proxmox`)](https://github.com)**  
  AGPL-3.0 open-source enterprise server virtualization platform integrating KVM hypervisor, LXC containers, Ceph distributed storage, and software-defined networking in a web UI.

- **[OpenNebula (`OpenNebula/one`)](https://github.com)**  
  Apache-2.0 flexible open-source cloud and edge management platform combining KVM/Firecracker virtualization, Kubernetes clusters, and hybrid bursting to AWS and Equinix Metal.

- **[Cozystack (`cozystack/cozystack`)](https://github.com)**  
  Apache-2.0 open-source PaaS and private cloud platform built on Talos Linux, KubeVirt, Cilium, and LINSTOR providing managed Kubernetes, VMs, and Database-as-a-Service on bare metal.

- **[Argo CD (`argoproj/argo-cd`) & Flux (`fluxcd/flux2`)](https://github.com)**  
  CNCF graduated declarative GitOps continuous delivery engines synchronizing applications, configurations, and policies consistently across hybrid multi-cluster fleets.

- **[Cilium Cluster Mesh (`cilium/cilium`)](https://github.com)**  
  CNCF graduated eBPF networking and security platform connecting pods and services seamlessly across multiple hybrid on-premises and cloud Kubernetes clusters with transparent encryption.

### Additional Strong Open-Source Options

- **[Submariner (`submariner-io/submariner`)](https://github.com)** for a CNCF sandbox Apache-2.0 tool enabling direct encrypted Layer 3 pod-to-pod and service networking across multi-cloud Kubernetes clusters.
- **[Liqo (`liqotech/liqo`)](https://github.com)** for an Apache-2.0 open-source platform enabling dynamic resource sharing, pod offloading, and peering across heterogeneous Kubernetes clusters.
- **[KubeEdge (`kubeedge/kubeedge`)](https://github.com)** for a CNCF graduated edge computing framework extending native Kubernetes orchestration and offline resilience to remote edge nodes.

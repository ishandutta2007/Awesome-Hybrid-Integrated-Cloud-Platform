![Awesome Hybrid & Integrated Cloud Platform](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🌐 Awesome-Hybrid-Integrated-Cloud-Platform

## 🚀 Top Hybrid & Integrated Cloud Platform Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Multi-Cluster Kubernetes Management, Hybrid IaaS/PaaS Orchestration, Edge-to-Cloud Control Planes, KubeVirt VM+Container Convergence & GitOps Fleet Governance*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms / proprietary enterprise cloud suites** and **open-source projects** for **Hybrid & Integrated Cloud Platforms**. These systems unify compute, storage, networking, and application orchestration across public clouds, on-premises data centers, and edge locations—providing a consistent control plane for Kubernetes clusters, virtual machines, multi-cluster GitOps, unified IAM/RBAC, and cloud-native developer workflows.



**Examples** include Oracle Integrated Cloud (OCI Dedicated Region / Alloy / Compute Cloud@Customer), Red Hat OpenShift, VMware Tanzu, Microsoft Azure Arc, Google Cloud Anthos (GKE Enterprise), AWS Outposts, Nutanix Cloud Platform, HPE GreenLake, IBM Cloud Satellite, and Dell APEX (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for open-source enterprise Kubernetes & hybrid distributions (`OKD`, `Rancher`, `Talos Linux`, `K3s`, `Harvester HCI`), multi-cluster & hybrid control planes (`Open Cluster Management (OCM)`, `Karmada`, `Cluster API`, `Crossplane`, `KubeFed`), private cloud IaaS engines (`OpenStack`, `Apache CloudStack`, `Proxmox VE`, `OpenNebula`), and unified VM + container runtimes (`KubeVirt`) — ideal for cloud architects, platform engineers, SREs, and infrastructure builders.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global hybrid cloud platform market is estimated at **$180B–$200B in 2026** (projected 12%–18% CAGR), driven by enterprise multi-cloud adoption, data sovereignty, and distributed AI workloads. Market structure is **concentrated** at the hyperscale infrastructure layer (led by AWS, Microsoft Azure, Google Cloud, IBM/Red Hat, and Oracle) and **moderately fragmented** at the cloud management, FinOps, and multi-cluster orchestration layer.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limit | Company Revenue (2026) |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS Outposts & AWS EKS Anywhere](https://amazon.com)** | Fully managed AWS infrastructure racks and hybrid Kubernetes software bringing native AWS APIs, EC2, EBS, RDS, and EKS into on-premises facilities for low-latency workloads. | EKS Anywhere: $0 open-source software; $18,000/cluster/yr (3-yr term) or $24,000/cluster/yr (1-yr term) for Enterprise Support & Curated Packages; Outposts requires a 3-yr hardware commitment. | EKS Anywhere core is free forever on your own hardware; AWS Outposts has no free trial (3-yr term), while Curated Packages offer a 7-day cancellation window / pilot on request. | ~$797.46B (Amazon TTM Q3 2026) |
| **[Google Cloud Anthos (GKE Enterprise)](https://google.com)** | Hybrid and multi-cloud application modernization platform enabling consistent Kubernetes fleet management, Anthos Config Management, and service mesh across GCP, AWS, and VMware. | Starts at ~$0.00822 to $0.03288 per vCPU-hour for multi-cloud/on-prem cluster management. | 90-day free trial with $300 in Google Cloud credits for new accounts (plus dedicated 90-day GKE Enterprise trial). | ~$471.10B (Alphabet TTM Q3 2026) |
| **[Microsoft Azure Arc](https://microsoft.com)** | Hybrid and multi-cloud management control plane extending Azure Resource Manager, Azure Policy, Defender, and Azure Kubernetes Service (AKS) to on-premises servers and edge clusters. | $0 for base control plane; add-ons start at ~$5/server/mo (Defender Plan 1) or ~$15/server/mo (Defender Plan 2). | Base control plane (inventory, tagging, RBAC, Azure Resource Graph) is free forever; new Azure accounts get $200 credit for 30 days + 30–90 day Defender trials. | $331.84B (Microsoft FY2026) |
| **[Dell APEX Cloud Platforms](https://dell.com)** | Turnkey hybrid and multicloud infrastructure portfolio integrating Dell compute and storage with Red Hat OpenShift, Microsoft Azure, and VMware ecosystems. | Managed Device Service starts at $70/device/mo; APEX Cloud & Storage infrastructure priced via base commitment + on-demand usage. | No self-service hardware trial; 30-day free trial downloads available for select Dell storage/data protection software (e.g., PowerProtect) + custom PoC pilots. | $113.54B (Dell Technologies FY2026) |
| **[VMware Tanzu (Broadcom)](https://vmware.com)** | Enterprise application and multi-cloud Kubernetes platform uniting Tanzu Kubernetes Grid, Spring runtime governance, and automated lifecycle management across vSphere and public clouds. | Per-core subscription licensing (vSphere Foundation / VCF bundles); marketplace entry feature tiers start around $995/feature/yr. | 7-day free trial on select cloud marketplace listings (e.g., AWS Marketplace); custom PoC evaluations via Broadcom sales. | $106.53B (Broadcom FY2026) |
| **[IBM Cloud Satellite](https://ibm.com)** | Distributed cloud solution extending IBM Cloud managed services, Red Hat OpenShift clusters, and unified security/observability to any on-premises or edge environment. | Flat location management fee of $0.10/hr (~$74.91/mo) per location; unassigned hosts incur $0. | No always-free Lite tier; new IBM Cloud Pay-As-You-Go accounts receive $200 promotional credit for 30 days. | ~$69.87B (IBM TTM Q3 2026) |
| **[Red Hat OpenShift (ROSA / ARO / OpenShift Platform Plus)](https://redhat.com)** | Enterprise hybrid cloud Kubernetes platform delivering a consistent developer and operations experience across AWS, Azure, Google Cloud, bare metal, and edge clusters. | $0.171/hr per 4 vCPUs (~$0.04275/vCPU-hr) for ROSA/ARO service fee (+ ~$0.25/hr for ROSA HCP control plane) plus cloud infra. | Developer Sandbox is free forever (renewable every 30 days, shared multi-tenant cluster); 60-day self-managed OpenShift trial. | ~$69.87B (IBM TTM Q3 2026) |
| **[Oracle Integrated Cloud (OCI Dedicated Region & Compute Cloud@Customer)](https://oracle.com)** | Full-stack hybrid cloud infrastructure deploying 100+ OCI cloud services, Autonomous Database, and Oracle Kubernetes Engine (OKE) inside customer data centers with unified cloud governance. | Compute Cloud@Customer billed per OCPU matching OCI public rates; Dedicated Region requires multi-million dollar annual commitment. | No free trial for Dedicated/C3 hardware; standard OCI Public Cloud offers Always Free Arm VMs & Autonomous DB + 30-day $300 free trial. | $67.36B (Oracle FY2026) |
| **[HPE GreenLake](https://hpe.com)** | Edge-to-cloud hybrid infrastructure platform delivering pay-per-use private cloud compute, storage, HPE Ezmeral containers, and centralized cloud operations. | Pay-per-use metered consumption with capacity buffers (custom-quoted per compute core, RAM, and storage TB). | 90-day free evaluation licenses for GreenLake cloud-native software (e.g., Compute Ops Management, Aruba Central) + interactive online demos. | $46.74B (HPE FY2026) |
| **[Nutanix Cloud Platform (NCP)](https://nutanix.com)** | Hybrid multicloud platform unifying hyperconverged compute/storage (AHV), Nutanix Kubernetes Platform (NKP), and unified data services across on-premises and public clouds. | Per-physical-core annual subscription (~$300 to $1,600+/core/yr depending on Starter/Pro/Ultimate tier). | Nutanix Community Edition (AOS + AHV) is free forever for non-production labs; 30-day free software trial for NC2 on AWS/Azure/GCP. | $2.85B (Nutanix FY2026) |



## 🛠️ Open-Source GitHub Projects

- **[K3s (`k3s-io/k3s`)](https://github.com/k3s-io/k3s)** [![GitHub Repo stars](https://img.shields.io/github/stars/k3s-io/k3s?style=social&color=white)](https://github.com/k3s-io/k3s/stargazers)  
  ⚡ CNCF sandbox Apache-2.0 lightweight, production-grade certified Kubernetes distribution packaged as a single <100 MB binary ideal for hybrid edge, branch, and IoT clusters.

- **[SUSE Rancher (`rancher/rancher`)](https://github.com/rancher/rancher)** [![GitHub Repo stars](https://img.shields.io/github/stars/rancher/rancher?style=social&color=white)](https://github.com/rancher/rancher/stargazers)  
  🐄 Apache-2.0 industry-standard multi-cluster Kubernetes management platform providing centralized RBAC, SSO, Helm app catalogs, and lifecycle provisioning across EKS, AKS, GKE, and on-prem clusters.

- **[Cilium Cluster Mesh (`cilium/cilium`)](https://github.com/cilium/cilium)** [![GitHub Repo stars](https://img.shields.io/github/stars/cilium/cilium?style=social&color=white)](https://github.com/cilium/cilium/stargazers)  
  🐝 CNCF graduated eBPF networking and security platform connecting pods and services seamlessly across multiple hybrid on-premises and cloud Kubernetes clusters with transparent encryption.

- **[Argo CD (`argoproj/argo-cd`)](https://github.com/argoproj/argo-cd)** [![GitHub Repo stars](https://img.shields.io/github/stars/argoproj/argo-cd?style=social&color=white)](https://github.com/argoproj/argo-cd/stargazers)  
  🐙 CNCF graduated declarative GitOps continuous delivery engine synchronizing applications, configurations, and policies consistently across hybrid multi-cluster fleets.

- **[Crossplane (`crossplane/crossplane`)](https://github.com/crossplane/crossplane)** [![GitHub Repo stars](https://img.shields.io/github/stars/crossplane/crossplane?style=social&color=white)](https://github.com/crossplane/crossplane/stargazers)  
  🧩 CNCF incubating Apache-2.0 cloud-native control plane framework uniting public cloud managed services and on-premises infrastructure behind custom Kubernetes APIs.

- **[Talos Linux (`siderolabs/talos`)](https://github.com/siderolabs/talos)** [![GitHub Repo stars](https://img.shields.io/github/stars/siderolabs/talos?style=social&color=white)](https://github.com/siderolabs/talos/stargazers)  
  🛡️ MPL-2.0 modern, immutable, API-driven Linux distribution engineered specifically for running Kubernetes securely across bare metal, edge, and cloud environments with zero SSH.

- **[vCluster (`loft-sh/vcluster`)](https://github.com/loft-sh/vcluster)** [![GitHub Repo stars](https://img.shields.io/github/stars/loft-sh/vcluster?style=social&color=white)](https://github.com/loft-sh/vcluster/stargazers)  
  📦 Apache-2.0 virtual Kubernetes clusters running inside regular namespaces on shared host clusters, enabling cost-effective multi-tenancy across hybrid environments.

- **[Flux (`fluxcd/flux2`)](https://github.com/fluxcd/flux2)** [![GitHub Repo stars](https://img.shields.io/github/stars/fluxcd/flux2?style=social&color=white)](https://github.com/fluxcd/flux2/stargazers)  
  🔄 CNCF graduated open and extensible continuous delivery solution for Kubernetes, keeping hybrid clusters in sync with Git repositories.

- **[KubeEdge (`kubeedge/kubeedge`)](https://github.com/kubeedge/kubeedge)** [![GitHub Repo stars](https://img.shields.io/github/stars/kubeedge/kubeedge?style=social&color=white)](https://github.com/kubeedge/kubeedge/stargazers)  
  📡 CNCF graduated edge computing framework extending native Kubernetes orchestration and offline resilience to remote edge nodes.

- **[KubeVirt (`kubevirt/kubevirt`)](https://github.com/kubevirt/kubevirt)** [![GitHub Repo stars](https://img.shields.io/github/stars/kubevirt/kubevirt?style=social&color=white)](https://github.com/kubevirt/kubevirt/stargazers)  
  🖥️ CNCF incubating Apache-2.0 virtualization add-on for Kubernetes enabling teams to run and manage traditional virtual machines side-by-side with containers using standard `kubectl` workflows.

- **[k0s (`k0sproject/k0s`)](https://github.com/k0sproject/k0s)** [![GitHub Repo stars](https://img.shields.io/github/stars/k0sproject/k0s?style=social&color=white)](https://github.com/k0sproject/k0s/stargazers)  
  🚀 Apache-2.0 zero-friction, all-inclusive Kubernetes distribution packaged as a single binary for bare metal, edge, and cloud deployments.

- **[OpenStack (`openstack/openstack`)](https://github.com/openstack/openstack)** [![GitHub Repo stars](https://img.shields.io/github/stars/openstack/openstack?style=social&color=white)](https://github.com/openstack/openstack/stargazers)  
  🏗️ Apache-2.0 leading open-source cloud operating system controlling large pools of compute (Nova), storage (Cinder/Swift), and networking (Neutron) resources across private and hybrid data centers.

- **[Karmada (`karmada-io/karmada`)](https://github.com/karmada-io/karmada)** [![GitHub Repo stars](https://img.shields.io/github/stars/karmada-io/karmada?style=social&color=white)](https://github.com/karmada-io/karmada/stargazers)  
  🌍 CNCF incubating Apache-2.0 open multi-cloud, multi-cluster Kubernetes orchestration engine allowing users to run cloud-native applications across multiple clusters without modifying YAML specs.

- **[Harvester (`harvester/harvester`)](https://github.com/harvester/harvester)** [![GitHub Repo stars](https://img.shields.io/github/stars/harvester/harvester?style=social&color=white)](https://github.com/harvester/harvester/stargazers)  
  🌾 Apache-2.0 modern open-source Hyperconverged Infrastructure (HCI) solution built on Kubernetes, KubeVirt, and Longhorn unifying VM and container orchestration on bare metal.

- **[Kubernetes Cluster API (`kubernetes-sigs/cluster-api`)](https://github.com/kubernetes-sigs/cluster-api)** [![GitHub Repo stars](https://img.shields.io/github/stars/kubernetes-sigs/cluster-api?style=social&color=white)](https://github.com/kubernetes-sigs/cluster-api/stargazers)  
  ⚙️ Apache-2.0 Kubernetes SIGs project bringing declarative, Kubernetes-style APIs to automate cluster creation, upgrades, and scaling across AWS, Azure, GCP, OpenStack, vSphere, and bare metal.

- **[Apache CloudStack (`apache/cloudstack`)](https://github.com/apache/cloudstack)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/cloudstack?style=social&color=white)](https://github.com/apache/cloudstack/stargazers)  
  ☁️ Apache-2.0 turnkey Infrastructure-as-a-Service (IaaS) cloud computing platform orchestrating KVM, VMware, XCP-ng, and Kubernetes clusters with multi-tenant VPCs and S3-compatible storage.

- **[Submariner (`submariner-io/submariner`)](https://github.com/submariner-io/submariner)** [![GitHub Repo stars](https://img.shields.io/github/stars/submariner-io/submariner?style=social&color=white)](https://github.com/submariner-io/submariner/stargazers)  
  🚢 CNCF sandbox Apache-2.0 tool enabling direct encrypted Layer 3 pod-to-pod and service networking across multi-cloud Kubernetes clusters.

- **[Cozystack (`cozystack/cozystack`)](https://github.com/cozystack/cozystack)** [![GitHub Repo stars](https://img.shields.io/github/stars/cozystack/cozystack?style=social&color=white)](https://github.com/cozystack/cozystack/stargazers)  
  🛋️ Apache-2.0 open-source PaaS and private cloud platform built on Talos Linux, KubeVirt, Cilium, and LINSTOR providing managed Kubernetes, VMs, and Database-as-a-Service on bare metal.

- **[OKD (`okd-project/okd`)](https://github.com/okd-project/okd)** [![GitHub Repo stars](https://img.shields.io/github/stars/okd-project/okd?style=social&color=white)](https://github.com/okd-project/okd/stargazers)  
  🎩 Apache-2.0 community distribution of Kubernetes powering Red Hat OpenShift, bundling integrated CI/CD, developer consoles, OVN-Kubernetes networking, and Fedora/CentOS Stream CoreOS.

- **[OpenYurt (`openyurtio/openyurt`)](https://github.com/openyurtio/openyurt)** [![GitHub Repo stars](https://img.shields.io/github/stars/openyurtio/openyurt?style=social&color=white)](https://github.com/openyurtio/openyurt/stargazers)  
  ⛺ CNCF incubating open platform extending native Kubernetes to edge computing with autonomous edge-node operation and cloud-edge collaboration.

- **[OpenNebula (`OpenNebula/one`)](https://github.com/OpenNebula/one)** [![GitHub Repo stars](https://img.shields.io/github/stars/OpenNebula/one?style=social&color=white)](https://github.com/OpenNebula/one/stargazers)  
  🌌 Apache-2.0 flexible open-source cloud and edge management platform combining KVM/Firecracker virtualization, Kubernetes clusters, and hybrid bursting to AWS and Equinix Metal.

- **[Liqo (`liqotech/liqo`)](https://github.com/liqotech/liqo)** [![GitHub Repo stars](https://img.shields.io/github/stars/liqotech/liqo?style=social&color=white)](https://github.com/liqotech/liqo/stargazers)  
  🔗 Apache-2.0 open-source platform enabling dynamic resource sharing, pod offloading, and peering across heterogeneous Kubernetes clusters.

- **[Open Cluster Management - OCM (`open-cluster-management-io/ocm`)](https://github.com/open-cluster-management-io/ocm)** [![GitHub Repo stars](https://img.shields.io/github/stars/open-cluster-management-io/ocm?style=social&color=white)](https://github.com/open-cluster-management-io/ocm/stargazers)  
  🧭 CNCF sandbox Apache-2.0 modular platform for multi-cluster Kubernetes orchestration, cross-cluster workload placement, policy distribution, and hub-spoke fleet governance.

- **[Proxmox VE (`proxmox/pve-manager`)](https://github.com/proxmox/pve-manager)** [![GitHub Repo stars](https://img.shields.io/github/stars/proxmox/pve-manager?style=social&color=white)](https://github.com/proxmox/pve-manager/stargazers)  
  🧱 AGPL-3.0 open-source enterprise server virtualization platform integrating KVM hypervisor, LXC containers, Ceph distributed storage, and software-defined networking in a web UI.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Hybrid-Integrated-Cloud-Platform&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Hybrid-Integrated-Cloud-Platform&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-Hybrid-Integrated-Cloud-Platform**! 🙏 If you find this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new platforms or updates
- 📢 **Sharing** it with your cloud-native & platform engineering community

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

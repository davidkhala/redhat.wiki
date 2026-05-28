CI/CD upstream
- [Tekton](https://github.com/davidkhala/ci-cd-utils/tree/master/tekton)
- Argo CD

# Pricing

Quote in Hongkong：没有direct sale，所有都是经过dist购买的，即使是Matthew自己报价也是dist的价格

- [AWS ROSA](https://aws.amazon.com/rosa/pricing/)
  - Worker Node Fee: one of
    - $1500, 4 vCPU/Year, on-demand
    - $1000, 4 vCPU/Year, 1-year contract
    - $667 , 4 vCPU/Year, 3-year contract
  - $0.25 per cluster/hour
- HKD 22308: Container Platform, Premium. 4 vCPU/Year
- HKD 15057: Container Platform, Standard. 4 vCPU/Year

**Compute node**: Instances (VMs or bare-metal hosts) where end-user application pods run.
- Control plane nodes and infrastructure nodes that support the compute nodes do not need subscriptions, but may incur infrastructure costs.

## [self-managed](https://www.redhat.com/en/resources/self-managed-openshift-subscription-guide)

Subscription types: Qty unit
- **Core-pair**: 2 physical cores or 4 vCPUs
  - **not** applicable to OpenShift Virtualization Engine.
- **Bare metal socket-pair**:
  - only for x86 and ARM bare-metal physical nodes.No 3rd party hypervisor is allowed.
  - It covers maximum of 128 cores
  - It covers maximum of 2 sockets
  - > A minimum of 1 subscription is required per server
  - When using OpenShift Virtualization Engine, this *includes unlimited OpenShift containers on the bare-metal server and support for running those containers in OpenShift VMs*

software editions
- Red Hat OpenShift Kubernetes Engine
- Red Hat OpenShift Container Platform
- Red Hat OpenShift Platform Plus
  - > available for x86-based clusters only.
- Red Hat OpenShift Virtualization Engine
  - A subset of OpenShift functionality, with only infrastructure services supported in containers
  - no end-user application containers support
# Single Node OpenShift (SNO)
https://docs.redhat.com/en/documentation/openshift_container_platform/latest/html/installing_on_a_single_node/index

# OpenShift Local
There are many features and benefits that come with using MicroShift with OpenShift Local, or CRC.

- CRC runs natively on Windows, MacOS, or Linux and configures a local VM using the native hypervisor of the operating system. Depending on the selected preset, OpenShift Local runs either Red Hat OpenShift on a larger VM or MicroShift on a smaller VM. 

- CRC saves you the trouble of creating/managing VMs and of installing/configuring RHEL, Red Hat OpenShift, and MicroShift. By using preconfigured VM images, it makes creating and starting these VMs quickly, to the point that some development teams use OpenShift Local to provide short-lived OpenShift instances for CI/CD jobs.

- CRC also takes care of post-installation tasks you would have to perform when manually installing MicroShift on RHEL and other Kubernetes distributions (i.e., Kind and MiniKube), such as creating a Kubeconfig file with remote access credentials and CA trust.

- An additional benefit of CRC is configuring the domain name system (DNS) of your laptop to resolve hostnames assigned to OpenShift routes, so you can access your applications without resorting to tricks, such as manual edits to your local hosts file.

- As an advanced use case, you could create your own custom bundles for CRC and use them to provision CRC VMs. In fact, some developer teams keep multiple CRC bundles on their machines, either from Red Hat or their own customizations, to support quickly testing software with different releases of OpenShift and MicroShift.
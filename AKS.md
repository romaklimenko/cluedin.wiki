When you install CluedIn from Azure Marketplace, the AKS cluster is properly configured during the installation. However, you can use this setup as a reference for custom installs.

## Node pools

> In Azure Kubernetes Service (AKS), nodes of the same configuration are grouped together into node pools. These node pools contain the underlying VMs that run your applications. https://learn.microsoft.com/en-us/azure/aks/use-multiple-node-pools

The default CluedIn configuration includes the following node pools:

### system

- Node count: 1
- Node size: Standard_DS2_v2

### general

- Node count: 1
- Node size: Standard_D8s_v4

### data

- Node count: 2
- Node size: Standard_D8s_v4

### dataneo

- Node count: 1
- Node size: Standard_D8s_v4

### processing

- Node count: 1
- Node size: Standard_F8s_v2

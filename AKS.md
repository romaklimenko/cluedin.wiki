When you install CluedIn from [Azure Marketplace](https://documentation.cluedin.net/deployment/azure-marketplace), the AKS cluster is properly configured during the installation. However, you can use this setup as a reference for custom installs.

## Node pools

> In Azure Kubernetes Service (AKS), nodes of the same configuration are grouped together into node pools. These node pools contain the underlying VMs that run your applications. https://learn.microsoft.com/en-us/azure/aks/use-multiple-node-pools

See also:
* https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/
* https://azureprice.net/

The CluedIn configuration comes with a set of node pools listed below. The YAML snippets for each node type include only their unique features to make them more brief.

### `system`

Node count: `1`

```yaml
apiVersion: v1
kind: Node
metadata:
  labels:
    agentpool: system
    kubernetes.azure.com/mode: system
    kubernetes.cluedin.com/pooltype: system
    node.kubernetes.io/instance-type: Standard_DS2_v2 # General purpose compute, 2 vCPUs, 7 GiB RAM.
spec:
  taints:
    - key: CriticalAddonsOnly
      value: 'true'
      effect: NoSchedule
```

The node pool runs [critical add-on pods](https://kubernetes.io/docs/tasks/administer-cluster/guaranteed-scheduling-critical-addon-pods/) only.


### `general`

Node count: `2`

```yaml
apiVersion: v1
kind: Node
metadata:
  labels:
    agentpool: general
    kubernetes.azure.com/agentpool: general
    kubernetes.azure.com/mode: user
    kubernetes.cluedin.com/pooltype: general
    node.kubernetes.io/instance-type: Standard_D8s_v4 # General purpose compute, 8 vCPUs, 32 GiB RAM.
```

The node pool runs more or less lightweight microservices but not databases or processing pods.

### `data`

Node count: `2`

```yaml
apiVersion: v1
kind: Node
metadata:
  labels:
    agentpool: data
    kubernetes.azure.com/agentpool: data
    kubernetes.azure.com/mode: user
    kubernetes.cluedin.com/pooltype: data
    node.kubernetes.io/instance-type: Standard_D8s_v4 # General purpose compute, 8 vCPUs, 32 GiB RAM.
spec:
  taints:
    - key: kubernetes.cluedin.com/pool
      value: data
      effect: NoSchedule
```

The node pool runs databases and the message broker: SQL Server, Elasticsearch, RabbitMQ, Redis, but not Neo4j.

### `dataneo`

Node count: `1`

```yaml
apiVersion: v1
kind: Node
metadata:
  labels:
    agentpool: dataneo
    kubernetes.azure.com/agentpool: dataneo
    kubernetes.azure.com/mode: user
    kubernetes.cluedin.com/pooltype: data-neo
    node.kubernetes.io/instance-type: Standard_D8s_v4 # General purpose compute, 8 vCPUs, 32 GiB RAM.
spec:
  taints:
    - key: kubernetes.cluedin.com/pool
      value: data-neo
      effect: NoSchedule
```

The node pool is dedicated to running Neo4j.

### `processing`

Node count: `1`

```yaml
apiVersion: v1
kind: Node
metadata:
  labels:
    agentpool: processing
    kubernetes.azure.com/agentpool: processing
    kubernetes.azure.com/mode: user
    kubernetes.cluedin.com/pooltype: processing
    node.kubernetes.io/instance-type: Standard_F8s_v2 # Compute optimized VMs, 8 vCPUs, 16 GiB RAM.
spec:
  taints:
    - key: kubernetes.cluedin.com/pool
      value: processing
      effect: NoSchedule
```

The node pool runs processing pods. You can scale this node pool horizontally when needed. For example, during historical data loads or full reprocessing.

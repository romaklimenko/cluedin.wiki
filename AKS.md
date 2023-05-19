## Get credentials

When you click the Connect button in the Overview tab of an Azure Kubernetes Service (AKS), it gives you two commands to run to connect to the  Kubernetes cluster.

The first command [sets a subscription to be the current active subscription](https://learn.microsoft.com/en-us/cli/azure/account?view=azure-cli-latest#az-account-set). Here and below, the personal information is replaced with the corresponding environment variables:

```shell
az account set --subscription $SUBSCRIPTION_ID
```

The second command [gets access credentials for a managed Kubernetes cluster](https://learn.microsoft.com/en-us/cli/azure/aks?view=azure-cli-latest#az-aks-get-credentials).

```shell
az aks get-credentials --resource-group $RESOURCE_GROUP_NAME --name $AKS_NAME
```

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

## Node Selectors

```yaml
infrastructure:
  elasticsearch:
    nodeSelector:
      kubernetes.cluedin.com/pooltype: data

  neo4j:
    nodeSelector:
      kubernetes.cluedin.com/pooltype: data-neo

  rabbitmq:
    nodeSelector:
      kubernetes.cluedin.com/pooltype: data

  redis:
    master:
      nodeSelector:
        kubernetes.cluedin.com/pooltype: data

  mssql:
    nodeSelector:
      kubernetes.cluedin.com/pooltype: data

application:
  cluedin:
    roles:
      processing:
        nodeSelector:
          kubernetes.cluedin.com/pooltype: processing
```

## Requests and Limits

```yaml
infrastructure:
  neo4j:
    core:
      resources:
        requests:
          cpu: "7"
          memory: "28Gi"
        limits:
          cpu: "7"
          memory: "28Gi"

  elasticsearch:
    resources:
      requests:
        cpu: "1"
        memory: "2Gi"
      limits:
        cpu: "6"
        memory: "26Gi"

  redis:
    master:
      resources:
        limits:
          cpu: "1"
          memory: "2Gi"

  mssql:
    resources:
      requests:
        cpu: "1"
        memory: "2Gi"
      limits:
        cpu: "5"
        memory: "22Gi"

  rabbitmq:
    resources:
      limits:
        cpu: "2"
        memory: "6Gi"


application:
  cluedin:
    roles:
      main:
        resources:
          limits:
            cpu: "2"
            memory: "12Gi"
      processing:
        resources:
          limits:
            cpu: "15"
            memory: "28Gi"
      crawling:
        resources:
          limits:
            cpu: "2"
            memory: "12Gi"

  cluedincontroller:
    resources:
      limits:
        cpu: "0.5"
        memory: "512Mi"

  annotation:
    resources:
      limits:
        cpu: "0.75"
        memory: "512Mi"

  prepare:
    resources:
      limits:
        cpu: "0.75"
        memory: "512Mi"

  datasource:
    resources:
      limits:
        cpu: "1"
        memory: "4Gi"

  submitter:
    resources:
      limits:
        cpu: "0.5"
        memory: "512Mi"

  gql:
    resources:
      limits:
        cpu: "0.5"
        memory: "2Gi"

  ui:
    resources:
      limits:
        cpu: "0.5"
        memory: "2Gi"

  webapi:
    resources:
      limits:
        cpu: "0.5"
        memory: "512Mi"
```

## Disks

```yaml
infrastructure:
  elasticsearch:
    volumeClaimTemplate:
      resources:
        requests:
          storage: "500Gi"

  mssql:
    persistence:
      dataSize: "750Gi"
      transactionLogSize: "750Gi"
      masterSize: "128Gi"

  neo4j:
    core:
      persistentVolume:
        size: "500Gi"

  rabbitmq:
    persistence:
      size: "150Gi"

  redis:
    master:
      persistence:
        size: "32Gi"
```
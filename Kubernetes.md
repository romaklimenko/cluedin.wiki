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

By default, `az aks get-credentials` merges new credentials into your `$HOME/.kube/config` file. However, you can store the credentials in a separate file if you specify a `--file` or `-f` paremeter:

```shell
az aks get-credentials --resource-group $RESOURCE_GROUP_NAME --name $AKS_NAME --file $HOME/.kube/prod.kubeconfig
```
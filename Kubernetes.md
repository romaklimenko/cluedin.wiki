See also: https://kubernetes.io/docs/reference/kubectl/cheatsheet/

## Alias `k`

To not type `kubectl` every time, you can add an alias in your shell:

```shell
alias k=kubectl
```

Or in PowerShell:

```powershell
Set-Alias -Name k -Value kubectl
```

By default, `az aks get-credentials` merges new credentials into your `$HOME/.kube/config` file. However, you can store the credentials in a separate file if you specify a `--file` or `-f` paremeter:

```shell
az aks get-credentials --resource-group $RESOURCE_GROUP_NAME --name $AKS_NAME --file $HOME/.kube/prod.kubeconfig
```

See also:
* https://github.com/ahmetb/kubectl-aliases
* https://github.com/shanoor/kubectl-aliases-powershell

## List contexts

```shell
kubectl config get-contexts
```

## Use context

```shell
kubectl config use-context my-cluster-name
```

## Set default namespace

```shell
kubectl config set-context --current --namespace=cluedin 
```

If you are not in the `cluedin` context by default, you have to add `-n cluedin` or `--namespace cluedin` for each `kubectl` command.
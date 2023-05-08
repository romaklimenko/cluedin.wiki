See also:
* https://github.com/CluedIn-io/Charts
* https://cluedin-io.github.io/Charts

## Pull values.yaml

When working with an existing CluedIn instance, you can pull the `values.yaml` applied to that instance:

```shell
helm get values cluedin-platform -n $RELEASE_NAME -o yaml > default-values.yaml
```
Now, you can create your custom values and apply them with the default values:
```shell
helm upgrade -i cluedin-platform -n $RELEASE_NAME cluedin/cluedin-platform --version $CHART_VERSION --values default-values.yaml --values custom-values.yaml
```

However, this approach may lead to problems if you can't guarantee that only you are working with this instance. Say someone deployed changes to that instance after you pulled `default-values.yaml`. You overwrite the other person's changes when you change your files and re-deploy.

In this case, it makes sense to just download the latest values, change them, and deploy:

```shell
helm get values cluedin-platform -n cluedin -o yaml > values.yaml

# change values.yaml...

helm upgrade -i cluedin-platform -n $RELEASE_NAME cluedin/cluedin-platform --version $CHART_VERSION --values values.yaml
```
# Kubectl

## Resources



## Examples

```sh
# List all pods in all namespaces
kubectl get pods -A

# List all pods in a specific namespace
kubectl get pods -n my-namespace

# list all resources in a namespace
kubectl get all -n my-namespace

# set namespace for future commands
kubectl config set-context --current --namespace=ggckad-s2
```

## With ArgoCD
The UI should give you a hint when there is an update available.

## With Helm CLI
If there are no changes in the values file:
```sh
helm repo update
NAMESPACE=$(helm list -A -o json | jq -r '.[] | select(.name=="federatednode") | .namespace')

helm upgrade federatednode federated-node/federated-node -n $NAMESPACE --version=x.y.z --reuse-values
```
Otherwise
```sh
helm repo update
NAMESPACE=$(helm list -A -o json | jq -r '.[] | select(.name=="federatednode") | .namespace')

helm get values federatednode -n $NAMESPACE -o yaml > values.yaml
# Use your editor of choice on values.yaml to make your changes
helm upgrade federatednode federated-node/federated-node -n $NAMESPACE --version=x.y.z -f values.yaml
```

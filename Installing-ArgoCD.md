# ArgoCD files
Navigate to the [ArgoCD folder](https://github.com/Aridhia-Open-Source/PHEMS_federated_node/tree/main/install_argocd) and run the [installation script](https://github.com/Aridhia-Open-Source/PHEMS_federated_node/tree/main/install_argocd/install_argocd/install_argocd.sh) 

This will:
- add the argoCD helm repository locally (just as listing)
- install the latest argo version with some of our custom configuration
- add the two github repository as available sources when adding a new application.

Once the installation is completed, argo can be accessed by "bridging" a connection:
```sh
kubectl port-forward service/argocd-server -n argocd 8000:443
```
This will allow you to access the UI at localhost:8000

You will need a set of credentials, which are stored in a kubernetes secret
```sh
kubectl -n argocd get secret argocd-initial-admin-secret -o json | jq -r '.data | .[] |= @base64d'
```
Note that this should be used as a temporary password, and should be changed after the first login. More details in the [ArgoCD official docs](https://github.com/argoproj/argo-cd/blob/master/docs/getting_started.md)
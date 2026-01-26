There are two main ways to deploy the Federated Node helm chart:
- via ArgoCD, to have a UI to help managing the deployment and upgrades.
- via helm CLI, fairly manual but more control over it

## Clusters
While certain local cluster *could* serve their purpose, those should be used for development purposes as not always can represent a production use-case. Due to either unstable environments, not receiving updates, etc.

### For development purposes
We do recommend to go for Kind if you are carrying active work on the codebase. 

Microk8s was used before the python 3.13 migration but then it's internal certificates for the k8s API stayed behind, and require some manual patching.

### For production purposes
Use any managed cloud cluster, such as AKS (Azure) or EKS (AWS). GKE (Google) has not been tested at this point. 

We have had feedback on AKS, and EKS, but none on GKE so far.


# Known issues
- With ArgoCD managing multiple clusters, and the FN being on a different one than Argo, the helm chart fails to automatically copy existing secrets.

   That is done to help minimising the manual setup. If this a widespread usage, then please raise a github issue, so that we can migrate from using templates (with the `lookup` function) to another k8s object to do this. Downside with that is the helm deployment should wait for hooks to succeed otherwise it might falsely report the deployment/upgrade as failed.
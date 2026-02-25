## General
In your values file:
```yaml
on_aks: true
```
__IMPORTANT NOTE__: When deploying on Azure AKS, set `on_aks` to `true`. This will make dedicated configuration active to run properly on that platform.

## Storage

_Note: The azure storage account file share has to exist already_
```sh
kubectl create secret generic $secret_name \
    --from-literal=azurestorageaccountkey="$accountkey" \
    --from-literal=azurestorageaccountname="$accountname"
```
or using the yaml template:
```yaml
apiVersion: v1
kind: Secret
metadata:
    # set a name of your choosing
    name:
    # use the namespace name in case you plan to deploy in a non-default one.
    # Otherwise you can set to default, or not use the next field altogether
    namespace:
data:
  azurestorageaccountkey:
  azurestorageaccountname:
type: Opaque
```
and in your values file
```yaml
storage:
  azure:
    secretName: <secret name here>
    shareName: files
```
## SSL Auto renewal

If you want to have SSL autorenewal, one more secret and a configmap needs to be created:
```sh
kubectl create secret generic $secret_name \
    --from-literal=SP_SECRET="$SP_SECRET"
```
where SP_SECRET is your service principal secret that is allowed to request a new certificate.

The config map would be a yaml file looking like:
```yaml
kind: ConfigMap
apiVersion: v1
metadata:
  name: 
data:
  EMAIL_CERT: 
  HOSTED_ZONE: 
  RG_NAME: 
  SP_ID: 
  SUBSCRIPTION_ID: 
  TENANT_ID:
```
Fill in with your service principal/subscription information and apply this template to the cluster.

To enable auto renewal, add the following to the values file:
```yaml
cert-manager:
  enabled: true
certs:
  azure:
    configmap: <configmap name from above>
    secretName: <secret name from above>
```

## Putting all together
The values file would start to look like the following:
```yaml
on_aks: true

storage:
  azure:
    secretName: <secret name here>
    shareName: files

cert-manager:
  enabled: true
certs:
  azure:
    configmap: <configmap name from above>
    secretName: <secret name from above>
```
Plus any other basic configuration

## With the outboundMode:

There will be some duplication, so we will use yaml anchors to avoid such duplication
```yaml
on_aks: true

storage: &storage
  azure:
    secretName: <secret name here>
    shareName: files

cert-manager:
  enabled: true
certs:
  azure:
    configmap: <configmap name from above>
    secretName: <secret name from above>

fn-task-controller:
  storage: *storage

```
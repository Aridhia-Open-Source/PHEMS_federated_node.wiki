There are only a few differences with the basic deployment

## General
In your values file:
```yaml
on_eks: true
```

## Storage
At the current stage we have tested it with EFS and the configuration is minimal and all done within the values file:
```yaml
storage:
  aws:
    fileSystemId:
    accessPointId:
```

## SSL pre-requisite
__AWS only__

If you are planning to have SSL certificates automatically renewed, a secret should be created carrying the details on which identity to use to renew the certificate:
```yaml
kind: Secret
apiVersion: v1
metadata:
  name: aws-ssl-secret
data:
  EMAIL_CERT:
  REGION:
  ACCOUNT_ID:
  ROLE_NAME:
```
```yaml
cert-manager:
    enabled: true
certs:
    aws: <secret name, aws-ssl-secret if the above example is used>
```

## Putting all together
The values file would start to look like the following
```yaml
on_eks: true
storage:
  aws:
    fileSystemId:
    accessPointId:
cert-manager:
    enabled: true
certs:
    aws: <secret name, aws-ssl-secret if the above example is used>
```
Plus any other basic configuration
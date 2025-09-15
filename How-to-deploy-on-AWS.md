There are only a few differences with the basic deployment

## General
In your values file:
```yaml
on_eks: true
```

## Storage (from Federated Node v1.2.0, and Federated Node Task Controller v1.1.0)
At the current stage we have tested it with EFS and the configuration is minimal and all done within the values file:
```yaml
storage:
  aws:
    fileSystemId: fs-xxxxxxxxxxxxxxx
    accessPointId: fsap-xxxxxxxxxxxxxxx
```
`accessPointId` is optional, but recommended as the `efs.csi.aws.com` csi driver would mount with incorrect permissions.

In detail, create an EFS access point by setting the `Root directory creation permissions` section:
- Owner user ID: `1001`
- Owner group ID: `1001`
- Permissions: `777`

Then on the user's section set the root path to something like `/files`.

More details on [AWS documentation](https://docs.aws.amazon.com/efs/latest/ug/create-access-point.html)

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
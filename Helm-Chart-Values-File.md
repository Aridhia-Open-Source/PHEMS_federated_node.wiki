# Federated Node Helm Chart Values file
There is now available the Federated Node Configuration Helper, available on this [repo](https://github.com/Aridhia-Open-Source/Federated-Node-Config-Helper)

The available configuration fields are:

|path|subpath|description|default|
|-|-|-|-|
|cleanupTime||How many days the results and related k8s resources are kept for|`3`|
|taskReview||Feature flag for task reviews|`false`|
|host||The URL where the FN will be hosted at||
|smoketests||Enable the availablity of smoketests|`false`|
|outboundMode||Enable the deployment of the Federated Node Task Controller|`false`|
|on_aks||Deploying on Azure|`false`|
|on_eks||Deploying on AWS|`false`|
|-|-|-|-|
|storage|capacity|How much to reserve for tasks, defaults to `10Gi`. Other possible units are `Mi`, `Ti`, `Ki`|`10Gi`|
|storage|local|If running a cluster off the cloud, this will be the suggested config||
|storage.local|path|Where to persist files in the host machine||
|storage|azure|If running a cluster on azure, or using an Azure Storage Class, this will be the suggested config||
|storage.azure|secretName|Secret name where the credentials for the azure storage are saved||
|storage.azure|shareName|Share name within the azure storage||
|storage.aws|fileSystemId|EFS system id, e.g. fs-xxxxxxxxx||
|storage.aws|accessPointId|Optional, access point id for better permission and isolation management in the EFS||
|-|-|-|-|
|namespaces|keycloak|Namespace for keycloak related pods|`keycloak`|
|namespaces|tasks|Namespace where the analytics pods will run on|`tasks`|
|namespaces|controller|Namespace for the Federated Node Task Controller pods|`fn-controller`|
|-|-|-|-|
|db|enforceSSL|Enforces SSL check on the connection string parameters for the internal DB|`false`|
|db|host|DB hostname||
|db|name|Database name|`fndb`|
|db|port|Database port|`5432`|
|db|user|DB username||
|db|secret|Secret for DB credentials||
|db.secret|key|Secret key where the password is stored||
|db.secret|name|Secret name||
|-|-|-|-|
|federatedNode|enable_registry_sync|This is for migration purposes. It will enable a job at deployment time to migrate from a centralized `imagePullSecret` to individual ones per registry|`false`|
|federatedNode|port|Backend port|`5000`|
|federatedNode.volumes|results_path|Internal path where to mount the persistent volumes in the backend pod|`/mnt/results`|
|federatedNode.volumes|task_pod_results_path|Internal path where to mount the persistent volumes in the analytics pods|`/mnt/data`|
|-|-|-|-|
|token|life|Duration in seconds for tokens|`2592000`|
|-|-|-|-|
|integrations|domains|The list of third party host that can reach the Federated Node. Otherwise these will be blocked by CSP policies. This will not affect direct user API usage.|`[self]`|
|whitelist|enabled|Enable the whitelist of IP CIDRs||
|whitelist|ips|List of IP CIDRs||
|blacklist|enabled|Enable the whitelist of IP CIDRs||
|blacklist|ips|List of IP CIDRs||
|tls|secretName|Secret name where the SSL certificate is stored|`tls`|
|-|-|-|-|
|cert-manager|enabled|Enable the cert manager helm chart to handle automatic SSL renewals|`false`|
|-|-|-|-|
|certs|rotationPolicy||`Never`|
|certs.azure|secretName|Secret name for configuring azure Service Principal for SSL renewals||
|certs.azure|configmap|Configmap name for configuring azure Service Principal for SSL renewals||
|certs|aws|Secret name for configuring AWS route53 access for SSL renewals||
|-|-|-|-|
|traefik|enabled|Enable the traefik helm chart|`false`|
|-|-|-|-|
|firstUserSecret|name|Secret name in which the first time user password is stored||
|firstUserSecret|passKey|Key within the above secret the password is stored||
|firstUserSecret|firstName|User's first name (Optional)||
|firstUserSecret|lastName|User's last name (Optional)||
|firstUserSecret|email|User's email, which will also be used as login username||
|-|-|-|-|


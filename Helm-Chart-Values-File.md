# Federated Node Helm Chart Values file
There is now available the Federated Node Configuration Helper, available on this [repo](https://github.com/Aridhia-Open-Source/Federated-Node-Config-Helper)

The available configuration fields are:

|path|subpath|description|
|-|-|-|
|cleanupTime||How many days the results and related k8s resources are kept for|
|taskReview||Feature flag for task reviews (defaults false)|
|host||The URL where the FN will be hosted at|
|smoketests||Enable the availablity of smoketests (defaults false)|
|outboundMode||Enable the deployment of the Federated Node Task Controller (defaults false)|
|on_aks||Deploying on Azure (defaults false)|
|on_eks||Deploying on AWS (defaults false)|
|-|-|-|
|storage|capacity|How much to reserve for tasks, defaults to `10Gi`. Other possible units are `Mi`, `Ti`, `Ki`|
|storage|local|If running a cluster off the cloud, this will be the suggested config|
|storage.local|path|Where to persist files in the host machine|
|storage|azure|If running a cluster on azure, or using an Azure Storage Class, this will be the suggested config|
|storage.azure|secretName|Secret name where the credentials for the azure storage are saved|
|storage.azure|shareName|Share name within the azure storage|
|storage.aws|fileSystemId|EFS system id, e.g. fs-xxxxxxxxx|
|storage.aws|accessPointId|Optional, access point id for better permission and isolation management in the EFS|
|-|-|-|
|db|enforceSSL|Enforces SSL check on the connection string parameters for the internal DB. Defaults `false`|
|db|host|DB hostname|
|db|name|Database name|
|db|user|DB username|
|db|secret|Secret for DB credentials|
|db.secret|key|Secret key where the password is stored|
|db.secret|name|Secret name|
|-|-|-|
|token|life|Duration in seconds for tokens|
|-|-|-|
|integrations|domains|The list of third party host that can reach the Federated Node. Otherwise these will be blocked by CSP policies. This will not affect direct user API usage.|
|whitelist|enabled|Enable the whitelist of IP CIDRs|
|whitelist|ips|List of IP CIDRs|
|blacklist|enabled|Enable the whitelist of IP CIDRs|
|blacklist|ips|List of IP CIDRs|
|tls|secretName|Secret name where the SSL certificate is. Defaults to `tls` if the `tls` section is set|
|-|-|-|
|cert-manager|enabled|Enable the cert manager helm chart to handle automatic SSL renewals (defaults false)|
|-|-|-|
|certs|rotationPolicy|(defaults Never)|
|certs.azure|secretName|Secret name for configuring azure Service Principal for SSL renewals|
|certs.azure|configmap|Configmap name for configuring azure Service Principal for SSL renewals|
|certs|aws|Secret name for configuring AWS route53 access for SSL renewals|
|-|-|-|
|traefik|enabled|Enable the traefik helm chart (defaults false)|
|-|-|-|
|firstUserSecret|name|Secret name in which the first time user password is stored|
|firstUserSecret|passKey|Key within the above secret the password is stored|
|firstUserSecret|firstName|User's first name (Optional)|
|firstUserSecret|lastName|User's last name (Optional)|
|firstUserSecret|email|User's email, which will also be used as login username|
|-|-|-|


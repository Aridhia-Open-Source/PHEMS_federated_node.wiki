Simple few steps to start interacting with the Federated Node API

### Assumptions

#### From v1.5.0
The first user configuration in the yaml file should create a user for you with the email and password choosen.

<details>
<summary>Optional from v1.5.0</summary>

All users of the Federated Node need credentials to directly interact with the API. These can be gathered from the `kc-secrets` secret in kubernetes.
```sh
NAMESPACE=$(helm list -A -o json | jq -r '.[] | select(.name=="federatednode") | .namespace')
kubectl get secret -n $NAMESPACE kc-secrets -o json | jq -r '.data.KEYCLOAK_ADMIN_PASSWORD' | base64 -d
```
or save it in an env var
```sh
NAMESPACE=$(helm list -A -o json | jq -r '.[] | select(.name=="federatednode") | .namespace')
PASSWORD=$(kubectl get secret -n $NAMESPACE kc-secrets -o json | jq -r '.data.KEYCLOAK_ADMIN_PASSWORD' | base64 -d)
```

Users who do don't have the required access should speak to the cluster administrator.
</details>

It is reccommended saving the hostname in the `HOSTNAME` environment variable. This is the public url (defined in the values file used during deployment, under `nginx.host`). In this document we will refer to this in all of the API calls

#### If running locally

You can port forward to the backend service with
```sh
kubectl port-forward -n $NAMESPACE service/backend 5000
```
and your environment variable will be
```sh
export HOSTNAME=http://localhost
```

In general if you want to know beforehand what all the endpoints do, or what their response is, visit `<HOSTNAME>/docs` on the public url set for your deployment.

#### Running with ingress/traefik
You can port forward to the ingress service with
```sh
kubectl port-forward -n $NAMESPACE service/federatednode-traefik 443
```
__Note that the service name relies on the helm release name__

and your environment variable will be
```sh
export HOSTNAME=https://localhost
```

## Login
```sh
TOKEN=$(curl --location "$HOSTNAME/login" \
    --header "Content-Type: application/x-www-form-urlencoded" \
    --data-urlencode "username=admin" \
    --data-urlencode "password=$PASSWORD" | jq -r '.token')
```
where `HOSTNAME` is the public url (defined in the values file used during deployment, under `nginx.host`)

The response will look like:
```json
{
    "token": "eyJhbGciOiJIU...."
}
```

By "passing" this response to `jq` it will automatically saves the token inside the `TOKEN` environment variable.

This token will have a default lifetime of 30 days, and can be used for that time even if the cluster restarts.

## Create a dataset
This creates a link, or maps the coordinates to the database, for a dataset in the FN.

Only administrators can create one.

```sh
curl --location "$HOSTNAME/datasets/" \
    --header 'Content-Type: application/json' \
    --header "Authorization: $TOKEN" \
    --data '{
        "name": "",
        "host": "",
        "port": 5432,
        "username": "",
        "password": "",
        "repository": "",
        "schema": "",
        "write_schema": ""
    }'
```

In response you will get the dataset id, e.g.
```json
{
    "id": 12
}
```

### Pre-existing dataset
If a dataset is already mapped before v 1.9.0, you can amend it with:
```sh
datasetid=1
curl --request PATCH \
    --location "$HOSTNAME/datasets/$datasetid" \
    --header 'Content-Type: application/json' \
    --header "Authorization: $TOKEN" \
    --data '{
        "repository": "",
        "schema": "",
        "write_schema": ""
    }'
```

## List all datasets
```sh
curl --location "$HOSTNAME/datasets/" \
    --header 'Content-Type: application/json' \
    --header "Authorization: $TOKEN"
```

<details>
<summary>Foolow this if <b>NOT</b> bypassing keycloak</summary>
## Add dataset permission to a user
Only Administrators can trigger this.
You can create an admin user yourself:

```sh
curl --silent "$HOSTNAME/users/" \
  --header "Content-Type: application/json" \
  --header "Authorization: Bearer $TOKEN" \
  --data-raw "{
    \"email\": \"$USER_EMAIL\",
    \"role\": \"Administrator\"
  }"
```
If the user doesn't exist, they  will be created with a basic role. At present adminstrators cannot be created  via the API.

```sh
curl --location "$HOSTNAME/datasets/token_transfer" \
    --header 'Content-Type: application/json' \
    --header "Authorization: $TOKEN"
    --data-raw '{
        "title": "",
        "project_name": "",
        "requested_by": {
            "email": ""
        },
        "description": "",
        "proj_start": "2024-10-01",
        "proj_end": "2025-02-25",
        "dataset_id": 1
    }'
```
</details>

## Add a Container Registry
As an additional security measure, we will only allow to run certain images from a declared registry. This can be done in two steps:

Adding the registry
```sh
curl --location "$HOSTNAME/registries/" \
--header 'Content-Type: application/json' \
--header "Authorization: $TOKEN" \
--data "{
	\"url\": \"ghcr.io/phds-centralized-services\",
	\"password\": \"<github PAT>\",
	\"username\": \"<github username>\"
}"
```
Then you can add the specific image to the "allowed list", i.e.:
```sh
curl --location "$HOSTNAME/containers" \
--header 'Content-Type: application/json' \
--header "Authorization: $TOKEN" \
--data "{
	\"name\": \"mvp-uc-one\",
	\"registry\": \"ghcr.io/phds-centralized-services\",
	\"tag\": \"1.0\",
	\"ml\": true,
	\"dashboard\": true
}"
```

## Create a task/analysis via the task controller
You can emulate the behaviour of github by applying the following file to your cluster:

```yaml
apiVersion: tasks.federatednode.com/v1
kind: Analytics
metadata:
  name: fn-task
spec:
  image: ghcr.io/phds-centralized-services/mvp-uc-one:1.0
  source:
    repository: PHDS-centralized-services/MVP-Code
```

## Create a task/analysis via the API
Only administrators or other approved users can trigger a task:
```sh
curl --location "$HOSTNAME/tasks/" \
--header 'Content-Type: application/json' \
--header "Authorization: $TOKEN" \
--data '{
	"name": "",
	"executors": [
		{
			"image": "ghcr.io/phds-centralized-services/mvp-uc-one:1.0"
		}
	],
        "tags": {
		"dataset_id": 1
	},
	"description": "First task ever!"
}'
```

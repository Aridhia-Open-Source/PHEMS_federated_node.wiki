# Beta: Dagster orchestration rewrite

> **This is a beta release.** It is published for PHEMS partners to test the new Dagster-based
> orchestration and the repository/pull-request ingestion flow. It is **not** a supported release.
>
> Expect the following to change before GA:
> - **The chart will be cleaned up.** Several secret names are currently hardcoded, one values flag
>   does nothing, and some secrets have to be created in more than one namespace by hand. All of
>   this is known and will be fixed — the manual steps below are workarounds, not the intended
>   design.
> - **Values keys may be renamed or restructured**, in particular the `fnDagster` block.
> - **No upgrade path is guaranteed** from this beta to GA, or between beta builds. Treat the
>   deployment as disposable and be prepared to reinstall.
>
> Please report anything you hit, including things this page already lists as known — knowing
> which problems actually bite partners is useful signal.

This page is **supplementary** to the existing guides. Work through
[Prerequisites](./Prerequisites), [Deploy: Core](./Deploy-Core) and your platform page
([Azure](./Deploy-Azure) / [AWS](./Deploy-AWS) / [On-Premises](./Deploy-On-Premises)) as normal,
then apply the additions here.


## 1. What is new in this beta

- **Dagster is deployed as a subchart** and orchestrates task execution. It brings its own
  webserver, daemon, run launcher and a user-code deployment (`dagster-fn`) built from the FN's
  Dagster app.
- **A `repositories` API**: a Git repository can be registered against a dataset, and merged pull
  requests in a watched directory become analysis specs that Dagster picks up and runs.
- **A `pull_requests` API** for inspecting and managing what has been ingested from those
  repositories.
- **Dataset connection changes**: datasets now carry `schema_write` and `extra_connection_args`
  alongside the existing connection fields.
- **Separate databases per component**: the chart can create `backend`, `dagster` and
  `keycloak_db` on an existing Postgres server rather than requiring the bundled in-cluster
  Postgres.


## 2. Chart version

This beta is pinned to a specific build. Do not use `latest` — you will get a non-beta chart.

```sh
helm repo add federated-node https://aridhia-open-source.github.io/PHEMS_federated_node
helm repo update

VERSION=1.18.0-v5fbfa2
```

The application images are tagged to match, and the example values file sets
`default_image_tag: 1.18.0-v5fbfa2` so every component moves together. **Keep the chart version and
`default_image_tag` in lockstep** — mixing them is the most common cause of confusing failures in
this beta.


## 3. Values file changes

A complete, working values file is included as **[Appendix A](#appendix-a-example-values-file)** — an
AKS deployment against an Azure Database for PostgreSQL Flexible Server. Start from that. This
section explains what changed relative to the current release, so you know what you *must* edit
rather than copy blindly.

### 3.1 Breaking change: `db.name` is gone

If you are adapting an existing values file, this is the change that will break it. The single
`db.name` (previously `fndb`) has been **removed** and replaced by a database block per component:

| Was | Now |
|---|---|
| `db.name: fndb` | `backend.db.name`, `keycloak.db.name`, `fnDagster.db.name` |

Each component now owns its own database, user and credentials secret. A values file that still
sets `db.name` will not error — the key is simply ignored, and the backend will connect to whatever
`backend.db.name` defaults to. Remove it and set the three blocks explicitly.

### 3.2 Database configuration (required)

The `db` block is now the **connection to the server**, plus the admin identity used to create the
per-component databases:

```yaml
db:
  enforceSSL: false
  host: <your-postgres-host>       # omit for the bundled in-cluster Postgres
  port: 5432
  # Admin login the *-db-init jobs connect as, to CREATE DATABASE / CREATE ROLE.
  superuser: <your-postgres-admin-user>
  secret:
    name: postgres-superuser       # chart default
    key: password
```

`db.superuser` is new and matters on managed Postgres. **Azure Database for PostgreSQL Flexible
Server has no role called `postgres`** — the chart default — so you must set this to the admin user
you chose at server creation time. The same applies to AWS RDS and Cloud SQL.

Then one block per component. `name` is the database, `user` is its owner, `secret` holds that
user's password:

```yaml
backend:
  db:
    name: backend
    user: <db-user>
    secret:
      name: internal-db            # chart default is backend-db
      key: password

keycloak:
  db:
    name: keycloak_db
    user: <db-user>
    secret:
      name: keycloak-db-secret
      key: password

fnDagster:
  db:
    host: <your-postgres-host>     # falls back to db.host if unset
    name: dagster
    user: <db-user>
    secret:
      name: dagster-postgresql-secret
      key: postgresql-password     # key name is fixed by the Dagster subchart
```

**On managed Postgres it is far simpler to point all three at the same admin user** and give every
secret the same password, as Appendix A does. Creating three separate owner roles works, but the
`*-db-init` jobs must then connect as `db.superuser` with rights to create all of them.

Note that `db.secret` and the hardcoded `postgres-superuser` secret are consulted by *different*
parts of the chart (init jobs vs. deployment init containers), so if you override `db.secret.name`
you still need `postgres-superuser` to exist with the same password. See §4.

### 3.3 Other new top-level values

| Value | Default | Why you care |
|---|---|---|
| `default_image_tag` | `1.9.0` | Must be set to the beta build (`1.18.0-v5fbfa2`) |
| `alpine.image` / `alpine.tag` | `ghcr.io/aridhia-open-source/alpine` | Image used by every init container and the `*-db-init` jobs |
| `backend.image` | `ghcr.io/aridhia-open-source/federated_node_run` | Now explicit in values |
| `backend.uri` | derived | In-cluster URL Dagster uses to reach the backend API. Leave empty to derive `http://backend.<namespace>.svc:<port>` |
| `dagsterHome` | `/opt/dagster/home` | Must match `dagster.global.dagsterHome` and the image — see §3.4 |
| `copySecrets` | `true` | **Has no effect** — no template reads it (§4) |

### 3.4 Dagster blocks (required)

`fnDagster` is the FN's own Dagster configuration; `dagster` is the upstream Dagster subchart's
values, which the FN sets up for you. Both default to disabled, so both must be configured.

```yaml
fnDagster:
  artifactMountPath: /mnt/dagster/artifacts
  artifactsPvcName: artifacts-pvc
  createDB: true                   # let the chart create the dagster database
  gh:
    delivery_repo: https://github.com/<org>/<repo>
    resultsDir: "mgmt/results"
  db:
    host: <your-postgres-host>
    name: dagster
    user: <db-user>
    secret:
      name: dagster-postgresql-secret
      key: postgresql-password

dagster:
  enabled: true                             # off by default
  generatePostgresqlPasswordSecret: false   # you supply the secret yourself — see §4
  global:
    dagsterHome: /opt/dagster/home
  postgresql:
    enabled: false                          # use your server, not a bundled Postgres
    postgresqlHost: <your-postgres-host>    # required when enabled is false
    postgresqlUsername: <db-user>
    postgresqlDatabase: dagster
```

Three traps in this block:

- **`dagster.postgresql.postgresqlHost` must be set when `postgresql.enabled` is `false`.** If you
  leave it out, the generated Dagster instance config gets an empty hostname and the daemon and
  webserver fail to start with an unhelpful connection error.
- **`dagsterHome` must agree in three places** — the top-level `dagsterHome`, `dagster.global.dagsterHome`,
  and the value baked into the image. If they diverge, the daemon and webserver look for the instance
  config in a different directory to the user-code server.
- **TLS to the Dagster database is configured separately.** `db.enforceSSL` only covers the backend.
  Azure Database for PostgreSQL requires TLS, so add:

  ```yaml
  dagster:
    postgresql:
      postgresqlParams:
        sslmode: require
  ```

### 3.5 The rest of the Dagster block (also required)

The snippet above is only the connection wiring. In practice the `dagster` subchart needs
substantially more before anything runs, because the upstream chart knows nothing about the FN's
images, config or storage. **None of the following is optional** — omit any of it and you get a
Dagster that starts but cannot load definitions, cannot reach the backend, or loses results.

There are three places that all need the same treatment: the **run launcher** (the pod template for
every job run), the **user-code deployment** (`dagster-fn`, which serves the FN's job definitions
over gRPC), and the **daemon/webserver**.

#### Images and tags

Three distinct images are involved. All must be pinned to the beta build:

| Image | Used by | Tag |
|---|---|---|
| `ghcr.io/aridhia-open-source/dagster_fn` | run launcher pods, `dagster-fn` user deployment | `1.18.0-v5fbfa2` |
| `ghcr.io/aridhia-open-source/alpine` | `wait-for-db` init containers | `1.18.0-v5fbfa2` |
| `ghcr.io/aridhia-open-source/federated_node_run` | backend (`backend.image`) | `1.18.0-v5fbfa2` |

The Dagster subchart does **not** inherit `default_image_tag` — it is a third-party chart with its
own image keys, so you have to set its tags explicitly in three places (`runLauncher`, and each
entry under `dagster-user-deployments.deployments`). Appendix A uses YAML anchors (`&tag` / `*tag`)
so a single edit updates all of them; that is worth keeping.

Also set `imagePullPolicy: "Always"` / `pullPolicy: "Always"`. With a fixed tag, anything else will
serve a cached image after a rebuild, which during a beta is almost never what you want.

#### Config and secrets — needed in all three places

```yaml
envConfigMaps:
  - name: dagster-env-config       # generated by the FN chart
envSecrets:
  - name: github-token             # GH_TOKEN
  - name: dagster-keycloak-creds   # DAGSTER_KC_USER / _PASSWORD / _EMAIL
```

`dagster-env-config` is a ConfigMap the FN chart generates as a `pre-install`/`pre-upgrade` hook. It
carries `BACKEND_API_URI`, `DAGSTER_PG_HOST` / `_USER` / `_NAME`, `DAGSTER_ARTIFACT_MOUNT_PATH`,
`DAGSTER_ARTIFACTS_PVC_NAME`, `GH_RESULTS_DIR` and `GH_DELIVERY_REPO`. Without it the Dagster app's
settings validation fails at import time, and the UI reports that it cannot load definitions.

`dagster-keycloak-creds` is generated by the chart in both namespaces — do not create it yourself.
`github-token` you must create (§4).

#### Artifact storage — run launcher only

Job runs write results to a shared PVC. The mount path **must** equal `fnDagster.artifactMountPath`,
and the claim name `fnDagster.artifactsPvcName`:

```yaml
runLauncher:
  type: K8sRunLauncher
  config:
    k8sRunLauncher:
      volumes:
        - name: artifacts-pvc
          persistentVolumeClaim:
            claimName: artifacts-pvc
      volumeMounts:
        - name: artifacts-pvc
          mountPath: /mnt/dagster/artifacts
```

If this is missing, runs succeed and then silently lose their output — the results transfer step
finds nothing to deliver.

#### The user-code deployment

```yaml
dagster-user-deployments:
  enabled: true
  enableSubchart: true
  deployments:
    - name: "dagster-fn"
      port: 3030
      image:
        repository: ghcr.io/aridhia-open-source/dagster_fn
        tag: 1.18.0-v5fbfa2
        pullPolicy: "Always"
      dagsterApiGrpcArgs:
        - "-m"
        - "app.definitions"
      envConfigMaps:
        - name: dagster-env-config
      envSecrets:
        - name: github-token
        - name: dagster-keycloak-creds
```

**`dagsterApiGrpcArgs` is the critical line** — `-m app.definitions` is the Python module Dagster
loads the FN's jobs, sensors and assets from. Get it wrong and the deployment comes up healthy
while the UI shows no jobs at all.

#### `wait-for-db` init containers

The daemon, the webserver and the user-code deployment each need one, via
`extraPrependedInitContainers` (daemon/webserver) or `initContainers` (user deployments):

```yaml
- name: wait-for-db
  image: ghcr.io/aridhia-open-source/alpine:1.18.0-v5fbfa2
  imagePullPolicy: Always
  command:
    - sh
    - -c
    - |
      until pg_isready -h $DAGSTER_PG_HOST -p 5432; do
        echo "waiting for postgres..."
        sleep 2
      done
  env:
    - name: DAGSTER_PG_HOST
      valueFrom:
        configMapKeyRef:
          name: dagster-env-config
          key: DAGSTER_PG_HOST
```

These are not cosmetic. Dagster's daemon and webserver exit rather than retry if the database is not
reachable at startup, so on a cold cluster — or any time the managed database is briefly
unavailable — you get a crash-loop instead of a wait. Appendix A includes all three.

Everything in this subsection is present and working in Appendix A, so the practical advice is:
**copy the whole `dagster:` block from Appendix A and change only the tags and hostnames.** Building
it up from the upstream Dagster chart's own documentation will not get you there, because the FN
pieces (`dagster-env-config`, `app.definitions`, the artifacts PVC) are not part of that chart.

### 3.6 Optional: in-cluster dataset databases

New `datasetDb` block, off by default. If set, the chart deploys a **separate** in-cluster Postgres
for dataset data (distinct from the FN's own database) and creates a database and user per entry:

```yaml
datasetDb:
  create: true
  host: db-datasets.<namespace>.svc
  port: 5432
  superuser: postgres
  secret:
    name: db-datasets-superuser
    key: password
  dbs:
    uc1:
      name: uc1_omop
      user: uc1_omop_user
      secret:
        name: db-datasets-uc1
        key: password
```

Leave `create: false` if your datasets live on an existing database server — that is the case in
Appendix A, which registers datasets against the same Azure server via the API instead (§8). You
must create the referenced secrets yourself before installing.

### 3.7 What to substitute in Appendix A

- `host` / `global.host` / `global.delivery_url` — your FQDN
- `db.host`, `fnDagster.db.host`, `dagster.postgresql.postgresqlHost` — your Postgres server
- `db.user` / `db.superuser` and the per-component `db.user` values — your Postgres admin user
- `default_image_tag` and `alpine_image` tag — the beta build, kept identical to `--version`
- `storage.azure`, `certs.azure` — your storage account and DNS service principal
- `firstUserSecret` — the admin user the realm controller creates for you
- `fnDagster.gh.delivery_repo` / `resultsDir` — the repo Dagster reads specs from and writes results to


## 4. Secrets you must create before installing

**This is the part that will catch you out.** The chart does not generate these, and it fails at
install time if they are missing rather than creating them with defaults.

Throughout, `$NS` is your release namespace (`federatednode` in the example file) and `$KC_NS` is
the Keycloak namespace (`keycloak` by default, configurable via `namespaces.keycloak`).

| Secret | Namespace | Key(s) | What it is |
|---|---|---|---|
| `internal-db` | `$NS` | `password` | Password for `db.user`. Referenced by both `db.secret` and `backend.db.secret` in the example. |
| `postgres-superuser` | **`$NS` _and_ `$KC_NS`** | `password` | Postgres superuser password. **Name is hardcoded in the chart — it cannot be renamed via values.** |
| `keycloak-db-secret` | `$NS` | `password` | Password for the `keycloak_db` owner. |
| `dagster-postgresql-secret` | `$NS` | `postgresql-password` | Password Dagster uses for its database. Key name is fixed by the upstream Dagster subchart. |
| `github-token` | `$NS` | `GH_TOKEN` | GitHub PAT that Dagster uses to read specs and push results. Needs read/write on the delivery repo. |
| `first-user` | `$NS` | `pass` | Initial admin password. Name and key come from your `firstUserSecret` values. |
| `azure-storage` | `$NS` | `azurestorageaccountname`, `azurestorageaccountkey` | Azure only — see [Deploy: Azure](./Deploy-Azure). |
| `azure-config` | `$NS` | `SP_SECRET` | Azure only, for cert-manager DNS-01 renewal. |

You can reuse one password across `internal-db`, `postgres-superuser` and the per-component
secrets if the same Postgres user owns everything — the example file does exactly that by pointing
`db.superuser` at `db.user`.

```sh
NS=federatednode
KC_NS=keycloak

kubectl create namespace "$NS"
kubectl create namespace "$KC_NS"

PGPASS='<your-postgres-admin-password>'

kubectl create secret generic internal-db                --from-literal=password="$PGPASS"              -n "$NS"
kubectl create secret generic postgres-superuser         --from-literal=password="$PGPASS"              -n "$NS"
kubectl create secret generic keycloak-db-secret         --from-literal=password="$PGPASS"              -n "$NS"
kubectl create secret generic dagster-postgresql-secret  --from-literal=postgresql-password="$PGPASS"   -n "$NS"
kubectl create secret generic github-token               --from-literal=GH_TOKEN='<github-pat>'         -n "$NS"
kubectl create secret generic first-user                 --from-literal=pass='<admin-password>'         -n "$NS"
```

### The manual duplication you cannot avoid yet

**`postgres-superuser` must exist in the Keycloak namespace as well as the release namespace.** The
Keycloak StatefulSet's `wait-for-db` init container reads it, and — unlike the other shared secrets
— it is *not* copied there for you.

```sh
kubectl create namespace "$KC_NS" 2>/dev/null || true
kubectl create secret generic postgres-superuser --from-literal=password="$PGPASS" -n "$KC_NS"
```

If you skip this, `keycloak-0` sits in `Init:0/2` and the install appears to hang with no obvious
error. This is the single most likely thing to go wrong on a first attempt.

### How the other cross-namespace secrets work

The chart has a `copy-secrets` template that duplicates certain secrets into the namespaces that
need them, as a `pre-install` hook. It handles:

| Secret | Copied to |
|---|---|
| `db.secret.name` (`internal-db`) | Keycloak namespace |
| `keycloak.db.secret.name` (`keycloak-db-secret`) | Keycloak namespace |
| `firstUserSecret.name` (`first-user`) | Keycloak namespace |
| `storage.azure.secretName` (`azure-storage`) | Tasks namespace (`tasks`) |
| `certs.azure.secretName` (`azure-config`) | cert-manager namespace (`fn-certmanager`) |

Two beta caveats:

- **The `copySecrets` values flag does nothing.** It appears in the example values files but no
  template reads it. Setting it to `false` does not disable copying; the template always runs.
- **`copy-secrets` reads the live cluster**, so the chart cannot be rendered without one. `helm
  template` and `helm install --dry-run` fail with `Secret <name> not found in namespace <ns>`
  unless the secrets already exist. This also means the source secrets must be created *before*
  the first install, not as part of it.

`kc-secrets` and `dagster-keycloak-creds` are generated by the chart in both namespaces — do not
create these yourself.


## 5. Databases

With `db.host` pointing at an external Postgres server, the chart runs three init Jobs that create
each database, its owner role, and grants:

| Job | Creates | Controlled by |
|---|---|---|
| `backend-db-init-<hash>` | `backend.db.name` | always |
| `dagster-db-init-<hash>` | `fnDagster.db.name` | `fnDagster.createDB` |
| `keycloak-db-init-<hash>` | `keycloak.db.name` | always |

The `<hash>` suffix is a hash of the Job's pod template. Kubernetes forbids patching a Job's pod
spec, so a fixed name would make `helm upgrade` fail with `field is immutable` as soon as any image
tag changed. The SQL is idempotent, so a Job re-running against an existing database is harmless.

If you would rather create the databases yourself, set `fnDagster.createDB: false` and provision
`backend`, `dagster` and `keycloak_db` manually with the owners named in your values.


## 6. Install

```sh
helm upgrade --install federatednode federated-node/federated-node \
    --version "$VERSION" \
    -f dagster.values.azure.yml \
    --namespace "$NS"
```

Watch for these to settle:

```sh
kubectl get pods -n "$NS"
kubectl get pods -n "$KC_NS"
```

You should end up with `backend`, the four `federatednode-dagster-*` pods, `keycloak-realm-init`,
Traefik, and three `*-db-init-*` Jobs in `Completed`.


## 7. Accessing the Dagster UI

**By design, the Dagster webserver is only reachable from inside the cluster.** It is deliberately
not published through the gateway — there is no HTTPRoute for it — and it carries no authentication
of its own, because access is expected to be mediated by your cluster access. Reach it with a
port-forward.

```sh
kubectl port-forward -n "$NS" svc/federatednode-dagster-webserver 3000:80
```

Then open <http://localhost:3000>.

The service name is `<release-name>-dagster-webserver`, so adjust if your release is not called
`federatednode`. It listens on port **80**, which is why the command maps `3000:80` — forwarding
`3000:3000` will fail.

> **Do not put an ingress, HTTPRoute or LoadBalancer in front of this service.** Because it has no
> authentication of its own, anyone who can reach it can launch, cancel and inspect runs, and read
> run logs including anything a job printed. Port-forwarding is the intended access route for this
> beta — treat the ability to reach the UI as equivalent to cluster access.

What you can do from the UI:

- **Runs** — see every job Dagster has launched, its status, and full logs per step. This is the
  first place to look when a pull request was ingested but nothing happened.
- **Assets / Jobs** — inspect the job graph loaded from the `dagster-fn` user-code deployment.
- **Sensors** — the ingestion sensors that poll registered repositories for merged pull requests.
  If a repository is registered but no runs appear, check that the relevant sensor is **running**
  here; sensors can be stopped, and a stopped sensor fails silently.
- **Launchpad** — trigger a job manually with your own config, useful for testing without merging
  a PR.

The user-code deployment is a separate service (`dagster-fn` on port 3030). You do not normally
need to reach it directly, but if the UI reports that it cannot load definitions, that pod's logs
are where the Python import error will be:

```sh
kubectl logs -n "$NS" -l deployment=dagster-fn --tail=100
```


## 8. Configure a dataset and a repository

Once the backend is up, register a dataset and point a repository at it. See
[Using the API](./Using-The-API) for the general API conventions.

```sh
FN=https://<your-fqdn>
FN_USER=<the email from firstUserSecret>
FN_PASS=$(kubectl get secret first-user -n "$NS" -o jsonpath='{.data.pass}' | base64 -d)
```

### Log in

`/login` takes **form** fields, not JSON. The token it returns is used directly as a bearer token.

```sh
TOKEN=$(curl -sS -X POST "$FN/login" \
  -F "username=$FN_USER" \
  -F "password=$FN_PASS" | jq -r .token)
```

### Create a dataset

```sh
curl -sS -X POST "$FN/datasets" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "uc1_omop",
    "host": "<dataset-db-host>",
    "port": 5432,
    "username": "<dataset-db-user>",
    "password": "<dataset-db-password>",
    "schema": "public",
    "schema_write": "results",
    "type": "postgres",
    "extra_connection_args": "sslmode=prefer"
  }' | jq
```

Things worth knowing about this payload:

- **`name` is the database name**, not a display label — it is used as `database=` in the
  connection string, so the database must already exist on that host.
- **`username` and `password` are not stored in the `datasets` table.** They are written to a
  Kubernetes secret named `<host>-<name>-creds` and then dropped from the model.
- **`schema_write`**, not `write_schema`. It reaches task pods as `WRITE_SCHEMA`, while `schema`
  becomes `CDM_SCHEMA`. The schema must already exist and the dataset user needs write rights on
  it — the FN does not create it.
- **`extra_connection_args`** is appended verbatim to an ODBC connection string
  (`driver={PostgreSQL ANSI};…`), so use ODBC option syntax. `sslmode=prefer` negotiates TLS and
  falls back; use `sslmode=require` if your server enforces TLS, or `sslmode=disable` only if it
  explicitly permits plaintext.
- Only `name`, `host`, `username` and `password` are required. `type` defaults to `postgres`;
  `mssql`, `mysql`, `mariadb` and `oracle` are also supported.
- **Unrecognised keys are silently ignored** — a misspelled field returns `201` with that value
  unset. Always read the dataset back to confirm:

  ```sh
  curl -sS "$FN/datasets" -H "Authorization: Bearer $TOKEN" \
    | jq '.[] | {id, name, schema, schema_write, extra_connection_args}'
  ```

### Create a repository

```sh
DS_ID=<id from the previous step>

curl -sS -X POST "$FN/repositories" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{
    \"uri\": \"github.com/<org>/<repo>\",
    \"dataset_id\": $DS_ID,
    \"watch_dir\": \"specs/\",
    \"base_branch\": \"main\",
    \"initial_cursor\": \"2026-08-01T00:00:00Z\"
  }" | jq
```

- Only `uri` and `dataset_id` are required. `watch_dir` defaults to `""`, `base_branch` to `main`,
  `initial_cursor` to now.
- `uri` has any `http(s)://` prefix stripped and is lowercased on save, and is unique — re-posting
  the same repository returns an error rather than creating a duplicate.
- **`initial_cursor` is effectively immutable once pull requests exist.** It is the point in time
  from which merged PRs are ingested, and the model refuses to change it while any PR rows are
  attached to the repository. Set it deliberately: too early and Dagster ingests historical PRs you
  did not intend to run.
- The GitHub PAT in `github-token` must have access to this repository.

### Verify

```sh
curl -sS "$FN/repositories" -H "Authorization: Bearer $TOKEN" | jq
curl -sS "$FN/repositories/1/pull_requests" -H "Authorization: Bearer $TOKEN" | jq
```

Then merge a PR that adds a spec under `watch_dir` and watch the Dagster webserver for a run.


## 9. New backend APIs in this beta

Compared to the `main` branch, this beta adds one new resource — **`/repositories`** — which also
carries the nested pull-request endpoints. Everything else under [Using the API](./Using-The-API)
is unchanged in shape.

### Repositories

| Method | Path | Notes |
|---|---|---|
| `GET` | `/repositories` | List all repositories |
| `GET` | `/repositories/<repo_id>` | Single repository |
| `POST` | `/repositories` | Create — `uri` and `dataset_id` required |
| `PATCH` | `/repositories/<repo_id>` | Update `dataset_id`, `base_branch`, `watch_dir`, `initial_cursor` |
| `DELETE` | `/repositories/<repo_id>` | Delete — cascades to its pull requests |

Repository fields:

| Field | Required | Default | Notes |
|---|---|---|---|
| `uri` | yes | — | `http(s)://` stripped, lowercased, must be unique |
| `dataset_id` | yes | — | Must reference an existing dataset |
| `watch_dir` | no | `""` | Directory within the repo that is watched for specs |
| `base_branch` | no | `main` | Branch merges are tracked against |
| `initial_cursor` | no | now | ISO 8601. Ingestion start point; **cannot be changed once PRs exist** |

Responses also include computed `path` (the `org/repo` part of the URI), `pr_cursor` (the effective
ingestion cursor — the latest ingested merge time, or `initial_cursor` if none) and `pr_count`.

`PATCH` rejects empty strings for `base_branch` and `watch_dir` rather than clearing them.

### Pull requests

Normally written by Dagster's ingestion sensors, but exposed for testing and manual correction.

| Method | Path | Notes |
|---|---|---|
| `GET` | `/repositories/<repo_id>/pull_requests` | Paginated list, newest merge first |
| `GET` | `/repositories/<repo_id>/pull_requests/<number>` | Single PR |
| `POST` | `/repositories/pull_requests` | Create one — `repository_id` in the **body** |
| `POST` | `/repositories/<repo_id>/pull_requests/batch` | Create many — body is a JSON **array**, max 100 |
| `PATCH` | `/repositories/<repo_id>/pull_requests/<number>` | Update `status` and/or `spec` |

The list endpoint takes `page` (default `1`), `per_page` (default `20`) and an optional `status`
filter, and returns `{items, page, per_page, total}`.

Required fields when creating a PR: `number`, `title`, `raised_by`, `merged_at`,
`merge_commit_sha`, `spec`. A PR is keyed by `(repository_id, number)`. For the batch endpoint the
`repository_id` always comes from the URL — any value in the body objects is ignored — and the
whole batch is committed as one transaction, so a single bad entry rolls back all of it.

`status` must be one of:

| Status | Meaning |
|---|---|
| `UNKNOWN` | Not yet validated (default on create) |
| `IGNORED` | Does not match the repository's watch criteria |
| `INVALID` | Spec was malformed or failed validation |
| `READY` | Validated and handed to Dagster; prevents re-pickup |
| `QUEUED` | Dagster run queued |
| `STARTED` | Dagster run started |
| `SUCCESS` | Dagster run succeeded |
| `FAILURE` | Dagster run failed |
| `CANCELLED` | Dagster run cancelled |

The first four are set by the FN's own ingestion and trigger sensors; the rest are mapped from
Dagster run events. A useful debugging move is to re-run a PR by setting its status back:

```sh
curl -sS -X PATCH "$FN/repositories/1/pull_requests/42" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"status": "UNKNOWN"}' | jq
```

### Changes to existing endpoints

- **Datasets** gained `schema_write` and `extra_connection_args` (see §8). The internal model was
  reworked substantially, but the request and response shapes are otherwise compatible with `main`.


## 10. Known beta issues

| Issue | Workaround |
|---|---|
| `postgres-superuser` is not copied to the Keycloak namespace | Create it there by hand (§4) |
| `postgres-superuser` name is hardcoded, not configurable via values | Use that exact name |
| `copySecrets` values flag is ignored | None needed — copying always happens |
| Chart cannot be rendered without a live cluster (`helm template` / `--dry-run` fail) | Create the source secrets first, then install for real |
| Misspelled dataset fields are accepted silently | Read the dataset back after writing |
| No guaranteed upgrade path between beta builds | Reinstall into a clean namespace |

These are chart-hygiene problems rather than functional ones, and all are on the list to fix before
GA.


## 11. Uninstalling

Helm does not own the secrets it copies into other namespaces, so they survive `helm uninstall`.
For a genuinely clean reinstall:

```sh
helm uninstall federatednode -n "$NS"
kubectl delete namespace "$KC_NS" tasks
kubectl delete secret postgres-superuser internal-db keycloak-db-secret \
    dagster-postgresql-secret github-token first-user -n "$NS"
```

The databases on your Postgres server are **not** dropped. Drop `backend`, `dagster` and
`keycloak_db` yourself if you want a true clean slate — otherwise the init Jobs will find them
already present and reuse them, including any stale schema from an earlier beta build.


## Appendix A: example values file

A complete AKS values file for this beta, against an Azure Database for PostgreSQL Flexible Server.

Every site-specific value is marked **`REPLACE-ME`** or uses an `example.org` hostname — search for
both and substitute your own before deploying. Nothing here is a real credential; the secrets
themselves are created separately (§4) and only referenced by name.

```yaml
pullPolicy: Always
create_db_deployment: false
local_development: false
smoketests: false
taskReview: false
cleanupTime: 3
on_aks: true
host: &host fn.example.org
copySecrets: true
default_image_tag: &tag 1.18.0-v5fbfa2
alpine_image: &alpine_image ghcr.io/aridhia-open-source/alpine:1.18.0-v5fbfa2
dagsterHome: /opt/dagster/home

db:
  enforceSSL: false
  host: &dbHost REPLACE-ME.postgres.database.azure.com
  name: federated_node_db
  port: 5432
  secret:
    key: password
    name: internal-db
  user: &dbUser REPLACE-ME-db-admin
  superuser: *dbUser

backend:
  image: ghcr.io/aridhia-open-source/federated_node_run
  tag: *tag
  replicas: 1
  db:
    name: backend
    user: *dbUser
    secret:
      name: internal-db
      key: password

storage:
  capacity: 10Gi
  azure:
    secretName: azure-storage
    shareName: files
  
global:
  host: *host
  delivery_url: fn-delivery.example.org
  postgresqlSecretName: dagster-postgresql-secret
  dagsterHome: /opt/dagster/home

tls:
  secretName: tls

cert-manager:
  enabled: true

certs:
  azure:
    configmap: azure-config
    secretName: azure-config

integrations:
  domains:
  - self

outboundMode: false

fn-task-controller:
  controller:
    tag:
  storage:
    size: 100Mi
    local:
      path: /data/controller

  idp:
    github: null

  delivery:
    other:
      url: fn-delivery.example.org
      auth_type: AzCopy

gatewayApi:
  installCRD: true

firstUserSecret:
  name: first-user
  passKey: pass
  firstName: REPLACE-ME
  lastName: REPLACE-ME
  email: REPLACE-ME@example.org

traefik:
  enabled: true
  providers:
    kubernetesIngress:
      enabled: false

### Dagster Internal Config
fnDagster:
  artifactMountPath: /mnt/dagster/artifacts
  artifactsPvcName: artifacts-pvc
  createDB: true
  gh:
    delivery_repo: https://github.com/REPLACE-ME-org/REPLACE-ME-repo
    resultsDir: "mgmt/results"
  db:
    host: *dbHost
    user: *dbUser
    name: dagster
    secret:
      key: postgresql-password
      name: dagster-postgresql-secret


### Dagster Subchart Config
dagster:
  enabled: true

  generatePostgresqlPasswordSecret: false

  postgresql:
    enabled: false
    postgresqlHost: *dbHost
    postgresqlUsername: *dbUser
    postgresqlDatabase: dagster

  runLauncher:
    type: K8sRunLauncher
    config:
      k8sRunLauncher:
        # Change with caution! If you're using a fixed tag for pipeline run images, changing the
        # image pull policy to anything other than "Always" will use a cached/stale image, which is
        # almost certainly not what you want.
        imagePullPolicy: "Always"
        # The run launcher can be deployed with a fixed image (no user code included)
        image:
          repository: ghcr.io/aridhia-open-source/dagster_fn
          tag: *tag
          pullPolicy: "Always"

        envConfigMaps:
          - name: dagster-env-config

        envSecrets:
          - name: github-token
          - name: dagster-keycloak-creds

        # Add volumes and volume mounts for artifacts-pvc
        volumes:
          - name: artifacts-pvc
            persistentVolumeClaim:
              claimName: artifacts-pvc
        volumeMounts:
          - name: artifacts-pvc
            mountPath: /mnt/dagster/artifacts

  dagsterDaemon:
    extraPrependedInitContainers:
      - name: wait-for-db
        image: *alpine_image
        imagePullPolicy: Always
        command:
          - sh
          - -c
          - |
            until pg_isready -h $DAGSTER_PG_HOST -p 5432; do
              echo "waiting for postgres..."
              sleep 2
            done
        env:
          - name: DAGSTER_PG_HOST
            valueFrom:
              configMapKeyRef:
                name: dagster-env-config
                key: DAGSTER_PG_HOST

  dagsterWebserver:
    extraPrependedInitContainers:
      - name: wait-for-db
        image: *alpine_image
        imagePullPolicy: Always
        command:
          - sh
          - -c
          - |
            until pg_isready -h $DAGSTER_PG_HOST -p 5432; do
              echo "waiting for postgres..."
              sleep 2
            done
        env:
          - name: DAGSTER_PG_HOST
            valueFrom:
              configMapKeyRef:
                name: dagster-env-config
                key: DAGSTER_PG_HOST

  dagster-user-deployments:
    # Creates a workspace file with the gRPC servers hosting your user code.
    enabled: true
    # If you plan on deploying user code in a separate Helm release, set this to false.
    enableSubchart: true

    # Specify secrets to run user code server containers based on images in private registries. See:
    # https://kubernetes.io/docs/concepts/containers/images/#referring-to-an-imagepullsecrets-on-a-pod
    imagePullSecrets: []

    # List of unique deployments
    deployments:
      - name: "dagster-fn"
        port: 3030
        image:
          repository: ghcr.io/aridhia-open-source/dagster_fn
          tag: *tag

          # Change with caution! If you're using a fixed tag for pipeline run images, changing the
          # image pull policy to anything other than "Always" will use a cached/stale image, which is
          # almost certainly not what you want.
          pullPolicy: "Always"

        envConfigMaps:
          - name: dagster-env-config

        envSecrets:
          - name: github-token
          - name: dagster-keycloak-creds

        # Arguments to `dagster api grpc`.
        # Ex: "dagster api grpc -m dagster_test.test_project.test_jobs.repo -a define_demo_execution_repo"
        # would translate to:
        dagsterApiGrpcArgs:
          - "-m"
          - "app.definitions"

        initContainers:
          - name: wait-for-db
            image: *alpine_image
            imagePullPolicy: Always
            command:
              - sh
              - -c
              - |
                until pg_isready -h $DAGSTER_PG_HOST -p 5432; do
                  echo "waiting for postgres..."
                  sleep 2
                done
            env:
              - name: DAGSTER_PG_HOST
                valueFrom:
                  configMapKeyRef:
                    name: dagster-env-config
                    key: DAGSTER_PG_HOST

keycloak:
  tag: *tag
  db:
    name: keycloak_db
    user: *dbUser
    secret:
      name: keycloak-db-secret
      key: password
    initializer:
      image: ghcr.io/aridhia-open-source/kc-init-fn
      tag: *tag
```

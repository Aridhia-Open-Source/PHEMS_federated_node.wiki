## Outbound connection only mode

If there is the need of running the Federated Node in outbound connection only mode, the Federated Node Task Controller (FNTC) should be installed.

What the FNTC does is relying on GitHub to trigger tasks, linking the FN and GitHub identities together, and shipping the results back to a repository of a user choice. More details in the wiki linked above.

### From version >= 1.0.0
The Task controller comes bundled in with the Federated Node helm chart. To deploy it, set `outboundMode` to true in the values file to enable it.

Additional configuration for it can be provided under the `fn-task-controller` field in the values file. An example would look like: 
```yaml
outboundMode: true
fn-task-controller:
  controller:
    vol_path: /data/controller

  storage:
    size: 100Mi
    local:
      path: /data/controller

  idp:
    github:
      secret_name: github-app
      secret_key: GH_SECRET
      clientid_key: GH_CLIENT_ID
      orgAndRepo: Aridhia-Open-Source/Federated-Node-Example-App
  delivery:
    github:
      repository: Aridhia-Open-Source/Federated-Node-Example-App
```
For more details about the Federated Node Task Controller configuration, see its [wiki page](https://github.com/Aridhia-Open-Source/federated-node-task-controller/wiki/How-to-deploy#deploy)

## From version < 1.0.0
Has to be installed separately.

Please find more information in its [wiki page](https://github.com/Aridhia-Open-Source/federated-node-task-controller/wiki)

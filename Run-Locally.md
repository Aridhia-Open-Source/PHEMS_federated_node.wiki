# Run locally
microk8s is required.
```sh
./scripts/run_local.sh
```

Open the nginx port with
```sh
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 443
```
or the backend directly
```sh
NAMESPACE=$(helm list -A -o json | jq -r '.[] | select(.name=="federatednode") | .namespace')
kubectl port-forward -n $NAMESPACE svc/backend 5000
```
Also add the custom host url to the hosts list
On Windows: `C:\WINDOWS\System32\drivers\etc\hosts`
On WSL/Linux: `/etc/hosts`
```
127.0.0.1 host-url
```
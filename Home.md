# Federated Node - Documentation

This documentation covers deploying, configuring, testing, and using the PHEMS Federated Node (FN).

## What is the Federated Node?

The Federated Node lets researchers run analytical tasks against sensitive datasets **without the data ever leaving your institution**. Analytics code (packaged as a Docker container) is sent to the data - not the other way around. Results are returned to the researcher after running locally inside your cluster.

It is built on the [ICODA Common API](https://github.com/federated-data-sharing/common-api) standard and deploys as a Helm chart onto a Kubernetes cluster.

Core components bundled in the chart:

- **Flask/Python backend** — the FN API
- **Keycloak** — authentication and role-based access control
- **Traefik** — reverse proxy and ingress (recommended for production)
- **PostgreSQL** — FN metadata (users, datasets, tasks, audit logs) — you provide this externally

---

## Quick orientation

**"I just want to deploy and verify it works"**
→ [Prerequisites](./Prerequisites) → your platform deploy guide → [Post-Deploy Testing](./Post-Deploy-Testing)

**"I'm joining an existing federated network and have been told to use the Task Controller"**
→ The network operator has standardised on outbound mode for all member institutions. Start at [Task Controller Overview](https://github.com/Aridhia-Open-Source/federated-node-task-controller/wiki) after completing your deployment.

**"My institution can't accept inbound connections from outside"**
→ Same answer — the Task Controller handles this. Start at [Task Controller Overview](https://github.com/Aridhia-Open-Source/federated-node-task-controller/wiki).

**"I'm building an analytics container — what environment variables will I receive?"**
→ [Analytics Container Development](./Analytics-Container-Development)

**"How do I give a researcher access to run tasks?"**
→ [User Roles](./User-Roles) then [Using the API](./Using-The-API) (dataset permissions section)

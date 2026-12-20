# ESDH Drift Lab

A hands-on operations lab: running a case and document management system (ESDH) on Kubernetes
for several customers, the way an operations team in the public sector would.

## What it covers

- A local Kubernetes cluster (kind) with the HAProxy ingress controller
- Alfresco Community Edition, installed with Helm, one namespace per customer
- Ordering a new customer with one script
- Fault tests and a daily health check
- Patching as a planned change: backup, restore test, upgrade and rollback
- TLS certificates: manual rotation and automatic renewal with cert-manager

## Layout

| Folder | Contents |
|---|---|
| platform/ | The kind cluster and the HAProxy ingress controller settings |
| customers/ | One folder per customer with its Helm values |
| scripts/ | One script per step |
| tests/ | Measurement and test scripts |

## Rules

- Every command targets the kind-esdh context only.
- Passwords live in Kubernetes Secrets, never in Git.
- Chart and image versions are pinned.
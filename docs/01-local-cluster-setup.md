# Local Kubernetes Cluster Setup with Kind

## Overview

This document explains how to create a local Kubernetes cluster using Kind.

The purpose of this environment is to provide a local Kubernetes playground for deploying and testing the Django application.

Kind runs Kubernetes nodes as Docker containers, which makes it lightweight and suitable for local development.

---

## Requirements

Make sure the following tools are installed:

- Docker
- kubectl
- Kind

Verify the installation:

```bash
docker version
kubectl version --client
kind version
````

---

## Cluster Configuration

The Kubernetes cluster configuration is defined in:

```text
kind-config.yml
```

Configuration:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4

name: django-stack

nodes:
  - role: control-plane
  - role: worker
  - role: worker
```

The cluster contains:

| Node                          | Role          |
| ----------------------------- | ------------- |
| django-stack-control-plane | Control Plane |
| django-stack-worker        | Worker Node   |
| django-stack-worker2       | Worker Node   |

This configuration allows testing Kubernetes features such as:

* Pod scheduling
* Deployments
* Services
* Replica management
* Multi-node workloads

---

## Create Kubernetes Cluster

Create the cluster using Kind:

```bash
kind create cluster --config kind-config.yml
```

Kind will create Kubernetes nodes as Docker containers and automatically configure the kubectl context.

---

## Verify Cluster Status

Check cluster information:

```bash
kubectl cluster-info
```

Check node status:

```bash
kubectl get nodes
```

Expected output:

```text
NAME                          STATUS   ROLE
django-stack-control-plane Ready    control-plane
django-stack-worker        Ready    <none>
django-stack-worker2      Ready    <none>
```

---

## Access Kubernetes Context

Check the current Kubernetes context:

```bash
kubectl config current-context
```

Expected:

```text
kind-django-stack
```

---

## Delete Cluster

To remove the local Kubernetes cluster:

```bash
kind delete cluster --name django-stack
```

---

## Next Steps

After creating the Kubernetes environment, the next steps are:

1. Build the Django Docker image
2. Create Kubernetes manifests
3. Deploy the Django application
4. Configure Services and Ingress
5. Add Monitoring and Observability
6. Implement CI/CD pipeline
```
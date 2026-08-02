# Kubernetes Refactoring

## Overview

This phase focuses on improving the Kubernetes project structure and following common Kubernetes best practices.

The main goals:

- Improve resource organization
- Add Kubernetes recommended labels
- Introduce Kustomize
- Improve secret management


---

## Resource Management

Kubernetes resources can define CPU and memory requirements for containers.

The Django application uses:

- CPU requests
- Memory requests
- CPU limits
- Memory limits


Example:

```yaml
resources:
  requests:
    cpu: 100m
    memory: 128Mi

  limits:
    cpu: 500m
    memory: 512Mi
````

### Requests

Requests define the minimum resources required by a container.

Kubernetes uses this information when scheduling Pods.

### Limits

Limits define the maximum resources a container can consume.

---

## Kubernetes Labels

Labels are key-value pairs attached to Kubernetes resources.

They help with:

* Resource organization
* Filtering
* Monitoring
* Automation

This project uses Kubernetes recommended labels:

```yaml
app.kubernetes.io/name
app.kubernetes.io/component
app.kubernetes.io/part-of
app.kubernetes.io/managed-by
```

Example:

```yaml
labels:
  app.kubernetes.io/name: django
  app.kubernetes.io/component: backend
  app.kubernetes.io/part-of: django-k8s-stack
```

---

## Kustomize

Kustomize is used to manage Kubernetes configurations without duplicating YAML files.

Project structure:

```
k8s/
├── base/
│
└── overlays/
    └── local/
```

### Base

The base directory contains common Kubernetes resources shared between environments.

### Overlays

Overlays allow environment-specific customization.

Currently the project contains:

```
overlays/local
```

Deployment example:

```bash
kubectl apply -k k8s/overlays/local
```

---

## Secret Management

Sensitive information should not be stored directly in Git repositories.

The project uses:

```
secret.example.yml
```

as a template.

The real secret file:

```
secret.yml
```

is excluded from version control.

Example:

```yaml
stringData:
  DJANGO_SECRET_KEY: <replace-me>
  POSTGRES_PASSWORD: <replace-me>
```

This approach prevents accidentally committing sensitive information.

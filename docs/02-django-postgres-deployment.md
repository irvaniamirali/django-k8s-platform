# Django and PostgreSQL Deployment on Kubernetes

## Overview

This document explains how to deploy the Django application and PostgreSQL database on the local Kubernetes cluster.

The deployment includes:

- Django application deployment
- PostgreSQL database deployment
- Kubernetes Services for internal communication
- ConfigMap for application configuration
- Secret for sensitive data
- PersistentVolumeClaim for database storage

---

## Architecture

The application consists of two main components:

| Component | Kubernetes Resource | Purpose |
|---|---|---|
| Django | Deployment | Runs the web application |
| PostgreSQL | Deployment | Provides database service |
| Django Service | ClusterIP | Internal access to Django |
| PostgreSQL Service | ClusterIP | Internal database communication |
| PersistentVolumeClaim | PVC | Persistent database storage |
| ConfigMap | Configuration | Stores non-sensitive settings |
| Secret | Credentials | Stores sensitive values |

---

## Kubernetes Resources

The Kubernetes manifests are located in:

```text
k8s/
├── deployment.yml
├── service.yml
├── postgres-deployment.yml
├── postgres-service.yml
├── postgres-pvc.yml
├── configmap.yml
└── secret.yml
````

---

## Configuration Management

Application configuration is managed using ConfigMap.

Example:

```yaml
POSTGRES_DB: django
POSTGRES_USER: django
POSTGRES_HOST: postgres
POSTGRES_PORT: "5432"
```

Sensitive values such as database passwords and Django secret keys are stored using Kubernetes Secrets.

---

## Database Deployment

PostgreSQL is deployed as a Kubernetes Deployment.

The database uses a PersistentVolumeClaim to store data outside the container lifecycle.

Example:

```yaml
volumeMounts:
  - mountPath: /var/lib/postgresql/data
    name: postgres-storage
```

This allows database data to persist even if the PostgreSQL pod is recreated.

---

## Local Docker Images with Kind

The Django image is built locally:

```bash
docker build -t django-k8s:v1 -f docker/Dockerfile .
```

Since Kind runs Kubernetes nodes as Docker containers, local images are not automatically available inside the cluster.

The image must be loaded into the Kind cluster:

```bash
kind load docker-image django-k8s:v2 --name django-k8s-stack
```

After loading the image, Kubernetes can start the Django pod successfully.

---

## Deploy Application

Apply Kubernetes resources:

```bash
kubectl apply -f k8s/configmap.yml
kubectl apply -f k8s/secret.yml

kubectl apply -f k8s/postgres-pvc.yml
kubectl apply -f k8s/postgres-deployment.yml
kubectl apply -f k8s/postgres-service.yml

kubectl apply -f k8s/deployment.yml
kubectl apply -f k8s/service.yml
```

---

## Verify Deployment

Check running pods:

```bash
kubectl get pods
```

Expected result:

```text
NAME                       READY   STATUS
django-xxxxx               1/1     Running
postgres-xxxxx             1/1     Running
```

Check services:

```bash
kubectl get services
```

Check persistent volumes:

```bash
kubectl get pvc
```

Expected:

```text
NAME            STATUS
postgres-pvc    Bound
```

---

## Database Migration

After Django and PostgreSQL are running, execute migrations:

```bash
kubectl exec -it <django-pod-name> -- bash
```

Inside the container:

```bash
python manage.py migrate
```

Successful migration confirms that Django can communicate with PostgreSQL.

---

## Troubleshooting

### ErrImageNeverPull

If the Django pod shows:

```text
ErrImageNeverPull
```

it means Kubernetes cannot find the local image.

Solution:

```bash
kind load docker-image django-k8s:v2 --name django-k8s-stack
```

Then restart the pod:

```bash
kubectl delete pod -l app=django
```

---

## Next Steps

The next improvements are:

1. Add Kubernetes health checks
2. Add resource requests and limits
3. Expose Django using Ingress
4. Add database migration Job
5. Introduce Kustomize for environment management
6. Add CI/CD pipeline

```

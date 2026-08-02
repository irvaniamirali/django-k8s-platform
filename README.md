# Django Kubernetes Platform

A production-oriented Django application demonstrating how to deploy a containerized web application on Kubernetes using industry-standard practices.

This project is designed as a learning and portfolio project for DevOps and Platform Engineering, focusing on Kubernetes fundamentals, containerization, configuration management, and production-oriented deployment patterns.

---

## Features

* Django application containerized with Docker
* Kubernetes Deployment and Service manifests
* PostgreSQL database deployment
* Persistent storage using PersistentVolumeClaim (PVC)
* Configuration management using ConfigMap
* Secret management using Kubernetes Secret
* Kubernetes health checks (liveness and readiness probes)
* Container resource management (CPU and memory requests/limits)
* Kubernetes recommended labels
* Kustomize-based deployment structure
* Environment-oriented Kubernetes configuration

---

## Technology Stack

| Category         | Technology                  |
| ---------------- | --------------------------- |
| Language         | Python 3.13                 |
| Framework        | Django 6                    |
| Containerization | Docker                      |
| Orchestration    | Kubernetes                  |
| Database         | PostgreSQL                  |
| Local Cluster    | Kind                        |
| Configuration    | Kustomize                   |

---

## Project Structure

```text
.
├── docker/
│   └── Dockerfile
├── k8s/
│   ├── base/
│   │   ├── configmap.yml
│   │   ├── django-deployment.yml
│   │   ├── django-service.yml
│   │   ├── namespace.yml
│   │   ├── postgres-deployment.yml
│   │   ├── postgres-pvc.yml
│   │   ├── postgres-service.yml
│   │   ├── secret.example.yml
│   │   └── kustomization.yml
│   │
│   └── overlays/
│       └── local/
│           └── kustomization.yml
│
├── docs/
├── src/
├── templates/
├── requirements.txt
└── README.md
````

---

## Architecture

```text
                    +----------------------+
                    |      Kubernetes      |
                    |   django-stack NS    |
                    +----------+-----------+
                               |
                 +-------------+-------------+
                 |                           |
      +----------v---------+       +---------v----------+
      |     Django Pod     |       |   PostgreSQL Pod   |
      +----------+---------+       +----------+---------+
                 |                            |
          Django Service              PostgreSQL Service
                                              |
                                   Persistent Volume Claim
```

---

## Getting Started

### Clone the repository

```bash
git clone https://github.com/irvaniamirali/django-k8s-stack.git
cd django-k8s-stack
```

---

## Create Kind Cluster

```bash
kind create cluster --config kind-config.yml
```

---

## Build Docker Image

```bash
docker build -t django-k8s:v3 -f docker/Dockerfile .
```

---

## Load Image into Kind

```bash
kind load docker-image django-k8s:v3 --name django-k8s-stack
```

---

## Deploy Application

This project uses Kustomize for Kubernetes configuration management.

Deploy local environment:

```bash
kubectl apply -k k8s/overlays/local
```

---

## Verify Deployment

Check running resources:

```bash
kubectl get all -n django-stack
```

Check Pod status:

```bash
kubectl get pods -n django-stack
```

---

## Configuration

Application configuration is managed using Kubernetes ConfigMaps and Secrets.

Managed configuration includes:

* Django debug settings
* Allowed hosts
* PostgreSQL connection settings
* Database credentials
* Django secret key

Sensitive values are not stored directly in Git.

A template file is provided:

```text
secret.example.yml
```

---

## Kubernetes Practices Implemented

### Health Checks

The Django application uses:

* Readiness Probe
* Liveness Probe

These checks help Kubernetes determine:

* When the application can receive traffic
* Whether the container needs to be restarted

---

### Resource Management

Containers define:

* CPU requests
* Memory requests
* CPU limits
* Memory limits

This allows Kubernetes to schedule workloads more reliably.

---

### Kustomize

The Kubernetes configuration is organized using Kustomize:

```text
k8s/
├── base/
└── overlays/
    └── local/
```

The base directory contains shared resources, while overlays allow environment-specific customization.

---

## Documentation

Project documentation is organized by milestones:

* [Local Cluster Setup](docs/01-local-cluster-setup.md)
* [Django and PostgreSQL Deployment](docs/02-django-postgres-deployment.md)
* [Health Checks](docs/03-health-checks.md)
* [Kubernetes Refactoring](docs/04-kubernetes-refactoring.md)

---

## Project Goals

This repository was created to practice and demonstrate:

* Docker image creation
* Kubernetes resource management
* Configuration management
* Stateful application deployment
* Kubernetes networking
* Infrastructure as Code principles
* Production-oriented deployment practices

---

## Roadmap

Planned improvements include:

* Ingress Controller
* GitHub Actions CI/CD
* Helm Chart
* Horizontal Pod Autoscaler (HPA)
* Prometheus & Grafana
* Loki Logging
* Argo CD
* Production-grade deployment pipeline

---

## License

This project is licensed under the MIT License.

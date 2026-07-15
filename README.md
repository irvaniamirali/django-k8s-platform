# Django Kubernetes Platform

A production-oriented Django application demonstrating how to deploy a containerized web application on Kubernetes using industry-standard practices.

The project is designed as a learning and portfolio project for DevOps and Platform Engineering, focusing on Kubernetes fundamentals, containerization, and application deployment.

---

## Features

* Django application containerized with Docker
* Kubernetes Deployment and Service manifests
* Configuration management using ConfigMap
* Secret management using Kubernetes Secret
* PostgreSQL deployment for database services
* Persistent Volume Claim (PVC) for database persistence
* Environment-based application configuration
* Production-ready project structure

---

## Technology Stack

| Category         | Technology                  |
| ---------------- | --------------------------- |
| Language         | Python 3.13                 |
| Framework        | Django 6                    |
| Containerization | Docker                      |
| Orchestration    | Kubernetes                  |
| Database         | PostgreSQL                  |
| Platform         | Kind (Kubernetes in Docker) |

---

## Project Structure

```text
.
├── docker/
│   └── Dockerfile
├── k8s/
│   ├── configmap.yml
│   ├── deployment.yml
│   ├── postgres-deployment.yml
│   ├── postgres-pvc.yml
│   ├── postgres-service.yml
│   ├── secret.yml
│   └── service.yml
├── src/
├── templates/
├── requirements.txt
├── manage.py
└── README.md
```

---

## Architecture

```text
                    +----------------------+
                    |      Kubernetes      |
                    +----------+-----------+
                               |
                 +-------------+-------------+
                 |                           |
      +----------v---------+       +---------v----------+
      |     Django Pod     |       |   PostgreSQL Pod   |
      +----------+---------+       +----------+---------+
                 |                            |
                 |                            |
          Django Service              PostgreSQL Service
                 |                            |
                 +-------------+--------------+
                               |
                    Persistent Volume Claim
```

---

## Getting Started

### Clone the repository

```bash
git clone https://github.com/irvaniamirali/django-k8s-platform.git
cd django-k8s-platform
```

### Build the Docker image

```bash
docker build -t django-k8s:v1 -f docker/Dockerfile .
```

### Create a Kind cluster

```bash
kind create cluster --name django-k8s
```

### Load the image into Kind

```bash
kind load docker-image django-k8s:v1 --name django-k8s
```

### Deploy the application

```bash
kubectl apply -f k8s/
```

---

## Configuration

Application configuration is managed through Kubernetes ConfigMaps and Secrets.

Configuration values include:

* Django Secret Key
* Debug mode
* Allowed Hosts
* PostgreSQL connection settings

---

## Project Goals

This repository was created to practice and demonstrate:

* Docker image creation
* Kubernetes resource management
* Application configuration with ConfigMaps and Secrets
* Stateful application deployment
* Infrastructure as Code principles
* Production-oriented deployment practices

---

## Roadmap

Planned improvements include:

* Ingress Controller
* GitHub Actions CI
* Helm Chart
* Horizontal Pod Autoscaler (HPA)
* Prometheus & Grafana
* Loki Logging
* Argo CD
* Production-grade deployment pipeline

---

## License

This project is licensed under the MIT License.


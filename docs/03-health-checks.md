# Kubernetes Health Checks

## Overview

Health checks allow Kubernetes to monitor the state of an application and take automated actions when necessary.

This project uses both readiness and liveness probes to improve application reliability and availability.

---

## Readiness Probe

A readiness probe determines whether the application is ready to receive traffic.

If the readiness probe fails:

- The Pod continues running.
- Kubernetes removes the Pod from the Service endpoints.
- No new requests are routed to the Pod until it becomes ready again.

Configuration:

```yaml
readinessProbe:
  httpGet:
    path: /healthz/
    port: 8000
  initialDelaySeconds: 5
  periodSeconds: 5
  timeoutSeconds: 2
  failureThreshold: 3
```

---

## Liveness Probe

A liveness probe determines whether the application is still functioning correctly.

If the liveness probe fails repeatedly:

- Kubernetes restarts the container automatically.

Configuration:

```yaml
livenessProbe:
  httpGet:
    path: /healthz/
    port: 8000
  initialDelaySeconds: 20
  periodSeconds: 10
  timeoutSeconds: 2
  failureThreshold: 3
```

---

## Health Endpoint

The application exposes a dedicated endpoint:

```text
GET /healthz/
```

Response:

```json
{
  "status": "healthy"
}
```

The endpoint returns HTTP 200 when the application is healthy.

---

## Verification

Apply the updated deployment:

```bash
kubectl apply -f k8s/deployment.yml
```

Check Pod status:

```bash
kubectl get pods
```

Inspect probe events:

```bash
kubectl describe pod <django-pod-name>
```

Successful probes appear in the Pod events section.

---

## Why Health Checks Matter

Health checks improve the reliability of Kubernetes workloads by:

- Preventing traffic from reaching unready Pods.
- Automatically recovering unhealthy containers.
- Reducing manual intervention during failures.
- Improving application availability.

---

## Next Steps

The next improvement is to define CPU and memory requests and limits for the Django container.

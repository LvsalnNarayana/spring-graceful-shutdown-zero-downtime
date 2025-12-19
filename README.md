
# Spring-Graceful-Shutdown-Zero-Downtime

## Overview

This project is a **multi-microservice demonstration** of **graceful shutdown** and **zero-downtime deployment** strategies in **Spring Boot 3.x**. It showcases how to properly handle application termination to prevent request loss during rolling updates, scaling events, or planned deployments — a critical requirement in cloud-native environments.

The focus is on **production best practices**: shutdown hooks, in-flight request draining, lifecycle management, and Kubernetes-compatible signals.

## Real-World Scenario (Simulated)

In cloud deployments like **Kubernetes** or cloud platforms (AWS ECS, Google Cloud Run):
- Rolling updates replace pods/instances gradually.
- If a service shuts down immediately on SIGTERM, in-flight requests are dropped.
- Long-running requests (e.g., report generation, payments) must complete or be handed off.
- Zero-downtime requires coordination between load balancer, container runtime, and application.

We simulate an order processing system where services handle long-running requests (simulated delays) and demonstrate how graceful shutdown ensures no requests are lost during pod termination.

## Microservices Involved

| Service                | Responsibility                                                                 | Port  |
|------------------------|--------------------------------------------------------------------------------|-------|
| **eureka-server**      | Service discovery (Netflix Eureka)                                             | 8761  |
| **order-service**      | Entry point: accepts orders, simulates long-running processing                 | 8081  |
| **inventory-service**  | Called by order-service, simulates external blocking call                      | 8082  |
| **payment-service**    | Final step: simulates payment processing with delay                            | 8083  |

All services implement graceful shutdown with configurable delays.

## Tech Stack

- Spring Boot 3.x
- Spring Lifecycle / SmartLifecycle
- Spring Boot Actuator (shutdown endpoint optional)
- Tomcat/Netty with graceful shutdown configuration
- Spring Cloud Netflix Eureka (deregistration on shutdown)
- WebClient (for inter-service calls)
- Micrometer + Actuator (request metrics)
- Lombok
- Maven (multi-module)
- Docker & Docker Compose
- Kubernetes manifests (for real zero-downtime demo)

## Docker Containers

```yaml
services:
  eureka-server:
    build: ./eureka-server
    ports:
      - "8761:8761"

  order-service:
    build: ./order-service
    depends_on:
      - eureka-server
    ports:
      - "8081:8081"

  inventory-service:
    build: ./inventory-service
    depends_on:
      - eureka-server
    ports:
      - "8082:8082"

  payment-service:
    build: ./payment-service
    depends_on:
      - eureka-server
    ports:
      - "8083:8083"
```

Run with: `docker-compose up --build`

## Graceful Shutdown Strategies

| Feature                        | Implementation Details                                                  |
|--------------------------------|-------------------------------------------------------------------------|
| **SIGTERM Handling**           | `@PreDestroy` + `SmartLifecycle` to stop accepting new requests        |
| **In-flight Request Draining** | Configurable shutdown timeout (e.g., 30s) to complete ongoing work     |
| **Eureka Deregistration**      | Graceful deregistration with delay                                     |
| **Tomcat Graceful Shutdown**   | `server.shutdown=graceful` + `spring.lifecycle.timeout-per-shutdown-phase=30s` |
| **Pre-stop Hook Simulation**   | Kubernetes `lifecycle.preStop` exec delay (demo script)                |
| **Long-running Request**       | Simulated 20s order processing to test draining                        |

## Key Features

- Configurable graceful shutdown timeout
- Prevents new requests during shutdown
- Completes in-flight requests before termination
- Eureka graceful deregistration
- Kubernetes-ready manifests with preStop hook
- Metrics for in-flight requests
- Load testing script to verify zero dropped requests
- Comparison: abrupt vs graceful shutdown

## Expected Endpoints

### Order Service (`http://localhost:8081`)

| Method | Endpoint                  | Description                                      |
|--------|---------------------------|--------------------------------------------------|
| POST   | `/api/orders`             | Place order (simulates 20s processing)           |
| GET    | `/api/orders/long-running`| Endpoint with configurable delay                 |

### Actuator (All services)

| Endpoint                          | Description                                      |
|-----------------------------------|--------------------------------------------------|
| GET `/actuator/health`            | Shows readiness (DOWN during shutdown)           |
| GET `/actuator/info`              | Shutdown status info                             |
| POST `/actuator/shutdown`         | Optional manual shutdown (disabled in prod)      |

## Architecture Overview

```
Load Balancer / Kubernetes Service
   ↓
Order Service → accepts requests
   ↓ (during shutdown)
Stop accepting → drain in-flight → deregister from Eureka → terminate
   ↓
Inventory / Payment Services (same pattern)
```

**Shutdown Flow**:
1. SIGTERM received (from Docker/K8s)
2. `spring.lifecycle.timeout-per-shutdown-phase` starts
3. Stop accepting new requests (Tomcat queue rejects)
4. Complete in-flight requests
5. Deregister from Eureka
6. Close connections → exit

## How to Run

1. Clone repository
2. Start Docker: `docker-compose up --build`
3. Access Eureka: `http://localhost:8761`
4. Send long-running order: POST `/api/orders`
5. While processing → stop service (`docker stop` or K8s delete pod)
6. Observe: request completes, no loss
7. Compare with abrupt kill (`docker kill`) → request dropped

## Kubernetes Zero-Downtime Demo

Provided `k8s/` manifests:
- Deployment with `terminationGracePeriodSeconds: 40`
- `lifecycle.preStop` sleep 35s
- RollingUpdate strategy

Deploy → trigger rollout → no request loss

## Testing Zero-Downtime

1. Start long-running request (20s)
2. Trigger shutdown → request completes successfully
3. Multiple concurrent requests → all finish
4. Check logs → "Graceful shutdown complete"
5. Eureka → instance removed only after timeout
6. Abrupt kill → request interrupted (comparison)

## Skills Demonstrated

- Spring Boot graceful shutdown configuration
- Handling SIGTERM in containerized environments
- In-flight request draining
- Kubernetes lifecycle integration (preStop)
- Zero-downtime deployment patterns
- Service discovery graceful deregistration
- Production operational best practices

## Future Extensions

- Blue-green or canary deployments
- Integration with Istio/Envoy traffic shifting
- Distributed tracing during shutdown
- Custom readiness probes
- Graceful shutdown with WebFlux
- Chaos engineering tests (Chaos Mesh)


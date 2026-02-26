# vdc-backup-jobs

A reliability-focused Go microservice modeling cloud-native backup job orchestration.

This project demonstrates production-grade backend patterns including:

- Structured logging (zap)
- Graceful shutdown with context propagation
- Readiness and liveness health probes
- Postgres connectivity via pgx
- Containerized deployment (Docker)
- Clean project structure aligned with Go best practices

The service is intentionally designed to mirror patterns used in scalable SaaS platforms, particularly in reliability-sensitive domains such as data protection and backup orchestration.

---

## 🚀 Architecture Overview


The system is structured to separate:

- Infrastructure concerns
- Application lifecycle management
- HTTP transport
- Persistence layer
- Observability

---

## 🧠 Reliability Patterns Implemented

- Graceful HTTP shutdown with timeout
- Context-aware database connectivity
- Structured logging with correlation-ready request IDs
- Health and readiness endpoints for container orchestration
- Clean dependency injection without frameworks

---

## 🛠 Running Locally

### Using Docker

```bash
make up

curl localhost:8080/healthz
curl localhost:8080/readyz
curl localhost:8080/v1/ping
# gx-infra Developer Guidelines

## Responsibility

Docker Compose local infrastructure only. No application business implementation.

## Project Structure

```text
docker-compose.yml
.env.example
prometheus/
tempo/
grafana/
Dockerfiles or build contexts for application repositories
```

## Coding and Configuration Style

- Explicit service names and image tags.
- One responsibility per service.
- YAML keys use lowercase snake or Compose standard conventions consistently.
- Use named volumes for persistent state.
- Use one application network unless isolation is explicitly required.
- Publish only frontend and Gateway ports by default.
- Commit `.env.example`; never commit `.env` or secrets.

## Runtime and Health

- Frontend: 5173 and `/` readiness.
- Gateway: 8080 and `/actuator/health`.
- Backend: 8081, `/actuator/health/liveness`, and `/actuator/health/readiness`.
- Define health checks and startup dependencies.

## Observability

- Micrometer metrics from Spring services.
- OpenTelemetry OTLP/HTTP to port 4318.
- Prometheus storage.
- Tempo trace storage.
- Grafana visualization.

Infrastructure logs must preserve the application's `request-id`, `trace-id`, `span-id`, `service`, container name, and health state. Never log environment secrets or full credential values.

Log-level guidance:

- `ERROR`: container crash, health failure, exporter failure, missing required configuration.
- `WARN`: retry, slow startup, degraded dependency, missing optional configuration.
- `INFO`: container lifecycle, health transition, topology startup/completion.
- `DEBUG`: Compose resolution, network routing, exporter connection diagnostics.

## POC Override

- POC Java runtime may use Java 17.
- POC container base may use `pocimg-base-java:17-jre-curl`.
- Java 21.0.8 remains the approved project constraint and POC substitutions require explicit architecture approval.

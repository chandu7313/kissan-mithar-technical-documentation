# Deployment Architecture

## Overview

The whole platform is deployed to **AWS Lambda as container images**, defined in a single **AWS SAM** template and released through **GitHub Actions**. AWS Lambda Web Adapter runs the unmodified Express and FastAPI servers inside Lambda, so the same image works in Docker Compose locally and in AWS.

![Deployment architecture](../architecture/deployment-architecture.png)

## Runtime topology

| Resource | Type | Notes |
| --- | --- | --- |
| Public API | API Gateway HTTP API | `ANY /` and `ANY /{proxy+}` routed to the gateway function; CORS configured at the edge |
| Gateway function | Lambda (image) | Only function reachable through the public API |
| Domain functions (7) | Lambda (image) | Identity, agricultural AI, field, marketplace, notification, media, analytics |
| ML function | Lambda (image, Python) | Larger memory allocation for model inference |
| Web function | Lambda (image, Nginx) | Serves the built SPA |
| Broadcast queue | SQS | Visibility timeout six times the function timeout; redrive to DLQ after 3 receives |
| Dead-letter queue | SQS | 14-day retention for inspection and redrive |
| Tracing | X-Ray | Active tracing on all functions |
| Database | Supabase PostgreSQL | External managed service |
| Cache | Upstash Redis | Optional; injected as a template parameter |

Function defaults: x86_64, 512 MB, 29-second timeout; memory is raised for the identity, AI, gateway and ML functions. Service-to-service URLs are wired by the template, so no service address is hard-coded.

## Container build

Each service has a multi-stage `Dockerfile.lambda`:

1. A builder stage on the official Node 20 (or Python 3.11) image installs dependencies and compiles TypeScript.
2. The runtime stage copies the build output and the Lambda Web Adapter extension.
3. The same image starts the HTTP server; the adapter translates Lambda events (HTTP and SQS) into HTTP requests.

## CI/CD pipeline

```mermaid
flowchart LR
    A["Push / PR to main<br/>or manual dispatch"] --> B["Detect changed services<br/>(path filters)"]
    B --> C["Service CI matrix<br/>install · build · test"]
    B --> D["Gateway E2E + RBAC suites<br/>RBAC catalogue drift check"]
    B --> E["KM 360 tests"]
    B --> F["Web build"]
    B --> G["Flutter analyze + tests"]
    B --> H["Infra validation<br/>compose config · sam validate"]
    C & D & E & F & H --> I{"Deploy mode"}
    I -->|infra changed or full-sam| J["sam build + sam deploy"]
    I -->|changed-only| K["Build & push changed images to ECR<br/>update those functions"]
```

- **Selective execution:** only services whose paths changed run their test jobs and deploy.
- **Two deploy modes:** a full SAM deployment when infrastructure changes (or when requested), and a fast path that rebuilds and updates only the changed function images.
- **Environments:** manual dispatch targets `production` or `staging`.
- **Secrets:** deployment credentials and runtime configuration are stored as CI secrets and passed as template parameters; deployment is skipped when credentials are absent (for example, on forks).
- **Concurrency:** one pipeline run per ref; superseded pull-request runs are cancelled.

## Local environment

Docker Compose starts all nine application services and Redis on a shared network, mirroring production service-to-service wiring. Each service can also run on its own with `npm run dev` or `uvicorn`.

## Operational practices

- Health and readiness endpoints for the gateway.
- Structured logs with request IDs, plus X-Ray traces across functions.
- Lambda concurrency monitored at the account level; the SQS consumer is capped to preserve headroom.
- Rollback by redeploying a previous image or stack version.

> *Requires confirmation:* the production host for the public website (Lambda web function or a static host) and whether the staging environment is actively used.

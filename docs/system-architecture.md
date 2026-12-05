# System Architecture

## Architectural style

Kissan Mithar uses a **gateway-fronted microservice architecture** with a **shared PostgreSQL database partitioned by ownership**. Clients never call domain services directly. The gateway service is the only public backend entry point; it authenticates, authorizes, rate-limits and forwards requests. Each domain service owns a set of routes and tables and carries its own Prisma schema covering only what it needs.

![System architecture](../architecture/system-architecture.png)

## Components

| Component | Runtime | Responsibility |
| --- | --- | --- |
| Flutter mobile app | Android / iOS | Farmer experience, voice, camera, GPS, offline drafts |
| React web app | Browser (SPA) | Public site, Agri Bazaar, staff and admin console |
| Amazon API Gateway (HTTP API) | Managed | TLS termination, CORS preflight, proxy to the gateway function |
| Gateway service | Node.js / Express | Authentication, RBAC, route policies, rate limits, proxying, admin and RBAC administration, finance endpoints, Socket.IO hub |
| Identity service | Node.js / Express | OTP and password login, token issuance, farmers, devices, audit logs, scheduled cleanup |
| Agricultural AI service | Node.js / Express | Chat orchestration, tool calling, knowledge lookup, orchard / disease / fertilizer workflows, advisories, weather |
| Field service | Node.js / Express | Experts, consultations, labour, machinery, partnerships, geography and district operations |
| Marketplace service | Node.js / Express | Catalogue, cart, orders, mandi prices, Agri Bazaar, district procurement |
| Notification service | Node.js / Express | Notification inbox, push broadcasts, SQS consumer |
| Media service | Node.js / Express | Upload signing, voice audio |
| Analytics service | Node.js / Express | KPI aggregation, service metrics |
| KM 360 ML service | Python / FastAPI | Model inference |
| PostgreSQL (Supabase) | Managed | System of record |
| Redis (Upstash) | Managed, optional | Shared rate-limit counters and response cache |
| Amazon SQS | Managed | Broadcast push batches with dead-letter queue |

## Request flow

![Frontend–backend communication](../architecture/frontend-backend-communication.png)

1. A client sends an HTTPS request with a bearer token.
2. Amazon API Gateway proxies all paths to the gateway function.
3. The gateway assigns a request ID, applies the rate limit for the caller class (staff, farmer, anonymous), verifies the token and resolves the caller's role, permissions and district scope.
4. A route policy decides whether the route requires authentication and which permission it needs; access is denied unless explicitly granted.
5. The gateway forwards the request to the owning service with an HMAC signature, a timestamp, and **verified** user-context headers. Any client-supplied user headers are discarded.
6. The service verifies the signature, validates input with Zod, and queries PostgreSQL through Prisma, filtered by the selected data environment.
7. The response returns through the gateway.

## Inter-service communication

| Caller | Callee | Purpose |
| --- | --- | --- |
| Gateway | All domain services | Proxied client requests |
| Agricultural AI | KM 360 ML | Model inference (signed) |
| Agricultural AI | Marketplace, Field | Tool execution: product search, mandi prices, labour and machinery booking |
| Agricultural AI | Media | Voice audio |
| Agricultural AI | Notification | Farmer notifications for request updates |
| Notification | Identity | Device tokens, broadcast targets, audit entries |
| Field, Agricultural AI | Gateway | Realtime events to staff rooms |

All internal calls are synchronous HTTP with a shared signing scheme. Background work that could exceed the request time limit (push broadcasts) goes through SQS.

## Realtime updates

The gateway hosts a Socket.IO server. Authenticated staff join rooms by role (`admins`, `experts`, combined `staff`, and per-expert rooms). Services publish events such as new or updated orchard requests through an internal endpoint on the gateway, which emits them to the relevant rooms. The web client connects with WebSocket transport and HTTP long-polling fallback.

> *Requires confirmation:* how persistent Socket.IO connections behave in the Lambda production deployment, where each function invocation is short-lived. Locally and in container deployments the hub runs as a normal long-lived server.

## Data ownership

The database is shared, but ownership is explicit: each service's Prisma schema contains only the models that service reads or writes. The gateway, identity and analytics services carry the full schema because they perform cross-domain administration and reporting. See [database-design.md](database-design.md).

## Cross-cutting concerns

| Concern | Approach |
| --- | --- |
| Configuration | Environment variables injected by the SAM template; no configuration in images |
| Observability | Structured JSON logging (Pino), request IDs propagated to services, AWS X-Ray active tracing, health and readiness endpoints |
| Caching | Per-route GET response cache keyed by user and data environment (15–300 s), weather cache (10 min) |
| Idempotency | `Idempotency-Key` header forwarded through the gateway for write requests |
| Data separation | `X-Data-Environment` header selects production or demo data; the gateway normalizes it before forwarding |

## Scalability and reliability

- **Stateless services on Lambda** scale per request; shared state lives in PostgreSQL and Redis.
- **Graceful degradation:** Redis is optional; when unavailable, rate limiting and caching fall back to in-process behaviour without adding latency.
- **LLM fallback:** if the LLM provider fails, the orchestrator answers through a rule-based provider using the same tools.
- **Queued fan-out:** broadcasts are queued, processed with bounded concurrency, retried three times and parked in a dead-letter queue for 14 days.
- **Bounded concurrency:** the SQS consumer is capped so background work cannot exhaust the account's Lambda concurrency.
- **Connection pooling:** services connect through a pooled PostgreSQL endpoint, with a direct URL reserved for migrations.

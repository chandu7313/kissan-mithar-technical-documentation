# Backend Architecture

## Overview

The backend consists of eight Node.js 20 / TypeScript services built on Express 4 and one Python 3.11 FastAPI service. Every Node service follows the same layout — routes, controllers, services, middleware, configuration, a generated copy of the RBAC catalogue, and a Prisma schema where the service uses the database — so engineers can move between services easily.

```mermaid
flowchart LR
    R["Routes"] --> M["Middleware<br/>auth context · validation · cache"] --> C["Controllers"] --> S["Domain services"] --> P["Prisma client"] --> DB[("PostgreSQL")]
    S --> X["Internal service client<br/>(signed HTTP)"]
```

## Common building blocks

| Concern | Library / pattern |
| --- | --- |
| HTTP | Express with Helmet and CORS |
| Validation | Zod schemas at the controller boundary |
| Data access | Prisma Client |
| Logging | Pino structured logs with request IDs |
| Tokens | jsonwebtoken |
| Cache | ioredis client with readiness check and in-process fallback |
| Internal calls | Shared signed-request helper (`x-service-name`, `x-service-timestamp`, `x-service-signature`) |
| Tests | Per-service test suites; gateway end-to-end and authorization suites |

## Gateway service

**Responsibilities:** public entry point, authentication, authorization, rate limiting, request forwarding, staff administration, RBAC administration, finance endpoints, Socket.IO hub.

Middleware chain per request:

1. Request ID assignment.
2. Rate limiting by caller class — staff, farmers and anonymous callers have separate 15-minute budgets; counters are stored in Redis when available so limits hold across Lambda instances.
3. Authentication: required or optional depending on the route group.
4. Route policy: maps the route and method to a required permission; deny by default.
5. Proxy: forwards to the owning service with verified user context (user ID, role, farmer or expert ID, staff role, permissions, district scope), client IP, data environment, request ID and idempotency key.

Route groups and owning services:

| Prefix | Service |
| --- | --- |
| `/auth`, `/farmers`, `/devices` | Identity |
| `/uploads` | Media |
| `/notifications` | Notification |
| `/experts`, `/consultations`, `/labour-requests`, `/labour-help`, `/labour-groups`, `/machinery`, `/collaborations`, `/partnerships`, `/geo`, `/districts`, `/district-ops` | Field |
| `/mandi-prices`, `/agri-bazaar`, `/crop-buying-selling`, `/commerce`, `/district-ops/procurement` | Marketplace |
| `/ai`, `/advisories`, `/orchard-requests`, `/weather`, `/fertilizer-requests`, `/fertilizer-guide`, `/disease-requests`, `/disease-help` | Agricultural AI |
| `/analytics` | Analytics |
| `/access`, `/admin`, `/admin/rbac`, `/admin/finance` | Gateway (local handlers) |

## Identity service

- Phone OTP delivered through an SMS gateway; email OTP; password login for staff with bcrypt hashing.
- OTP records are stored with purpose, expiry and attempt counts; issuance and verification are separately rate-limited per phone/email and per IP.
- Issues JWTs with separate lifetimes for staff and farmers.
- Verifies Firebase ID tokens where that sign-in path is used.
- Manages farmer profiles, devices (push tokens) and an authentication audit log; a scheduled cleanup removes expired records.

## Agricultural AI service

### Conversational orchestrator

```mermaid
flowchart TB
    IN["Farmer message"] --> LIM["Usage limits<br/>burst · daily messages · daily tokens · guest cap"]
    LIM --> LANG["Language detection<br/>(Telugu / Hindi / English)"]
    LANG --> INT["Intent classification"]
    INT --> CTX["Farmer context + session history + memory"]
    CTX --> SEL{"LLM available?"}
    SEL -->|yes| LLM["Gemini provider"]
    SEL -->|no / error| FB["Rule-based fallback provider"]
    LLM --> TOOLS["Tool registry"]
    FB --> TOOLS
    TOOLS --> OUT["Reply + UI cards<br/>persisted as chat messages"]
```

- **Provider abstraction:** an `LLMProvider` interface with a Gemini implementation and a deterministic fallback; failures in the primary provider switch to the fallback within the same request.
- **Usage limits:** per-minute burst limit, daily message cap per caller, daily token cap per signed-in farmer, and a shared daily cap for guests.
- **Tool registry (12 tools):** product search, mandi prices, weather forecast, machinery booking, labour booking, crop recommendation, soil analysis, fertilizer recommendation, disease prediction, yield prediction, irrigation recommendation, agricultural knowledge lookup.
- **Knowledge lookup:** a curated corpus of agronomic guidance attributed to public agricultural research and extension sources, plus knowledge documents and chunks stored in PostgreSQL. Retrieval is keyword- and crop-based; *vector similarity search is not implemented* in the current version.
- **Persistence:** conversation sessions, chat messages (including tool calls, UI cards and token usage) and long-term farmer memory.

### Domain workflows

Orchard requests and reports, disease requests and treatment plans, fertilizer requests and plans, crop advisories and weather forecasts (Open-Meteo, cached in Redis).

## Field service

Experts and expert profiles, consultations (voice, video, chat) with prescriptions, labour requests, allocations, labour groups and capacity, machinery assets and bookings, service providers, partnership and collaboration requests with internal notes and audit trail, geography master data and district operations (farms, crop cycles, soil tests, advisory cases, field visits, support tickets).

## Marketplace service

Product catalogue, cart and order lifecycle with payment-status tracking, mandi prices, Agri Bazaar listings and purchase requests with matching and history, district procurement.

> **Payments status:** the payment flow runs in test mode. Live payments will be enabled once the company's current account is opened. The data model already holds orders, payment transactions and finance reconciliation records.

## Notification service

Farmer notification inbox and admin broadcasts. A broadcast resolves target farmers, stores in-app notifications, splits device tokens into batches of 500, signs each batch and enqueues it on SQS, then responds immediately. The same function consumes the queue (delivered by Lambda Web Adapter as HTTP POSTs), sends each batch through Firebase Cloud Messaging, and reports only failed messages for retry.

## Media service

Signs uploads for Cloudinary and handles voice audio uploads.

## Analytics service

Aggregates platform KPIs for the executive and overview dashboards and exposes service metrics. KPI cards follow the selected data environment.

## KM 360 ML service

A FastAPI application exposing versioned inference endpoints. Requests from the AI service are verified with an HMAC signature.

| Model family | Endpoint (v1) | Task |
| --- | --- | --- |
| Crop recommendation | `POST /crop/recommend` | Classification |
| Soil analysis / classification | `POST /soil/analyze`, `POST /soil-classification` | Analysis / classification |
| Fertilizer | `POST /fertilizer/recommend` | Recommendation |
| Crop disease | `POST /disease/predict` | Classification |
| Yield | `POST /yield/predict` | Regression |
| Irrigation | `POST /irrigation/recommend` | Recommendation |

- Training scripts compare candidate algorithms (decision trees, random forests, gradient boosting, XGBoost) and select a champion per model family.
- Each family has a versioned model directory and a JSON registry; predictions can be recorded in a prediction audit log linked to a model registry table.
- **Limitation:** models are trained on synthetic and reference datasets. Reported evaluation scores describe performance on that data, not field accuracy, so this showcase does not quote them. Outputs are used as decision support with expert review.

# Contributions

**Role:** Freelance Full-Stack Developer
**Client:** Kissan Mithar Private Limited
**Engagement:** August 2026 – present (*confirm dates before publishing*)
**Scope:** Mobile application, web application, backend microservices, ML service integration, database design, cloud deployment and CI/CD

> The repository history for the platform is authored under my account. The list below describes the work at the level of architecture and features. *Review it and remove anything that another team member owned before publishing.*

---

## 1. Backend architecture and microservices

- Decomposed an initial single backend into **eight Express/TypeScript services** (gateway, identity, agricultural AI, field, marketplace, notification, media, analytics), defining service ownership of routes and tables.
- Built the **API gateway**: JWT verification, route-level permission policies, request IDs, rate limiting, request forwarding with verified user-context headers, admin orchestration endpoints and the Socket.IO realtime hub.
- Designed **service-to-service authentication** with HMAC-signed, timestamped headers, used for gateway-to-service, service-to-service and AI-to-ML calls.
- Implemented domain services for consultations, labour, machinery, partnerships, product catalogue, cart and orders, mandi prices, Agri Bazaar matching, notifications and analytics.
- Wrote service test suites and a gateway end-to-end integration and authorization suite.

## 2. Authentication and access control

- Implemented phone OTP (SMS gateway), email OTP and password login for farmers and staff, token issuance with separate staff and farmer lifetimes, logout and an authentication audit log.
- Designed a **central RBAC catalogue**: ten business roles, `module.action` permissions with deny-by-default, field-level policies, district data scopes, role defaults overridable from the database, founder-only permissions and an immutable super-admin role.
- Added a generator that copies the catalogue into every service and the web console, and a CI check that fails on drift.

## 3. Conversational assistant and ML integration

- Built the chat orchestrator in the agricultural AI service: language and intent detection, farmer context and memory, session and message persistence, usage limits.
- Implemented a **tool registry of twelve tools**: product search, mandi prices, weather forecast, machinery and labour booking, six ML model tools and knowledge-corpus lookup.
- Integrated **Google Gemini** as the primary model behind a provider interface, with a rule-based fallback provider when the LLM is unavailable.
- Integrated the **KM 360 FastAPI service** (crop, soil, fertilizer, disease, yield and irrigation endpoints) through a signed HTTP client.
- Integrated **Open-Meteo** for forecasts and geocoding, with Redis caching.

## 4. Mobile application (Flutter)

- Structured the app into feature modules with Riverpod state and GoRouter navigation.
- Built phone-OTP authentication, language selection, home, notifications and profile.
- Built the **orchard planning wizard** (land photos, GPS boundary, crop and soil choices, voice notes) and request tracking.
- Built consultations (farmer and expert views), disease help, fertilizer guide, labour, machinery, crop buying and selling, weather, videos and the AI assistant with voice input and spoken step guidance.
- Implemented an **offline sync queue** for drafts with periodic retry.
- Localized the app into English, Telugu, Hindi and Kannada; prepared localized Play Store listing copy.

## 5. Web application (React)

- Built the **public website** (landing, service details, about, partnerships, contact, privacy and terms) with translations into Telugu, Hindi and Kannada.
- Built **Agri Bazaar** public marketplace pages.
- Built the **staff and admin console**: dashboard, request queues and detail pages with image viewer and audio playback, consultations, experts, farmers, labour, machinery, partnerships, notifications and broadcasts, finance, reports and report builder, district operations, staff and access control, system health.
- Implemented role-aware navigation from the RBAC catalogue, live updates over Socket.IO, a production/demo data-view switch, and client-side PDF generation for feasibility reports.

## 6. Data model

- Designed the PostgreSQL schema with Prisma across identity, agronomy operations, marketplace, commerce, conversational AI, ML audit, RBAC and district operations domains (about seventy models).
- Added **district operations** data: official geography (state, district, revenue division, mandal, village), farms and crop cycles, soil tests, advisory cases, field visits, support tickets, labour capacity and machinery bookings.
- Introduced a **data-environment** column and demo-batch tracking so demo datasets can be seeded and removed without touching production records.

## 7. Infrastructure, deployment and operations

- Containerized every service for **AWS Lambda** with AWS Lambda Web Adapter, so the same images run in Docker Compose locally.
- Authored the **AWS SAM template**: HTTP API with CORS, ten Lambda functions, function-URL wiring between services, SQS broadcast queue and dead-letter queue, X-Ray tracing.
- Built the **GitHub Actions pipeline**: per-service change detection, selective CI, infrastructure validation, and either full SAM deployment or fast per-image updates.
- Added **Redis (Upstash)** for shared rate limits and caching with graceful fallback, and moved push broadcasts to **SQS** with partial-batch failure handling.
- Diagnosed throttling caused by the account's Lambda concurrency limit and resolved it with a quota increase and capped queue-consumer concurrency.

## 8. Launch readiness

- Prepared legal pages, contact page, accurate marketing copy and government-scheme content for the public site.
- Wrote internal architecture, RBAC, district operations and infrastructure documentation.

# Technical Challenges and Solutions

## 1. Moving from a single backend to microservices without a rewrite

**Problem.** The platform started as one Express backend. Domains (identity, agronomy, field operations, marketplace) were growing at different speeds, and deployments of one area put the others at risk.

**Approach.** Controllers were mapped to target services and moved in stages behind a gateway that preserved the public API paths, so clients did not change. The database stayed shared, with ownership expressed by per-service Prisma schemas.

**Trade-off.** A shared database is simpler to operate and keeps cross-domain reporting easy, at the cost of weaker isolation than database-per-service. Ownership rules and narrow schemas limit the coupling.

## 2. Running stateful concerns on stateless Lambda

**Problem.** Rate limits, caches and OTP counters held in memory reset on every cold start and differ between concurrent instances.

**Approach.** Introduced a shared Redis (Upstash) client used for rate-limit counters, GET response caching and weather caching. Redis is optional: if it is not configured or not ready, commands are skipped immediately and callers fall back to in-process behaviour, so an outage adds no latency.

## 3. Broadcast notifications versus the request time limit

**Problem.** Admin broadcasts sent push notifications in a loop inside the HTTP request. With enough devices, the request ran past the 29-second limit.

**Approach.** The API now stores in-app notifications, splits device tokens into 500-token batches (the push multicast limit), signs each batch and enqueues it on SQS, and returns at once with a broadcast ID. The notification function consumes the queue with a small batch size and capped concurrency, reports only failed messages for retry, and moves batches to a dead-letter queue after three attempts.

## 4. Rate limiting behind a gateway

**Problem.** After the split, every OTP and login attempt reached the identity service from the gateway's address, so per-IP limits effectively applied to all users at once.

**Approach.** The gateway forwards the original client IP; the identity service trusts it only on signed gateway requests.

## 5. Trusting identity across services

**Problem.** Domain services need to know who the caller is without re-verifying tokens or trusting arbitrary headers.

**Approach.** The gateway verifies the token, discards any client-supplied user headers, and forwards verified context (user, role, permissions, district scope) alongside an HMAC signature with a timestamp. Services reject unsigned requests.

## 6. Consistent permissions across eight services and a web app

**Problem.** Role and permission definitions copied by hand drift over time, producing UI that shows actions the server refuses, or worse, the opposite.

**Approach.** One dependency-free TypeScript catalogue defines actions, modules, roles, defaults, field policies and data scopes. A script generates copies into each service and the web console, and CI fails when a copy differs from the canonical file.

## 7. Separating demo data from real farmer data

**Problem.** Sales demonstrations and the district pilot needed realistic data, but mixing it with real farmer records would corrupt dashboards and risk exposing test content to farmers.

**Approach.** Added a data-environment column, source fields and demo batch IDs across operational tables. Staff choose a data view in the console; the gateway normalizes the header and services filter by it. Demo datasets are seeded and removed by batch. The edge CORS configuration had to allow the new header, because API Gateway answers preflight requests before they reach the service.

## 8. Lambda concurrency throttling

**Problem.** The portal became slow and returned `429` responses. The cause was the AWS account's concurrency limit, far below what ten functions plus a queue consumer need.

**Approach.** Requested a concurrency quota increase and capped the SQS consumer's maximum concurrency so background work cannot starve user-facing functions.

## 9. Reliable, grounded assistant answers

**Problem.** An LLM alone can be unavailable, slow or wrong, and agronomic mistakes have real cost.

**Approach.** The assistant is built around tool calling: facts come from weather, mandi prices, catalogue, ML models and a curated knowledge corpus. A provider interface allows a rule-based fallback when the LLM fails. Usage limits cap cost per farmer and for guests.

**Limitation.** Retrieval is keyword- and crop-based; vector search is a planned improvement.

## 10. Multilingual, low-literacy UX

**Problem.** Farmers prefer regional languages and voice over typing.

**Approach.** Four languages in both clients, speech-to-text for input, text-to-speech for step-by-step guidance, and forms built around photos, GPS and simple choices. Language detection in the assistant uses Unicode script ranges and romanized markers for Telugu and Hindi.

## 11. Intermittent connectivity

**Problem.** Submissions fail in areas with weak signal.

**Approach.** Drafts are saved locally and pending submissions are queued and retried in the background every 60 seconds, with sync status shown to the user.

## 12. Selective CI/CD for a monorepo

**Problem.** Building and deploying ten images on every change was slow.

**Approach.** Path-based change detection builds dynamic job matrices. Only changed services are tested and deployed, with a fast per-image update path, while infrastructure changes trigger a full SAM deployment.

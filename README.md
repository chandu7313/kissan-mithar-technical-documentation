# Kissan Mithar — Agricultural Services Platform

**Project showcase · Web platform, mobile application and cloud backend Intern at Kissan Mithar Private Limited**

![Flutter](https://img.shields.io/badge/Flutter-Dart%203-02569B?logo=flutter&logoColor=white)
![React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-20-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-4.21-000000?logo=express&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-ML%20inference-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Prisma%205-4169E1?logo=postgresql&logoColor=white)
![AWS Lambda](https://img.shields.io/badge/AWS-Lambda%20%7C%20SAM%20%7C%20SQS-FF9900?logo=amazonwebservices&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)

> **Confidentiality notice**
> This repository is a documentation-only showcase of a software development project undertaken for Kissan Mithar Private Limited. The application source code, proprietary implementation, and confidential business information are not included. All company-owned intellectual property remains the property of its respective owner. This repository is intended solely to demonstrate project scope, architecture, documentation, and development contributions.

---

## Contents

1. [Introduction](#1-introduction)
2. [Company overview](#2-company-overview)
3. [Project objectives](#3-project-objectives)
4. [Problem statement](#4-problem-statement)
5. [Solution](#5-solution)
6. [Key features](#6-key-features)
7. [Technology stack](#7-technology-stack)
8. [Architecture overview](#8-architecture-overview)
9. [Application screenshots](#9-application-screenshots)
10. [My role](#10-my-role)
11. [Technical contributions](#11-technical-contributions)
12. [Engineering challenges and solutions](#12-engineering-challenges-and-solutions)
13. [Deployment overview](#13-deployment-overview)
14. [Documentation index](#14-documentation-index)
15. [Project links](#15-project-links)
16. [Confidentiality and ownership](#16-confidentiality-and-ownership)

---

## 1. Introduction

Kissan Mithar is a multilingual digital platform that connects smallholder farmers in India with agronomy experts, farm labour, machinery, produce buyers and agricultural advisory services. The platform consists of:

- a **Flutter mobile application** for farmers (Android, with iOS project support),
- a **React web application** that serves the public website, the Agri Bazaar produce marketplace and a role-based staff and administration console,
- a **cloud backend of eight Node.js/TypeScript microservices** plus a **Python machine-learning inference service**, deployed as container images on AWS Lambda.

The product supports English, Telugu, Hindi and Kannada across both the mobile app and the web application.

## 2. Company overview

Kissan Mithar Private Limited is an Indian agri-services company. Its platform targets farmers who need affordable access to agronomic guidance, orchard planning, crop-health support, labour and machinery, and fair markets for their produce. Operations include a district-level pilot in Jogulamba Gadwal district, Telangana, which the platform models with official administrative geography (district, mandals and villages).

## 3. Project objectives

| Objective | How the platform addresses it |
| --- | --- |
| Give farmers one entry point for agricultural services | A single mobile app covering advisory, consultations, labour, machinery, marketplace and weather |
| Remove language and literacy barriers | Four-language UI, voice input (speech-to-text) and spoken guidance (text-to-speech) |
| Let a small operations team serve many farmers | Staff console with request queues, live updates, role-based access and district scoping |
| Ground digital advice in agronomic knowledge | AI assistant that calls structured tools (ML models, weather, mandi prices, curated knowledge) instead of answering freely |
| Run reliably at low operating cost | Serverless deployment (pay-per-request Lambda), managed PostgreSQL, optional managed Redis |
| Keep demonstration data apart from real farmer data | A data-environment flag (production / demo) applied across operational tables and enforced by the API |

## 4. Problem statement

Smallholder farmers typically depend on fragmented, informal channels for advice, labour, equipment and price information. The result is delayed crop-health decisions, inconsistent input usage, difficulty finding labour at peak season, and weak price discovery when selling produce. Service providers, in turn, lack a structured way to receive, triage and track farmer requests at district scale. See [docs/business-problem.md](docs/business-problem.md).

## 5. Solution

A request-driven service platform: farmers raise structured requests (orchard plans, disease help, fertilizer guidance, consultations, labour, machinery, produce listings) from the mobile app, often by photo and voice. Requests flow into a staff console where agronomy experts and operations staff review, assign and resolve them, with status changes pushed back to the farmer. A conversational assistant offers a faster path for common questions by calling the same backend capabilities as tools. See [docs/solution-overview.md](docs/solution-overview.md).

## 6. Key features

### Farmer mobile application

| Module | Capabilities |
| --- | --- |
| Authentication | Phone-number login with SMS one-time password; language selection on first launch |
| AI assistant | Text and voice chat in four languages; replies can carry action cards (products, bookings) |
| Orchard planning | Three-step wizard: land photographs, GPS boundary, crop and soil choices, voice notes; staged status tracking and report viewing |
| Crop health | Disease help (photo-based requests) and fertilizer guidance |
| Consultations | Booking voice, video or chat consultations with agronomy experts; expert-side portal |
| Labour and machinery | Posting labour requirements (task, crew size, dates, wages) and machinery requests |
| Crop buying and selling | Produce listings and purchase requests (Agri Bazaar) |
| Weather | Location-based forecast |
| Farm records | Farm-level record keeping (newer module) |
| Offline support | Locally queued drafts with periodic background retry when connectivity returns |
| Notifications | In-app notification inbox and local notifications |

### Web application

| Area | Capabilities |
| --- | --- |
| Public website | Landing page, service detail pages, about, partnerships, contact and legal pages, translated into four languages |
| Agri Bazaar | Public produce marketplace pages |
| Staff and admin console | Dashboard, request queues and detail views (multi-image viewer, audio playback), consultations, experts, farmers, labour, machinery, Agri Bazaar moderation, partnerships, notifications and broadcasts, finance, reports and report builder, district operations, staff management, access control, system health |
| Reports | Client-side PDF generation for orchard feasibility reports (jsPDF, pdf-lib) |
| Live updates | Socket.IO connection that pushes new and updated requests to staff |
| Data view switch | Staff can view the production or demo data environment |

### Backend platform

| Capability | Summary |
| --- | --- |
| API gateway | Single entry point: JWT authentication, permission checks, rate limiting, request IDs, request forwarding and realtime hub |
| Role-based access control | Ten business roles, `module.action` permissions, field policies and district data scopes, defined in one shared catalogue |
| Conversational orchestration | Language and intent detection, farmer context, tool calling against twelve registered tools, LLM with rule-based fallback |
| ML inference | Crop recommendation, soil analysis and classification, fertilizer recommendation, disease prediction, yield prediction and irrigation recommendation |
| Notifications | In-app inbox and queued push broadcasts with retry and dead-letter handling |
| Analytics | KPI aggregation for the staff dashboard |

## 7. Technology stack

### Mobile

| Concern | Technology |
| --- | --- |
| Framework | Flutter (Dart 3) |
| State management | Riverpod |
| Navigation | GoRouter |
| Networking | Dio (with bearer-token interceptor), http |
| Localization | Flutter `gen-l10n` with ARB files (en, te, hi, kn) |
| Device features | geolocator, google_maps_flutter, image_picker, file_picker, speech_to_text, flutter_tts, permission_handler, video_player |
| Local storage | shared_preferences, path_provider |
| Charts | fl_chart |

### Web

| Concern | Technology |
| --- | --- |
| Framework | React 18.3 with TypeScript 5.6 |
| Build tool | Vite 5 |
| HTTP | Axios |
| Realtime | socket.io-client |
| Documents | jsPDF, jspdf-autotable, pdf-lib |
| Icons | lucide-react, react-icons |
| Internationalization | In-house message catalogues (en, te, hi, kn) |

### Backend

| Concern | Technology |
| --- | --- |
| Runtime and language | Node.js 20, TypeScript 5.6 |
| HTTP framework | Express 4 |
| Validation | Zod |
| ORM | Prisma 5 |
| Security middleware | Helmet, CORS, express-rate-limit (Redis-backed store when available) |
| Authentication | JSON Web Tokens, bcrypt password hashing, SMS OTP, Firebase Admin SDK (token verification and push) |
| Realtime | Socket.IO |
| Logging | Pino |
| Caching | ioredis (optional) |
| Messaging | AWS SDK for SQS |

### Machine learning

| Concern | Technology |
| --- | --- |
| Service | Python 3.11, FastAPI, Pydantic 2 |
| Models | scikit-learn, XGBoost |
| Data | NumPy, pandas, joblib |
| Model management | Versioned model directories with a JSON registry per model family |

### Data and infrastructure

| Concern | Technology |
| --- | --- |
| Database | PostgreSQL (Supabase-hosted) |
| Cache / rate-limit store | Redis (Upstash), optional |
| Compute | AWS Lambda (container images, x86_64) with AWS Lambda Web Adapter |
| API edge | Amazon API Gateway (HTTP API) |
| Queueing | Amazon SQS with dead-letter queue |
| Infrastructure as code | AWS SAM / CloudFormation |
| Container registry | Amazon ECR |
| Tracing | AWS X-Ray (active tracing) |
| CI/CD | GitHub Actions |
| Local orchestration | Docker Compose (all services + Redis) |

### Third-party integrations

| Integration | Purpose |
| --- | --- |
| Google Gemini API | LLM for the conversational assistant |
| Open-Meteo | Weather forecasts and geocoding |
| Firebase Cloud Messaging | Push notification delivery |
| Cloudinary | Image and media hosting |
| SMS gateway | OTP delivery for phone login |
| Google Maps | Map display and boundary capture in the mobile app |

## 8. Architecture overview

The platform follows a gateway-fronted microservice design. All client traffic enters through Amazon API Gateway and a single API gateway service, which authenticates the caller, applies permission and rate-limit policies, and forwards the request to the owning domain service with a signed service-to-service header. Domain services share a PostgreSQL database, with each service owning a defined subset of tables and carrying its own Prisma schema.

![System architecture](architecture/system-architecture.png)

```mermaid
flowchart LR
    subgraph Clients
        APP["Flutter app"]
        WEB["React web app"]
    end
    APP & WEB --> EDGE["API Gateway (HTTP API)"] --> GW["Gateway service<br/>auth · RBAC · rate limit · proxy"]
    GW --> ID["Identity"] & AI["Agricultural AI"] & FIELD["Field"] & MKT["Marketplace"] & NOTIF["Notification"] & MEDIA["Media"] & AN["Analytics"]
    AI -->|signed| ML["KM 360 ML (FastAPI)"]
    ID & AI & FIELD & MKT & NOTIF & AN & GW --> PG[("PostgreSQL")]
    NOTIF <--> SQS[["SQS"]]
```

| Diagram | File |
| --- | --- |
| High-level system architecture | [architecture/system-architecture.png](architecture/system-architecture.png) |
| Database relationship diagram (core entities) | [architecture/database-erd.png](architecture/database-erd.png) |
| Deployment architecture | [architecture/deployment-architecture.png](architecture/deployment-architecture.png) |
| Main application workflow | [architecture/application-workflow.png](architecture/application-workflow.png) |
| Mobile application architecture | [architecture/mobile-architecture.png](architecture/mobile-architecture.png) |
| Frontend–backend communication | [architecture/frontend-backend-communication.png](architecture/frontend-backend-communication.png) |

Mermaid sources for every diagram are in [architecture/src/](architecture/src/).

### Service responsibilities

| Service | Responsibility |
| --- | --- |
| API gateway | Edge routing, JWT verification, RBAC and route policies, rate limiting, staff administration, realtime (Socket.IO) hub |
| Identity | Phone and email OTP, password login, token issuance, farmer profiles, devices, authentication audit log |
| Agricultural AI | Conversational orchestrator, tool registry, knowledge retrieval, orchard, disease and fertilizer workflows, advisories, weather |
| Field | Experts, consultations, labour requests, machinery, partnerships and collaboration requests |
| Marketplace | Product catalogue, cart and orders, mandi prices, Agri Bazaar listings and buyer–seller matching |
| Notification | Farmer notification inbox, push broadcasts via SQS |
| Media | Upload signing and voice audio handling |
| Analytics | Platform KPIs and service metrics |
| KM 360 ML | Model inference endpoints for crop, soil, fertilizer, disease, yield and irrigation |

## 9. Application screenshots

Public website (captured from the live public site; no personal data):

| Landing page | Agri Bazaar |
| --- | --- |
| ![Landing page](screenshots/website/landing-page-desktop.png) | ![Agri Bazaar](screenshots/website/agri-bazaar-desktop.png) |

| About | Partnerships |
| --- | --- |
| ![About page](screenshots/website/about-page-desktop.png) | ![Partnerships page](screenshots/website/partnerships-page-desktop.png) |

Mobile app and staff console screenshots are added only after review for personal data. See [screenshots/README.md](screenshots/README.md) for the capture checklist.

## 10. My role

**Freelance Full-Stack Developer, Kissan Mithar Private Limited** (June 2026 – November 2026)

I was the sole developer on the platform and worked across the full product: mobile application, web application, backend services, ML service integration, database design, infrastructure and CI/CD. Responsibilities included translating business requirements into features, designing service boundaries and data models, implementing and testing features end to end, and preparing the platform for production launch. Full details: [CONTRIBUTIONS.md](CONTRIBUTIONS.md).

## 11. Technical contributions

- Designed and built the **microservice backend**: eight Express/TypeScript services behind a gateway, with HMAC-signed internal calls and per-service Prisma schemas over a shared PostgreSQL database.
- Implemented a **central RBAC catalogue** (ten roles, `module.action` permissions, field policies, district data scopes) shared by every service and the web console, with a CI check that rejects drifted copies.
- Built the **Flutter farmer app**: feature-module structure, Riverpod state, GoRouter navigation, four-language localization, voice input and output, orchard planning wizard, consultations, labour, marketplace and offline draft sync.
- Built the **React web application**: four-language public website, Agri Bazaar, and a role-aware staff console with live request updates and client-side PDF report generation.
- Integrated the **conversational assistant**: language and intent detection, farmer context, a twelve-tool registry, Gemini as the primary model and a deterministic fallback.
- Integrated the **KM 360 FastAPI ML service** via signed requests and model-backed assistant tools.
- Delivered the **serverless deployment**: SAM template with ten Lambda container functions, HTTP API, SQS queue with dead-letter queue, and a GitHub Actions pipeline with per-service change detection.
- Added **production hardening**: Redis-backed shared rate limits and caching with in-process fallback, queued push broadcasts, a production/demo data separation and district-level operations data.

## 12. Engineering challenges and solutions

| Challenge | Approach |
| --- | --- |
| In-memory state does not survive across Lambda instances | Shared Redis for rate limits and response caching, with automatic fallback to in-process behaviour when Redis is absent or unreachable |
| Push broadcasts to many devices exceeded the 29-second request limit | Broadcasts split into 500-token batches, signed and queued on SQS; a consumer with partial-batch failure reporting, three retries and a 14-day dead-letter queue |
| Rate limits counted every user against the gateway's own IP | Gateway forwards the client IP; the identity service trusts it only on signed gateway requests |
| Preventing services from trusting forged identity headers | Gateway strips client-supplied user headers and forwards only verified user context with an HMAC service signature |
| Permission definitions drifting between services and the web console | One canonical catalogue, generated copies, and a CI step that fails on drift |
| Demo data mixing with real farmer data | A data-environment column on operational tables, a request header selected by staff, and enforcement in the gateway and services |
| Account-level Lambda concurrency throttling | Concurrency quota increase and a capped SQS consumer concurrency to keep headroom |
| LLM availability and safety | Tool-calling design that routes facts through structured services, and a rule-based fallback provider when the LLM fails |

More detail: [docs/technical-challenges.md](docs/technical-challenges.md).

## 13. Deployment overview

Every service is packaged as a Docker image and deployed as an AWS Lambda function using AWS Lambda Web Adapter, so the same Express or FastAPI application runs unchanged locally (Docker Compose) and in Lambda. AWS SAM defines the HTTP API, functions, SQS queues and function wiring. GitHub Actions detects which services changed, runs only the relevant test suites, validates the Compose file and SAM template, then either performs a full SAM deployment or rebuilds and updates only the changed service images.

![Deployment architecture](architecture/deployment-architecture.png)

See [docs/deployment-architecture.md](docs/deployment-architecture.md).

## 14. Documentation index

| Document | Topic |
| --- | --- |
| [Project overview](docs/project-overview.md) | Scope, users, modules |
| [Business problem](docs/business-problem.md) | Context and pain points |
| [Solution overview](docs/solution-overview.md) | Product approach and workflows |
| [System architecture](docs/system-architecture.md) | Components, data flow, inter-service communication |
| [Frontend architecture](docs/frontend-architecture.md) | React web application |
| [Backend architecture](docs/backend-architecture.md) | Microservices, gateway, AI orchestration, ML service |
| [Mobile architecture](docs/mobile-architecture.md) | Flutter application |
| [Database design](docs/database-design.md) | Domains, entities, ER diagrams |
| [API documentation](docs/api-documentation.md) | High-level API surface |
| [Deployment architecture](docs/deployment-architecture.md) | AWS, CI/CD, environments |
| [Security considerations](docs/security-considerations.md) | Authentication, authorization, data protection |
| [Technical challenges](docs/technical-challenges.md) | Problems solved and trade-offs |

## 15. Project links

| Link | Status |
| --- | --- |
| Company website: [kissanmithar.com](https://kissanmithar.com) | Live (served from AWS Lambda) |
| Android app (Google Play) | Development complete; store release pending the company's remaining business registrations |
| Source code | Not public (proprietary) |

## 16. Confidentiality and ownership

See [LICENSE-NOTICE.md](LICENSE-NOTICE.md). No open-source licence is granted. Kissan Mithar names, logos, screenshots and documentation describing the product remain the property of Kissan Mithar Private Limited and are shown here with the company's permission for portfolio purposes only.
# kissan-mithar-technical-documentation

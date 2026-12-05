# API Documentation (High Level)

This document describes the shape of the platform API. It omits internal endpoints, request/response schemas and host names.

## Conventions

| Aspect | Convention |
| --- | --- |
| Transport | HTTPS, JSON bodies |
| Base path | Versionless `/api` prefix behind the public API domain |
| Authentication | `Authorization: Bearer <JWT>` |
| Access levels | Public, optional authentication (richer response when signed in), or required authentication plus a permission |
| Correlation | `X-Request-Id` accepted and returned |
| Idempotency | `Idempotency-Key` on write requests where duplicates matter |
| Data view (staff) | `X-Data-Environment: PRODUCTION \| DEMO` |
| Validation errors | `400` with field-level messages |
| Auth errors | `401` unauthenticated, `403` missing permission |
| Rate limiting | `429` when a caller-class or endpoint budget is exceeded |
| Health | `GET /health`, `GET /api/health`, `GET /api/readiness` |

## Resource groups

| Group | Base path | Access | Purpose |
| --- | --- | --- | --- |
| Authentication | `/auth` | Public / optional | Phone OTP send and verify, email OTP, staff password login, password reset, logout |
| Farmers | `/farmers` | Optional / required | Current farmer profile (`/me`), staff search and facets, profile updates |
| Devices | `/devices` | Required | Register push tokens |
| Uploads | `/uploads` | Optional | Signed upload parameters, voice audio |
| Notifications | `/notifications` | Required | Inbox, read state, admin broadcasts |
| Experts | `/experts` | Required | Expert directory and availability |
| Consultations | `/consultations` | Required | Book, schedule, complete, prescriptions |
| Labour | `/labour-requests`, `/labour-help`, `/labour-groups` | Optional / required | Labour requests, allocation, groups and capacity |
| Machinery | `/machinery` | Required | Assets and bookings |
| Partnerships | `/collaborations`, `/partnerships` | Optional | Partnership enquiries and staff review |
| Geography and districts | `/geo`, `/districts`, `/district-ops` | Required | Master geography and district operations records |
| Mandi prices | `/mandi-prices` | Optional | Commodity prices by market |
| Agri Bazaar | `/agri-bazaar`, `/crop-buying-selling` | Optional | Listings, purchase requests, matching |
| Commerce | `/commerce` | Optional | Catalogue, cart, orders |
| Assistant | `/ai` | Optional | Chat sessions and messages |
| Advisories | `/advisories` | Optional | Crop advisories |
| Orchard planning | `/orchard-requests` | Required | Submit, track, assign, publish reports |
| Fertilizer | `/fertilizer-requests`, `/fertilizer-guide` | Optional | Requests, plans, guidance |
| Disease | `/disease-requests`, `/disease-help` | Optional | Requests, treatment plans |
| Weather | `/weather` | Optional | Forecast by location |
| Analytics | `/analytics` | Required | Dashboard KPIs |
| Access | `/access` | Required | Caller's role, permissions, navigation and data scopes |
| Administration | `/admin`, `/admin/rbac`, `/admin/finance` | Required (staff) | Staff, roles and permissions, finance |

## Example interaction: phone login

```mermaid
sequenceDiagram
    participant App as Mobile app
    participant GW as Gateway
    participant ID as Identity service
    participant SMS as SMS gateway
    App->>GW: POST /api/auth/send-phone-otp {phone}
    GW->>ID: forward (signed)
    ID->>ID: rate-limit per phone and IP, create OTP with expiry
    ID->>SMS: deliver OTP
    ID-->>App: 200 {expiresIn}
    App->>GW: POST /api/auth/verify-phone-otp {phone, otp}
    GW->>ID: forward (signed)
    ID->>ID: verify, mark used, upsert farmer, audit LOGIN
    ID-->>App: 200 {token, farmer}
    App->>App: persist token, attach to later requests
```

## Example interaction: assistant message

```text
POST /api/ai/...            (chat message: text, language hint, session)
  → gateway: optional auth, rate limit, policy
  → agricultural AI service: limits → language/intent → context → LLM + tools
  ← reply text, optional UI cards (products, bookings), session reference
```

## ML service (internal)

The KM 360 service is not exposed to clients. The AI service calls it with signed requests:

| Endpoint | Purpose |
| --- | --- |
| `POST /crop/recommend` | Crop recommendation from soil and climate inputs |
| `POST /soil/analyze` | Soil health analysis |
| `POST /soil-classification` | Soil type classification |
| `POST /fertilizer/recommend` | Fertilizer recommendation |
| `POST /disease/predict` | Crop disease prediction |
| `POST /yield/predict` | Yield estimate |
| `POST /irrigation/recommend` | Irrigation recommendation |

## Realtime events

Staff clients subscribe over Socket.IO. Examples: `new_orchard_request`, `updated_orchard_request`, delivered to the staff room.

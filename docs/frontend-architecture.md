# Frontend Architecture (Web)

## Overview

The web application is a single React 18 / TypeScript SPA built with Vite. One bundle serves three experiences, selected by URL path:

| Experience | Paths (examples) | Audience |
| --- | --- | --- |
| Public website | `/`, `/about`, `/services/:slug`, `/partnerships`, `/contact`, `/privacy`, `/terms` | Public, partners |
| Agri Bazaar | `/agri-bazaar` | Buyers and sellers |
| Staff and admin console | `/admin-login`, `/admin/:section` | Staff |

```mermaid
flowchart TB
    MAIN["main.tsx"] --> APP["App shell<br/>path-based view selection"]
    APP --> PUB["Public pages"]
    APP --> BAZ["Agri Bazaar"]
    APP --> ADM["Admin console"]

    subgraph Providers["Context providers"]
        ACC["AccessContext<br/>role, permissions, navigation"]
        DENV["DataEnvironmentContext<br/>production / demo"]
        SOCK["SocketContext<br/>Socket.IO client"]
        I18N["i18n provider<br/>en · te · hi · kn"]
    end

    ADM --> ACC & DENV & SOCK
    PUB & BAZ --> I18N

    subgraph Data["Data layer"]
        CLIENT["Axios API client<br/>token + data-environment headers"]
        MODS["Typed API modules<br/>auth · farmer · orchard · consultation · agriBazaar ·<br/>analytics · districtOps · access · ai · ..."]
    end

    ACC & DENV --> CLIENT
    ADM & BAZ --> MODS --> CLIENT --> API["Platform API"]
    SOCK --> API
```

## Structure

| Folder | Contents |
| --- | --- |
| `pages/public`, `pages/bazaar`, `pages/admin` | Route-level screens (about 20 admin pages) |
| `components/` | Feature components grouped by area: layout, UI primitives, chat, bazaar, district ops, RBAC, services, profile, public |
| `api/` | One typed module per backend domain over a shared Axios client |
| `context/` | Access, data environment and socket providers |
| `rbac/` | Generated copy of the shared RBAC catalogue |
| `i18n/` | Provider and message catalogues for four languages |
| `services/` | Auth session store, PDF generation and merging |
| `data/` | Static content for service pages and legal pages |

## Key design decisions

- **Path-based view selection without a router library.** The app shell maps `window.location.pathname` to a view and uses the History API for navigation, keeping the bundle small for a site with a limited set of top-level views.
- **RBAC-driven navigation.** The console reads the caller's role and permissions from the access endpoint and builds navigation from the shared catalogue, so menus and server authorization use the same definitions. The server remains the enforcement point.
- **Explicit data environment.** Staff choose production or demo data; the choice is sent as a header on every request and reflected in dashboards and KPIs.
- **Live operations.** The Socket.IO client receives new and updated requests so queues refresh without polling.
- **Client-side document generation.** Orchard feasibility reports are produced in the browser with jsPDF and jspdf-autotable, and documents are merged with pdf-lib.
- **Farmer chat drawer.** A chat component talks to the AI service and renders tool-generated cards.

## Admin console areas

Dashboard, requests list and detail, services, consultations, experts, farmers, labour, machinery, Agri Bazaar moderation, partnerships, notifications and broadcasts, finance, reports and report builder, districts and district operations, staff, access control, system health.

## Build and delivery

Vite produces a static bundle. The SAM template deploys it in an Nginx container on Lambda; the repository also contains an SPA rewrite configuration for static hosting.

> *Requires confirmation:* which host serves the production website (the Lambda container or a static host).

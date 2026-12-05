# Project Overview

## Summary

Kissan Mithar is an agricultural services platform for smallholder farmers in India. It combines a farmer-facing mobile application, a public website with a produce marketplace, an internal staff console, and a cloud backend that includes a conversational assistant and machine-learning inference.

## Users

| User group | Primary channel | Typical tasks |
| --- | --- | --- |
| Farmers | Flutter mobile app | Request orchard plans, disease and fertilizer help, book consultations, hire labour and machinery, list or buy produce, check weather, chat with the assistant |
| Agronomy experts | Web console, expert views in the mobile app | Review requests, conduct consultations, prepare plans and prescriptions |
| Operations and support staff | Web console | Triage requests, assign experts and labour groups, moderate marketplace listings, send notifications |
| Management and analysts | Web console | Dashboards, reports, finance views, district operations |
| Administrators | Web console | Staff accounts, roles and permissions, system health |
| Public visitors and partners | Website | Learn about services, submit partnership enquiries, browse Agri Bazaar |

## Platform components

| Component | Description |
| --- | --- |
| Mobile app | Flutter application with about twenty feature modules and four languages |
| Web app | React single-page application serving public pages, Agri Bazaar and the staff console |
| Gateway and domain services | Eight Node.js/TypeScript microservices |
| KM 360 ML service | Python FastAPI service exposing six model families |
| Data | PostgreSQL with Prisma; optional Redis; SQS for background push delivery |
| Delivery | AWS SAM on Lambda, GitHub Actions CI/CD |

## Functional modules

| Domain | Modules |
| --- | --- |
| Agronomy | Orchard planning and reports, disease diagnosis requests and treatment plans, fertilizer requests and plans, crop advisories |
| Expert services | Expert directory, voice / video / chat consultations, prescriptions |
| Field operations | Labour requests and allocations, labour groups, machinery assets and bookings, service providers |
| Marketplace | Agri Bazaar listings, purchase requests and matching, mandi prices, product catalogue, cart, orders, payment records |
| Conversational AI | Sessions, messages, farmer memory, knowledge documents, tool calling |
| Engagement | Notifications, device registration, broadcast campaigns |
| District operations | Geography master data, farms, crop cycles, soil tests, advisory cases, field visits, support tickets |
| Governance | Roles, permissions, access and authentication audit logs, finance reconciliation |

## Localization

Both clients support English, Telugu (తెలుగు), Hindi (हिंदी) and Kannada (ಕನ್ನಡ). The mobile app uses Flutter ARB resources; the web app uses typed message catalogues.

## Project status

Development is complete. The public website is live on AWS. The mobile app is finished, and its public release is waiting on the company's remaining business registrations; company incorporation (MCA) is done. Payments run in test mode until the company's current account is opened. District operations are modelled for the Jogulamba Gadwal district pilot in Telangana. The ML models are trained on synthetic and reference data and are treated as decision support, not validated field-accuracy models (see [backend-architecture.md](backend-architecture.md#km-360-ml-service)).

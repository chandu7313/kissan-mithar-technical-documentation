# Solution Overview

## Approach

Kissan Mithar treats each farmer need as a **structured service request** with a lifecycle, handled by people and supported by software. Software captures rich input, routes work, and automates routine answers; experts stay in the loop for decisions that carry agronomic risk.

## Product pillars

| Pillar | Implementation |
| --- | --- |
| Capture | Mobile forms built around photos, GPS, voice notes and simple choices rather than free text |
| Route and track | Requests are stored with explicit status enums and surfaced to staff in live queues |
| Resolve | Experts produce plans, prescriptions and reports in the web console; farmers are notified |
| Self-service | A conversational assistant answers common questions and starts bookings by calling backend tools |
| Govern | Role-based access, district scoping, audit logs and a production/demo data split |

## Core workflows

### Orchard planning

1. The farmer completes a three-step wizard: land photographs, GPS boundary, crop and soil choices, optional voice note.
2. The request is saved with status `SUBMITTED` and a realtime event notifies staff.
3. Staff review and assign an expert (`UNDER_REVIEW` → `EXPERT_ASSIGNED`).
4. The expert prepares the plan — recommended varieties, plantation layout, water requirement, soil treatment, fertilizer schedule, pest control, budget, timeline and relevant government schemes — and a PDF report is generated (`PLAN_READY`).
5. The farmer is notified and views the plan (`COMPLETED`).

![Application workflow](../architecture/application-workflow.png)

### Consultations

Farmers book a voice, video or chat consultation by category and language. Experts conduct the session and can attach a prescription and follow-up date.

### Labour and machinery

Farmers describe the task (type, crop, acreage, crew size, dates, wage, meals and transport), optionally by voice. Operations staff allocate labour groups or machinery assets from registered service providers.

### Agri Bazaar

Sellers list produce (quantity range, price, location, photos) and buyers post requirements. Staff verify and match requests to listings, with a history of each request.

### Conversational assistant

The farmer asks a question by text or voice. The service detects language and intent, loads farmer context, and lets the LLM call registered tools — weather, mandi prices, product search, ML predictions, knowledge lookup, labour or machinery booking. Replies can include UI cards. If the LLM fails, a rule-based provider answers from the same tools.

## What the platform deliberately does not do

- It does not let the LLM invent chemical dosages; dosage content comes from a curated knowledge corpus, and treatment plans are expert-reviewed.
- It does not present ML outputs as certified field accuracy; models are decision support.

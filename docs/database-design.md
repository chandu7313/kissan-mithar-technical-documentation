# Database Design

## Overview

| Property | Value |
| --- | --- |
| Engine | PostgreSQL, hosted on Supabase |
| Access | Prisma ORM from every Node service |
| Size of model | About 70 Prisma models plus supporting enums |
| Connection | Pooled connection URL for application traffic; direct URL for migrations |
| Ownership | Shared database; each service's Prisma schema contains only the models it owns or reads |

![Core entities](../architecture/database-erd.png)

## Domains

| Domain | Main entities | Owning service |
| --- | --- | --- |
| Identity | Farmer, Expert, Admin, Device, EmailOtp, AuthAuditLog | Identity |
| Agronomy operations | OrchardRequest, OrchardReport, FertilizerRequest, FertilizerPlan, DiseaseRequest, DiseaseTreatmentPlan, CropAdvisory, OfflineDraft | Agricultural AI |
| Expert services | Consultation, ExpertProfile | Field |
| Labour and machinery | LabourRequest, LabourAllocation, LabourGroup, LabourCapacityRecord, MachineryAsset, MachineryBooking, ServiceProvider | Field |
| Partnerships | CollaborationRequest, CollaborationAuditLog, CollaborationInternalNote | Field |
| Marketplace | MandiPrice, AgriProductListing, AgriProductRequest, AgriProductRequestMatch, AgriProductRequestHistory | Marketplace |
| Commerce | ProductCatalog, Cart, CartItem, Order, OrderItem, PaymentTransaction, FinanceReconciliation | Marketplace / Gateway |
| Conversational AI | ConversationSession, ChatMessage, FarmerMemory, KnowledgeDocument, KnowledgeChunk | Agricultural AI |
| ML governance | MLModelRegistry, PredictionAuditLog | Agricultural AI |
| Engagement | Notification | Notification |
| Access control | RbacRole, RbacPermission, RbacRolePermission, AccessAuditLog | Gateway |
| Geography | GeoState, GeoDistrict, GeoRevenueDivision, GeoMandal, GeoVillage, GeoAlias | Field |
| District operations | DistrictServiceConfig, DistrictStaffAssignment, AgriMasterValue, OpsActivityLog, Crop, Farm, CropCycle, SoilTest, AdvisoryCase, AgriRecommendation, FieldVisit, SupportTicket | Field |
| Data management | DemoDatasetBatch | Gateway / seeding tools |

## Design conventions

- **UUID primary keys** on all entities.
- **Explicit status enums** for every workflow entity (orchard, consultation, fertilizer, disease, labour, Agri Bazaar listing and request, order, payment).
- **JSON columns for variable-shape input** such as photo sets, GPS boundaries, land details, prescriptions, tool calls and UI cards; relational columns for anything that is filtered or joined.
- **Snake-case table names** mapped from PascalCase models.
- **Indexes** on foreign keys and on common filters (district, provider type, data environment).
- **Data environment columns.** Operational tables carry `dataEnvironment` (production or demo) plus source-tracking fields and an optional demo batch ID, so demonstration datasets can be seeded and removed as a unit without touching real records.
- **Cascading deletes** only for strictly owned children (for example, chunks of a knowledge document); optional relations use set-null.

## Domain diagrams

### Agronomy and expert services

```mermaid
erDiagram
    FARMER ||--o{ ORCHARD_REQUEST : submits
    FARMER ||--o{ DISEASE_REQUEST : raises
    FARMER ||--o{ FERTILIZER_REQUEST : raises
    FARMER ||--o{ CONSULTATION : books
    EXPERT ||--o{ ORCHARD_REQUEST : reviews
    EXPERT ||--o{ DISEASE_REQUEST : diagnoses
    EXPERT ||--o{ FERTILIZER_REQUEST : prescribes
    EXPERT ||--o{ CONSULTATION : conducts
    EXPERT ||--o{ CROP_ADVISORY : authors
    EXPERT ||--o| EXPERT_PROFILE : has
    ORCHARD_REQUEST ||--o| ORCHARD_REPORT : produces
    DISEASE_REQUEST ||--o| DISEASE_TREATMENT_PLAN : produces
    FERTILIZER_REQUEST ||--o| FERTILIZER_PLAN : produces
```

### Labour, machinery and providers

```mermaid
erDiagram
    FARMER ||--o{ LABOUR_REQUEST : posts
    FARMER ||--o{ MACHINERY_BOOKING : books
    LABOUR_REQUEST ||--o{ LABOUR_ALLOCATION : fulfilled_by
    LABOUR_GROUP ||--o{ LABOUR_REQUEST : assigned_to
    LABOUR_GROUP ||--o{ LABOUR_CAPACITY_RECORD : tracks
    SERVICE_PROVIDER ||--o{ LABOUR_GROUP : manages
    SERVICE_PROVIDER ||--o{ MACHINERY_ASSET : owns
    SERVICE_PROVIDER ||--o{ MACHINERY_BOOKING : fulfils
    MACHINERY_ASSET ||--o{ MACHINERY_BOOKING : reserved_by
```

### Marketplace and commerce

```mermaid
erDiagram
    FARMER ||--o{ AGRI_PRODUCT_LISTING : sells
    FARMER ||--o{ AGRI_PRODUCT_REQUEST : buys
    AGRI_PRODUCT_REQUEST ||--o{ AGRI_PRODUCT_REQUEST_MATCH : matched_with
    AGRI_PRODUCT_LISTING ||--o{ AGRI_PRODUCT_REQUEST_MATCH : supplies
    AGRI_PRODUCT_REQUEST ||--o{ AGRI_PRODUCT_REQUEST_HISTORY : logs
    FARMER ||--o{ CART : owns
    CART ||--o{ CART_ITEM : holds
    PRODUCT_CATALOG ||--o{ CART_ITEM : referenced_by
    FARMER ||--o{ ORDER : places
    ORDER ||--o{ ORDER_ITEM : contains
    PRODUCT_CATALOG ||--o{ ORDER_ITEM : referenced_by
    ORDER ||--o{ PAYMENT_TRANSACTION : settled_by
    PAYMENT_TRANSACTION ||--o{ FINANCE_RECONCILIATION : reconciled_in
```

### Conversational AI and ML governance

```mermaid
erDiagram
    FARMER ||--o{ CONVERSATION_SESSION : chats
    CONVERSATION_SESSION ||--o{ CHAT_MESSAGE : contains
    FARMER ||--o{ FARMER_MEMORY : has
    KNOWLEDGE_DOCUMENT ||--o{ KNOWLEDGE_CHUNK : split_into
    ML_MODEL_REGISTRY ||--o{ PREDICTION_AUDIT_LOG : records
    FARMER |o--o{ PREDICTION_AUDIT_LOG : subject_of
```

### Geography and district operations

```mermaid
erDiagram
    GEO_STATE ||--o{ GEO_DISTRICT : contains
    GEO_DISTRICT ||--o{ GEO_REVENUE_DIVISION : contains
    GEO_DISTRICT ||--o{ GEO_MANDAL : contains
    GEO_REVENUE_DIVISION |o--o{ GEO_MANDAL : groups
    GEO_MANDAL ||--o{ GEO_VILLAGE : contains
    GEO_DISTRICT ||--o{ DISTRICT_SERVICE_CONFIG : configures
    GEO_DISTRICT ||--o{ DISTRICT_STAFF_ASSIGNMENT : staffs
    FARMER ||--o{ FARM : owns
    FARM ||--o{ CROP_CYCLE : grows
    CROP ||--o{ CROP_CYCLE : planted_in
    FARM ||--o{ SOIL_TEST : sampled_by
    FARMER ||--o{ ADVISORY_CASE : opens
    EXPERT |o--o{ ADVISORY_CASE : handles
    FARMER ||--o{ FIELD_VISIT : receives
    FARMER ||--o{ SUPPORT_TICKET : raises
```

### Access control

```mermaid
erDiagram
    RBAC_ROLE ||--o{ RBAC_ROLE_PERMISSION : grants
    RBAC_PERMISSION ||--o{ RBAC_ROLE_PERMISSION : granted_by
```

Roles and permissions are defined in code (the RBAC catalogue) and may be overridden per role in these tables. Staff accounts reference a role key; access decisions are written to an access audit log.

## Database interactions

- Services query through Prisma with data-environment filters applied from the forwarded header.
- Cross-domain reads that the gateway, identity or analytics services need (dashboards, administration) use the full schema; domain services keep narrower schemas.
- Demo datasets are seeded by scripts that tag every row with a demo batch, allowing clean removal.
- Schema changes are written as versioned SQL migration scripts kept alongside the canonical Prisma schema, and applied through the direct (non-pooled) connection.

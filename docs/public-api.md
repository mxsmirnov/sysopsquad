# Public API & Component Guide

This guide consolidates every externally visible API surface, long-running job, and cross-domain component described in the Sysops Squad target architecture. It is organized by architectural quantum to keep the customer, expert (Sysops), admin, billing, notification, and analytics responsibilities clear. Use it as the canonical contract between product teams and integration partners.

---

## Domain Map

| Domain / Quantum | Gateway & Base URL (example) | Exposed Interfaces | Primary Consumers |
| --- | --- | --- | --- |
| Customer Experience | `customer.api.sysops.example.com` | REST JSON + WebSocket callbacks | Customer Web Portal, mobile app |
| Sysops Expert Operations | `sysops.api.sysops.example.com` | REST JSON | Expert mobile app, scheduling tooling |
| Administration & Reporting | `admin.api.sysops.example.com` | REST JSON + CSV export | Helpdesk console, managers |
| Billing & Payments | `billing.api.sysops.internal` | REST JSON (mTLS) + nightly payment job | Billing staff UI, Payment Job |
| Notification Fabric | `notifications.sysops.internal` | REST JSON + Message queues | All domains (producer) & SMS/Email adapters |
| Analytics & Reporting | `analytics.api.sysops.internal` | REST JSON + SQL-over-HTTP | BI tooling, Admin UI |

All public traffic terminates at the corresponding API Gateway ([ADR-12](../ADR/ADR-12-gateways.md)); gateways enforce authentication, rate limiting, audit logging, and route requests to the appropriate modular service (see [ADR-10](../ADR/ADR-10-modular-services.md)).

---

## Common Conventions

- **Versioning**: Prefix every path with `/v1`. Breaking changes require a new versioned prefix.
- **Authentication**: OAuth 2.0 client credentials for first-party backends. End-user flows use Authorization Code + PKCE. Billing API additionally requires mutual TLS and hardware-backed service identities.
- **Media type**: `application/json; charset=utf-8`.
- **Idempotency**: Mutating endpoints accept an optional `Idempotency-Key` header; repeated keys must replay the original response.
- **Pagination**: Cursor-based (`?cursor=<opaque>&limit=50`). Default limit 25, max 200.
- **Errors**: Standard problem+json payload
  ```json
  {
    "type": "https://sysops.example.com/errors/validation",
    "title": "Validation error",
    "detail": "ticketType must be HARDWARE or SOFTWARE",
    "instance": "urn:trace:9f2b..."
  }
  ```
- **Timestamps**: ISO 8601 UTC with milliseconds (e.g., `2025-03-18T12:34:56.789Z`).

---

## 1. Customer API (Customer Quantum)

**Audience**: Web & mobile customers  
**Gateway**: Customer API Gateway  
**Primary data stores**: Customer DB ([ADR-6](../ADR/ADR-6-separate-customer-db.md)), replicated support contracts, cached ticket projections  
**Async responsibilities**: Emit ticket submissions, survey events, billing instrument requests ([ADR-5](../ADR/ADR-5-extract-customer-quantum.md))

### 1.1 Endpoints

| Method & Path | Purpose |
| --- | --- |
| `POST /v1/customers` | Register customer profile + support plan |
| `GET /v1/support-contracts` | List available support contracts |
| `PATCH /v1/customers/{customerId}` | Update profile, contact info |
| `POST /v1/customers/{customerId}/payment-sources` | Capture credit card stub (async tokenization in Billing) |
| `POST /v1/customers/{customerId}/tickets` | Submit new ticket (fire-and-forget) |
| `GET /v1/customers/{customerId}/tickets` | Paginated ticket list |
| `GET /v1/customers/{customerId}/tickets/{ticketId}` | Ticket detail, status timeline |
| `POST /v1/customers/{customerId}/tickets/{ticketId}/attachments` | Upload photos/logs |
| `POST /v1/customers/{customerId}/tickets/{ticketId}/comments` | Customer comment thread |
| `POST /v1/customers/{customerId}/surveys` | Submit satisfaction survey |
| `GET /v1/customers/{customerId}/invoices` | View billing history |

### 1.2 Create Customer Profile

**POST `/v1/customers`**

Request
```json
{
  "firstName": "Ada",
  "lastName": "Lovelace",
  "email": "ada@example.com",
  "phone": "+1-222-555-0199",
  "supportPlanId": "plan-premium",
  "preferredContact": "SMS"
}
```

Response `201 Created`
```json
{
  "customerId": "cust_4d92c4",
  "supportPlan": {
    "id": "plan-premium",
    "slaHours": 24
  },
  "createdAt": "2025-05-01T10:02:12.233Z"
}
```

Usage notes:
- Returns a short-lived provisioning token that the UI exchanges for authenticated access.
- Support plan catalog is cached client-side; invalidate cache when `ETag` changes.

### 1.3 Submit Ticket

**POST `/v1/customers/{customerId}/tickets`**

Request
```json
{
  "title": "TV flickers after firmware update",
  "category": "VIDEO",
  "priority": "NORMAL",
  "device": {
    "sku": "TV-55Q90",
    "serial": "SN123456789",
    "purchaseDate": "2024-11-02"
  },
  "description": "Screen flickers every 10 minutes..."
}
```

Response `202 Accepted`
```json
{
  "ticketId": "tkt_c2f88d",
  "status": "QUEUED",
  "trackingUrl": "https://customer.sysops.example.com/tickets/tkt_c2f88d"
}
```

Usage:
- API Gateway writes to the `queue.customer.ticket-submitted` broker (see §7). Customer DB stores a projection so the ticket instantly appears in history.
- Attachments must use pre-signed uploads via `POST .../attachments` to avoid bloating the message payload.

### 1.4 Submit Survey

**POST `/v1/customers/{customerId}/surveys`**

Request
```json
{
  "ticketId": "tkt_c2f88d",
  "score": 4,
  "nps": 8,
  "comments": "Expert arrived on time and fixed the issue."
}
```

Response `202 Accepted` (survey stored in analytics quantum asynchronously).

---

## 2. Sysops API (Expert Quantum)

**Audience**: Field expert mobile app, scheduling consoles  
**Gateway**: Sysops API Gateway  
**Primary components**: Ticket API, Ticket Processor (Receiver, Provider, Notifier, Expert Profile; see backup `component-ticket-processor.puml`)  
**Data stores**: Operational Sysops DB (tickets, assignments, KB)

### 2.1 Endpoints

| Method & Path | Purpose |
| --- | --- |
| `POST /v1/experts/login` | Exchange device attestation for JWT |
| `GET /v1/experts/{expertId}/assignments?status=PENDING` | List pending assignments |
| `PATCH /v1/experts/{expertId}/assignments/{assignmentId}` | Accept / decline |
| `POST /v1/experts/{expertId}/assignments/{assignmentId}/status` | Update ticket status (ON_ROUTE, IN_PROGRESS, COMPLETED) |
| `GET /v1/knowledge-base/articles` | Search KB |
| `GET /v1/tickets/{ticketId}` | Detailed ticket, history, customer notes |

Example — accept assignment:

Request
```json
{
  "status": "ACCEPTED",
  "etaMinutes": 45
}
```

Response
```json
{
  "assignmentId": "asn_91d733",
  "ticketId": "tkt_c2f88d",
  "status": "ACCEPTED",
  "acceptedAt": "2025-05-09T08:11:00Z"
}
```

Ticket status updates synchronously persist to the Sysops DB and emit a `TicketStatusChanged` event for downstream notification (§7).

---

## 3. Admin API (Administration Quantum)

**Audience**: Helpdesk, workforce planners, managers  
**Gateway**: Admin API Gateway  
**Data stores**: Admin DB, Reporting DB ([ADR-7](../ADR/ADR-7-separate-reporting-db.md))

### 3.1 Endpoints

| Method & Path | Purpose |
| --- | --- |
| `POST /v1/admin/users` | Provision admin/helpdesk accounts |
| `PATCH /v1/admin/users/{userId}` | Suspend/role change |
| `GET /v1/experts` | Search experts by skill/location |
| `PATCH /v1/experts/{expertId}` | Update skills, region, availability |
| `POST /v1/assignments/manual` | Manual re-route ticket |
| `GET /v1/reports/tickets` | Filterable ticket KPIs (CSV / JSON) |
| `GET /v1/reports/billing` | Finance snapshot (pulls from billing replica) |
| `GET /v1/reports/customer-satisfaction` | Aggregated survey stats |

Reports accept date ranges, grouping dimensions (`interval=day|week|month`), and respond with aggregated measures plus links to downloadable CSV.

---

## 4. Billing API & Payment Job (Billing Quantum)

**Audience**: Billing UI, Payment Job, Customer Gateway (limited)  
**Gateway**: Billing API Gateway (mTLS, VPN access for admins)  
**Components**: Billing Service, Vaulted Card Store, Payment Job ([ADR-4](../ADR/ADR-4-extract-billing-quanta.md), [ADR-11](../ADR/ADR-11-extract-payment-job.md))  
**Async**: Emits invoice events, subscribes to customer payment-source messages

### 4.1 Endpoints

| Method & Path | Purpose |
| --- | --- |
| `POST /v1/tokenize-card` | Receive encrypted PAN payload, return `billingSourceId` |
| `GET /v1/customers/{customerId}/billing-sources` | View masked cards |
| `DELETE /v1/customers/{customerId}/billing-sources/{sourceId}` | Remove card |
| `GET /v1/customers/{customerId}/invoices` | Authoritative invoice data |
| `POST /v1/manual-charges` | Ad-hoc charge (admin only) |
| `POST /v1/payments/retry` | Retry failed invoice |

### 4.2 Nightly Payment Job

- Triggers on the first of each month (configurable cron).
- Steps:
  1. Read billable customers/support plans due this window.
  2. Fetch vaulted card via Billing API.
  3. Authorize & capture payment with PSP.
  4. Persist invoice status, schedule retries with exponential backoff.
  5. Emit `InvoiceReady` event for the customer notification flow.
- Rerunnable: job keeps idempotency tokens per invoice cycle.

---

## 5. Notification Service

**Audience**: System services (producer) and external channels (SMS, email)  
**Interfaces**:
- `POST /v1/notifications/test` (health)
- `POST /v1/channels/email` – render template, queue send
- `POST /v1/channels/sms`
- `GET /v1/templates/{templateId}` – fetch template metadata

Services do not call Notification APIs synchronously in critical paths; instead they publish standardized events (TicketAssigned, InvoiceReady, SurveyRequested) that the Notification Service consumes and maps to channel deliveries. Retries follow exponential schedule with dead-letter queue for investigation.

---

## 6. Analytics & Reporting API

**Audience**: Admin UI, BI tooling  
**Base**: `analytics.api.sysops.internal`  
**Endpoints**:

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/v1/dashboards/customer-health` | Aggregated KPIs (active tickets, SLA breaches) |
| `POST` | `/v1/queries` | Submit SQL-like analytic query (async job) |
| `GET` | `/v1/queries/{jobId}` | Poll job status/results |
| `GET` | `/v1/surveys` | Raw survey feed filtered by score, timeframe |

Survey ingestion occurs via the `event.customer.survey-submitted` queue; ETL jobs land data into the reporting DB, isolating workload from operational stores ([ADR-7](../ADR/ADR-7-separate-reporting-db.md)).

---

## 7. Asynchronous Messaging Contracts

| Channel | Producer | Consumer(s) | Payload Highlights |
| --- | --- | --- | --- |
| `queue.customer.ticket-submitted` | Customer API | Ticket Receiver (Ticket Processor) | `ticketId`, `customerContext`, `device`, `priority` |
| `queue.ticket.assignment-ready` | Ticket Processor | Notification Service, Sysops API | `assignmentId`, `expertId`, `windowStart`, `windowEnd` |
| `queue.ticket.status-changed` | Sysops API | Customer API, Analytics | `ticketId`, `oldStatus`, `newStatus`, `actorId` |
| `queue.billing.card-tokenize` | Customer API | Billing API | `customerId`, `cardNonce` |
| `queue.billing.invoice-ready` | Payment Job | Notification Service, Customer API | `invoiceId`, `amount`, `dueDate`, `downloadUrl` |
| `queue.customer.survey-submitted` | Customer API | Analytics | `surveyId`, `ticketId`, `score`, `nps`, `comments` |

### Example — `ticket-submitted`

```json
{
  "eventId": "evt_7fe0b4",
  "timestamp": "2025-05-09T08:07:12.993Z",
  "ticket": {
    "ticketId": "tkt_c2f88d",
    "customerId": "cust_4d92c4",
    "priority": "NORMAL",
    "category": "VIDEO",
    "description": "Screen flickers every 10 minutes",
    "attachments": [
      {
        "type": "IMAGE",
        "url": "https://cdn.sysops.example.com/tickets/tkt_c2f88d/photo1.jpg"
      }
    ]
  }
}
```

Message contracts use JSON Schema stored alongside the services; schema changes must respect compatibility rules (additive fields only).

---

## 8. Internal Components & Functions

### 8.1 Ticket Processor (Sysops Quantum)

Derived from the PlantUML component diagram in `backup/component-ticket-processor.puml`, the processor contains:

| Component | Function |
| --- | --- |
| Ticket Receiver | Subscribes to customer and status queues; validates and writes inbound events into the Sysops DB. |
| Ticket Provider | Provides transactional read/write access for Ticket API. |
| Expert Profile | Caches skills, geography, availability for assignment logic. |
| Ticket Component (Orchestrator) | Applies assignment heuristics, orchestrates hand-off to batch job or notifier. |
| Ticket Notifier | Emits assignment events to the message bus for notifications and expert devices. |

All components share the Sysops operational database and rely on synchronous calls within the boundary while exposing only the Sysops API externally.

### 8.2 Payment Job

- Stateless container/VM executing cron schedule.
- Uses Billing API to fetch billable accounts, PSP SDK for charge capture.
- Retries failed PSP interactions up to 5 times with jitter; after that, raises an alert and writes to a dead-letter queue for manual remediation.

### 8.3 Survey ETL

- Consumes `queue.customer.survey-submitted`.
- Writes raw events to blob storage, transforms into analytics schema, upserts into Reporting DB nightly.

---

## 9. Usage Scenarios

### 9.1 Customer Registers & Submits a Ticket
1. Customer UI calls `POST /v1/customers` to get `customerId`.
2. UI immediately adds a card via `POST /payment-sources`; the card nonce is relayed to Billing via `queue.billing.card-tokenize`.
3. Customer files a ticket through `POST /tickets`; UI polls `GET /tickets/{ticketId}` until status transitions from `QUEUED` to `PENDING_ASSIGNMENT`.
4. Notifications arrive when `queue.ticket.assignment-ready` triggers; customer sees expert ETA.

### 9.2 Expert Resolves a Ticket
1. Expert mobile app polls `GET /experts/{id}/assignments?status=PENDING`.
2. Expert accepts via `PATCH /assignments/{assignmentId}`; Ticket Processor emits `ticket.status-changed`.
3. Expert progresses statuses (`ON_ROUTE`, `IN_PROGRESS`, `COMPLETED`) through `POST /assignments/{assignmentId}/status`.
4. Customer receives completion email; survey link triggers `POST /customers/{id}/surveys`.

### 9.3 Monthly Billing
1. Payment Job queries Billing service for due accounts.
2. For each success, creates invoice and emits `queue.billing.invoice-ready`.
3. Customer API mirrors invoice metadata so customers can download via `GET /customers/{id}/invoices`.
4. Failed payments are retried via `POST /v1/payments/retry` or escalated to Admin API for follow-up.

---

## 10. Testing & Sandbox Guidelines

- Each gateway exposes a `/v1/health` and `/v1/openapi` endpoint for automated documentation.
- Use dedicated sandbox hostnames (`*.sandbox.sysops.example.com`) with mock PSP and SMS providers.
- Seed data utilities:
  - `POST /v1/sandbox/customers` (Customer API) creates random demo customers.
  - `POST /v1/sandbox/tickets` (Sysops API) injects tickets for load testing.
- Contract tests should validate both REST schemas and message payloads; publish schema versions in the `schemas/` bucket and pin CI to them.

---

By adhering to these contracts, each domain team can evolve independently while preserving the guarantees established in the ADRs and architectural blueprint.

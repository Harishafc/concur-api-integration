# SAP Concur API Inventory — Expense & Travel

Compiled from the official SAP Concur developer docs source
(`SAP-docs/preview.developer.concur.com`, `src/api-reference/`), scoped to
the modules the client actually uses: **Concur Expense** and **Concur Travel**.

Base URL pattern: `https://{datacenterURI}/...` (datacenter-specific, e.g.
`us.api.concursolutions.com`, `us2.api.concursolutions.com`,
`emea.api.concursolutions.com`). Legacy v1–v3 endpoints instead use
`https://www.concursolutions.com/api/...`.

Auth: OAuth 2.0 Bearer token (Company token for server-to-server, User token
for on-behalf-of-user calls). Scopes are granted per API — see
`src/api-reference/authentication/scopes.markdown` for the full scope catalog.

Legend: **[Current]** = actively recommended version to build against.
**[Legacy]** = older version, still live but superseded by a v4 (or v3)
equivalent — avoid for new integrations unless a v4 equivalent doesn't exist.

---

## 1. Authentication

| Resource | Notes |
|---|---|
| OAuth 2.0 Company Token | `company-auth.markdown` — server-to-server, no end-user context |
| OAuth 2.0 User Token / Authorization Code | `getting-started.markdown`, `authorization-pre-2017.markdown` |
| Refresh Token rotation / tool | `rotating-secrets.markdown`, `company-refresh-tool.md` |
| Scopes catalog | `scopes.markdown` — defines every `expense.*` / `travel*.*` scope |
| App Center / App Management | `app-center-learn-more.markdown`, `oauth2-app-mgmt-tool.md` |

---

## 1a. Event Subscription Service (ESS) — Webhooks

Source: `src/api-reference/common/{ess,event-pubsub}/getting-started.markdown`.

Push-based alternative to polling. SAP Concur calls **your** public HTTPS
endpoint when an event occurs, instead of you repeatedly calling Concur.

| Aspect | Detail |
|---|---|
| Model | Topic-based pub/sub. Topics are streams of events for an entity, e.g. `Concur.expense.report`, `Concur.travel.request`, `Concur.user`. |
| Event | A state change with an `EventType`, e.g. Report Created, Report Submitted, Report Status Change. |
| Delivery | Outbound callout from SAP Concur to a client/partner-hosted public HTTPS endpoint. At-least-once delivery, retried on `5xx`/`401`/`403`/`429`; not retried on `2xx` (success) or other `4xx` (rejected as malformed). |
| Retention | Events retried for up to 72 hours (event-pubsub doc) / at least 3 days (ess doc) from publish time, then dropped. Delivery attempts logged ~30 days. |
| Endpoint requirements | Public HTTPS, CA-signed cert (no self-signed), reachable via DNS, should acknowledge in <3 seconds, recommend a queue behind the endpoint since Concur delivers via ~24 concurrent threads by default. |
| Auth of *inbound* calls from Concur | Client x509 cert (fixed CN) and/or a digital signature in the `Concur-Signature` header, verifiable with Concur's published public key. |
| Access control | Caller needs `events.topic.read` (ESS API-level scope) **plus** a resource-level scope matching the topic, e.g. `expense.report.read` for the `expense.report` topic. |
| Subscribing | Not self-service via API — you must work with your SAP Concur technical/web-services contact (or partner enablement contact) to subscribe your endpoint to specific topic(s). |

**Why it matters for this project**: every "poll and alert" idea in this
doc (unassigned card charges, stuck exceptions, approval bottlenecks) could
instead be event-driven — subscribe to report status-change events and react
immediately, instead of running a scheduled fetch job. Trade-off: requires
hosting a real public endpoint and a one-time enablement conversation with
SAP Concur, versus a polling job that needs nothing but API credentials.
Good candidate for a v2 of the alerting build once the polling MVP proves
the concept.

---

## 2. Expense APIs

### 2.1 Expense Reports v4 **[Current]** — `expensereports/v4`

The core of Concur Expense automation. Base path:
`/expensereports/v4/users/{userID}/context/{contextType}/reports/...`
(`contextType`: `TRAVELER`, `MANAGER`, `PROCESSOR`, `PROXY`) plus a parallel
"system user" path `/expensereports/v4/reports/{reportId}/...` for
integrations acting without a specific user context.

| Endpoint | Method | Path | Purpose |
|---|---|---|---|
| Get report by ID | GET | `.../reports/{reportId}` | Retrieve report header |
| Create report | POST | `.../reports` | Create new expense report |
| Update unsubmitted report | PATCH | `.../reports/{reportId}` | Edit header (name, business purpose, etc.) |
| Update submitted report | PATCH | `/reports/{reportId}` | Edit submitted report header |
| Delete report | DELETE | `/reports/{reportId}` | Delete unsubmitted report |
| Get reports to approve | GET | `.../reportsToApprove` | Approver's queue |
| Get report form fields | GET | `.../reports/{reportId}/formFields` | Dynamic form schema |
| **Expenses** — get all on report | GET | `.../reports/{reportId}/expenses` | List line items |
| Get expense by ID | GET | `.../expenses/{expenseId}` | Single line item |
| Update submitted expense | PATCH | `/reports/{reportId}/expenses/{expenseId}` | Edit line item |
| Delete expense | DELETE | `/reports/{reportId}/expenses/{expenseId}` | Remove line item |
| Get expense form fields | GET | `.../expenses/{expenseId}/formFields` | Dynamic form schema |
| **Allocations** — get for expense | GET | `.../expenses/{expenseId}/allocations` | Cost-object splits |
| Get allocation by ID | GET | `.../allocations/{allocationId}` | Single allocation |
| Update allocation | PATCH | `.../allocations/{allocationId}` | Edit split |
| **Itemizations** — get for expense | GET | `.../expenses/{expenseId}/itemizations` | Line-item breakdown (e.g. hotel folio) |
| **Comments** — get report comments | GET | `.../reports/{reportId}/comments` | Header comments |
| Post/update/delete report comment | POST/PUT/DELETE | `.../reports/{reportId}/comments` | Manage header comments |
| Get/post/update/delete expense comments | GET/POST/PUT/DELETE | `.../expenses/{expenseId}/comments` | Line-item comments |
| **Exceptions** — get report/expense/allocation exceptions | GET | `.../exceptions` (report, expense, allocation levels) | Policy violation flags |
| Add/delete exception | POST/DELETE | `.../exceptions/{exceptionCode}` | Manual exception management |
| **Attendee Associations** — associate/disassociate | POST/DELETE | `.../expenses/{expenseId}/attendees` | Link attendees to an expense |
| **Cash Advance Associations** — get/associate/disassociate | GET/POST/DELETE | `/reports/{reportId}/cashAdvances` | Tie cash advances to a report |
| **Request Associations** — get | GET | `.../reports/{reportId}/requestassociations` | Linked Concur Request (pre-trip approval) |
| **Expense Tax** — update tax detail | PATCH | `/reports/{reportId}/expenses/{expenseId}/tax/{taxAuthorityId}` | VAT/tax adjustments |
| **Workflows** — approve / send back / recall | PATCH | `.../reports/{reportId}/approve`, `.../sendBack`, `.../recall` | Approval actions |
| Submit report | PATCH | `/users/{userId}/reports/{reportId}/submit` | Submit for approval |
| Get cost objects for approver | GET | `/users/{userId}/reports/{reportId}/costObjectsForApprover` | Approver cost-object view |

### 2.2 Expense Configuration v4 **[Current]** — `expenseconfig/v4`

| Endpoint | Method | Path |
|---|---|---|
| List policies | GET | `/users/{userID}/policies` |
| List expense types for a policy | GET | `/users/{userID}/policies/{policyId}/expensetypes` |
| List payment types | GET | `/users/{userID}/paymenttypes` |
| List attendee types | GET | `/users/{userID}/attendeetypes` |
| Get expense group for user | GET | `/users/{userID}/groupconfigs` |
| List expense groups for company | GET | `/companies/{companyId}/groupconfigs` |
| Get expense group by ID | GET | `/companies/{companyId}/groupconfigs/{hierarchyNodeId}` |

### 2.3 Other current (v4) Expense modules

| Module | Path base | Purpose |
|---|---|---|
| Quick Expense v4 | `/quickexpense/v4/users/{userID}/context/{contextType}/quickexpenses` (+ `/image`) | Create expenses from receipt images/mobile capture |
| Travel Allowance v4 | `/api/v4/travelallowance/allowancedays/companyUUID/{companyUUID}/contexts/{Context}/{ContextId}` | Per-diem / travel allowance days |
| Exchange Rate v4 | `v4.exchange-rate.md` | Query/set exchange rates used on reports |
| Currency Admin Configuration v4 | `v4.admin-config.md` | Admin-level currency config |

### 2.4 Legacy (v1–v3) Expense modules — still live, avoid for new builds

| Module | Version | Notes |
|---|---|---|
| Attendees | v1, v1.1, v2, v3 | v3 is REST/JSON (`/api/v3.0/expense/attendees`); v4 attendee *associations* exist but attendee CRUD itself has no v4 |
| Attendee Types | v1, v3 | `/api/v3.0/expense/attendeetypes` (full CRUD) |
| Allocations | v3 | `/api/v3.0/expense/allocations` — superseded by v4 allocations under expensereports |
| Reports | v1.1, v2, v3 | Superseded by Reports v4 |
| Expense Entries / Itemizations | v3, v1.1 | Superseded by Expenses v4 / Itemizations under expensereports v4 |
| Expense Entry Attendee | v2, v3 | Superseded by v4 Attendee Associations |
| Expense Group Configurations | v1.1, v3 | Config metadata, still used alongside v4 |
| Digital Tax Invoices | 1 version | `/api/v3.0/expense/digitaltaxinvoices` |
| Payment Batches | v1 (1.1/1.2) | `/api/v1/expense/paymentbatches` equivalent — batch payment file retrieval |
| Company Card Transaction resource | 1 version | Read-only card transaction feed |
| Expense Delegators | 1 version | Delegate access list |

---

## 3. Travel APIs

### 3.1 Itinerary v4 **[Current]** — `itinerary-v4`

Modern REST itinerary retrieval (replaces the legacy SOAP/XML itinerary
service below). Confirm exact verbs/paths from
`src/api-reference/travel/itinerary-v4/v4.itinerary.md` (doc used relative
URI blocks that didn't resolve to full paths in this pass — needs a direct
read before building against it).

### 3.2 Travel Profile **[Current/Legacy mix]**

| Module | Version | Path base | Purpose |
|---|---|---|---|
| Profile Resource | v1 | `/api/travelprofile/v1.0/profile` | Get traveler profile |
| Profile Resource | v2 | `/api/travelprofile/v2.0/profile` | **[Current]** Get traveler profile (superset of v1) |
| Profile Service | v2 | `v2.profile-service.markdown` | Higher-level profile service description |
| Reference Resource | v2 | `v2.reference-resource.markdown` | Reference/lookup data for profile fields |
| Loyalty Program Resource | v1 | `v1.loyalty-program-resource.markdown` | Post loyalty program updates from supplier/TMC |
| Company Notification | v1 | `/api/company/v1.0/subscribe` | Subscribe company to itinerary/FOP/profile change events |
| User Notification | v1 | `/api/travelprofile/v1.0/subscribe` (+ `/unsubscribe`) | Subscribe/unsubscribe user-level change notifications |

### 3.3 Itinerary / Booking / Trip (legacy, XML/SOAP-flavored) — `itinerary`

| Module | Path base | Purpose |
|---|---|---|
| Itinerary Service v1 | `itinerary.markdown` | Legacy itinerary read |
| Booking | `booking.markdown` | Create / get / update / cancel a booking |
| Booking Resource v1.1 | `booking-resource.markdown` | Booking detail schema |
| Trips v1.1 | `/api/travel/trip/v1.1/` | Get trip summaries (by date range, booking type, created date, paging), get trip details, create/cancel trip |
| Trip Extras | `trip-extras.md` | Additional trip data (POST/PUT) |
| Itinerary Web Service (TMC/Third-Party) | `itinerary-tmc-thirdparty/index.markdown` | XML-based booking push/cancellation from TMC or third-party suppliers |

### 3.4 Travel Receipts **[Current]** — `travelreceipts/v1`

| Endpoint | Method | Path | Purpose |
|---|---|---|---|
| Get receipt request | GET | `/travelreceipts/v1/receiptrequests/{ts}/{key}` | Retrieve e-receipt data pushed by supplier |

---

## 4. Recommendation for this integration

Given the client uses **Concur Expense + Concur Travel** and the goal is
process efficiency, the highest-value targets are almost certainly:

- **Expense Reports v4** (reports, expenses, allocations, workflows,
  exceptions) — this is where report submission/approval automation lives.
- **Expense Configuration v4** — needed to resolve policy/expense-type/
  payment-type IDs used by the Reports v4 payloads.
- **Travel Profile v2** — read traveler data to reconcile with expense data.
- **Itinerary v4** and **Travel Receipts v1** — if the client wants trip
  data or e-receipts flowing into the same automation.

Next step: confirm with the client which specific manual process they want
automated (e.g. auto-submission, exception handling, approval routing,
travel-to-expense reconciliation) so we can narrow this list to a concrete
set of endpoints and design the integration flow / data model.

---

*Source: `SAP-docs/preview.developer.concur.com` (public GitHub mirror of
developer.concur.com), `src/api-reference/{expense,travel,travel-profile,
travel-receipts}`. Some legacy-doc paths (marked "needs direct read") use
relative URI templates that require opening the source file directly to
confirm the full method/path — flagged inline above.*

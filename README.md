# PSP — Professional Services Platform

**Practice management for law firms and consulting companies: matters, clients, staff, documents, invoicing with Serbian e-invoicing (SEF), annual leave, an internal news feed and real-time notifications.**

> **Status:** commercial product in active development (started September 2026).
> This repository contains the public documentation and architecture overview. The frontend and backend source code are kept in private repositories (see [Code Access](#code-access)).

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Tech Stack](#tech-stack)
3. [System Architecture](#system-architecture)
   - [Services and Modules](#services-and-modules)
   - [Authentication and Client–Server Communication](#authentication-and-clientserver-communication)
   - [Event-Driven Communication](#event-driven-communication)
   - [Real-Time Notifications](#real-time-notifications)
   - [News Feed](#news-feed)
   - [Electronic Invoicing (SEF) Flow](#electronic-invoicing-sef-flow)
   - [Data Model](#data-model)
   - [Lifecycles](#lifecycles)
4. [Key Technical Features and Solutions](#key-technical-features-and-solutions)
5. [Development Status](#development-status)
6. [Code Access](#code-access)

---

## Project Overview

### The problem

Small and mid-sized law firms usually manage their work across disconnected tools: spreadsheets for time and fees, a separate accounting program for invoices, shared folders for documents and e-mail for internal approvals. Since 2023 every invoice between companies in Serbia must also go through the government e-invoicing system (**SEF**), which adds another manual step and another place where invoices can get stuck.

### The solution

PSP puts the daily work of a firm into one application built around the **Matter** — a legal case, consulting engagement or project:

- **Matters** with participants (clients, opposing parties, contacts), the assigned team, hourly rates by position or by person, sub-matters and a controlled lifecycle.
- **Clients and parties** — people and organizations, with bank accounts.
- **Staff and user accounts** with roles (administrator, partner, staff, finance, HR) and access to one or more legal entities (companies) of the same organization.
- **Work activities** recorded on matters, with activity reports exported to Word and PDF.
- **Invoicing** — invoices, advance invoices, pro-forma invoices, credit and debit notes, payments and receivables, PDF documents and **direct submission to SEF**, including synchronization of incoming invoices.
- **Document management** backed by **Alfresco** (organization, staff and matter documents, administrator-defined categories).
- **Annual leave** — work calendar, entitlements with carry-over, requests with substitutes and unanimous approval, cancellation and early return, team calendar.
- **Tasks and real-time badges** — approvals become tasks, and the menu shows how many are waiting, updated live.
- **News feed** — an internal bulletin board for the selected company: announcements, events and birthday greetings with images, reactions and comments, an unread badge in the menu and live notifications for important posts. Birthdays are announced only with the employee's own consent.
- **Audit log** of security and business events, and a **dashboard** with revenue and receivables per currency.

The product is **single-tenant**: each customer gets its own deployment and database. One installation can hold several legal entities (companies), and all business data is scoped to the company the user has selected.

---

## Tech Stack

### Backend

| Area | Technology |
| --- | --- |
| Language and framework | **Java 21**, **Spring Boot 3.5** (Spring MVC, Spring Data JPA, Spring Security, Spring WebSocket, Spring Kafka) |
| Build | Maven multi-module reactor (30+ modules) |
| Persistence | **PostgreSQL 17**, Hibernate (schema validation only), **Flyway** migrations owned by each module |
| Messaging | **Apache Kafka** (transactional outbox, idempotent consumers, dead-letter topics) |
| Real time | **WebSocket + STOMP** (in-memory broker, ticket-based authentication) |
| Sessions | **Spring Session JDBC** (server-side sessions stored in PostgreSQL) |
| Documents | **Alfresco Content Services** (REST API) |
| Documents output | Apache POI (Word reports, Excel import), OpenHTMLtoPDF (invoice PDFs), LibreOffice headless conversion |
| Integrations | Serbian government e-invoicing **SEF Public API**, **UBL 2.1** XML (invoice, credit note) |
| API | REST under `/api/v1`, **RFC 9457 Problem Details**, Bean Validation, **OpenAPI / Swagger UI** (springdoc) |
| Testing | JUnit 5, Mockito, Spring Boot Test, **Testcontainers** (PostgreSQL) |
| Tooling | Lombok, Docker (Kafka, Alfresco), Git |

### Frontend

| Area | Technology |
| --- | --- |
| Framework | **Angular 22** — standalone components, **Signals**, RxJS, strict TypeScript |
| UI | **PrimeNG 22** with a custom design system (design tokens, Inter typography) |
| Internationalization | **Transloco** runtime i18n — Serbian (Latin), English, Russian |
| Real time | `@stomp/stompjs` |
| State | Signals and services (no NgRx) |
| Testing | **Vitest** with the Angular unit-test builder |
| Tooling | Angular CLI, Prettier, dev-server proxy for the API and WebSocket |

### Databases

Each service owns its own PostgreSQL database and migrations:

| Database | Owner | Content |
| --- | --- | --- |
| `professional_services` | Backoffice | Business data, sessions, event outbox |
| `psp_sef` | SEF service | Durable SEF submissions, synchronization jobs and status changes observed on SEF |
| `psp_tasks` | Task service | Tasks opened and closed by events |
| `psp_audit` | Audit service | Audit events |

---

## System Architecture

PSP is a **modular monolith** (the backoffice) surrounded by a few **independent services** where a separate lifecycle, database or availability profile is justified: the government integration, the task service, the audit log and the real-time gateway.

```mermaid
flowchart LR
    subgraph Browser
        SPA["Angular 22 SPA"]
    end

    RP["Reverse proxy (HTTPS)"]
    SPA -- "REST /api/v1" --> RP
    SPA -. "WebSocket /ws (STOMP)" .-> RP

    RP --> BO["Backoffice<br/>Spring Boot modular monolith"]
    RP --> RT["psp-realtime<br/>WebSocket gateway"]

    BO --> BODB[("PostgreSQL<br/>business data, sessions, outbox")]
    BO --> ALF["Alfresco<br/>document content"]
    BO -- "outbox events" --> K[["Kafka"]]

    K --> AUD["psp-audit"]
    AUD --> AUDDB[("PostgreSQL<br/>audit")]
    K --> TSK["psp-tasks"]
    TSK --> TSKDB[("PostgreSQL<br/>tasks")]
    TSK -- "task count snapshots" --> K
    K -- "count snapshots, news events" --> RT

    BO -- "REST + service token" --> TSK
    BO -- "REST + service token" --> AUD
    BO -- "invoice XML + service token" --> SEFS["psp-sef"]
    SEFS --> SEFDB[("PostgreSQL<br/>submissions, sync jobs")]
    SEFS -- "SEF Public API" --> GOV["Government e-invoicing system (SEF)"]
    SEFS -- "status, failures, incoming invoices" --> BO
    RT -- "current counts on connect" --> TSK
```

### Services and Modules

| Deployable | Responsibility |
| --- | --- |
| **Backoffice** | The main application: REST API, security, matters, parties, staff, companies, documents, invoicing, leave, news feed, dashboard. Assembled from domain modules. |
| **psp-sef** | Isolated integration with the government e-invoicing system: accepts invoices from the backoffice, sends them with retries, follows their status, discovers incoming invoices and detects status changes made outside the application. Holds the SEF API keys; nothing else does. |
| **psp-tasks** | Generic task service. Modules open and close tasks through events; the service knows nothing about leave or invoices. |
| **psp-audit** | Stores audit events from the event stream; the backoffice reads them for the audit screen. |
| **psp-realtime** | WebSocket/STOMP gateway that pushes live updates to the browser: the number of open tasks and signals about news (new posts, comments and reactions). |

The backend reactor is split by **domain** and by **contract vs. implementation**. Every domain has a `lib*` module with DTOs and service interfaces and a `psp-*` module with controllers, entities, repositories and adapters:

```mermaid
flowchart TB
    subgraph Contracts["Contract modules: DTOs and interfaces"]
        direction LR
        c1["libshared"]
        c2["libsecurity"]
        c3["libparty, libcompany, libstaff"]
        c4["libmatter, libdocument"]
        c5["libfinance, libsef"]
        c6["libleave, libfeed, libtasks"]
        c7["libevents, librealtime"]
    end
    subgraph Implementations["Implementation modules: controllers, entities, repositories, adapters"]
        direction LR
        i1["psp-security"]
        i2["psp-party, psp-company, psp-staff"]
        i3["psp-matter, psp-document, psp-alfresco"]
        i4["psp-finance"]
        i5["psp-leave, psp-feed"]
        i6["psp-event-publisher"]
    end
    BO["psp-backoffice: executable assembly"] --> Implementations
    Implementations --> Contracts
```

Rules enforced by the structure:

- Contract modules never depend on implementation modules.
- Implementation modules depend on contracts and only on the domains they really need; cross-domain rules go through ports defined in the contract module (avoiding dependency cycles).
- Each implementation module owns the Flyway migrations of its tables. Hibernate only validates the schema.
- JPA entities own their mapping to and from DTOs; relationships are resolved by services, never inferred from incoming identifiers.

### Authentication and Client–Server Communication

The SPA uses **server-side sessions**, not JWTs: the session lives in PostgreSQL (Spring Session JDBC), so it survives restarts and can be invalidated centrally. Because the session cookie is sent automatically, every state-changing request is protected by a **CSRF token** (cookie-to-header pattern adapted for an SPA).

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser (Angular)
    participant BO as Backoffice
    participant DB as PostgreSQL

    B->>BO: GET /api/v1/auth/csrf
    BO-->>B: XSRF-TOKEN cookie
    B->>BO: POST /api/v1/auth/login (credentials, X-XSRF-TOKEN)
    BO->>DB: verify BCrypt hash, create session (Spring Session JDBC)
    BO-->>B: HttpOnly session cookie + current user, roles, companies
    opt user belongs to several companies
        B->>BO: POST /api/v1/auth/company-context
        BO-->>B: user with the selected company
    end
    B->>BO: GET /api/v1/matters (session cookie)
    BO->>BO: role check (method security) + company scope
    BO-->>B: data of the selected company only
    Note over B,BO: Errors are RFC 9457 Problem Details with stable codes,<br/>translated in the client. A 401 clears the client session.
```

Security highlights:

- **Role-based access** with method-level authorization, mirrored by route guards in the client for usability (the server is always authoritative).
- **Company scoping:** the selected company is part of the session; queries and commands are limited to it.
- **Initial administrator bootstrap:** on an empty database one administrator is created from configuration with expired credentials, so the first login forces a password change. No credentials live in migrations.
- **Service-to-service calls** carry dedicated tokens per caller, compared in constant time; each token grants only the endpoints that caller needs.

### Event-Driven Communication

Business modules never call Kafka directly. They write events into an **outbox table in the same database transaction** as the business change, and a dispatcher publishes them. A change and its event are therefore either both stored or both rolled back.

```mermaid
flowchart LR
    subgraph TX["One database transaction"]
        S["Domain service<br/>(e.g. leave request submitted)"] --> BR[("business tables")]
        S --> OB[("event_outbox")]
    end
    D["Outbox dispatcher<br/>(batches, retries)"] --> OB
    D -- "psp.events.v1" --> K[["Kafka"]]
    K --> A["psp-audit<br/>stores audit event"]
    K --> T["psp-tasks<br/>opens / closes tasks"]
    K --> N["psp-realtime<br/>news signals"]
    K -. "failed after retries" .-> DLT[["dead-letter topic"]]
```

Consumers are built for **at-least-once** delivery:

- Every event has a unique ID; processing is **idempotent** (a redelivered event changes nothing).
- Kafka does not order events with different keys, so a "task completed" event can arrive **before** the "task assigned" event it closes. The task service remembers such closures and applies them when the opening event arrives.
- Failing records are retried with exponential backoff and then moved to a dead-letter topic.

### Real-Time Notifications

The menu shows badges with the number of tasks waiting for the user (for example leave approvals). The design avoids a classic race: if the real-time gateway read the same events as the task service, it could announce a task before the task service had stored it. Instead, the **task service publishes a snapshot of the counts after its own transaction commits**, and the gateway only forwards it.

The WebSocket does not use the session cookie. The browser asks the backoffice for a **short-lived HMAC-signed ticket** (60 seconds, bound to the user and the selected company) and presents it in the STOMP `CONNECT` frame. The gateway verifies the signature locally — it needs neither the session store nor the backoffice database.

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant BO as Backoffice
    participant RT as psp-realtime
    participant T as psp-tasks
    participant K as Kafka

    B->>BO: POST /api/v1/realtime/ticket (session + CSRF)
    BO-->>B: signed ticket (user, company, expiry)
    B->>RT: STOMP CONNECT (ticket)
    RT->>RT: verify HMAC signature and expiry
    B->>RT: SUBSCRIBE /app/task-counts
    RT->>T: GET current counts (service token)
    RT-->>B: current counts
    B->>RT: SUBSCRIBE /user/queue/task-counts

    Note over BO,K: Later: an employee submits a leave request
    BO->>K: TASKS_ASSIGNED (via outbox)
    K->>T: store tasks, commit
    T->>K: count snapshot (key = account)
    K->>RT: snapshot
    RT-->>B: new counts → badge updates without reload
```

Details that make it robust:

- Messages are **snapshots, not increments**, so duplicates and replays are harmless; each carries `computedAt`, and the client ignores a snapshot older than the one it shows.
- The client reconnects with a **fresh ticket** every time (growing delay, immediate retry when the network returns or the tab becomes visible) and drops counts on sign-out or company change.
- Clients may subscribe only to their own destinations and cannot send messages. The only shared destination is the news topic of the company named in the client's own ticket; a client cannot listen to the news of another company.
- A failure to publish counts never blocks or fails the task flow — the badge simply catches up on the next change or reconnect.
- The same gateway also carries the news signals described in [News Feed](#news-feed). Unlike task counts, those signals contain no data and no number: they only say that something happened.

### News Feed

News is an internal bulletin board for the company the user has selected: office announcements, events and birthday greetings. It replaces mail threads and chat groups for "the office is closed on Friday" type of messages, and it reuses the infrastructure the platform already has: the outbox, Kafka, the real-time gateway, the file cache and the audit log.

**What it offers**

- **Posts of three kinds.** An announcement, an event (start, optional end, place) and a birthday greeting. Greetings are created only by the system.
- **Who publishes.** Administrators, HR and partners. Every employee of the company reads, reacts and comments. The author edits a post; the author or an administrator deletes it (soft delete, recorded in the audit log).
- **Images.** Up to four per post, PNG, JPEG or WebP, at most 5 MB each. The type is checked by the **content of the file** (magic bytes), never by the name or the declared type. Images are stored in the application's file cache and are **deliberately kept out of the document repository**, so the feed cannot become a side door for client documents. Files are deleted after the transaction commits (or immediately if it rolls back).
- **Reactions and comments.** Four fixed reactions, one per person per post. Comments have one level; the author of a post can switch them off, a comment is edited by its author and removed by its author, the author of the post or an administrator. Comments are rate-limited per account (HTTP 429), counted in the database so the limit holds across several instances.
- **Pinned and important posts.** At most three posts per company can be pinned. An **important** post pops up as a notification for everyone and stays in a bar on top until each person confirms it.
- **Unread badge.** The menu shows how many posts were published since the user last opened the news.
- **Paging.** The feed uses **keyset (cursor) pagination** over publication time and ID, so pages never skip or repeat posts, even when several posts share a timestamp. The browser loads further pages while the user scrolls.

**Everything is scoped to the selected company.** A post of another company behaves as if it did not exist (404), including its images, comments and reactions. Texts are stored as plain text and the client never renders them as HTML (links are recognized by splitting the text into segments).

**Real-time flow.** Publishing a post follows the same outbox pattern as the rest of the platform, and `psp-realtime` reads the event stream with its own consumer group:

```mermaid
sequenceDiagram
    autonumber
    participant A as Author (browser)
    participant BO as Backoffice
    participant K as Kafka
    participant RT as psp-realtime
    participant R as Colleague (browser)

    A->>BO: POST /api/v1/feed/posts
    BO->>BO: save post + FEED_POST_PUBLISHED in one transaction (outbox)
    BO->>K: event (outbox dispatcher)
    K->>RT: event (own consumer group)
    RT-->>R: signal on the company topic (post ID, important flag, no content)
    R->>BO: GET /api/v1/feed/unread
    BO-->>R: unread count and number of unconfirmed important posts
    Note over R: badge updates; an important post also shows a notification
```

- **Signals carry no content and no count.** The number of unread posts is different for every user (it depends on when they last looked and on who wrote the post), and the gateway knows nothing about that. After a signal the browser asks the backoffice, which computes the number and checks the access rights in one place. The same call runs on sign-in, after a reconnect and when the user leaves the page, so the badge always catches up.
- **A new post** is sent to the topic of its company (`/topic/feed.{companyId}`). **A comment or a reaction** is sent only to the author of the post (a per-user queue), and never when the author did it themselves. Only the first reaction of a person to a post produces a notification, so changing a reaction does not spam the author.
- **Which notification appears:** a pop-up for an important post, for a comment on one's own post and for a reaction to it; an ordinary post only raises the badge (or shows a "new posts" button when the user is already on the page).

**Birthdays and privacy.** Birthday greetings are the part designed with personal data in mind:

```mermaid
flowchart LR
    P["Employee profile<br/>date of birth + consent<br/>(consent is off by default)"] --> W["Daily worker 05:30<br/>and once at startup"]
    W -->|"active staff, consent given,<br/>birthday today"| C["one greeting per person,<br/>company and day"]
    C --> F["News feed + reactions and comments as congratulations"]
```

- **Consent belongs to the employee.** Only the employee can give or withdraw it, in their own profile; administrators can correct the date of birth but cannot give consent for someone else. Withdrawing it stops further greetings.
- **Minimal exposure.** The date of birth is returned only to the employee, administrators and HR (everyone else gets `null` from the API, not just a hidden field). The greeting names the person and the day, **never the year or the age**. Audit events record that the date or the consent changed but not the date itself.
- **Safe to rerun.** A unique index (company, person, day) makes the worker idempotent, so a restart or a second run on the same day creates nothing new; a deleted greeting is not recreated. People born on 29 February are celebrated on 28 February in common years.

### Electronic Invoicing (SEF) Flow

Since 2023, invoices between companies in Serbia must be submitted to the government system **SEF**. PSP generates the **UBL 2.1 XML** for each document type and hands it to the dedicated **psp-sef** service, which guarantees delivery even when SEF or the network is unavailable.

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant BO as Backoffice
    participant S as psp-sef
    participant G as SEF (government)

    U->>BO: issue invoice
    BO->>BO: freeze revision, generate PDF + UBL XML, store in Alfresco
    U->>BO: send to SEF
    BO->>S: submission (invoice ID as idempotency key + XML)
    S-->>BO: 202 Accepted, state NEW
    BO->>BO: invoice → SENDING_TO_SEF
    loop dispatch worker
        S->>G: send XML (same request ID on every retry)
        G-->>S: SEF invoice ID or error
    end
    loop status worker
        S->>G: read status
    end
    S->>BO: callback: status / failure / documents
    BO->>BO: invoice → SENT_TO_SEF or SEF_FAILED (new revision with the error)
```

```mermaid
stateDiagram-v2
    [*] --> NEW: accepted from the backoffice
    NEW --> SENDING: worker claims atomically
    SENDING --> SENT: SEF confirmed, invoice ID stored
    SENDING --> RETRY_WAIT: network error, timeout, 408, 429, 5xx
    RETRY_WAIT --> SENDING: backoff 1, 2, 4 ... 60 min
    SENDING --> FAILED: validation error
    SENT --> END: SEF reports delivery
    SENT --> FAILED: SEF reports a mistake
    FAILED --> [*]: failure reported to the backoffice
    END --> [*]
    note right of SENDING
        A claim abandoned by a stopped worker
        becomes eligible again after 2 minutes.
    end note
```

The same service also **discovers incoming invoices and invoices created directly on SEF**, downloads their XML and PDF, and the backoffice parses the UBL, matches or creates the business partner and records them.

#### Status changes made outside the application

An invoice can also change on SEF without PSP: the buyer approves or rejects an outgoing invoice, the seller reverses an incoming one, or someone uses the SEF portal directly. psp-sef learns about these changes from two sources and reconciles them with the application's own actions:

```mermaid
flowchart LR
    N["SEF notifications<br/>(near real time)"] --> INBOX["inbox<br/>verify status on SEF"]
    C["daily SEF change list<br/>(05:00, previous day)"] --> REC
    INBOX --> REC{"record once per<br/>SEF event ID"}
    REC -- "matches an own pending<br/>or confirmed action" --> OWN["ignored:<br/>confirmed by our own flow"]
    REC -- "otherwise" --> EXT["external change"]
    EXT --> BO["backoffice:<br/>new revision, new status"]
    OWN -. "own action later fails" .-> EXT
```

- **Two sources, one record.** Notifications arrive within seconds; the daily change list is the safety net when a notification is lost. Every SEF event is stored exactly once (unique per company, direction and event ID), so the second source is a harmless duplicate.
- **Own actions are not reported twice.** A change caused by the application's own approve, reject or reversal is matched to its submission, including while the submission is still waiting for its confirmation, and ignored. If that action later fails because someone already made the same change on the portal, the change is released and applied as external.
- **The backoffice stays the authority on invoice state.** It applies a change as a new invoice revision that names who made it (the counterparty or the company's own portal user), drops changes older than the last one applied, answers `409` while its own action for the same status is still pending (psp-sef retries with backoff), and treats an already reached status as a no-op.
- **Consistent reporting.** An incoming invoice reversed by the seller is no longer counted as an expense on the dashboard.

### Data Model

A simplified view of the core business schema (technical columns such as timestamps and optimistic-lock versions are omitted):

```mermaid
erDiagram
    ORGANIZATION ||--|{ COMPANY : "has legal entities"
    COMPANY ||--o{ STAFF_COMPANY_ASSIGNMENT : employs
    STAFF ||--o{ STAFF_COMPANY_ASSIGNMENT : "works for"
    STAFF ||--o| USER_ACCOUNT : "signs in with"
    USER_ACCOUNT ||--|{ USER_ACCOUNT_ROLE : has
    COMPANY ||--o{ MATTER : owns
    MATTER |o--o{ MATTER : "sub-matters"
    MATTER ||--o{ MATTER_PARTICIPANT : has
    PARTY ||--o{ MATTER_PARTICIPANT : "takes part as"
    MATTER ||--o{ MATTER_STAFF : "team"
    STAFF ||--o{ MATTER_STAFF : "assigned to"
    MATTER ||--o{ MATTER_RATE : "hourly rates"
    MATTER ||--o{ MATTER_ACTIVITY : records
    STAFF ||--o{ MATTER_ACTIVITY : performs
    MATTER_ACTIVITY_TYPE ||--o{ MATTER_ACTIVITY : classifies
    MATTER ||--o{ INVOICE : billed
    INVOICE ||--|{ INVOICE_ITEM : contains
    INVOICE ||--o{ INVOICE_ACTIVITY_LINK : bills
    MATTER_ACTIVITY ||--o{ INVOICE_ACTIVITY_LINK : "billed by"
    INVOICE ||--o{ INVOICE_REVISION : "history"
    INVOICE ||--o{ INVOICE_PAYMENT : "paid by"
    INVOICE ||--o{ INVOICE_REFERENCE : "credit/debit note refers to"
    PARTY ||--o{ BANK_ACCOUNT : owns
    COMPANY ||--o{ BANK_ACCOUNT : owns
    DOCUMENT_CATEGORY ||--o{ DOCUMENT : classifies
    COMPANY ||--o{ FEED_POST : "publishes news"
    STAFF ||--o{ FEED_POST : writes
    FEED_POST ||--o{ FEED_ATTACHMENT : "images"
    FEED_POST ||--o{ FEED_COMMENT : "discussed in"
    FEED_POST ||--o{ FEED_REACTION : "reacted to"
    STAFF ||--o{ LEAVE_REQUEST : submits
    LEAVE_REQUEST ||--|{ LEAVE_REQUEST_DAY : "working days"
    LEAVE_REQUEST ||--|{ LEAVE_REQUEST_APPROVER : "decided by"
    STAFF ||--o{ LEAVE_ENTITLEMENT : "days per year"

    MATTER {
        uuid id PK
        string reference UK
        string status
        string currency
    }
    PARTY {
        uuid id PK
        string type "PERSON or ORGANIZATION"
    }
    INVOICE {
        uuid id PK
        string type "INVOICE, PREPAYMENT, PROFORMA, CREDIT_NOTE, DEBIT_NOTE"
        string number
        string status
        string sef_invoice_id
    }
    FEED_POST {
        uuid id PK
        string type "ANNOUNCEMENT, EVENT, CELEBRATION"
        boolean important
        boolean pinned
    }
    DOCUMENT {
        uuid id PK
        string owner_type "STAFF, MATTER, COMPANY"
        uuid owner_id
        string content_node_id "Alfresco"
    }
```

Conventions: application-generated UUID keys, UTC timestamps, `numeric(19,4)` money with ISO 4217 currencies, optimistic locking on every aggregate, enums stored as strings, and one table with a discriminator instead of JPA inheritance (for example people and organizations in `party`).

### Lifecycles

```mermaid
stateDiagram-v2
    direction LR
    state "Matter" as M {
        [*] --> DRAFT
        DRAFT --> ACTIVE
        ACTIVE --> ON_HOLD
        ON_HOLD --> ACTIVE
        ACTIVE --> CLOSED
        ON_HOLD --> CLOSED
        CLOSED --> ARCHIVED
    }
```

```mermaid
stateDiagram-v2
    direction LR
    [*] --> PENDING: employee submits days, substitute, approvers
    PENDING --> APPROVED: every approver approved all days
    PENDING --> PARTIALLY_APPROVED: approved days = intersection of all approvals
    PENDING --> REJECTED: any approver refuses
    PENDING --> WITHDRAWN: employee withdraws
    APPROVED --> CANCELLED: unanimous cancellation before start
    PARTIALLY_APPROVED --> CANCELLED: unanimous cancellation before start
```

---

## Key Technical Features and Solutions

**1. Modular monolith with clear boundaries.**
Thirty-plus Maven modules split by domain and by contract vs. implementation keep the code navigable and make future extraction of a service a packaging decision instead of a rewrite. Services were separated only where it pays off: the government integration (own credentials, retries, database), tasks, audit and the WebSocket gateway.

**2. Reliable messaging with a transactional outbox.**
Business changes and their events are committed atomically; consumers are idempotent and tolerate redelivery and out-of-order events. A generic task service is driven entirely by events, so new workflows (for example invoice approvals) can reuse it without code changes in the service.

**3. Resilient government e-invoicing integration.**
A durable submission state machine with atomic claims, exponential backoff, recovery of abandoned claims, a stable idempotency key per invoice and separate workers for dispatch, status tracking, document download and failure callbacks. Incoming invoices and invoices created directly on SEF are discovered and imported, including UBL parsing and partner matching. Status changes made outside the application arrive through SEF notifications with a daily change list as a fallback, are deduplicated per SEF event and reconciled with the application's own pending actions.

**4. Complete invoicing domain.**
Drafts and immutable issued revisions, five document types (invoice, advance invoice, pro-forma, credit note, debit note) with per-company, per-type, per-year numbering under row locks, pro-forma conversion, balances that account for notes and payments, multi-currency documents with exchange rates, bilingual PDFs, and an activity report appended to the invoice PDF via headless LibreOffice conversion.

**5. Security designed for an SPA and multiple services.**
Database-backed sessions, CSRF protection, role-based method security, company scoping, forced password change for the bootstrap administrator, per-caller service tokens with least privilege, and HMAC-signed short-lived tickets for WebSocket authentication.

**6. Real-time updates without race conditions.**
Counts are published only after the owning service commits; snapshots with timestamps make duplicates and reordering harmless; the client reconnects with fresh credentials and degrades gracefully when the gateway is down. News signals reuse the same gateway and ticket, with each client limited to the topic of its own company.

**7. Leave management with concurrency safety.**
Unanimous and partial approvals, substitutes, cancellation and early return, a configurable work calendar and carry-over of unused days. Double booking is prevented at the database level (partial unique index on active days) together with row locks during balance checks.

**8. An internal news feed with privacy by design.**
Posts, images, comments and reactions scoped to the selected company, with cursor pagination and rights computed on the server. Real-time signals carry no content: the gateway only says that something happened and the client asks the backoffice, so access rules live in one place. Images are verified by content and kept out of the document repository; birthday greetings are created by an idempotent worker only with the employee's own consent, and the date of birth is hidden from everyone but the employee, administrators and HR.

**9. Document management on Alfresco.**
Metadata and categories in PostgreSQL, content in Alfresco under a predictable folder structure created on demand, with categories loaded idempotently from a catalog without overwriting administrator changes.

**10. Modern Angular frontend.**
Standalone components and Signals without a global store, a custom PrimeNG design system with accessibility rules (visible focus, labelled controls, status never conveyed by color alone), runtime switching between three languages, global loading and error handling through HTTP interceptors, and lazy-loaded feature routes.

**11. Engineering practice.**
Integration tests against real PostgreSQL with Testcontainers, frontend unit tests with Vitest, Flyway-only schema changes, and documentation treated as part of the definition of done: every behavioral, API or configuration change updates the written source of truth (product scope, domain model, architecture, roadmap) in the same change. Larger features start from a written implementation plan.

---

## Development Status

| Area | Status |
| --- | --- |
| Authentication, roles, staff and user accounts | Done |
| Companies, organization settings, parties and bank accounts | Done |
| Matters, participants, teams, rates, sub-matters | Done |
| Activities and activity reports (Word, PDF) | Done |
| Invoicing and SEF integration | Done; additional document types and SEF notifications being verified on the SEF test environment |
| Document management (Alfresco) | Done; per-user access control in progress |
| Annual leave and task service | Done |
| Real-time task badges | Done |
| News feed (posts, images, comments, reactions, birthday greetings, live notifications) | Done |
| Audit log and dashboard | Done |
| E-mail notifications | Planned |
| In-app chat (per user and per matter) | Planned |

---

## Code Access

The frontend and backend source code are in **private repositories** because PSP is a commercial product.

**A live code walkthrough is available during a technical interview** — including the architecture, selected modules (for example the e-invoicing integration, the outbox and event consumers, security and the real-time gateway), tests and the design documents that preceded the implementation.

| Repository | Visibility |
| --- | --- |
| Documentation and architecture (this repository) | Public |
| Frontend (Angular) | Private — walkthrough on request |
| Backend (Spring Boot) | Private — walkthrough on request |

---

*Author: Dušan Stoimenović*

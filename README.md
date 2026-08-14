# Event Management Platform

A scalable, multi-tenant **Event Management SaaS platform** designed to manage different types of events from a single system.

The platform supports events such as:

* Conferences
* Weddings
* Concerts
* Workshops
* Training
* Corporate events
* Exhibitions
* Sports events
* Private events
* Webinars
* School/university events

The system is designed around a **generic event core with configurable modules**, allowing each event to activate only the features it needs.

---

## 1. Vision

The goal is to provide event organizers with one platform to manage the complete event lifecycle:

```text
Plan
  ↓
Create Event
  ↓
Configure Event
  ↓
Publish
  ↓
Register Attendees
  ↓
Sell Tickets
  ↓
Manage Operations
  ↓
Check-in
  ↓
Track Finances
  ↓
Analyze Results
  ↓
Archive
```

The platform should work for both small private events and large professional events.

---

# 2. Architecture

The project uses a **modular monolith** architecture.

```text
                    ┌────────────────────┐
                    │      Next.js       │
                    │      Frontend      │
                    └─────────┬──────────┘
                              │
                             REST
                              │
                    ┌─────────▼──────────┐
                    │       NestJS       │
                    │        API         │
                    └─────────┬──────────┘
                              │
          ┌───────────────────┼───────────────────┐
          │                   │                   │
          ▼                   ▼                   ▼
      Event Core         Registration         Ticketing
          │                   │                   │
          ▼                   ▼                   ▼
       Venues              People             Payments
          │                   │                   │
          └───────────────────┼───────────────────┘
                              │
                       ┌──────▼──────┐
                       │   Prisma    │
                       └──────┬──────┘
                              │
                       ┌──────▼──────┐
                       │ PostgreSQL  │
                       └─────────────┘
```

---

# 3. Technology Stack

## Frontend

* Next.js
* React
* TypeScript
* Nx
* Redux Toolkit / RTK Query
* React Hook Form
* Yup or Zod
* SCSS / Tailwind depending on project configuration

## Backend

* NestJS
* TypeScript
* Prisma
* PostgreSQL
* REST API
* JWT authentication

## Infrastructure

* Docker
* Nginx
* GitHub Actions
* PostgreSQL
* Object storage for files

---

# 4. Monorepo Structure

The project is organized using Nx.

```text
apps/
├── admin/
├── public-event/
├── check-in/
└── api/

libs/
├── auth/
├── users/
├── organizations/
├── events/
├── attendees/
├── registrations/
├── tickets/
├── orders/
├── payments/
├── venues/
├── sessions/
├── speakers/
├── seating/
├── vendors/
├── sponsors/
├── exhibitors/
├── tasks/
├── finance/
├── communications/
├── notifications/
├── documents/
├── database/
└── shared/
```

The exact structure may evolve as the application grows.

---

# 5. Multi-Tenancy

The application is a SaaS platform.

An **Organization** represents a tenant.

```text
Platform
│
├── Organization A
│   ├── Users
│   ├── Events
│   ├── People
│   └── Venues
│
├── Organization B
│   ├── Users
│   ├── Events
│   ├── People
│   └── Venues
│
└── Organization C
    ├── Users
    ├── Events
    ├── People
    └── Venues
```

Tenant isolation is mandatory.

A user must never be able to access data belonging to another organization.

Never trust `organizationId` coming from the client.

The backend must derive the organization context from the authenticated user and authorization rules.

---

# 6. Core Domain

The central entity is:

```text
Organization
    │
    └── Event
          │
          ├── Attendees
          ├── Registration
          ├── Tickets
          ├── Sessions
          ├── Speakers
          ├── Venue
          ├── Seating
          ├── Vendors
          ├── Sponsors
          ├── Exhibitors
          ├── Tasks
          ├── Finance
          ├── Communication
          └── Documents
```

---

# 7. Event Types

The platform initially supports:

```text
CONFERENCE
WEDDING
CONCERT
WORKSHOP
TRAINING
EXHIBITION
SPORTS
CORPORATE
PRIVATE
WEBINAR
OTHER
```

Event type should **not** determine business logic throughout the application.

Instead, event types provide defaults for which modules should be enabled.

---

# 8. Event Modules

Each event can enable or disable modules.

Available modules may include:

```text
REGISTRATION
TICKETING
CHECK_IN
SESSIONS
SPEAKERS
SEATING
VENDORS
SPONSORS
EXHIBITORS
CATERING
ACCOMMODATION
TRANSPORTATION
TASKS
FINANCE
COMMUNICATION
DOCUMENTS
SURVEYS
```

For example:

### Conference

```text
Registration
Ticketing
Check-in
Sessions
Speakers
Sponsors
Exhibitors
Communication
```

### Wedding

```text
Guests
Seating
Catering
Vendors
Tasks
Finance
Documents
```

### Concert

```text
Ticketing
Seating
Check-in
Artists
Staff
Security
Sponsors
```

This modular approach allows the platform to support many event types without creating separate applications.

---

# 9. Event Lifecycle

Events follow this lifecycle:

```text
DRAFT
  ↓
PLANNING
  ↓
PUBLISHED
  ↓
REGISTRATION_OPEN
  ↓
ONGOING
  ↓
COMPLETED
  ↓
ARCHIVED
```

An event can also be:

```text
CANCELLED
```

---

# 10. Main Modules

## Authentication

Responsible for:

* Login
* Logout
* Access tokens
* Refresh tokens
* Password management
* User sessions

---

## Organizations

Responsible for:

* Organization creation
* Organization settings
* Members
* Roles
* Permissions
* Subscription information

---

## Events

Responsible for:

* Event CRUD
* Event types
* Event statuses
* Event modules
* Event settings
* Event dashboard

---

## People & Attendees

A `Person` can attend multiple events.

```text
Person
   │
   ├── Event A
   ├── Event B
   └── Event C
```

This avoids duplicating people across events.

---

## Registration

Supports configurable registration forms.

Fields can include:

* Text
* Number
* Email
* Phone
* Select
* Multi-select
* Checkbox
* Radio
* Date
* File

Registration forms must support custom questions.

---

## Ticketing

Supports:

* Ticket types
* Ticket pricing
* Free tickets
* Paid tickets
* Early bird tickets
* VIP tickets
* Ticket limits
* Orders
* Payments
* QR codes

Ticket lifecycle:

```text
RESERVED
  ↓
ACTIVE
  ↓
USED
```

Tickets can also be:

```text
CANCELLED
EXPIRED
```

---

## Check-in

Attendees can check in using QR codes.

The system must validate:

* Ticket existence
* Ticket status
* Event
* Expiration
* Previous check-in

Possible results:

```text
VALID
ALREADY_USED
CANCELLED
EXPIRED
NOT_FOUND
```

---

## Venues

Reusable venues can contain multiple rooms.

```text
Venue
├── Main Hall
├── Conference Room A
└── Outdoor Area
```

---

## Sessions & Speakers

Used for:

* Conferences
* Workshops
* Training
* Webinars

Supports:

* Sessions
* Agenda
* Speakers
* Multiple speakers per session
* Rooms
* Session capacity

---

## Seating

Supports different seating models:

* Tables
* Rows
* Sections
* Individual seats

Examples:

```text
Wedding → Tables
Concert → Sections + Seats
Conference → Rooms
Theater → Rows + Seats
```

---

## Vendors

Used for external service providers.

Examples:

* Catering
* Photography
* Decoration
* Music
* Security
* Transportation
* Equipment
* Lighting
* Sound

---

## Tasks

Event organizers can manage operational tasks.

Statuses:

```text
TODO
IN_PROGRESS
BLOCKED
DONE
```

Priorities:

```text
LOW
MEDIUM
HIGH
URGENT
```

---

## Finance

Manage:

* Budget
* Expenses
* Income
* Vendor payments
* Financial reports

Dashboard metrics:

```text
Total Budget
Planned Expenses
Actual Expenses
Income
Remaining Budget
Profit
```

---

## Sponsors

Support:

* Sponsors
* Sponsor packages
* Benefits
* Sponsorship amounts
* Contracts

Default packages:

```text
GOLD
SILVER
BRONZE
CUSTOM
```

---

## Exhibitors

Support:

* Exhibitor companies
* Booths
* Booth sizes
* Booth assignments
* Exhibitor status

---

## Communication

Support:

* Email
* SMS
* Push notifications

Communication should support audiences such as:

```text
All Attendees
VIP Attendees
Speakers
Sponsors
Staff
Not Checked-in
```

Campaigns should support scheduling.

---

## Documents

Event documents can include:

* Contracts
* Invoices
* Floor plans
* Presentations
* Menus
* Agreements

Storage must be abstracted so the storage provider can be changed later.

---

# 11. Roles & Permissions

Initial organization roles:

```text
OWNER
ADMIN
EVENT_MANAGER
FINANCE
STAFF
CHECKIN_STAFF
```

Permissions should be granular.

Examples:

```text
events.create
events.read
events.update
events.delete

attendees.read
attendees.update

tickets.manage
payments.manage

checkin.perform

vendors.manage
finance.manage
```

---

# 12. Public Event Website

Each published event should have a public page.

Example:

```text
/events/tech-conference-2026
```

The public page can contain:

* Event information
* Date and time
* Location
* Speakers
* Schedule
* Sponsors
* Exhibitors
* Tickets
* Registration
* FAQ
* Contact information

Only published/public events should be accessible.

---

# 13. Admin Dashboard

## Organization Dashboard

Display:

* Total events
* Upcoming events
* Ongoing events
* Completed events
* Total attendees
* Revenue

## Event Dashboard

Display:

* Attendees
* Tickets sold
* Revenue
* Check-in percentage
* Tasks
* Sessions
* Expenses
* Event status

---

# 14. Event Creation

Event creation should use a wizard:

```text
Basic Information
        ↓
Event Type
        ↓
Date & Time
        ↓
Location
        ↓
Modules
        ↓
Registration
        ↓
Tickets
        ↓
Review
        ↓
Create
```

The UI should only display configuration relevant to the selected modules.

---

# 15. Database Principles

Use PostgreSQL with Prisma.

All important entities should have:

```text
id
createdAt
updatedAt
```

Use UUIDs for primary keys.

Use:

* Foreign keys
* Unique constraints
* Indexes
* Transactions
* Soft deletion where appropriate

Important indexes should include:

```text
organizationId
eventId
personId
email
ticketNumber
slug
```

Use pagination for large collections.

---

# 16. API Principles

Use REST APIs.

Examples:

```text
POST   /events
GET    /events
GET    /events/:id
PATCH  /events/:id
DELETE /events/:id

GET    /events/:id/attendees
POST   /events/:id/attendees

GET    /events/:id/tickets
POST   /events/:id/tickets

POST   /events/:id/check-in

GET    /events/:id/sessions
POST   /events/:id/sessions

GET    /events/:id/tasks
POST   /events/:id/tasks
```

Follow consistent naming, validation, authorization, pagination, and error-handling conventions.

---

# 17. Security

The platform must implement:

* JWT authentication
* Refresh token rotation
* Password hashing
* RBAC
* Tenant isolation
* DTO validation
* Authorization guards
* Rate limiting
* Secure file uploads
* Audit logging

Never trust authorization information from the frontend.

---

# 18. Audit Logs

Track important actions:

```text
EVENT_CREATED
EVENT_UPDATED
ATTENDEE_REGISTERED
TICKET_CREATED
TICKET_CANCELLED
PAYMENT_RECORDED
ATTENDEE_CHECKED_IN
USER_PERMISSION_CHANGED
```

Audit logs should contain:

```text
organizationId
userId
action
entityType
entityId
metadata
createdAt
```

---

# 19. Frontend Principles

Use feature-based architecture.

Example:

```text
features/events/
├── api/
├── components/
├── hooks/
├── forms/
├── types/
└── utils/
```

Do not put business logic directly inside UI components.

Components should be reusable and composable.

Common components include:

* DataTable
* Modal
* Drawer
* Form
* Select
* DatePicker
* StatusBadge
* EmptyState
* LoadingState
* ConfirmDialog
* Pagination

---

# 20. Development Phases

The project should be implemented incrementally.

### Phase 1 — Foundation

* Nx setup
* Database
* Prisma
* Authentication
* Organizations
* Users
* Roles
* Permissions
* Tenant isolation
* API architecture
* Frontend shell

### Phase 2 — Event Core

* Events
* Event types
* Event statuses
* Event modules
* Event creation wizard
* Event dashboard
* Public event page

### Phase 3 — Registration

* People
* Attendees
* Registration forms
* Registration fields
* Registrations
* Custom questions

### Phase 4 — Ticketing

* Ticket types
* Orders
* Payments abstraction
* Tickets
* QR codes
* Check-in

### Phase 5 — Operations

* Venues
* Sessions
* Speakers
* Seating
* Vendors
* Tasks

### Phase 6 — Business Management

* Finance
* Sponsors
* Exhibitors
* Documents
* Communication
* Notifications

### Phase 7 — Advanced Features

* Analytics
* Advanced reporting
* Mobile check-in
* Automation
* WhatsApp integration
* Custom domains
* White labeling
* Third-party integrations
* AI features

---

# 21. Development Rules

The following rules must always be respected:

1. Keep the architecture modular.
2. Do not introduce microservices prematurely.
3. Keep business logic outside controllers.
4. Keep business logic outside React components.
5. Do not duplicate event-type-specific logic.
6. Use event modules for specialization.
7. Enforce tenant isolation on the backend.
8. Never trust `organizationId` from the client.
9. Use transactions for multi-step operations.
10. Use pagination for large datasets.
11. Validate all API inputs.
12. Keep TypeScript strict.
13. Avoid unnecessary `any`.
14. Write tests for business-critical logic.
15. Keep APIs consistent.
16. Keep reusable UI components in shared libraries.
17. Do not create duplicate utilities or services.
18. Prefer simple solutions over premature abstractions.
19. Do not implement future features unless required by the current phase.
20. Keep the project production-ready and easy to extend.

---

# 22. Definition of Done

A feature is considered complete only when:

* Database schema is implemented
* Prisma migration is created
* Backend module is implemented
* API endpoints are implemented
* Authorization is implemented
* Tenant isolation is verified
* Frontend UI is implemented
* Loading states are handled
* Error states are handled
* Validation is implemented
* Pagination is implemented where needed
* Tests are added for critical behavior
* Lint passes
* Type checking passes
* Build passes

---

# 23. Long-Term Vision

The final platform should allow an organization to create an event and configure it according to its needs.

For example:

```text
Create Event
     ↓
Choose "Conference"
     ↓
Enable:
 ├── Registration
 ├── Ticketing
 ├── Sessions
 ├── Speakers
 ├── Sponsors
 ├── Exhibitors
 └── Check-in
     ↓
Configure
     ↓
Publish
     ↓
Manage Event
```

Another organization could create:

```text
Create Event
     ↓
Choose "Wedding"
     ↓
Enable:
 ├── Guests
 ├── Seating
 ├── Catering
 ├── Vendors
 ├── Tasks
 └── Finance
```

Both are powered by the **same platform and same event core**.

The main architectural principle is:

> **Build one flexible Event Management platform, not separate applications for different event types.**

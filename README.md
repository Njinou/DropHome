# DropHome

DropHome is a remote-first logistics prototype that brings together administration, partner operations, customer ordering and tracking, driver workflows, finance, fleet management, audit controls, and carefully bounded AI-assisted quick ordering.

## Prototype scope

The design inventory currently includes:

- Admin console, dashboards, registers, forms, hubs and management lists
- Partner portal and partner order queue
- Customer account, ordering, history and tracking
- Driver application and delivery status workflow
- Public ordering and tokenized public tracking
- Finance views and fleet depreciation
- PIN locking, authentication, permissions, sessions and audit controls
- Shared UI components and an AI-assisted quick-order flow with confirmation and deterministic fallback

## Proposed architecture

- **Frontend:** TypeScript application with shared components, role-aware navigation and responsive admin/customer/partner/driver experiences
- **Backend:** Node.js/TypeScript REST or GraphQL service with validated contracts, service/repository separation and structured errors
- **Data:** relational or document database with users, roles, partners, customers, drivers, orders, order events, finance, fleet and audit entities
- **Authentication:** registration, login, recovery, session lifecycle, RBAC, PIN lock and inactivity timeout
- **AI boundary:** server-side quick-order extraction with confidence thresholds, explicit user confirmation, deterministic fallback and telemetry
- **Testing:** unit, contract, integration, security, end-to-end and user-acceptance checks in each vertical slice

## Local setup target

The implementation should converge on a one-command development setup. Until the application scaffold lands, use the following target convention:

```bash
git clone https://github.com/Njinou/DropHome.git
cd DropHome
cp .env.example .env
npm install
npm run dev
```

Expected quality commands:

```bash
npm run lint
npm run typecheck
npm test
npm run test:integration
npm run test:e2e
npm run build
```

The exact commands must be updated when the selected framework and package layout are committed.

## Development rules

1. Keep frontend, backend and tests moving in the same vertical slice.
2. Validate all input at UI and API boundaries.
3. Enforce least privilege and tenant isolation.
4. Never commit secrets, credentials or private customer data.
5. Add automated evidence for happy paths, error states and permissions.
6. Keep pull requests focused, reviewable and linked to an issue.
7. Document assumptions, blockers and deferred prototype scope.
8. Do not promote a critical defect or failing quality gate.

## Branching process

- `base` — shared reviewed integration base
- `testing` — integrated release candidate and end-to-end testing
- `production` — reviewed and accepted production candidate only
- `engineer/jean-pierre` — authentication, security and onboarding work
- `engineer/philips-marin` — partner and customer experience work
- `engineer/pascal-nitcheu` — product, backend, architecture and AI work

Workflow:

1. Update the engineer branch from `base`.
2. Commit a focused change linked to a ticket.
3. Open a pull request into `base` and request review.
4. After approval, merge into `base`.
5. Promote coordinated, reviewed work from `base` into `testing`.
6. Run all automated and manual acceptance checks.
7. Promote from `testing` to `production` only after the final release decision.

Direct feature pushes to `testing` or `production` are not allowed.

## Sprint ownership colors

- Pascal Nitcheu — Blue — product, project management, backend, architecture and AI
- Jean Pierre — Purple — authentication, sessions, permissions, security and onboarding
- Philips Marin — Green — partner and customer accounts, profiles, dashboards and relationship workflows

## Current sprint

The seven-day prototype sprint is scheduled for August 6–12, 2026. Its objective is a testable end-to-end prototype, not a collection of disconnected screens. Each feature must include its UI, API/data behavior, permissions and test evidence before it is considered complete.

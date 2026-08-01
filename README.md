# DropHome

DropHome is a prototype logistics platform covering public ordering and tracking, customer and partner workspaces, driver workflows, operational dashboards, hubs, finance, fleet depreciation, administrative registers, audit controls, and account security.

## Prototype delivery window

The initial implementation sprint runs **August 10–16, 2026** in the `America/Chicago` timezone. The prototype is organized as end-to-end vertical slices so frontend, backend, authentication, and automated tests progress together.

## Proposed architecture

```text
apps/
  web/          Customer, partner, admin, public tracking, and driver-responsive UI
  api/          Authentication adapters, domain APIs, orchestration, audit, and AI assistance
packages/
  ui/           Shared components and design tokens
  contracts/    API schemas, validation, generated types, and test fixtures
  config/       Shared linting, TypeScript, test, and build configuration
```

Recommended prototype stack:

- TypeScript across frontend and backend
- React-based responsive frontend
- Node.js API with versioned REST or GraphQL contracts
- PostgreSQL or Firebase/Firestore, selected during architecture freeze
- Managed identity provider with server-side role enforcement
- Unit, contract, integration, security, accessibility, and end-to-end tests
- Optional explainable dispatch/ETA/risk assistance with deterministic fallback

## Feature areas

- Registration, login, verification, password recovery, sessions, permissions, PIN lock, and onboarding
- Customer profiles, preferences, dashboard, order history, ordering, and public tracking
- Partner organization profiles, teams, dashboard, relationship management, and order handoff
- Driver availability and protected delivery workflow
- Orders, dispatch, status timeline, hubs, operational lists, and dashboards
- Finance, fleet depreciation, administrative forms/registers, audit, and control
- Shared components, responsive states, loading/error/empty states, and accessibility

## Install and run

The repository is currently in prototype initialization. The commands below define the target developer experience and must be updated if the chosen framework differs.

```bash
# Requirements: Node.js 20+ and pnpm
pnpm install
cp .env.example .env.local
pnpm dev
```

Expected validation commands:

```bash
pnpm lint
pnpm typecheck
pnpm test
pnpm test:integration
pnpm test:e2e
pnpm build
```

Never commit secrets. Document every required environment variable in `.env.example` using non-sensitive placeholders.

## Branching and promotion process

Six project branches are used:

- `base` — shared project foundation and the source used to refresh engineer branches
- `jean-pierre` — authentication, security, sessions, permissions, onboarding, and driver identity
- `philips-marin` — customer and partner experiences, profiles, dashboards, management, and frontend integration
- `pascal-nitcheu` — product decisions, architecture, backend/APIs, AI, integration, and release coordination
- `testing` — reviewed feature integration and full test execution
- `production` — release candidates that passed testing and received approval

Workflow:

1. Refresh the named engineer branch from `base` before starting new work.
2. Work in small commits tied to a GitHub issue.
3. Open a pull request from the named branch into `testing`.
4. Require review, green CI, acceptance-criteria evidence, and no unresolved critical findings.
5. Promote `testing` to `production` only after regression, security, accessibility, and end-to-end checks pass.
6. Do not push unreviewed feature work directly to `testing` or `production`.

## Pull request requirements

Each pull request must include:

- linked issue and responsible engineer
- scope and out-of-scope notes
- screenshots or API examples when applicable
- tests added and commands executed
- security, data, migration, and rollback considerations
- known limitations or blockers

## Definition of done

A task is done only when the expected result is available through the integrated frontend and backend, acceptance criteria pass, permissions are enforced server-side, automated tests are green, manual evidence is attached where needed, documentation is updated, and no open P0/P1 defect remains.

## Team responsibility colors

- **Jean Pierre:** Blue — `#2563EB`
- **Philips Marin:** Green — `#16A34A`
- **Pascal Nitcheu:** Purple — `#7C3AED`

These colors are also used in the sprint tracker and planning documents.

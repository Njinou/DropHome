# DropHome

DropHome is a logistics and delivery-management prototype covering public ordering and tracking, customer and partner portals, driver workflows, operational dashboards, finance, fleet controls, security and auditability.

## Design inventory reviewed

The connected Dropbox archive currently exposes the following screen groups by filename:

- `2a-connexion.png` — login and authentication entry
- `4b-registres.png` — operational registers and record views
- `1a-console-avant.png`, `1b-console-apres.png` — operations console states
- `2b-driver-app.png` — driver application workflow
- `2c-finance.png` — finance and reconciliation
- `2d-nouvelle-commande.png` — new-order creation
- `3a-flotte-amortissement.png` — fleet and depreciation management
- `4a-dashboards.png` — administrative dashboards
- `4c-commande-rapide.png`, `4g-commander-public.png` — quick and public ordering
- `4d-formulaires-admin.png` — administrative forms
- `4e-hubs-listes.png` — hub and list management
- `4f-challenges-growth.png` — growth or challenge features
- `4h-verrouillage-pin.png` — PIN locking and account protection
- `4i-audit-controle.png` — audit and controls
- `4j-composants-globaux.png` — shared UI components
- `5a-portail-partenaire.png` — partner portal
- `5b-espace-client.png` — customer area
- `5c-suivi-public.png` — public delivery tracking

The ZIP archive has not exposed the individual PNG pixels through the connector, so implementation details must be validated against extracted images before visual acceptance is finalized.

## Core user flows

1. **Authentication and onboarding** — registration/login, password recovery, secure sessions, role assignment, PIN lock and onboarding.
2. **Public customer flow** — create an order, receive a tracking token and follow delivery progress without an internal account.
3. **Registered customer flow** — manage profile, addresses, order history, active orders and support information.
4. **Partner flow** — onboard a partner, manage partner users, customers, orders, service settings and dashboard metrics.
5. **Driver flow** — authenticate, receive assignments, update delivery statuses, capture proof and operate under intermittent connectivity.
6. **Operations flow** — use the console, dashboards, registers, hubs and exception-management tools to supervise delivery execution.
7. **Finance and fleet flow** — reconcile amounts, track expenses and collections, and manage fleet assets and depreciation.
8. **Audit flow** — record sensitive actions, permission changes, financial operations and operational overrides.

## Recommended architecture

- **Frontend:** TypeScript with React/React Native, a shared component library, role-aware navigation and reusable form/table primitives.
- **Backend:** Node.js/TypeScript APIs with schema validation, explicit service boundaries and event-driven workflows.
- **Data:** PostgreSQL for transactional consistency or Firestore for rapid real-time prototyping; the final choice should be documented in an architecture decision record.
- **Authentication:** secure password handling, session/token rotation, role-based access control, PIN protection, rate limiting and audit logging.
- **Real-time:** WebSockets or Firestore listeners for order status, driver telemetry and operations dashboards.
- **Testing:** unit, API-contract, integration, end-to-end, security-negative, accessibility, offline/retry and release smoke tests.
- **AI opportunities:** dispatch recommendations, ETA prediction, anomaly detection, demand forecasting and operational summarization. AI output must remain explainable, audited and backed by deterministic fallbacks.

## Team ownership

| Engineer | GitHub | Primary ownership |
|---|---|---|
| Pascal Nitcheu | `Njinou` | Product leadership, architecture, backend/APIs, integration, AI and release management |
| Jean Pierre | `Mbouendeu2015` | Authentication, sessions, password recovery, authorization, PIN security and onboarding |
| Philips Marin | `nitcheu-mercor` | Customer and partner accounts, profiles, dashboards and relationship-management frontend flows |

Pascal's background in React Native, Node.js/GraphQL, Firebase/Firestore, real-time logistics, AI dispatch, forecasting and technical leadership makes him the best fit for architecture, backend ownership, integration and AI work.

## Branch workflow

- `base` — shared development baseline
- `testing` — reviewed integration branch
- `production` — release-ready branch
- `jean-pierre` — Jean Pierre's working branch
- `philips-marin` — Philips Marin's working branch
- `pascal-nitcheu` — Pascal's working branch

Required flow:

1. Refresh the engineer branch from `base`.
2. Implement one coherent ticket with tests.
3. Open a pull request into `testing`.
4. Obtain review and pass automated/manual checks.
5. Merge into `testing`.
6. Promote `testing` to `production` only after regression and release approval.

## Definition of done

A feature is complete when frontend and backend work end to end, acceptance criteria pass, error and authorization paths are tested, evidence is attached to the pull request, and no P0/P1 defect remains open.

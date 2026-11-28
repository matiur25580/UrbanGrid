# UrbanGrid

**Smart Infrastructure & City Operations Management Platform**

UrbanGrid is a MERN-based, multi-tenant platform foundation for managing public and enterprise infrastructure assets, their geographic locations, maintenance work, and the organizations responsible for operating them. It combines a React client with a modular Express API and MongoDB persistence.

> Connect infrastructure records, location-aware discovery, and accountable maintenance workflows—while keeping organization boundaries explicit.

## Project status

**Current status: milestones 1–6 are merged into `main`.**

The first six milestones are implemented on the default branch. The repository's PR history records PRs #1–#5 as merged; milestone 1 is the initial foundation.

| Milestone | Status | Delivered scope |
| --- | --- | --- |
| 1. Foundation | Implemented | React/Vite client, Express API, MongoDB configuration, health/readiness endpoints, workspace scripts, documentation and CI baseline |
| 2. Identity & tenancy | Merged — PR #1 | Registration/login, bcrypt password hashing, short-lived access JWTs, rotating opaque refresh sessions, revocation, organization provisioning and server-side permission policies |
| 3. Organizations & workforce | Merged — PR #2 | Invitations, memberships, organization switching, custom roles, departments, teams and audit events |
| 4. Infrastructure asset registry | Merged — PR #3 | Tenant-scoped categories and metadata, asset identifiers, lifecycle controls, asset records, evidence metadata, search/filter/pagination and audit events |
| 5. Geospatial intelligence | Merged — PR #4 | Tenant-scoped GeoJSON map discovery, bounded bounding-box queries, radius search and authenticated Leaflet asset explorer |
| 6. Maintenance work orders | Merged — PR #5 | Work-order scheduling, assignment, checklists, lifecycle transitions, independent completion review and asset maintenance-history entries |

A merged milestone describes repository implementation, not an independent security certification or production-readiness approval. Review the linked engineering documents for precise behavior and known limitations.

## Who UrbanGrid is for

- **Municipal and infrastructure operators** coordinating roads, lighting, water, public facilities and other asset portfolios.
- **Asset and facilities managers** maintaining reliable inventory, lifecycle, ownership and evidence records.
- **Maintenance supervisors and field teams** managing prioritized work, assignments, checklists and completion approvals.
- **Organization administrators** managing membership, roles, departments, teams and tenant access.

## Core capabilities on `main`

### Enterprise identity and organization management

- Organization provisioning and organization-scoped sign-in.
- Bcrypt password hashing, short-lived JWT access tokens and rotating opaque refresh sessions.
- HttpOnly refresh cookies, session listing/revocation and sign-out-all.
- Active membership resolution and permission enforcement on protected API requests.
- Single-use, expiring organization invitations; organization switching; custom roles, departments and teams.
- Tenant-scoped audit events for organization and membership administration.

### Infrastructure asset registry

- Organization-scoped asset categories with configurable metadata fields.
- Human-readable asset identifiers allocated using an organization-scoped counter.
- Asset records for category, serial/model/manufacturer, acquisition and warranty dates, criticality, lifecycle, assignment, address and GeoJSON location.
- Validated lifecycle transitions and soft archiving.
- Search, filtering, allowlisted sorting and bounded pagination.
- Evidence/document metadata registration. **Binary upload and download are not configured.**

### Geospatial discovery

- GeoJSON Point records with `[longitude, latitude]` coordinate order.
- Tenant-prefixed MongoDB `2dsphere` indexing.
- Bounded map viewport queries and nearby-asset radius discovery.
- An authenticated Leaflet map explorer with viewport refresh, search, lifecycle/criticality filters, marker selection and a tenant-scoped asset detail panel.
- OpenStreetMap public raster tiles are used for the current preview with attribution; production deployments should configure a suitable tile provider.

### Maintenance work orders

- Preventive, corrective, emergency and inspection work-order types.
- Organization-scoped human-readable work-order identifiers.
- Scheduling, due dates, priority, technician assignment and completion checklists.
- Validated lifecycle transitions and required completion prerequisites.
- Independent supervisor approval/rejection; requesters cannot approve their own completion.
- Approved work orders append a maintenance-history entry to the linked asset.
- Tenant-scoped queue/detail APIs, filters, pagination and audit events.

## Illustrative dashboard gallery

The following original SVG concepts communicate possible product workflows and information hierarchy. **They are documentation mockups, not screenshots of a deployed dashboard.** All displayed names, counts, coordinates, dates and operational values are synthetic. Some screens depict future-facing concepts and must not be interpreted as implemented functionality.

### 1. City operations overview

<p><img src="docs/readme-dashboard/01-city-operations-overview.svg" alt="Illustrative UrbanGrid city operations overview with synthetic operational metrics" width="100%"/></p>

### 2. Infrastructure asset registry

<p><img src="docs/readme-dashboard/02-infrastructure-asset-registry.svg" alt="Illustrative tenant-scoped infrastructure asset registry" width="100%"/></p>

### 3. Geospatial asset explorer

<p><img src="docs/readme-dashboard/03-geospatial-asset-explorer.svg" alt="Illustrative geospatial asset discovery workspace" width="100%"/></p>

### 4. Asset detail and lifecycle

<p><img src="docs/readme-dashboard/04-asset-detail-and-lifecycle.svg" alt="Illustrative asset detail, ownership and lifecycle view" width="100%"/></p>

### 5. Maintenance work-order queue

<p><img src="docs/readme-dashboard/05-maintenance-work-order-queue.svg" alt="Illustrative maintenance work-order queue" width="100%"/></p>

### 6. Work-order approval review

<p><img src="docs/readme-dashboard/06-work-order-approval-review.svg" alt="Illustrative work-order checklist and independent approval review" width="100%"/></p>

### 7. Organization and membership

<p><img src="docs/readme-dashboard/07-organization-and-membership.svg" alt="Illustrative organization and membership administration" width="100%"/></p>

### 8. Workforce coordination

<p><img src="docs/readme-dashboard/08-workforce-teams-and-departments.svg" alt="Illustrative departments, teams and workforce coordination" width="100%"/></p>

### 9. Asset criticality and risk view

<p><img src="docs/readme-dashboard/09-asset-risk-and-criticality.svg" alt="Illustrative asset criticality distribution and prioritization view" width="100%"/></p>

### 10. Audit and activity trail

<p><img src="docs/readme-dashboard/10-audit-and-activity-trail.svg" alt="Illustrative tenant-scoped audit and activity trail" width="100%"/></p>

### 11. Geospatial query insights

<p><img src="docs/readme-dashboard/11-geospatial-query-insights.svg" alt="Illustrative spatial query controls and constraints" width="100%"/></p>

### 12. Platform governance and roadmap

<p><img src="docs/readme-dashboard/12-platform-governance-and-roadmap.svg" alt="Illustrative platform governance and capability roadmap" width="100%"/></p>

## Architecture

UrbanGrid starts as a **modular monolith**: one React client and one Express API, organized around domain modules. MongoDB is the system of record.

```text
UrbanGrid/
├── client/                         # React + TypeScript + Vite
├── server/
│   └── src/
│       ├── config/                 # Environment and database configuration
│       ├── middleware/             # Authentication and authorization
│       ├── models/                 # Mongoose models
│       └── modules/
│           ├── auth/               # Identity and sessions
│           ├── organizations/      # Membership, roles and teams
│           ├── assets/             # Asset registry and geospatial APIs
│           └── maintenance/        # Work-order workflows
├── docs/                           # Architecture, API and security guidance
├── .github/workflows/              # GitHub Actions CI
├── package.json                    # npm workspace scripts
└── .env.example
```

**Request flow:** React client → versioned JSON REST API (`/api/v1`) → validation/authentication/authorization → domain services → MongoDB.

Tenant-owned queries derive organization scope from the authenticated membership context. A caller-supplied organization ID is not an authorization source.

## Technology stack

| Area | Technologies |
| --- | --- |
| Frontend | React 19, TypeScript, Vite |
| Mapping | Leaflet |
| Backend | Node.js 22+, Express 5 |
| Database | MongoDB, Mongoose 8 |
| Validation | Zod |
| Authentication | bcrypt, JWT, HttpOnly refresh cookie |
| Security middleware | Helmet, CORS allowlist, rate limiting, cookie-parser |
| Client tests | Vitest |
| Server tests | Node.js test runner, Supertest |
| CI | GitHub Actions, MongoDB service container |

## Getting started

### Prerequisites

- Node.js 22 or later
- npm 10 or later
- MongoDB 7+ (local instance or managed deployment)

### 1. Clone and install

```bash
git clone https://github.com/matiur25580/UrbanGrid.git
cd UrbanGrid
npm install
```

### 2. Configure the environment

```bash
cp .env.example .env
```

Set a unique, high-entropy `JWT_ACCESS_SECRET` (at least 32 characters) and confirm the MongoDB connection string and client origin for your local setup. Do not commit real secrets.

### 3. Start the application

```bash
npm run dev
```

The root development script starts the API and Vite client concurrently. The API defaults to `http://localhost:5000`; the client defaults to the Vite development server at `http://localhost:5173`.

### 4. Verify service health

- `GET /api/v1/health` — API liveness and service metadata.
- `GET /api/v1/ready` — readiness; returns not-ready when MongoDB is not connected.

## Environment variables

The committed `.env.example` documents these variables:

| Variable | Purpose |
| --- | --- |
| `NODE_ENV` | Runtime environment |
| `PORT` | API port (default 5000) |
| `CLIENT_ORIGIN` | Allowed client origin for credentialed CORS |
| `API_PREFIX` | Versioned API prefix (default `/api/v1`) |
| `LOG_LEVEL` | Log-level configuration |
| `MONGODB_URI` | MongoDB connection URI |
| `JWT_ACCESS_SECRET` | High-entropy access-token signing secret |
| `ACCESS_TOKEN_TTL` | Access-token lifetime (default `15m`) |

See `.env.example` and `server/src/config/env.js` for the source of truth. Use environment-specific secrets and never publish production credentials.

## API surface

The implemented API domains are:

| Base path | Purpose | Reference |
| --- | --- | --- |
| `/api/v1/auth` | Registration, login, refresh/logout, sessions and permissions | [Authentication](docs/AUTHENTICATION.md) |
| `/api/v1/organizations` | Organization switching, invitations, members, roles, departments, teams and audit | [Organization management](docs/ORGANIZATION-MANAGEMENT.md) |
| `/api/v1/assets` | Asset/category CRUD, search, map/nearby discovery and document metadata | [Asset registry](docs/ASSET-REGISTRY.md) |
| `/api/v1/work-orders` | Work-order queue, assignment, lifecycle, checklist and review | [Maintenance work orders](docs/MAINTENANCE-WORK-ORDERS.md) |

All protected domain routes enforce authentication and the relevant server-side permissions. Consult each domain document for exact endpoint methods, parameters, validation, permissions and limitations.

## Security and tenant isolation

Implemented safeguards include:

- bcrypt password hashing and short-lived access tokens with issuer/audience validation.
- Rotating opaque refresh credentials; only SHA-256 hashes are persisted.
- HttpOnly, SameSite=Strict refresh cookies, Secure in production.
- Server-side active membership and permission resolution on protected requests.
- Tenant-scoped queries and organization-bound related-record validation.
- Zod request validation, Helmet, configured CORS, bounded request bodies and rate limiting.
- Tenant-aware unique and geospatial indexes.
- Audit events for implemented organization, asset and maintenance operations.

**Important production boundaries:** the project has not received an independent security audit or production certification. Email verification, password reset, MFA, SSO, ownership transfer, automated invitation delivery, transaction/outbox-backed audit coupling, CSRF review for a changed deployment topology, dependency/secret scanning, penetration testing, and operational backup/incident runbooks remain work items. Refresh-session revocation does not invalidate an already-issued access token before its short expiry.

## Testing and quality checks

Run the repository scripts from the root:

```bash
npm run test
npm run lint
npm run build
```

- `npm run test` runs the server Node test suite and client Vitest suite.
- `npm run lint` runs the client TypeScript check and server syntax checks.
- `npm run build` builds the client and runs the server syntax check.
- GitHub Actions provisions MongoDB for the server test job and builds/type-checks the client.

A successful local command or workflow is evidence only for the checks it actually runs; it is not a substitute for deployment validation or a security assessment.

## Roadmap

The next planned areas include inspections and field-team workflows, monitoring and incident scenarios, explainable asset-health indicators, budget analytics, observability, deployment automation and production-readiness work. These are roadmap items unless explicitly listed as implemented above.

See [docs/ROADMAP.md](docs/ROADMAP.md) for milestone exit criteria.

## Engineering documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Authentication, sessions and RBAC](docs/AUTHENTICATION.md)
- [Organization and workforce management](docs/ORGANIZATION-MANAGEMENT.md)
- [Infrastructure asset registry and geospatial API](docs/ASSET-REGISTRY.md)
- [Maintenance work orders](docs/MAINTENANCE-WORK-ORDERS.md)
- [Security baseline and production gaps](docs/SECURITY.md)
- [Development roadmap](docs/ROADMAP.md)
- [Contributing guidelines](CONTRIBUTING.md)

## Contributing

Create a focused branch from `main`, keep changes within the relevant domain, add tests for expected and failure paths (including tenant/permission boundaries), update documentation and environment examples, and never commit secrets or personal data. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

No open-source license is currently declared. The project is marked **All rights reserved** pending an explicit license decision; do not assume permission to redistribute or reuse the source.

# Flexcoz Project Profile

## Overview

Flexcoz is a **construction project cost management system** with a 3-layer architecture:

```
authapi/     → Laravel 5.8 JWT Auth API (SSO identity provider)
appapi/      → Laravel 5.8 Business CRUD API (budget vs actual cost tracking)
appnextjs/   → Next.js 16 PWA Frontend (spreadsheet-based data entry)
```

---

## Layer 1: authapi/ — JWT Authentication API

### Purpose
Central SSO identity provider for the Flexcoz ecosystem. Handles user registration, JWT issuance/refresh/blacklist, role-based access control, and attendance (checkin/checkout).

### Tech Stack
- **Laravel 5.8** (PHP ^7.1.3)
- **tymon/jwt-auth ^1.0** (JWT with HS256, 1yr TTL)
- MySQL/MariaDB (InnoDB, utf8mb4)
- Intervention Image ^2.7, Guzzle ^6.5
- Custom internal package: `Arins\` namespace (repositories, services, helpers, facades, middleware)

### Database Tables
- `users` — id, name, email, dept, noabsen, password, bo, disabled, timestamps
- `password_resets` — Standard Laravel password reset
- `apps` — Registered applications (mstapp, cct, cpt)
- `roles` — Application-specific roles with app_id FK
- `app_user` — Pivot: users <-> apps (M2M)
- `role_user` — Pivot: users <-> roles with app_id context
- `attends` — Checkin/checkout records with GPS, timezone, images, metadata

### API Endpoints

**Auth:**
| Method | Path | Auth |
|--------|------|------|
| POST | auth/register | No |
| POST | auth/login | No |
| POST | auth/logout | authjwt |
| POST | auth/refresh | authjwt |
| DELETE | auth/blacklist | authjwt |
| GET | auth/me | authjwt |
| GET | auth/status | No (optional token) |

**Attendance:**
| Method | Path | Auth |
|--------|------|------|
| GET | absen/check-by-email/{email} | authjwt |
| POST | absen/check-history-post | authjwt |
| POST | absen/post-history-by-userid-checkpointdate | authjwt |
| POST | absen/checkin | authjwt |
| POST | absen/checkout | authjwt |

### Key Patterns
- **Custom auth middleware `authjwt`** — parses Bearer token, handles expired/invalid/absent
- **Repository pattern** — `Arins\Repositories\Data\EloquentRepository` base
- **Service layer** — Locater (Geocoding via Google Maps API), Formater, Response
- **JWT custom claims** — `username`, `roles[]` (code, name), `bo` (boolean), `prv` (name, email, dept, noabsen)
- **Indonesian locale** — Asia/Jakarta timezone, id_ID locale, WIB/WITA/WIT support

### Config Highlights
- `JWT_TTL=525600`, `JWT_REFRESH_TTL=525600` (1 year)
- HS256 algorithm, blacklist enabled
- DB: `authdb`, user: `authusr`
- CORS: allow all origins (`*`)

---

## Layer 2: appapi/ — Application Business API

### Purpose
RESTful backend for construction project cost management. Manages budgets (RAP via contract sheets), actual spending (via order sheets), expense documentation, and master data.

### Tech Stack
- Same as authapi: Laravel 5.8, tymon/jwt-auth, Arins package
- Vue 2 + Bootstrap 4 (built-in views, mostly unused by frontend)

### Database Tables (20+)

**Core Business:**
- `projects` — Projects (name, number, status, dates, GPS, is_active)
- `contracts` — Per-project contracts (number, name, amount, status, dates, payment info)
- `contractsheets` — Budget line items (RAP) with header/item hierarchy (sheet_type: 0=header, 1=item, sheetheader_id self-ref)
- `orders` — Purchase orders per contract
- `ordersheets` — Actual line items (references contractsheet, expense, vendor, uom)
- `expenses` — Expense documents linking to ordersheets

**Lookup/Master:**
- `projectstatuses`, `contractstatuses`, `orderstatuses`, `expensestatuses`
- `sheetgroups` — sheetgroup_type: 0=Work, 1=Cost
- `vendors`, `vendortypes`
- `uoms`, `uom_normalizations`
- `refftypes` — PO, WO, INV, DN, PR, GRN

**View:**
- `view_contract_order_summary` — Budget vs actual join

### API Endpoints (40+)

| Group | Endpoints |
|-------|-----------|
| Auth | auth/login, register, logout, refresh, blacklist, me, status |
| Attendance | absen/checkin, checkout, check-by-email, check-history-post |
| Projects | GET/POST /projects, GET/PUT/DELETE /projects/{id} |
| Contracts | GET/POST /contracts, GET/PUT/DELETE /contracts/{id} |
| Contract Sheets | GET/POST /contractsheets, GET/PUT/DELETE /contractsheets/{id}, summary queries |
| Orders | GET/POST /orders, GET/PUT/DELETE /orders/{id}, filtered by project/contract |
| Order Sheets | GET/POST /ordersheets, GET/PUT/DELETE /ordersheets/{id}, filtered queries |
| Expenses | GET/POST /expenses, GET/PUT/DELETE /expenses/{id}, filtered by project/contract |
| Vendors | Full CRUD /vendors, /vendortypes |
| Sheet Groups | Full CRUD /sheetgroups, filtered by type |
| UOM Normalization | Full CRUD /uom-normalizations |
| Reff Types | Full CRUD /refftypes |
| Statuses | Read-only /orderstatuses, /contractstatuses, /projectstatuses |
| Reports | GET /reports/order-recap?project_id=X&contract_id=Y |

### Key Patterns
- Routes served WITHOUT `/api` prefix
- Repository pattern with 16+ repository interfaces bound via `RepositoryServiceProvider`
- **Conflict-guarded deletion** — 409 if in use, offers `force_soft_delete` param to set `is_active=0`
- **Bulk operations** — Contract sheets and order sheets accept arrays
- **Header-item auto-calculation** — Sheet headers sum child item amounts
- **Expense-ordersheet bidirectional sync** — Creating/deleting expense updates ordersheet references

---

## Layer 3: appnextjs/ — Next.js Frontend

### Purpose
PWA frontend for cost management with spreadsheet-based data entry.

### Tech Stack
- **Next.js 16.0.10** (App Router), TypeScript 5
- **Tailwind CSS v4**, Montserrat font, Material Icons
- **Zustand v5** — Client state (auth, UI sidebar)
- **TanStack React Query v5** — Server state (data fetching, caching, mutations)
- **Axios 1.x** — HTTP client with auth interceptors
- **jspreadsheet-ce v5** — Spreadsheet data entry
- **framer-motion** — Page transitions
- **next-pwa** — PWA service worker (workbox)
- **next-themes** — Dark mode (default dark)
- **jspdf + jspdf-autotable + xlsx** — Export
- **Jest v30** — Unit tests, **Playwright** — E2E tests

### Pages & Routes

```
/                    → redirect /dashboard
/(auth)/
  /login             Login form
  /register          Registration form
/(dashboard)/        (Protected, with Sidebar + Header layout)
  /dashboard         Stats cards
  /contracts         List, /new (3-step wizard), /[id] detail
  /orders            List, /new, /[id] detail
  /expenses          List, /new, /[id] detail
  /projects          List (modal CRUD)
  /vendors           List (modal CRUD)
  /vendor-types      Master data
  /reff-types        Master data
  /sheet-groups      Master data
  /references        Master data
  /reports/order-recap  Report
```

### Authentication Flow
1. Login → POST to authapi → JWT returned
2. Token stored in `localStorage` + Zustand (persist middleware)
3. Axios interceptor attaches `Authorization: Bearer {token}` to all requests
4. On 401 (except /auth/login), auto-refresh via POST auth/refresh
5. On refresh fail → clear auth → redirect /login
6. `(dashboard)` layout checks `isAuthenticated` → redirect if not

### API Client Setup
- `authApi` base URL: `NEXT_PUBLIC_AUTHAPIURL` (dev: `http://authapi.localhost/`, prod: `https://authapi.hd-desk.com/`)
- `appApi` base URL: `NEXT_PUBLIC_APPAPIURL` (dev: `http://appapi.localhost/`, prod: `https://dnbcostapi.hd-desk.com/`)
- Both share same auth token and interceptor

### Key Patterns
- Route groups for layout isolation: `(auth)` centering card, `(dashboard)` sidebar+header
- 3-step wizard for contract creation (Stepper component)
- SheetComponent wrapper around jspreadsheet with imperative ref API
- Consistent CRUD pattern: Service → Hook (useQuery/useMutation) → Page
- Static export (`output: "export"`) + optional custom Node server for cPanel
- PWA with UpdateNotification component

### Testing
- Jest: `test/` directory, example test + ContractsPage.test.tsx + ContractModal.test.tsx
- Playwright: `e2e/example.spec.ts` (Chromium desktop + mobile)

### Scripts
- `npm run dev` — next dev --webpack
- `npm run build` — next build --webpack
- `npm run customstart` — NODE_ENV=production node server.js
- `npm run customwinstart` — Windows variant
- `npm run lint` — eslint
- `npm test` — jest
- `npm run test:e2e` — playwright

---

## Connection Architecture

```
authapi (Laravel 5.8, :9000)          appapi (Laravel 5.8, :9000)
      │                                      │
      │ JWT tokens                            │ REST JSON + JWT Bearer
      │                                      │
      └──────────────┬───────────────────────┘
                     │
            appnextjs (Next.js 16, :3000)
              Axios + React Query
```

The authapi and appapi share the same codebase structure (Arins package, repository pattern, JWT auth). The frontend communicates with both via Axios using a single shared JWT token.

---

## Seed Data

- Users: Master User, Super Admin, Admin, John, Lisa (password: `masterapp99`)
- Apps: Master Application (mstapp), Cost Control (cct), Checkpoint (cpt)
- Roles: 14 roles across 3 apps (dnb-super/admin/dsg/plk/user, hrd-super/admin, etc.)

---

## Indonesian-Centric Design

- Timezone: Asia/Jakarta (WIB UTC+7, WITA UTC+8, WIT UTC+9)
- Locale: id_ID
- Faker locale: id_ID
- UI labels: Indonesian language
- Month/day names: Indonesian mapping to English

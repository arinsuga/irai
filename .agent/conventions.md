# Flexcoz Code Conventions & Patterns

## 3-Layer Architecture (AGENTS.md)

1. **Layer 1: Directive** — SOPs in `directives/` (Markdown)
2. **Layer 2: Orchestration** — AI agent (decision making, routing, error handling)
3. **Layer 3: Execution** — Python scripts in `execution/` (deterministic, testable)

### Operating Principles
- Check `execution/` for tools before writing new scripts
- Self-anneal: fix → update tool → test → update directive
- Update directives with learnings
- `.tmp/` for intermediates (never committed)
- Deliverables in cloud services (Google Sheets, Slides, etc.)

---

## Laravel Conventions (authapi & appapi)

### Repository Pattern
- Interface per entity in `app/Repositories/Contracts/`
- Base implementation: `App\Repositories\Data\EloquentRepository`
- Concrete repositories extend base, implement interface
- Bound to interfaces via `RepositoryServiceProvider`
- Injected into controllers via constructor DI

### Custom Arins Package (`arins/`)
- `Arins\Services\` — Service layer (Locater/Geocoding, Formater, Converter, Response, Role)
- `Arins\Repositories\` — Repository implementations
- `Arins\Helpers\` — Helper classes (Filex, Formater, Response, Converter)
- `Arins\Facades\` — Facade accessors (Response, Filex, Formater, ConvertDate, ConvertNumber, Role, Template)
- `Arins\Bo\Http\Middleware\` — CheckRole, IsAdmin, AuthenticateAdmin
- `Arins\Fo\Models\` — Front Office models (Attend)
- `Arins\A0\` — Base/Admin-level controllers and repositories

### JWT Authentication
- **Middleware: `authjwt`** — Custom middleware (AuthenticateJWT) that parses Bearer token
- Token claims: `sub` (user ID), `username`, `roles[]` (code, name), `bo`, `prv` (name, email, dept, noabsen)
- Login uses `JWTAuth::claims($claims)->attempt($credentials)`
- HS256 algorithm, blacklist enabled
- Routes without `/api` prefix

### Controller Patterns
- Extend `App\Http\Controllers\Controller`
- Constructor injection of repository interfaces
- Standard REST: `index()`, `show()`, `store()`, `update()`, `destroy()`
- Inline validation via `$request->validate([...])`
- 404 for missing, 409 for conflict (in-use deletion)

### Soft Delete
- **No Laravel SoftDeletes trait**
- Uses `is_active` boolean column
- Delete returns 409 with `in_use: true` if referenced
- Accepts `force_soft_delete` param to set `is_active=0`

### Response Format
- Standard JSON with `data` wrapping
- Appropriate HTTP status codes (200, 201, 400, 401, 404, 409, 500)
- Indonesian response messages

---

## Next.js Conventions (appnextjs)

### Project Structure
```
src/
├── app/           # App Router pages (route groups)
│   ├── (auth)/    # Login, Register (centered card layout)
│   └── (dashboard)/  # Protected pages (sidebar + header layout)
├── components/
│   ├── common/    # Reusable UI (Button, Input, Modal, Pagination, etc.)
│   ├── layout/    # Sidebar.tsx, Header.tsx
│   ├── features/  # Domain components (ContractForm, OrderSheetTable, etc.)
│   └── providers/ # ThemeProvider + QueryClientProvider
├── hooks/         # React Query hooks (useContracts, useOrders, etc.)
├── services/      # Axios API clients + service files
├── store/         # Zustand stores (authStore, uiStore)
├── types/         # TypeScript declarations
├── utils/         # Utilities (cn, numberFormat, uomNormalizer, wsStyle)
└── constants/     # Constants (orderStatusOptions)
```

### State Management Split
- **Zustand** — Client state only (auth, UI sidebar toggle)
- **TanStack React Query** — All server state (data fetching, mutations, cache invalidation)

### Consistent CRUD Pattern
```
Service (Axios calls) → Hook (React Query wrapper) → Component/Page
```
Each entity follows: `entityService.ts` → `useEntity.ts` → Page component

### Auth Flow
- Token in `localStorage('auth_token')`
- Zustand persist middleware saves to `localStorage('auth-storage')`
- Axios request interceptor: attach Bearer token
- Axios response interceptor: on 401 → attempt refresh → retry → else redirect /login
- Protected route group `(dashboard)/layout.tsx`: check `isAuthenticated` → redirect

### Spreadsheet Component
- `SheetComponent` wraps jspreadsheet-ce
- Imperative ref API: `getJson()`, `getData()`, `setData()`
- Dark/light mode styling via `wsStyle.ts`

### UI Conventions
- Tailwind CSS v4 with CSS variables
- Montserrat font (Google Fonts)
- Material Icons
- Dark mode by default (next-themes)
- framer-motion for page transitions

### Build
- Static export: `output: "export"` in next.config.mjs
- PWA via next-pwa (workbox)
- Unoptimized images
- `generateStaticParams` for dynamic routes

### Environment Variables
- `NEXT_PUBLIC_AUTHAPIURL` — authapi base URL
- `NEXT_PUBLIC_APPAPIURL` — appapi base URL
- Development: `.env.development`
- Production: `.env.production`

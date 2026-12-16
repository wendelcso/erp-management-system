# Commercial & Production ERP Management System

Web-based ERP application built with TypeScript, Express, React, and MySQL for managing commercial and production operations in an artisanal bakery and food-manufacturing company.

## 1. Problem Definition

Small-scale food production businesses often track customer records, supplier contacts, stock movements, employee assignments, billing entries, and equipment maintenance across disconnected spreadsheets. This system centralizes seven administrative modules (`clientes`, `fornecedores`, `unidades`, `funcionarios`, `estoque`, `faturamento`, and `manutencao`) behind a single authenticated manager interface backed by a relational MySQL database (`sistema_paes`).

At the data-model level, `funcionarios.unidade_id` enforces a foreign key to `unidades(id)`, `estoque_movimentacoes.item_id` references `estoque(id)` with cascading deletes, and `manutencoes.equipamento_id` references `equipamentos(id)` with cascading deletes. Billing (`faturamentos`) and inventory (`estoque`) records are stored globally without foreign keys to `unidades`.

## 2. Architecture & Directory Layout

The application follows a decoupled client-server architecture:

1. **Frontend (`React 18` + `Vite` + `TypeScript` on `:5173`)**: Single-page application using `react-router-dom` v6 (`ProtectedRoute`) and Bootstrap 5.3.3 (loaded via CDN). All API requests flow through `frontend/src/services/api.ts` using `fetch` with `credentials: "include"`.
2. **Backend (`Node.js` + `Express 4` + `TypeScript` on `:3000`)**: REST API exposing session-based authentication (`/api/auth/*`), health and module metadata (`/api/health`, `/api/dashboard`, `/api/modules`), and seven protected module routers guarded by `requireAuth`.
3. **Database (`MySQL` via `mysql2/promise`)**: Connection pool (`connectionLimit: 10`) executing parameterized SQL queries and row-level transactions against the `sistema_paes` schema.

```text
erp-management-system/
├── .env.example
├── .gitattributes
├── .gitignore
├── README.md
├── package.json
├── package-lock.json
├── backend/
│   ├── package.json
│   ├── package-lock.json
│   ├── tsconfig.json
│   └── src/
│       ├── config/
│       │   ├── database.ts          # MySQL pool, health check, and server connection factory
│       │   └── env.ts               # Loads ../.env and exposes typed config defaults
│       ├── middlewares/
│       │   └── requireAuth.ts       # Rejects unauthenticated sessions with HTTP 401
│       ├── routes/
│       │   ├── authRoutes.ts        # /api/auth/login, /logout, /me
│       │   ├── clientesRoutes.ts    # Customer CRUD with unique CPF handling
│       │   ├── estoqueRoutes.ts     # Stock CRUD + transactional entry/exit movements
│       │   ├── faturamentoRoutes.ts # Billing CRUD
│       │   ├── fornecedoresRoutes.ts# Supplier CRUD with unique CNPJ handling
│       │   ├── funcionariosRoutes.ts# Employee CRUD with unit FK validation
│       │   ├── manutencaoRoutes.ts  # Equipment & maintenance CRUD
│       │   ├── systemRoutes.ts      # /api/health, /api/dashboard, /api/modules
│       │   └── unidadesRoutes.ts    # Business unit CRUD with referential delete guard
│       ├── scripts/
│       │   ├── initDb.ts            # Idempotent DDL initializer (database + 10 tables)
│       │   ├── seedDb.ts            # Populates sample dataset (supports --reset)
│       │   └── testDb.ts            # Verifies MySQL connectivity
│       ├── services/
│       │   └── modules.ts           # Static registry of the 7 system modules
│       ├── server.ts                # Express app bootstrap, CORS, express-session, route mounting
│       └── types.ts                 # express-session SessionData module augmentation
├── frontend/
│   ├── index.html                   # App shell loading Bootstrap 5.3.3 CSS/JS via CDN
│   ├── package.json
│   ├── package-lock.json
│   ├── tsconfig.json
│   ├── vite.config.ts               # Vite dev server configured on port 5173
│   └── src/
│       ├── pages/
│       │   ├── ClientesPage.tsx
│       │   ├── DashboardPage.tsx
│       │   ├── EstoquePage.tsx
│       │   ├── FaturamentoPage.tsx
│       │   ├── FornecedoresPage.tsx
│       │   ├── FuncionariosPage.tsx
│       │   ├── LoginPage.tsx
│       │   ├── ManutencaoPage.tsx
│       │   ├── ModulePage.tsx       # Fallback route view for unmapped :endpoint params
│       │   └── UnidadesPage.tsx
│       ├── services/
│       │   └── api.ts               # Typed fetch client targeting http://localhost:3000/api
│       ├── App.tsx                  # Route definitions, ProtectedRoute, and navbar layout
│       ├── main.tsx                 # ReactDOM root with BrowserRouter
│       └── styles.css               # Custom card hover and login wrapper rules
├── database/
│   └── schema.sql                   # Standalone MySQL schema (10 tables + initial system row)
├── docs/
│   ├── API.md                       # Endpoint inventory
│   ├── TESTES.md                    # Manual verification checklist
│   ├── planejamento.md              # Sprint planning records (Portuguese)
│   └── requisitos.md                # Functional requirements specification (Portuguese)
└── reports/
    └── Relatorio_EngenhariaII.pdf   # Software Engineering II academic report
```

## 3. Technical Decisions

- **Cookie-Based Session Authentication & CORS Whitelist**: `express-session` manages server-side session state (`resave: false`, `saveUninitialized: false`) using an `httpOnly`, `sameSite: "lax"` cookie (`secure: false` for local HTTP). CORS permits credentials only from `CLIENT_URL`, `http://localhost:5173`, and `http://127.0.0.1:5173`.
- **Transactional Stock Movements with Row Locking**: `POST /api/estoque/movimentacoes` opens an explicit transaction (`beginTransaction`), locks the target row with `SELECT id, quantidade FROM estoque WHERE id = ? FOR UPDATE`, verifies that `quantidade` will not drop below zero on `"saida"` (returning HTTP `400` and rolling back if negative), updates `estoque.quantidade`, and inserts the audit entry into `estoque_movimentacoes` before committing.
- **Relational Integrity & MySQL Error Mapping**:
  - `clientes.cpf`, `funcionarios.cpf`, and `fornecedores.cnpj` carry `UNIQUE` constraints; duplicate inserts/updates catch `ER_DUP_ENTRY` and return HTTP `409`.
  - Deleting a unit referenced by `funcionarios` catches `ER_ROW_IS_REFERENCED_2` and returns HTTP `409`; creating/updating an employee or maintenance record with a nonexistent foreign key catches `ER_NO_REFERENCED_ROW_2` and returns HTTP `400`.
  - `estoque_movimentacoes` and `manutencoes` declare `ON DELETE CASCADE` on their parent foreign keys (`estoque` and `equipamentos`).
- **Parameterized SQL & Strict TypeScript**: Every database read and write uses `mysql2` `?` placeholders. Both `backend/tsconfig.json` (`NodeNext` module resolution) and `frontend/tsconfig.json` (`ESNext` + `react-jsx`) enforce `"strict": true`.
- **Idempotent Database Scripts**: `initDb.ts` uses `CREATE DATABASE IF NOT EXISTS`, `CREATE TABLE IF NOT EXISTS`, and `INSERT IGNORE`. `seedDb.ts` skips non-empty tables by default and supports `--reset` to `TRUNCATE` all 9 operational tables (with `FOREIGN_KEY_CHECKS = 0`) before re-seeding sample data.

## 4. Prerequisites & Environment Variables

### Prerequisites

- **Node.js** and **npm** (tested with TypeScript `5.4.3` and `@types/node` `20.11.30`)
- **MySQL Server** running locally or remotely with privileges to create databases and tables

### Environment Variables

`backend/src/config/env.ts` reads `../.env` relative to `backend/` (that is, `<repo-root>/.env`) and falls back to process environment variables or defaults:

| Variable | `.env.example` Value | Code Fallback | Description |
| :--- | :--- | :--- | :--- |
| `PORT` | `3000` | `3000` | Express HTTP server port |
| `NODE_ENV` | `development` | `development` | Node runtime mode |
| `SESSION_SECRET` | `chave-local-de-desenvolvimento` | `dev-session-secret` | Secret used to sign `express-session` cookies |
| `ADMIN_USERNAME` | `admin` | `admin` | Manager login username |
| `ADMIN_PASSWORD` | `admin123` | `admin123` | Manager login password |
| `DB_HOST` | `localhost` | `localhost` | MySQL host |
| `DB_PORT` | `3306` | `3306` | MySQL port |
| `DB_USER` | `root` | `root` | MySQL user |
| `DB_PASSWORD` | *(empty)* | `""` | MySQL password |
| `DB_NAME` | `sistema_paes` | `sistema_paes` | Target MySQL schema name |
| `CLIENT_URL` | `http://localhost:5173` | `http://localhost:5173` | Allowed frontend origin for CORS |

## 5. Installation, Build & Run Commands

### Install Dependencies

```bash
npm install
npm run install:all
```

### Configure Environment

Copy `.env.example` to `.env` in the repository root and set `DB_PASSWORD` and `SESSION_SECRET` as needed:

```bash
cp .env.example .env
```

### Database Setup & Seed Scripts

Run these commands from the repository root (`init:db` creates the database and tables automatically; alternatively, import `database/schema.sql` directly into MySQL):

```bash
npm run init:db --prefix backend
npm run test:db --prefix backend
npm run seed:db --prefix backend
```

To wipe the operational tables and reload the sample dataset:

```bash
npm run seed:db:reset --prefix backend
```

### Run & Build

```bash
# Start backend (tsx watch on :3000) and frontend (vite --host 0.0.0.0 on :5173) concurrently
npm run dev

# Compile TypeScript backend (backend/dist) and bundle React frontend (frontend/dist)
npm run build

# Run compiled backend server in production mode
npm run start

# Preview built frontend bundle
npm run preview --prefix frontend
```

Once running, open `http://localhost:5173` and sign in with the credentials configured in `.env` (default `admin` / `admin123`).

### REST API Summary

All routes except `/api/health` and `/api/auth/*` require an active session (`requireAuth`). See [docs/API.md](docs/API.md) and [docs/TESTES.md](docs/TESTES.md) for the route list and manual test checklist.

| Prefix | Methods | Purpose |
| :--- | :--- | :--- |
| `/api/auth` | `POST /login`, `POST /logout`, `GET /me` | Manager session lifecycle |
| `/api` | `GET /health`, `GET /dashboard`, `GET /modules` | Service status, DB check, module list |
| `/api/clientes` | `GET`, `POST`, `PUT /:id`, `DELETE /:id` | Customer management |
| `/api/fornecedores` | `GET`, `POST`, `PUT /:id`, `DELETE /:id` | Supplier management |
| `/api/unidades` | `GET`, `POST`, `PUT /:id`, `DELETE /:id` | Unit management |
| `/api/funcionarios` | `GET`, `POST`, `PUT /:id`, `DELETE /:id` | Employee management linked to units |
| `/api/estoque` | `GET`, `POST`, `PUT /:id`, `DELETE /:id`, `GET /movimentacoes`, `POST /movimentacoes` | Stock items and atomic entry/exit movements |
| `/api/faturamento` | `GET`, `POST`, `PUT /:id`, `DELETE /:id` | Sales billing entries |
| `/api/manutencao` | `GET/POST/PUT/DELETE /equipamentos`, `GET/POST/PUT/DELETE /manutencoes` | Equipment registry and maintenance logs |

## 6. Screenshots & Media

<!-- TODO: Capture screenshots of the running UI after `npm run dev` and store them under `docs/media/`. -->

- **Manager Login:**
  <!-- TODO: Replace with screenshot of LoginPage (`http://localhost:5173/login`) -->
  ![Manager Login](docs/media/login.png)

- **Administrative Dashboard:**
  <!-- TODO: Replace with screenshot of DashboardPage (`http://localhost:5173/dashboard`) -->
  ![Administrative Dashboard](docs/media/dashboard.png)

- **Inventory & Movements:**
  <!-- TODO: Replace with screenshot of EstoquePage (`http://localhost:5173/modulos/estoque`) -->
  ![Inventory and Movements](docs/media/inventory.png)

- **Equipment Maintenance:**
  <!-- TODO: Replace with screenshot of ManutencaoPage (`http://localhost:5173/modulos/manutencao`) -->
  ![Equipment Maintenance](docs/media/maintenance.png)

## 7. Limitations & Next Steps

- **Session Store & Cookie Security:** `express-session` uses the default in-memory `MemoryStore` and `cookie.secure: false`. Moving to a persistent store (Redis or MySQL session store) and enabling `secure: true` behind TLS is required for multi-instance or production deployments.
- **Single Static Credential:** Authentication checks a single plaintext `ADMIN_USERNAME`/`ADMIN_PASSWORD` pair from `.env`. Introducing a `users` table with salted password hashing (`bcrypt` or `argon2`) and role-based permissions would support multiple operators.
- **Hardcoded Frontend API URL:** `frontend/src/services/api.ts` sets `const API_URL = "http://localhost:3000/api"`. Reading `import.meta.env.VITE_API_URL` (or configuring a Vite dev proxy) avoids rebuilding for non-local hosts.
- **Express 4 Async Error Handling:** Route handlers that perform `await pool.query(...)` without a `try/catch` block will leave rejected promises unhandled if MySQL errors occur outside `clientesRoutes`, `fornecedoresRoutes`, `funcionariosRoutes`, `unidadesRoutes`, `estoqueRoutes`, or `manutencaoRoutes`. Adding an async wrapper and a centralized Express error middleware is recommended.
- **Validation, Pagination & Automated Tests:** There are no automated unit or integration tests (only the manual checklist in [docs/TESTES.md](docs/TESTES.md)), CPF/CNPJ fields lack format/checksum validation, and `GET /api/estoque/movimentacoes` is capped at `LIMIT 50` without pagination or search filters.
- **Cross-Module Foreign Keys & Placeholder View:** `faturamentos` and `estoque` are not linked to `unidades` or `clientes`, and `ModulePage.tsx` remains as a fallback route component even though all seven registered modules have dedicated pages.

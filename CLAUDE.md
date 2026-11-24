# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

Run everything from the repo root (npm workspaces, `packages/*`). `npm install` at the root is required; each package has no independent install.

- `npm run dev:api` — API on :3000 (tsx watch).
- `npm run dev:admin` / `dev:empleados` / `dev:clientes` — Angular dev servers on :4200 / :4201 / :4202. They proxy `/api` to :3000 via `proxy.conf.json`, so the API must be running and the app should be opened on the frontend port.
- `npm run seed` — idempotent seed (`INSERT OR IGNORE`) into `packages/api/resttek.db`. Test credentials are in the README (password = email).
- `npm test` — API tests (vitest, 66 tests). Only the API has tests.
- Single test file: `cd packages/api && npx vitest run src/services/order.service.test.ts`
- Single test by name: `cd packages/api && npx vitest run -t "name of the test"`
- Typecheck the API: `cd packages/api && npx tsc --noEmit`. It currently fails with 12 pre-existing errors, all in `src/scripts/seed.ts`.
- Frontend build: `npm run build -w @resttek/web-admin` (same for the other two frontends).
- There is no lint script. Only `web-clientes` has Prettier configured (`.prettierrc`).

## Architecture

**Monorepo layout.** One Express API (`packages/api`) and three Angular 21 apps (`web-admin`, `web-empleados`, `web-clientes`) that all consume the shared library `packages/web-shared` (`@resttek/web-shared`, consumed from source via its `src/index.ts`). Frontends never import each other. Angular changes in `web-shared` are not picked up by a running dev server; restart it.

**Roles and apps.** The API enforces roles per route with `authenticate` + `authorize([...])`. The roles are `admin`, `manager`, `cocinero`, `camarero`, and `cliente`. Each frontend is a role-specific view of the same API:
- `web-admin`: restaurants, dishes, ingredients, employees, dashboard.
- `web-empleados`: kitchen (`/cocina`), bar (`/barra`), and dining room (`/salon`) item-status views.
- `web-clientes`: customer restaurant browsing, menu, cart, and own orders. Registration goes through `web-shared`'s `RegisterComponent`.

**API has two architectural styles coexisting** (see `docs/arquitectura/arquitectura-api.md`):
- `src/contexts/employee/` is hexagonal/DDD: `domain/` (entities, value objects, repository and auth interfaces), `application/` (use cases such as `LoginUseCase`, `RegisterClientUseCase`), `infrastructure/` (SQLite repo, bcrypt auth, and `infrastructure/http/` controllers and routes). Its wiring is manual in `infrastructure/http/dependencies.ts`.
- Everything else (`restaurant`, `dish`, `ingredient`, `order`) is layered: `src/routes/` → `src/controllers/` → `src/services/` → `src/repositories/` → SQLite, with models in `src/models/`.
- Route mounting for both lives in `src/app.ts`. Shared HTTP middleware (`authenticate`, `authorize`) and the error handler are in `src/contexts/shared/infrastructure/http/`. Domain errors live in `src/errors/DomainErrors.ts`.

**Path aliases.** Use `@employee/*`, `@shared/*`, `@routes/*`, `@services/*`, `@repositories/*`, `@models/*`, `@errors/*`, `@config/*`, and so on, as defined in `packages/api/tsconfig.json`. Vitest picks them up via `vite-tsconfig-paths`. Imports use `.js` extensions (`module: nodenext`).

**Database.** SQLite via the `sqlite3` package, wrapped in `src/config/database.ts`. Tables are created by migrations in code on startup. `NODE_ENV=test` switches to `:memory:`, which is what the repository tests use. The file DB is `packages/api/resttek.db`.

**Auth.** `POST /api/v1/auth/login` returns a JWT (8h). The frontends store it and `auth.interceptor` in `web-shared` attaches it. `authGuard` protects routes. The JWT secret comes from `JWT_SECRET` and falls back to a hardcoded default in two places (`BcryptAuthService.ts` and `middlewares.ts`); keep them in sync if you change one.

**Orders.** `OrderService.create` expands each item into one `OrderItem` per unit, each with status `pendiente`. Kitchen and bar then move items through statuses via `PATCH /api/v1/orders/:orderId/items/:itemId/status`. The domain vocabulary (restaurant, dish, ingredient, order, item statuses) is in `docs/dominio/glosario.md` and `docs/dominio/modelo-datos.md`.

**Public vs. authenticated routes.** `/api/v1/public/restaurants` and its nested dishes route are unauthenticated and used by the customer app's browsing; everything else under `/api/v1/` requires a token.

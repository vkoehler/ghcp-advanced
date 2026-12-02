# Duck Emporium Project Instructions

## Project overview

Duck Emporium is a small Hono/TypeScript application that serves a JSON-backed catalog and a single-page app.

- Backend: Hono, Node.js, Zod, and `@hono/node-server`
- Frontend: dependency-free JavaScript modules in `public/app`
- Catalog persistence: a JSON file configured by `DATA_FILE`
- Tests: Vitest in `tests/unit`, `tests/contract`, and `tests/integration`
- Module format: ES modules with NodeNext resolution

## Commands

Run commands from the project root:

- Install dependencies: `npm install`
- Start the server: `npm start`
- Development server with reload: `npm run dev`
- Run all tests: `npm test`
- Run one test file: `npx vitest run tests/unit/price.test.ts`
- Type-check: `npm run typecheck`

Always run the smallest relevant test file while iterating. Before finishing a code change, run `npm run typecheck` and `npm test` when the change can affect multiple areas.

## Setup and configuration

- Copy `.env.example` to `.env` for a local environment.
- `ADMIN_SECRET` is required.
- `PORT` defaults to `3000`.
- `DATA_FILE` defaults to `data/catalog.json`.
- `vitest.config.ts` supplies `ADMIN_SECRET=test-admin-secret` for tests.
- Do not commit real secrets or local `.env` files.

## Architecture and ownership

- `src/server.ts` creates the Hono app, middleware, dependency-injected stores, routes, and static SPA fallback.
- `src/routes/` contains HTTP request/response and route-specific parsing.
- `src/domain/` contains catalog, cart, quiz, Duck-of-the-Day, and domain error behavior.
- `src/lib/` contains small reusable pure helpers.
- `src/middleware/` contains session, authentication, and error handling.
- `public/app/` contains browser-side modules and API calls.
- `public/index.html` and `public/styles.css` contain the SPA shell and presentation.
- `data/catalog.seed.json` is the initial catalog seed; `data/catalog.json` is runtime data and is created when missing.

Keep dependencies injected when adding app behavior. Preserve the `createApp(deps)` testability pattern rather than making routes read global state or bind to a port.

## Backend conventions

- Use strict TypeScript. Respect `noUncheckedIndexedAccess`, NodeNext imports, and the existing `".js"` ESM import suffix in TypeScript source.
- Define persisted/API shapes in Zod schemas in `src/domain/duck.ts` or the relevant domain module.
- Use Zod for external input. Reject malformed JSON and unknown fields where the route contract requires strict input.
- Express monetary values as integer cents. Use `src/lib/price.ts` for currency formatting and keep arithmetic integer-based.
- Generate catalog IDs from names through `src/lib/slug.ts`; do not accept client-supplied IDs for curator-added ducks.
- Persist catalog changes atomically. Preserve the existing in-memory store plus temp-file/rename behavior unless the task requires a larger storage redesign.
- Add domain errors to `src/domain/errors.ts` and map them in `src/middleware/error-mapper.ts`.
- Preserve existing API error envelopes:
  `{"error":{"code":"...","message":"...","fields":{...}}}`
- Keep route handlers thin: validate and parse at the boundary, delegate state changes to stores/domain functions, and return Hono JSON responses.
- Keep `ADMIN_SECRET` server-side. The admin routes require authentication; do not weaken or bypass `createAdminAuth`.

## Frontend conventions

- Use the existing ES module structure and relative imports under `public/app`.
- Keep API transport in `public/app/api.js` and use the existing helper functions where applicable.
- Preserve browser behavior for session cookies and static SPA fallback.
- Keep user-facing currency formatting consistent with the integer-cent backend model.
- Avoid introducing a framework or build step unless explicitly requested.

## Testing conventions

- Write Vitest tests with explicit `describe`, `it`, and `expect` imports.
- Use `makeApp()` from `tests/_helpers/app.ts` for contract and integration tests.
- Unit tests belong in `tests/unit` and should cover pure/domain behavior.
- Contract tests belong in `tests/contract` and should verify HTTP status, response shapes, validation, and error codes.
- Integration tests belong in `tests/integration` and should verify flows across multiple features.
- Use temporary catalog files and fresh cart instances; tests must not mutate shared runtime data.
- Add focused tests for changed behavior and edge cases. Preserve existing FR/US references in test names when extending related coverage.
- Do not assert implementation-only details when a public behavior or response contract is available.

## Change checklist

Before completing a task:

- Preserve the public API and existing SPA routes unless the requested change intentionally alters them.
- Update both backend behavior and relevant frontend/API usage when a contract changes.
- Keep domain schemas, route validation, and test fixtures consistent.
- Add or update tests at the smallest appropriate test level.
- Run `npm run typecheck`.
- Run relevant tests, then `npm test` for a cross-cutting change.

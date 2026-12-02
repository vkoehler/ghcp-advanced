  ---
description: Conventions for writing tests in the duck-emporium project.
applyTo: "**/tests/**"
---

# Test conventions
- Always use `makeApp()` from `tests/_helpers/app.ts`. It returns `{ app, cleanup }`.
- Use `app.request(path, init?)` directly (Hono's built-in test client). No supertest.
- Import `{ describe, it, expect, beforeEach, afterEach }` from `vitest`.
- Check response status AND body shape. Assert error envelopes: `{ error: { code, message } }`.
- Unit: `tests/unit/`, Contract: `tests/contract/`, Integration: `tests/integration/`.
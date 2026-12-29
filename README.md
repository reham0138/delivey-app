## My contributions (Mahyar)

Team project, forked from reham0138/delivey-app to showcase my part of the work.

**Backend (NestJS + MongoDB)**

- Set up the NestJS project structure and the shared API contract (`docs/API_CONTRACT.md`).
- Implemented JWT authentication with rotating refresh tokens, reuse detection, and role-based guards.
- Added admin user suspension, platform stats, and owner restaurant creation at registration.
- Wrote an idempotent seed pipeline and Jest tests.

**Frontend (React + TypeScript + Vite)**

- Shared UI components, login/register/profile pages, meal details.
- Typed API client with automatic token refresh and role-protected routes.
- Connected orders/checkout and the admin users page to the real API.

**Testing / QA**

- Wrote Jest unit tests for the backend (auth service, guards, users service, admin service, and user seed scripts).
- Verified the API against the contract using Swagger and manual requests: status codes, validation errors, suspended-user login, and role permission checks.
- Ran manual end-to-end test passes for the three roles (customer, restaurant owner, admin) before deployment, using a written checklist.
- Frontend tests (Vitest) were added during the AI-assisted phase; I reviewed and ran them.
- Investigated and documented a React StrictMode bug where the order confirmation page stayed on "Loading confirmation..." although the API calls succeeded (cause: a `useRef` flag cleared on cleanup and never re-armed; fixed by re-arming it inside the effect).

**AI-assisted work:** the final integration phase (customer reviews, admin orders/reviews pages, admin overview, cleanup, deploy readiness) was done with an AI coding agent (Devin), then reviewed, tested and verified by me.

**Live demo:** https://delivey-app.onrender.com

zorvia-project.zip
zorvia-project.zip
@paschalokoro77-max
Commit changes
Commit summary
Add files via upload
Optional extended description
# Zorvia — Fintech Platform (Frontend + Backend)

A Nigerian Naira (₦) fintech dashboard: a full user-facing app, an admin
dashboard, and a Node/Express backend with a modular multi-payment-gateway
system.

```
zorvia/
├── frontend/           11 user-facing pages + admin.html — static HTML/CSS/JS
└── backend/             Node.js/Express API
    ├── server.js
    ├── db/
    │   ├── schema.sql          core tables (users, wallets, plans, transactions, ...)
    │   └── gateway_schema.sql  payment_gateways, gateway_transactions, webhook_logs
    ├── config/          db pool, AES-256-GCM credential encryption
    └── src/
        ├── models/       one file per table, thin query wrappers
        ├── controllers/  user + admin controllers, one file per domain
        ├── routes/       one file per domain, admin routes prefixed "admin"
        ├── middleware/   auth (JWT + role check), central error handler
        ├── utils/        password hashing, token generation, async wrapper
        └── services/paymentGateways/
            ├── PaymentGatewayInterface.js   the contract every adapter implements
            ├── GatewayRegistry.js           slug -> adapter class map
            ├── GatewayFactory.js            runtime resolver (read side)
            ├── GatewayAdminService.js       admin CRUD (write side)
            └── adapters/                    Flutterwave, Paystack, Monnify, Opay
                                              Business, PalmPay Business, Paga,
                                              Manual Bank Transfer, Bank Transfer,
                                              USDT TRC20, USDT BEP20
```

---

## Frontend

Pure HTML/CSS/JS, no build step. Open `frontend/zorvia-dashboard.html` in a
browser, or serve the folder with any static file server:

```bash
cd frontend
python3 -m http.server 8080
# visit http://localhost:8080/zorvia-dashboard.html
```

All 11 app pages plus `admin.html` share one design system (navy/electric-blue,
Space Grotesk + Inter + IBM Plex Mono, rounded cards, the same sidebar) and are
fully cross-linked. Every figure in the UI uses ₦ formatting — no `$` anywhere.

The frontend currently runs on **mock, in-memory data** written directly in
each page's `<script>` block. Wiring it to the real backend means replacing
those hardcoded arrays with `fetch()` calls to the endpoints listed below —
the UI, state, and interactions are already built to support that swap.

---

## Backend

### 1. Prerequisites
- Node.js 18+
- PostgreSQL 14+

### 2. Install

```bash
cd backend
npm install
cp .env.example .env
# edit .env — set DB credentials, JWT_SECRET, and GATEWAY_ENCRYPTION_KEY
# generate the encryption key with: openssl rand -hex 32
```

### 3. Create the database and run migrations

```bash
createdb zorvia
psql "$DATABASE_URL" -f db/schema.sql
psql "$DATABASE_URL" -f db/gateway_schema.sql
```

### 4. Run

```bash
npm run dev     # nodemon, auto-restart
# or
npm start
```

The API listens on `http://localhost:4000` by default. `GET /health` returns
`{ status: "ok" }` once it's up.

---

## Modular payment gateway system — how switching works

This is the core architectural answer to "switch gateways from the Admin
Dashboard without changing application code":

1. **`payment_gateways` table** is the single source of truth — name, slug,
   enabled/disabled, default flag, priority, mode (test/live), encrypted
   API key + secret, webhook URL, and a JSON `extra_config` blob for
   provider-specific fields (bank account for Manual Bank Transfer, wallet
   address for USDT, etc.).
2. **`GatewayRegistry.js`** is the only file that maps a `slug` string to a
   concrete adapter class. Adding a new provider means writing one adapter
   file and adding one line here — nothing else changes.
3. **`GatewayFactory.js`** is what application code actually calls
   (`GatewayFactory.getDefaultGateway()`). It reads the current DB state on
   every call and constructs the right adapter with decrypted credentials.
   `paymentController.js` never imports a specific adapter directly.
4. When an admin flips Enabled/Disabled, changes the Default, edits keys, or
   reorders Priority from the Admin Dashboard (`PATCH /api/admin/gateways/...`),
   the very next deposit/withdrawal request picks it up — no redeploy.
5. **Fallback**: `GatewayFactory.getFallbackChain()` returns every enabled +
   configured gateway ordered by priority, for retry logic if the default
   gateway's call fails.

### Key admin endpoints
| Method | Path | Purpose |
|---|---|---|
| GET | `/api/admin/gateways` | List all gateways (never returns secret keys) |
| POST | `/api/admin/gateways` | Register a new gateway (name, slug, type) |
| PATCH | `/api/admin/gateways/:id` | Update API key/secret/webhook/priority/mode |
| PATCH | `/api/admin/gateways/:id/enabled` | Enable/disable |
| PATCH | `/api/admin/gateways/:id/default` | Set as the default gateway (atomic, one at a time) |
| POST | `/api/admin/gateways/:id/test-connection` | Verify credentials against the live provider |

### Key user-facing endpoints
| Method | Path | Purpose |
|---|---|---|
| GET | `/api/payments/gateways` | Enabled gateways, for a "choose payment method" screen |
| POST | `/api/payments/deposit` | Initiate a deposit via the default (or chosen) gateway |
| POST | `/api/payments/withdraw` | Initiate a withdrawal via the default gateway |
| GET | `/api/payments/:reference` | Poll status (fallback if a webhook is missed) |
| POST | `/api/payments/webhook/:slug` | Inbound webhook receiver, routed per-gateway |

---

## Security notes already implemented

- Passwords hashed with **bcrypt** (12 rounds), never stored or logged in plaintext
- JWT access tokens (15 min) + opaque, hashed refresh tokens (30 days) stored in a `sessions` table so they can be revoked
- Gateway API keys/secrets encrypted at rest with **AES-256-GCM**; secret values are never sent to the frontend, ever
- Webhook idempotency: `webhook_logs (gateway_id, event_id)` is unique, so a provider's retried delivery cannot double-credit a wallet
- Deposit/withdrawal idempotency keys prevent double-submission from a retried/double-clicked request
- Wallet balance updates happen inside `SELECT ... FOR UPDATE` transactions to prevent race conditions
- Rate limiting on all API routes, with a stricter limit on `/api/auth/*`
- `helmet` for standard HTTP security headers, `cors` restricted to configured origins
- Role-based access control (`user` / `admin` / `super_admin`) enforced per-route via middleware

---

## What has and hasn't been verified

**Verified in this environment:**
- Every backend `.js` file passes `node --check` (syntax-valid)
- Every relative `require()` path resolves to a real file
- Every npm package imported is declared in `package.json`
- The entire require graph (server → routes → controllers → models →
  services → adapters) loads successfully end-to-end against stub modules
- Every frontend page: no duplicate DOM ids, no dead `getElementById` calls,
  no broken internal links, no forbidden words, ₦-only formatting throughout

**NOT verified (no network/database available in the build environment):**
- No live database connection has been tested — run the migrations yourself and confirm
- No live payment gateway credentials have been tested against any provider's
  real API. Each adapter follows that provider's publicly documented REST
  shape from general knowledge, not a live sandbox call — **verify field names
  and signing rules against each provider's current docs before going live**,
  starting in their test/sandbox mode
- The two USDT adapters explicitly leave `initiateWithdrawal()` as a
  placeholder — wire it to a real custody provider (Fireblocks, BitGo, etc.)
  or an HSM/KMS-backed signer. Never store a raw private key in this codebase
- No load testing, no penetration testing, no accessibility audit

This is a complete, coherent, well-structured codebase ready for a developer
to `npm install`, point at a real database, and start integration-testing
against real gateway sandboxes — not a black-box claim that it's already
running in production somewhere.


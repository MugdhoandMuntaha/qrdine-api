# QR Dine — API Gateway

Multi-tenant Next.js API Gateway & PostgreSQL service for the QR Dine platform.

## Features
- Unified **Supabase Auth** bridge (email/password signup & login, magic link, confirmation resend, callback exchange) linked to `public.users.supabase_user_id`
- Multi-tenant RLS isolation (`qrdine_app` role) with automatic SQL migration runner (`./supabase/migrations`)
- Authentication, RBAC, 2FA TOTP, sessions, password reset & email verification
- Real-time SSE streams for live orders (`/api/realtime/order`), kitchen KDS (`/api/realtime/kds`), and staff/waiters (`/api/realtime/staff`)
- Public QR menu, ordering, service requests, feedback, customer loyalty & SSLCommerz sandbox/webhook payments
- Full Restaurant Admin & Platform Super Admin REST endpoints

## Local Development

```bash
npm install
# Copy .env.example to .env.local and fill in your Supabase/Postgres values
npm run dev
```

Runs on **http://localhost:3000**.

## Key Environment Variables
- `DATABASE_URL` — PostgreSQL / Supabase session pooler connection string
- `DATABASE_SSL` — `true` for Supabase
- `DATABASE_SSL_REJECT_UNAUTHORIZED` — `false` if required for local pooler TLS
- `NEXT_PUBLIC_SUPABASE_URL` — Supabase project URL
- `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` — Supabase publishable/anon key
- `ALLOWED_APP_HOSTS` — Comma-separated hostnames of all deployed frontend apps
- `SUPER_ADMIN_SIGNUP_CODE` — Optional invite code enabling instant Super Admin signup

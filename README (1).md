# Zaman Agency — Project Package

A premium, conversion-focused marketing-agency website + lead/CRM backend.

This package contains two things you can use **today**:

| What | Where | Status |
|------|-------|--------|
| Polished landing page (10 sections, Uzbek, dark/light, fully responsive) | `index.html` | ✅ Done — open in any browser |
| **CRM admin panel** (login, dashboard, charts, lead management) | `admin.html` | ✅ Done — open in any browser |
| Lead-capture + CRM **API** (Express + PostgreSQL + JWT) | `backend/` | ✅ Done — runnable |
| `robots.txt`, `sitemap.xml`, SEO meta, JSON-LD | root + in `index.html` | ✅ Done |
| Admin **content editing** (services/portfolio/FAQ/media CRUD) | placeholder tab in `admin.html` | ⛓️ Next build |
| **Theme builder** | — | ⛓️ Next build |
| React + Vite conversion of the pages | — | ⛓️ Optional |

> The landing page form already POSTs to `/api/leads`, and the admin panel reads
> the same API — so once the backend is deployed, all three halves connect with
> zero extra wiring. The admin panel also has a **demo mode** (sample data, no
> server needed) so you can explore the full interface immediately.

---

## 1. Run the landing page

It's a single self-contained file — no build step.

```bash
# just open it
open index.html           # macOS
# or serve it
npx serve .
```

Replace before launch: phone/email/address in the footer, the placeholder
client names & stats, and the Open Graph image URL.

---

## 1b. Open the admin / CRM panel

Open `admin.html` in any browser — no build step.

- Click **"Demo rejimida ko'rish"** (View in demo mode) to explore the full
  interface immediately with realistic sample leads — no server required.
- Or, once the backend is running, log in with the admin email/password you
  created. The panel then reads live data from `/api/leads`.

It includes a dashboard (stat cards + monthly/status/business-type charts), a
filterable lead table with inline status changes, and a detail drawer with notes
and delete. Set `API_BASE` at the top of the `<script>` in `admin.html` to your
backend URL when you deploy.

---

## 2. Run the backend

**Prerequisites:** Node 18+ and a PostgreSQL database
(free options: [Neon](https://neon.tech), [Supabase](https://supabase.com)).

```bash
cd backend
npm install
cp .env.example .env        # then edit .env (DATABASE_URL, JWT_SECRET)
npm run db:setup            # creates all tables
npm run dev                 # http://localhost:4000
```

Create your first admin (works only once, then it locks):

```bash
curl -X POST http://localhost:4000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"you@zaman.agency","password":"a-strong-password","full_name":"Admin"}'
```

You'll get back a JWT — use it as `Authorization: Bearer <token>` for all
protected routes.

---

## 3. Project structure

```
.
├── index.html              # landing page (complete)
├── admin.html              # CRM / admin panel (complete, with demo mode)
├── robots.txt
├── sitemap.xml
└── backend/
    ├── server.js           # Express app: helmet, cors, rate-limit, routes
    ├── package.json
    ├── .env.example
    ├── db/
    │   ├── schema.sql      # full PostgreSQL schema (CRM + content tables)
    │   └── pool.js         # pg connection pool
    ├── middleware/
    │   └── auth.js         # JWT verify + role gate
    └── routes/
        ├── auth.js         # admin register (bootstrap) + login
        └── leads.js        # public submit + CRM CRUD + notes + analytics
```

When you build the React frontend, the recommended layout is:

```
frontend/  (Vite)
└── src/
    ├── pages/        Landing.jsx, admin/Dashboard.jsx, admin/Leads.jsx, admin/Login.jsx
    ├── components/   sections/*  (Hero, Services, …), ui/*
    ├── lib/api.js    fetch wrapper that attaches the JWT
    └── router.jsx
```

---

## 4. API reference

Base URL: `http://localhost:4000`

### Public

| Method | Path | Body | Purpose |
|--------|------|------|---------|
| `POST` | `/api/leads` | `fullName, phone, company?, businessType?, budget?, message?` | Landing form submission (rate-limited 10/hr/IP) |
| `GET`  | `/api/health` | — | Health check |

### Auth

| Method | Path | Body |
|--------|------|------|
| `POST` | `/api/auth/register` | `email, password, full_name` — **first admin only** |
| `POST` | `/api/auth/login` | `email, password` → `{ token, user }` |

### CRM (require `Authorization: Bearer <token>`)

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/api/leads` | List + filter: `?status=&businessType=&budget=&from=&to=&q=` |
| `GET` | `/api/leads/:id` | One lead + its notes |
| `PATCH` | `/api/leads/:id` | Update status / fields / assignment |
| `DELETE` | `/api/leads/:id` | Delete a lead |
| `POST` | `/api/leads/:id/notes` | Add a note (`{ body }`) |
| `GET` | `/api/leads/analytics/summary` | Totals, conversion rate, monthly series, sources — powers the charts |

Lead statuses: `new · contacted · qualified · proposal_sent · won · lost`.

`analytics/summary` returns exactly the shape the dashboard charts need:

```json
{
  "total": 184,
  "new": 23,
  "conversionRate": 12.5,
  "byStatus": { "new": 23, "contacted": 40, "won": 23, ... },
  "monthly":  [ { "month": "2026-01", "n": 42 }, ... ],
  "bySource": [ { "source": "website", "n": 184 } ]
}
```

---

## 5. Security checklist (mapped to the spec)

| Requirement | How it's handled |
|-------------|------------------|
| JWT Authentication | `jsonwebtoken`, 7-day tokens, signed with `JWT_SECRET` |
| Protected admin routes | `requireAuth` middleware on every CRM route |
| Password storage | `bcryptjs`, 12 salt rounds — never stored in plaintext |
| Input validation | `express-validator` on all write endpoints |
| XSS protection | input `.escape()` on free-text fields + `helmet` headers |
| Rate limiting | global 300/15min, public form 10/hr/IP |
| SQL injection | parameterized queries everywhere (no string concat) |
| CORS | locked to `CORS_ORIGIN` allow-list |
| Register lockout | `/auth/register` disables itself after the first admin |

> **CSRF:** the API uses stateless `Authorization: Bearer` tokens (not cookies),
> so traditional CSRF doesn't apply. Keep the token in memory or `sessionStorage`,
> not in a non-HttpOnly cookie.

---

## 6. SEO & performance notes

Already in `index.html`: title/description/keywords, Open Graph + Twitter cards,
JSON-LD `Organization`, semantic landmarks, `prefers-reduced-motion`, lazy-friendly
single-file delivery. Plus `robots.txt` and `sitemap.xml` at the root.

To push Lighthouse to 95+ in production: serve over HTTPS with gzip/brotli,
add real `og:image` (1200×630) and a favicon set, self-host the Google Fonts or
keep the `preconnect` hints (already present), and set long cache headers on static assets.

---

## 7. Deployment

**Recommended (free-tier friendly):**

- **Database** → Neon or Supabase → copy the connection string into `DATABASE_URL`.
- **Backend** → Render or Railway → root `backend/`, build `npm install`,
  start `npm start`, add the env vars from `.env.example`. Run `db/schema.sql` once.
- **Frontend** → Vercel. For now you can deploy the static `index.html` directly.
  Set the form's `API_BASE` (top of the submit handler) to your backend URL,
  and add that URL to the backend's `CORS_ORIGIN`.

---

## 8. Suggested next build order

1. **Admin content editing** — CRUD screens (in `admin.html`'s "Kontent" tab,
   currently a placeholder) for services/portfolio/testimonials/FAQ + media
   upload, reading/writing the content tables already in `schema.sql`. This also
   needs matching API routes (the data model is ready; the endpoints aren't yet).
2. **Theme builder** — edits the `site_settings.theme` JSON; the frontend reads
   those tokens as CSS variables (both pages already use CSS variables, so this
   wires in cleanly).
3. **React/Vite conversion** of `index.html` + `admin.html` into the component
   structure above, if you want a single buildable codebase.

Tell me which one to build next and I'll generate the full code for it.

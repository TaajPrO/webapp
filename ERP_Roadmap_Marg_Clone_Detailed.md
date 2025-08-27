# ERP Website Roadmap — Marg-like (Detailed, Phase-wise)

> This document is a complete, step-by-step roadmap to build a web-based ERP inspired by Marg ERP. It starts from absolute basics (accounts, tools) and walks through Supabase schema, RLS, offline-first billing, keyboard-first UI, integrations, deployment, monitoring, and advanced topics. Use this as your master blueprint.

---

## Overview & Goals

**Primary goals:**
- Build a cloud-first web ERP accessible from any device (responsive + PWA).
- Keyboard-first billing experience (mouse not required).
- Offline-capable billing (local cache in browser using IndexedDB + background sync).
- Supabase as Auth + Postgres DB backend.
- Multi-business support (each business is a context/tenant for data).
- Full audit trail (activity logs) and role-based access control (RBAC).

**Audience:** Small/medium retailers, distributors, pharmacies, small manufacturers.

**Tech choices (recommended):**
- Frontend: **Next.js (React)** — SEO, routes, and Vercel friendliness.
- State & data: **React Query** for server sync; **Dexie.js** for IndexedDB local cache.
- Keyboard handling: lightweight custom key handlers or **mousetrap.js**.
- Backend: **Supabase** (Auth + Postgres + Realtime + Functions).
- Deploy: Frontend on **Vercel**, Supabase managed DB.
- Optional: `next-pwa` or Workbox for Service Worker support.

---

# Phase 1 — Foundations (Day 0: setup)

### 1. Accounts & Tools (what you need)
- Supabase account (https://app.supabase.com)
- GitHub account
- Vercel account (for deployment)
- Install **Node.js** (LTS). Test: `node -v` and `npm -v`.
- Install **VS Code** and recommended extensions: ESLint, Prettier, Tailwind CSS IntelliSense (if using Tailwind).
- Basic CLI: Git installed (optional but recommended).

**Commands** (Mac / Linux / Windows via terminal):
```bash
# check versions
node -v
npm -v
# install create-next-app if you want
npx create-next-app@latest my-erp
```

---

# Phase 2 — Supabase Project & Basic Auth (1–2 days)

### 2. Create Supabase project
1. Create new project in Supabase.
2. Enable **Authentication** providers: Email + Google (OAuth). You will add Google client ID/secret under Auth > Settings.
3. Keep your Supabase `URL` and `anon` key safe for frontend.

### 3. Basic tables
Create the following tables (SQL provided below). Use Supabase SQL editor or GUI.

**Core tables (first-pass)**:
- `profiles` — user profile details
- `businesses` — businesses created by users
- `business_members` — link users to businesses with roles
- `products` — product master for each business
- `warehouses` — warehouse/godown locations
- `stock_levels` — per product per warehouse
- `customers`, `suppliers`
- `invoices`, `invoice_items`
- `activity_logs` — audit trail

### 4. First SQL (create tables)

```sql
-- profiles
CREATE TABLE public.profiles (
  id uuid PRIMARY KEY DEFAULT auth.uid(),
  full_name text,
  phone text,
  created_at timestamptz DEFAULT now()
);

-- businesses
CREATE TABLE public.businesses (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  owner_id uuid REFERENCES public.profiles(id) ON DELETE SET NULL,
  name text NOT NULL,
  gstin text,
  address text,
  currency text DEFAULT 'INR',
  created_at timestamptz DEFAULT now()
);

-- business_members
CREATE TABLE public.business_members (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  business_id uuid REFERENCES public.businesses(id) ON DELETE CASCADE,
  user_id uuid REFERENCES public.profiles(id) ON DELETE CASCADE,
  role text NOT NULL DEFAULT 'staff', -- owner/manager/accountant/staff
  status text DEFAULT 'active',
  created_at timestamptz DEFAULT now()
);

-- products
CREATE TABLE public.products (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  business_id uuid REFERENCES public.businesses(id) ON DELETE CASCADE,
  sku text,
  name text NOT NULL,
  description text,
  hsn_code text,
  unit text,
  price numeric,
  gst_rate numeric,
  created_at timestamptz DEFAULT now()
);

-- warehouses
CREATE TABLE public.warehouses (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  business_id uuid REFERENCES public.businesses(id) ON DELETE CASCADE,
  name text,
  address text
);

-- stock_levels
CREATE TABLE public.stock_levels (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  business_id uuid REFERENCES public.businesses(id) ON DELETE CASCADE,
  product_id uuid REFERENCES public.products(id) ON DELETE CASCADE,
  warehouse_id uuid REFERENCES public.warehouses(id) ON DELETE CASCADE,
  quantity numeric DEFAULT 0,
  batch text,
  expiry_date date
);

-- customers
CREATE TABLE public.customers (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  business_id uuid REFERENCES public.businesses(id) ON DELETE CASCADE,
  name text,
  phone text,
  address text
);

-- invoices + invoice_items
CREATE TABLE public.invoices (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  business_id uuid REFERENCES public.businesses(id) ON DELETE CASCADE,
  customer_id uuid REFERENCES public.customers(id),
  invoice_number text,
  total_amount numeric,
  status text DEFAULT 'draft', -- draft/issued/paid/cancelled
  created_by uuid REFERENCES public.profiles(id),
  created_at timestamptz DEFAULT now()
);

CREATE TABLE public.invoice_items (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  invoice_id uuid REFERENCES public.invoices(id) ON DELETE CASCADE,
  product_id uuid REFERENCES public.products(id),
  quantity numeric,
  unit_price numeric,
  gst_rate numeric
);

-- activity_logs
CREATE TABLE public.activity_logs (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  business_id uuid REFERENCES public.businesses(id) ON DELETE CASCADE,
  user_id uuid REFERENCES public.profiles(id),
  action text,
  details jsonb,
  created_at timestamptz DEFAULT now()
);
```

> Note: Supabase projects usually come with `auth.users` table; `profiles.id` should match `auth.uid()` for easy joins.

---

# Phase 3 — Row Level Security (RLS) & Policies (1 day)

To ensure data isolation per business, enable RLS and add policies.

### 1. Basic principle
- A logged-in user should only read/write rows where they are a member of the business (in `business_members`). Use `auth.uid()`.

### 2. Example policy (products table)

```sql
-- enable RLS
ALTER TABLE public.products ENABLE ROW LEVEL SECURITY;

-- policy: allow select for users who are members of this business
CREATE POLICY "select_products_if_member" ON public.products
  FOR SELECT
  USING (
    exists (
      select 1 from public.business_members bm
      where bm.business_id = products.business_id
        and bm.user_id = (select id from public.profiles where id = auth.uid())
        and bm.status = 'active'
    )
  );

-- policy: allow insert for users who are members
CREATE POLICY "insert_products_if_member" ON public.products
  FOR INSERT
  WITH CHECK (
    exists (
      select 1 from public.business_members bm
      where bm.business_id = products.business_id
        and bm.user_id = (select id from public.profiles where id = auth.uid())
        and bm.role in ('owner','manager')
    )
  );
```

> Repeat similar patterns for invoices, stock_levels, customers, etc.

---

# Phase 4 — Frontend Bootstrapping (Next.js) (1–2 days)

### 1. Create project
```bash
npx create-next-app@latest marg-clone
cd marg-clone
npm install @supabase/supabase-js react-query dexie
# optional UI + styles
npm install tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

### 2. Set up Supabase client
Create `/lib/supabaseClient.js`:

```js
import { createClient } from '@supabase/supabase-js'

const supabaseUrl = process.env.NEXT_PUBLIC_SUPABASE_URL
const supabaseAnonKey = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY

export const supabase = createClient(supabaseUrl, supabaseAnonKey)
```

### 3. Auth pages (login/signup)
- Use `supabase.auth.signInWithOAuth({provider: 'google'})` for Google.
- Use `supabase.auth.signUp({email, password})` for email.

### 4. Protect pages
- Use server-side session checks (Next.js `getServerSideProps`) or client-side hooks to require login.

---

# Phase 5 — Profile & Business Flow (2 days)

### 1. On first login
- Check if `profiles` row exists for `auth.uid()`.
- If not → show Profile Setup screen to collect `full_name`, `phone`.
- Create profile row and return user to business creation screen.

### 2. Create Business
- Simple form: `name`, `address`, `gstin`, `currency`.
- Insert into `businesses` and add a `business_members` row with `role='owner'`.
- After create, set `currentBusinessId` in localStorage or user session.

### 3. Business switcher
- Header component shows active business; dropdown lists all businesses where `business_members.user_id = profile.id`.
- On switch, update `currentBusinessId` in client state + re-fetch data.

---

# Phase 6 — Inventory & Local Cache (3–5 days)

### 1. Products page
- CRUD UI for products.
- Use React Query to fetch `/products?business_id=...` and cache.

### 2. IndexedDB schema (Dexie)

```js
import Dexie from 'dexie'
const db = new Dexie('erp_local')

db.version(1).stores({
  products: 'id,business_id,name,sku',
  invoices: 'id,business_id,status,created_at',
  customers: 'id,business_id,name'
})

export default db
```

### 3. Sync on login
- On successful login & business select:
  - Fetch all `products` for that business (or only top N fields) and bulk `db.products.bulkPut(products)`.
  - Keep a `last_synced_at` timestamp per business.

### 4. Search performance
- Billing search box queries `db.products` (IndexedDB) with a fuzzy search or prefix search — returns instant results.
- Use an in-memory index (e.g., load list of product names/codes into Trie) for ultra-fast typeahead if dataset is small.

---

# Phase 7 — Billing Screen (Keyboard-first + Offline) (4–6 days)

### 1. UX design principles
- Single-screen fast workflow.
- Inputs accept barcode scan (barcode scanners act as keyboard input + Enter).
- Most actions accessible via function keys or combos (F2 = new bill, Ctrl+S = save/print).
- Visual focus ring on inputs for clear keyboard navigation.

### 2. Example React component (simplified)

```jsx
// pages/billing.js (simplified)
import { useEffect, useRef, useState } from 'react'
import db from '../lib/dexie'

export default function Billing() {
  const searchRef = useRef()
  const [query, setQuery] = useState('')
  const [results, setResults] = useState([])

  useEffect(() => {
    async function run() {
      if (!query) return setResults([])
      const items = await db.products.where('name').startsWithIgnoreCase(query).limit(20).toArray()
      setResults(items)
    }
    run()
  }, [query])

  useEffect(() => {
    function onKey(e) {
      if (e.key === 'F2') {
        e.preventDefault(); searchRef.current.focus()
      }
      if (e.ctrlKey && e.key === 's') {
        e.preventDefault(); // call save invoice
      }
    }
    window.addEventListener('keydown', onKey)
    return () => window.removeEventListener('keydown', onKey)
  }, [])

  return (
    <div>
      <input ref={searchRef} value={query} onChange={e => setQuery(e.target.value)} placeholder="Search product (or scan barcode)" />
      <ul>
        {results.map(r => <li key={r.id}>{r.name} — {r.sku}</li>)}
      </ul>
    </div>
  )
}
```

### 3. Save invoice flow (offline-first)
1. Build `invoice` object locally (items, totals, customer, created_by, status = 'pending').
2. Save to IndexedDB `db.invoices.put(invoice)`.
3. Try to POST to Supabase via RPC or REST:
   - If success → update `db.invoices` record to `status='synced'` and insert `invoice` + `invoice_items` server-side.
   - If offline or server error → keep as `pending` and schedule background sync.

### 4. Background sync
- Use `navigator.onLine` and `window.addEventListener('online', ...)` to trigger sync.
- Service Worker or background interval in app can attempt to sync every X seconds when online.

### 5. Conflict handling
- When syncing invoice, server should do: START TRANSACTION → check `stock_levels` for availability → if OK, deduct stock, insert invoice, insert invoice_items, commit → return success.
- If stock insufficient (because other synced invoices already consumed it), return an error and mark invoice `conflict` for manual review.

---

# Phase 8 — Activity Logs & Triggers (1 day)

### 1. Insert logs via DB triggers
Create a Postgres function and trigger to log critical actions (invoices, product changes):

```sql
CREATE OR REPLACE FUNCTION public.log_activity() RETURNS trigger AS $$
BEGIN
  INSERT INTO public.activity_logs (business_id, user_id, action, details)
  VALUES (
    COALESCE(NEW.business_id, OLD.business_id),
    current_setting('request.jwt.claims.user_id', true)::uuid,
    TG_OP || ' on ' || TG_TABLE_NAME,
    row_to_json(COALESCE(NEW, OLD))
  );
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_log_invoice
AFTER INSERT OR UPDATE OR DELETE ON public.invoices
FOR EACH ROW EXECUTE PROCEDURE public.log_activity();
```

> Note: `current_setting('request.jwt.claims.user_id', true)` can be set by Supabase Edge function or passed in via `auth` context so triggers know `user_id`.

### 2. Display on Dashboard
- Query `activity_logs` for the `business_id`, order by `created_at desc` and show a timeline.

---

# Phase 9 — Roles & Permissions (RBAC) (2 days)

### 1. Role design
- `owner` (full access)
- `manager` (inventory + billing + reports)
- `accountant` (accounting, reports)
- `staff` (billing only)

### 2. Implementation
- Use `business_members.role` to gate UI routes and API calls.
- Add RLS `WITH CHECK` policies to restrict writes to certain roles.

Example: allow insert invoice for staff/manager/owner only:

```sql
CREATE POLICY "insert_invoices_if_member" ON public.invoices
FOR INSERT
WITH CHECK (
  exists (
    select 1 from public.business_members bm
    where bm.business_id = invoices.business_id
      and bm.user_id = (select id from public.profiles where id = auth.uid())
      and bm.role in ('owner','manager','staff')
  )
);
```

---

# Phase 10 — Integrations (payments, GST/e-invoice, SMS/WhatsApp) (3–7 days depending on complexity)

### 1. Payments
- Integrate **Razorpay** (India) or **Stripe** (global) for receiving online payments.
- Add `payments` table referencing `invoices`.

### 2. GST / E-Invoice (India-specific)
- E-Invoice requires API calls (IRP) and JWT tokens. This is country & time-sensitive — implement server-side RPC/Edge functions to handle it.

### 3. SMS & WhatsApp
- Use Twilio or local SMS provider for SMS.
- For WhatsApp, consider **WhatsApp Business API** or third-party providers (e.g., Twilio Conversations or Gupshup) to send invoice links.

**Security tip:** Do integration calls from server-side (Supabase Edge functions or your own microservice) to keep secrets off the client.

---

# Phase 11 — PWA & Offline polish (2–4 days)

### 1. Add PWA
- Add manifest.json and basic Service Worker using `next-pwa` or Workbox.
- Cache static assets and optionally API responses (careful with dynamic data).

### 2. Sync indicators
- On billing screen, show network status and `pending invoices` count.
- Provide manual "Retry Sync" button and automatic background retry.

---

# Phase 12 — Testing, QA & Data Migration (2–5 days)

### 1. Testing plan
- Unit tests for core functions (stock deduction, invoice total calculation).
- Integration tests for offline sync scenarios (simulate offline + concurrent billing).
- E2E tests for key flows (signup → create business → billing → sync) using Playwright.

### 2. Data migration
- If migrating from Excel/Tally/Marg exports: build CSV import tools (products, customers, opening stock).
- Validate data before final import.

---

# Phase 13 — Deployment & CI/CD (1–2 days)

### 1. Frontend
- Deploy Next.js app to Vercel (connect GitHub repo to Vercel). Set environment variables for Supabase keys.

### 2. Supabase
- Supabase is hosted; configure backups and alerts in Supabase project settings.

### 3. CI
- GitHub Actions to run tests, lint, and deploy.

---

# Phase 14 — Security, Monitoring & Scaling (ongoing)

### 1. Security
- HTTPS everywhere (Vercel/Supabase default).
- Encrypt sensitive fields if needed.
- Regular audits & dependency updates.

### 2. Monitoring
- Use Sentry for frontend errors.
- Use Supabase logs + Postgres monitoring for slow queries.
- Set up alerts for failed background syncs and high queue of pending invoices.

### 3. Scaling
- Use pagination and server-side filters for lists.
- For heavy workloads: separate read replicas, caching layer or Redis for ephemeral locks.

---

# Phase 15 — Advanced Topics & Enhancements (future)

- **AI Forecasting:** Sales forecasting using historical data.
- **Automated Purchase Suggestions:** Reorder levels auto-generated.
- **Multi-currency & multi-country accounting rules.**
- **Plugin system** so businesses can add optional modules.
- **Mobile native apps** using Capacitor or React Native (use PWA as interim solution).

---

# Appendices

## A. Sample Supabase trigger to capture `user_id` in requests
Supabase passes JWT claims; to make them available to Postgres functions, you may set `request.jwt.claims.user_id` in Edge function context or via `set_config` before calling.

Example (edge/edge-function style):
```js
// when calling a Postgres function from server-side, set the user id
await supabase.rpc('my_function', {}, { headers: { 'x-user-id': userId } })
```

In Postgres, you can read a header into a setting and use in trigger. Consult Supabase docs for exact patterns.

## B. Helpful libraries & resources
- Supabase docs (auth, RLS, functions)
- Dexie.js (IndexedDB helper)
- React Query (synchronization)
- TailwindCSS (fast UI)
- next-pwa (PWA in Next.js)

---

# Ready-made Checklist (copy-paste)

1. Create Supabase project & enable Email+Google Auth
2. Create DB tables (run SQL)
3. Add RLS policies for each table
4. Bootstrap Next.js app and connect supabase
5. Implement auth + profile setup
6. Implement business creation + business switcher
7. Implement products CRUD + IndexedDB sync
8. Implement billing screen (keyboard-first)
9. Implement offline invoice storage & sync
10. Implement activity logs via triggers
11. Implement roles & RLS policies
12. Integrate payments, SMS, e-invoice (if needed)
13. PWA & service worker
14. Testing & data import tools
15. Deploy to Vercel & monitor

---

# Final notes
- Build the product iteratively. Start with a small MVP: Auth → Create Business → Products → Billing (online). Then add offline sync and team features.
- Keep UI simple and test keyboard flows early: keyboard-first UX is much easier to fix at the start than later.
- When you’re ready I can generate the **exact SQL**, the React components, the Dexie sync code, and sample triggers — phase by phase. Tell me which phase you want to start and I will give you a step-by-step implementation guide with full code snippets.

---

*End of document.*

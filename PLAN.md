# FisCopilot — AI-Optimized Implementation & Deployment Guide

---

## 1. 🧠 TECH STACK & ARCHITECTURE ALIGNMENT

### Confirmed Stack (from README)

| Layer | Technology | Justification |
|-------|-----------|---------------|
| **Frontend** | Next.js 14 (App Router), React 18, TypeScript 5, Tailwind CSS 3.4, shadcn/ui, Framer Motion, Recharts | README-specified. App Router enables RSC for dashboard performance. |
| **Backend/DB** | Supabase (PostgreSQL 15, Auth, RLS, Storage, Edge Functions) | README-specified. Eliminates custom backend for MVP. |
| **AI** | OpenAI API (GPT-4o-mini for cost, GPT-4o for complex tasks) | README-specified. Vercel AI SDK for streaming. |
| **Payments** | Mercado Pago (primary), Asaas (secondary) | Most Brazilian SMB-friendly. Deep Pix integration. |
| **Messaging** | WhatsApp deep links (MVP), WhatsApp Business API (V2) | README-specified phasing. |
| **File Storage** | Supabase Storage (S3-compatible) | README-specified. Free tier generous. |
| **Analytics** | PostHog (self-serve, LGPD-friendly) | README-specified. Event-based, no cookie banners needed. |
| **Deployment** | Vercel (frontend), Supabase Cloud (backend) | README-specified. Zero-config CI/CD. |
| **Email** | Resend (transactional) | Modern, cheap, good DX with React Email. |
| **i18n** | pt-BR primary, structure for en later | Brazilian market focus. |

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client (Vercel Edge)"
        A[Next.js App Router] --> B[React Server Components]
        A --> C[Client Components + shadcn/ui]
    end

    subgraph "Supabase Cloud"
        D[PostgreSQL + RLS]
        E[Supabase Auth]
        F[Supabase Storage]
        G[Edge Functions - Deno]
        H[Realtime Subscriptions]
    end

    subgraph "External Services"
        I[OpenAI API]
        J[Mercado Pago / Asaas]
        K[WhatsApp Deep Links]
        L[PostHog]
        M[Resend]
    end

    A -->|Auth| E
    A -->|CRUD + RLS| D
    A -->|File Upload| F
    A -->|AI Calls| G
    G -->|LLM| I
    G -->|Payment Events| J
    A -->|Analytics| L
    G -->|Emails| M
    C -->|wa.me links| K
    D -->|Triggers| G
```

### Required Services & Accounts

| Service | Purpose | Free Tier? |
|---------|---------|------------|
| Supabase | DB, Auth, Storage, Edge Functions | Yes (500MB DB, 1GB storage) |
| Vercel | Frontend hosting, Edge middleware | Yes (hobby) |
| OpenAI | AI features | No ($5 min credit) |
| Mercado Pago | Pix QR/payment links (V2) | Yes (pay-per-transaction) |
| PostHog | Product analytics | Yes (1M events/mo) |
| Resend | Transactional email | Yes (100 emails/day) |
| GitHub | Source control, CI/CD | Yes |

### Assumptions & Gaps Called Out

| Gap | Default Assumed | Action Required |
|-----|----------------|-----------------|
| Multi-tenancy model | Row-Level Security per `business_id` | Confirm no need for schema-per-tenant |
| Rate limiting | Vercel Edge Middleware + Supabase pg rate limits | May need Upstash Redis at scale |
| AI token budget | $0.50/user/month cap with GPT-4o-mini | Confirm acceptable cost ceiling |
| File size limits | 10MB per upload, 1GB per business | Confirm with target user behavior |
| Locale | pt-BR only for MVP | Confirm no English needed for V1 |
| Mobile app | Responsive PWA only for MVP | Confirm no React Native needed |

---

## 2. 🗺️ PHASED IMPLEMENTATION PLAN

### Phase 1: Project Scaffold & Dev Environment (1 session)
Set up monorepo, tooling, CI, Supabase project, and design system foundation.

### Phase 2: Database Schema & Supabase Configuration (1 session)
All tables, RLS policies, storage buckets, and seed data.

### Phase 3: Auth, Business Profile & Multi-Tenancy (1 session)
Sign-up, login, business onboarding, role system, RLS enforcement.

### Phase 4: Core CRM & Order Pipeline (2 sessions)
Customer CRUD, order pipeline (kanban), search, filters, tags.

### Phase 5: Pix Tracker, WhatsApp Templates & Reminders (2 sessions)
Payment tracking, proof upload, message templates, task/reminder system, dashboard.

### Phase 6: Fiscal Copilot Lite & Profit Copilot Lite (2 sessions)
Document vault, accountant export, expense tracker, margin calculator, AI explainer.

### Phase 7: Social Media Tracker, AI Features & Polish (2 sessions)
Content calendar, lead source tracking, AI message generation, note parser, onboarding, landing page.

### Phase 8: Testing, Security, Deployment & Launch (1-2 sessions)
E2E tests, LGPD compliance, security audit, production deploy, monitoring.

---

## 3. 🛠️ STEP-BY-STEP AI PROMPTS (PER PHASE)

---

### PHASE 1: Project Scaffold & Dev Environment

#### Step 1.1 — Initialize Next.js Project

- 🎯 **Goal:** Create Next.js 14 project with App Router, TypeScript strict mode, Tailwind CSS, and ESLint.
- 💻 **Exact AI Prompt:**

  ```
  Create a new Next.js 14 project using App Router with TypeScript strict mode enabled. Configure:
  - Tailwind CSS 3.4 with the default config
  - ESLint with next/core-web-vitals and @typescript-eslint
  - Prettier with tailwind plugin
  - Path alias "@/" pointing to "src/"
  - src/ directory structure with: app/, components/, lib/, hooks/, types/, styles/
  - A .env.local.example file with placeholders for NEXT_PUBLIC_SUPABASE_URL, NEXT_PUBLIC_SUPABASE_ANON_KEY, SUPABASE_SERVICE_ROLE_KEY, OPENAI_API_KEY
  - tsconfig.json with strict: true, noUncheckedIndexedAccess: true
  Do NOT add any pages or components yet.
  ```

- 📁 **Expected File Changes:**

  ```
  fiscopilot/
  ├── src/app/layout.tsx
  ├── src/app/page.tsx
  ├── src/lib/
  ├── src/components/
  ├── src/hooks/
  ├── src/types/
  ├── tailwind.config.ts
  ├── tsconfig.json
  ├── .eslintrc.json
  ├── .prettierrc
  ├── .env.local.example
  └── package.json
  ```

- 📦 **Dependencies/Commands:**

  ```bash
  npx create-next-app@latest fiscopilot --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"
  cd fiscopilot
  npm install -D prettier prettier-plugin-tailwindcss @typescript-eslint/eslint-plugin
  ```

- ✅ **Validation:** `npm run build` passes. `npm run lint` passes. TypeScript strict mode catches type errors.
- ⚠️ **Pitfalls:**
  - AI may use Pages Router instead of App Router. Verify `src/app/` exists, not `src/pages/`.
  - AI may install Tailwind v4 (alpha). Pin to `tailwindcss@^3.4`.

#### Step 1.2 — Install & Configure shadcn/ui

- 🎯 **Goal:** Set up shadcn/ui component library with consistent theme variables for Brazilian market (warm, professional).
- 💻 **Exact AI Prompt:**

  ```
  Initialize shadcn/ui in this Next.js project with the following config:
  - Style: "default"
  - Base color: "slate"
  - CSS variables: yes
  - Path aliases already configured as "@/"
  
  Then install these components: button, card, input, label, select, badge, dialog, dropdown-menu, table, tabs, toast, separator, avatar, command, popover, calendar, sheet, skeleton, form, textarea
  
  Configure the theme in globals.css with a professional color palette suitable for a Brazilian business SaaS (blues and greens, warm accents). Keep dark mode support.
  ```

- 📁 **Expected:** `components/ui/` populated, `globals.css` updated, `components.json` created.
- 📦 **Commands:**

  ```bash
  npx shadcn-ui@latest init
  npx shadcn-ui@latest add button card input label select badge dialog dropdown-menu table tabs toast separator avatar command popover calendar sheet skeleton form textarea
  ```

- ✅ **Validation:** Import a Button component in `page.tsx`, run `npm run dev`, verify it renders.
- ⚠️ **Pitfalls:**
  - AI may forget to add `cn()` utility in `lib/utils.ts`. Verify it exists.
  - If using React 19 (Next.js 15), some shadcn components may have peer dep warnings. Stay on Next.js 14.

#### Step 1.3 — Supabase Client Setup

- 🎯 **Goal:** Configure Supabase client for both server and client components with type safety.
- 💻 **Exact AI Prompt:**

  ```
  Set up Supabase client configuration for a Next.js 14 App Router project:
  
  1. Install @supabase/supabase-js and @supabase/ssr
  2. Create src/lib/supabase/client.ts - browser client using createBrowserClient
  3. Create src/lib/supabase/server.ts - server client using createServerClient with cookies
  4. Create src/lib/supabase/middleware.ts - middleware client for auth session refresh
  5. Create src/middleware.ts - Next.js middleware that refreshes Supabase auth session on every request
  6. Create src/types/database.ts - placeholder for generated types (export empty Database type for now)
  
  Use the @supabase/ssr package patterns. Read env vars from NEXT_PUBLIC_SUPABASE_URL and NEXT_PUBLIC_SUPABASE_ANON_KEY.
  Do NOT create any auth pages yet.
  ```

- 📁 **Expected:**

  ```
  src/lib/supabase/client.ts
  src/lib/supabase/server.ts
  src/lib/supabase/middleware.ts
  src/middleware.ts
  src/types/database.ts
  ```

- 📦 **Commands:**

  ```bash
  npm install @supabase/supabase-js @supabase/ssr
  ```

- ✅ **Validation:** `npm run build` passes. No runtime errors when accessing Supabase URL from env.
- ⚠️ **Pitfalls:**
  - AI may use deprecated `@supabase/auth-helpers-nextjs`. Ensure it uses `@supabase/ssr` instead.
  - AI may forget cookie handling in server client. Verify `cookies()` from `next/headers` is used.

#### Step 1.4 — Project Utilities & Constants

- 🎯 **Goal:** Set up shared constants, types, and utility functions for the Brazilian context.
- 💻 **Exact AI Prompt:**

  ```
  Create the following utility files for a Brazilian SaaS product called FisCopilot:
  
  1. src/lib/constants.ts:
     - ORDER_STATUSES array with value/label pairs in Portuguese (new_lead, quote_sent, waiting_response, waiting_pix, paid, in_progress, completed, canceled, lost)
     - PAYMENT_STATUSES array (not_requested, payment_requested, waiting_pix, paid, partially_paid, overdue, canceled) with Portuguese labels
     - CUSTOMER_TAGS array: ['Novo lead', 'Cliente recorrente', 'VIP', 'Aguardando resposta', 'Aguardando Pix', 'Inadimplente', 'Perdido']
     - EXPENSE_CATEGORIES array with value/label pairs
     - DOCUMENT_CATEGORIES array
     - SOCIAL_POST_STATUSES array
     - LEAD_SOURCES array
     - MESSAGE_TEMPLATE_TYPES array
  
  2. src/lib/format.ts:
     - formatCurrency(value: number): string — formats as BRL (R$ 1.234,56)
     - formatPhone(phone: string): string — formats Brazilian phone
     - formatCPF(cpf: string): string
     - formatCNPJ(cnpj: string): string
     - formatDate(date: string): string — dd/MM/yyyy format
     - formatWhatsAppLink(phone: string, message?: string): string — wa.me link
  
  3. src/lib/validators.ts:
     - Using zod, create validation schemas for: customerSchema, orderSchema, paymentSchema, expenseSchema, fiscalDocumentSchema, socialPostSchema, taskSchema
     - All required fields from the data model in the README
  
  All labels should be in Portuguese (pt-BR).
  ```

- 📁 **Expected:**

  ```
  src/lib/constants.ts
  src/lib/format.ts
  src/lib/validators.ts
  ```

- 📦 **Commands:**

  ```bash
  npm install zod date-fns
  ```

- ✅ **Validation:** `npm run build` passes. Import formatCurrency and verify `formatCurrency(1234.5)` returns `"R$ 1.234,50"`.
- ⚠️ **Pitfalls:**
  - AI may use `Intl.NumberFormat` with `en-US` locale. Verify `pt-BR` is used.
  - AI may forget that Brazilian phones have 11 digits (with area code). Validate phone regex.

---

### PHASE 2: Database Schema & Supabase Configuration

#### Step 2.1 — Create Supabase Project & Database Schema

- 🎯 **Goal:** Create all MVP tables with proper types, constraints, indexes, and relationships.
- 💻 **Exact AI Prompt:**

  ```
  Create a Supabase SQL migration file (supabase/migrations/001_initial_schema.sql) for FisCopilot MVP with the following tables. Use UUID primary keys with gen_random_uuid(), timestamptz for dates, and proper foreign keys with ON DELETE CASCADE where appropriate.
  
  Tables:
  1. businesses (id, name, segment, cnpj, pix_key, owner_id references auth.users, created_at, updated_at)
  2. profiles (id references auth.users, business_id references businesses, name, email, phone, role enum('owner','manager','attendant','accountant'), avatar_url, created_at, updated_at)
  3. customers (id, business_id, name, phone NOT NULL, email, cpf_cnpj, address, tags text[], notes, last_interaction_at, created_at, updated_at)
  4. orders (id, business_id, customer_id, title, description, price numeric(10,2), estimated_cost numeric(10,2), status enum, payment_status enum, source_channel, due_date, created_at, updated_at)
  5. payments (id, business_id, order_id, customer_id, amount numeric(10,2), method enum('pix','cash','card','boleto','other'), status enum('pending','paid','partial','overdue','canceled'), proof_url, paid_at, created_at)
  6. fiscal_documents (id, business_id, customer_id nullable, order_id nullable, file_url, file_name, file_type enum('xml','pdf','image','other'), category enum, month_reference varchar(7), notes, created_at)
  7. expenses (id, business_id, title, amount numeric(10,2), category enum, is_fixed boolean default false, due_date, paid_at, created_at, updated_at)
  8. social_posts (id, business_id, platform enum, title, content, status enum, campaign_id nullable, posted_at, views int, likes int, comments int, shares int, saves int, leads_generated int, sales_generated int, revenue_generated numeric(10,2), created_at, updated_at)
  9. tasks (id, business_id, customer_id nullable, order_id nullable, title, type enum('follow_up','payment','appointment','fiscal','marketing','other'), due_date date, status enum('pending','done','overdue','canceled'), created_at, updated_at)
  10. message_templates (id, business_id, title, content, type enum, variables text[], tone varchar, is_default boolean, created_at)
  
  Add indexes on: business_id (all tables), customer_id (orders, payments), status fields, due_date fields.
  Add updated_at trigger function that auto-updates on row change.
  Use CREATE TYPE for all enums.
  ```

- 📁 **Expected:** `supabase/migrations/001_initial_schema.sql`
- 📦 **Commands:**

  ```bash
  npm install -D supabase
  npx supabase init
  npx supabase db push  # or apply via Supabase dashboard SQL editor
  ```

- ✅ **Validation:** Run migration in Supabase Dashboard SQL editor. All tables visible in Table Editor. No errors.
- ⚠️ **Pitfalls:**
  - AI may use `serial` instead of `uuid`. Ensure `gen_random_uuid()` for all PKs.
  - AI may forget the `updated_at` trigger. Verify trigger function exists and is attached to all tables with `updated_at`.

#### Step 2.2 — Row Level Security Policies

- 🎯 **Goal:** Implement multi-tenant RLS so users can only access their own business data.
- 💻 **Exact AI Prompt:**

  ```
  Create a Supabase SQL migration (supabase/migrations/002_rls_policies.sql) that:
  
  1. Enables RLS on ALL tables (businesses, profiles, customers, orders, payments, fiscal_documents, expenses, social_posts, tasks, message_templates)
  
  2. Creates a helper function get_user_business_id() that returns the business_id for the current auth.uid() by looking up the profiles table
  
  3. For each table (except businesses and profiles), create policies:
     - SELECT: user can read rows where business_id = get_user_business_id()
     - INSERT: user can insert rows where business_id = get_user_business_id()
     - UPDATE: user can update rows where business_id = get_user_business_id()
     - DELETE: user can delete rows where business_id = get_user_business_id()
  
  4. For businesses table:
     - SELECT: user can read the business they belong to
     - UPDATE: only owner role can update
  
  5. For profiles table:
     - SELECT: user can read profiles in their business
     - UPDATE: user can update their own profile
     - INSERT: handled by trigger on auth.users creation
  
  6. Create a trigger function handle_new_user() that creates a profile row when a new user signs up (with role 'owner' and creates a new business)
  
  Use security definer on helper functions. Test that an unauthenticated user gets zero rows.
  ```

- 📁 **Expected:** `supabase/migrations/002_rls_policies.sql`
- ✅ **Validation:** In Supabase Dashboard, go to Authentication > test user, verify they can only see their own business data via the API.
- ⚠️ **Pitfalls:**
  - AI may create policies that reference `auth.uid()` directly instead of using the helper function, causing N+1 queries. Use `get_user_business_id()` cached in a session variable.
  - AI may forget `SECURITY DEFINER` on the helper function, causing infinite recursion with RLS.

#### Step 2.3 — Storage Buckets & Policies

- 🎯 **Goal:** Create storage buckets for payment proofs and fiscal documents with RLS.
- 💻 **Exact AI Prompt:**

  ```
  Create a Supabase SQL migration (supabase/migrations/003_storage.sql) that:
  
  1. Creates storage buckets:
     - 'payment-proofs' (private, 10MB max file size, allowed: image/jpeg, image/png, image/webp, application/pdf)
     - 'fiscal-documents' (private, 10MB max, allowed: image/jpeg, image/png, application/pdf, text/xml, application/xml)
     - 'avatars' (public, 2MB max, allowed: image/jpeg, image/png, image/webp)
  
  2. Storage policies for payment-proofs and fiscal-documents:
     - Users can upload to their business folder: {business_id}/{filename}
     - Users can read files in their business folder
     - Users can delete files in their business folder
     - Path structure enforced: first folder segment must match user's business_id
  
  3. Storage policy for avatars:
     - Anyone can read
     - Users can upload/update their own avatar: {user_id}/{filename}
  
  Use the pattern: storage.objects policies with bucket_id filter and (storage.foldername(name))[1] = business_id check.
  ```

- 📁 **Expected:** `supabase/migrations/003_storage.sql`
- ✅ **Validation:** Upload a test file via Supabase Dashboard Storage section. Verify RLS blocks cross-tenant access.
- ⚠️ **Pitfalls:**
  - AI may use `storage.filename()` instead of `storage.foldername()` for path checks.
  - Bucket creation via SQL may not work in all Supabase versions — may need to create via Dashboard UI.

#### Step 2.4 — Generate TypeScript Types

- 🎯 **Goal:** Generate typed database client from Supabase schema.
- 💻 **Exact AI Prompt:**

  ```
  Set up automatic Supabase type generation:
  
  1. Add a script to package.json: "db:types": "npx supabase gen types typescript --project-id YOUR_PROJECT_ID > src/types/database.ts"
  
  2. Create src/lib/supabase/typed-client.ts that:
     - Imports the Database type from src/types/database.ts
     - Re-exports createClient with Database generic applied
     - Exports helper types: Tables<T>, Inserts<T>, Updates<T> using Supabase helper types
  
  3. Create src/types/index.ts that re-exports all types and creates convenient aliases:
     - Customer = Tables<'customers'>
     - Order = Tables<'orders'>
     - Payment = Tables<'payments'>
     - etc.
  
  Show the placeholder database.ts structure matching the schema we defined.
  ```

- 📁 **Expected:**

  ```
  src/types/database.ts (generated)
  src/types/index.ts
  src/lib/supabase/typed-client.ts
  package.json (updated script)
  ```

- 📦 **Commands:**

  ```bash
  npx supabase login
  npx supabase gen types typescript --project-id <project-id> > src/types/database.ts
  ```

- ✅ **Validation:** `npm run build` passes with full type safety. Hovering over a query shows typed columns.
- ⚠️ **Pitfalls:**
  - AI may hardcode the project ID. Use env var or .env file for the gen command.
  - Generated types may show `Json` for arrays. May need to manually type `tags` as `string[]`.

#### Step 2.5 — Seed Data

- 🎯 **Goal:** Create seed script with sample Brazilian business data for development.
- 💻 **Exact AI Prompt:**

  ```
  Create supabase/seed.sql with realistic Brazilian sample data:
  
  1. A business: "Studio Bella" (beauty salon in São Paulo)
  2. 8 customers with Brazilian names, phone numbers (11 digits), varied tags
  3. 10 orders across different statuses (new_lead through completed)
  4. 5 payments (mix of paid, pending, overdue)
  5. 3 expenses (rent, supplies, software)
  6. 4 tasks (follow_up, payment reminders, appointment)
  7. 5 message templates (payment reminder, appointment confirmation, follow-up, thank-you, quote)
  8. 3 social posts (one posted with metrics, one scheduled, one idea)
  
  Use realistic Brazilian Portuguese content. Phone numbers should be São Paulo format (11 9XXXX-XXXX). CPFs should be formatted. Prices in BRL realistic for beauty services (R$80-R$500).
  
  NOTE: Do not insert into auth.users. The seed assumes a test user already exists.
  Use a hardcoded business_id UUID that can be referenced by the test user's profile.
  ```

- 📁 **Expected:** `supabase/seed.sql`
- ✅ **Validation:** Run seed in SQL editor. Verify data appears in Table Editor.
- ⚠️ **Pitfalls:**
  - AI may generate invalid CPFs. Use known test CPF formats (e.g., 123.456.789-09).
  - AI may forget to match the `business_id` FK across all seed records.

---

### PHASE 3: Auth, Business Profile & Multi-Tenancy

#### Step 3.1 — Authentication Pages

- 🎯 **Goal:** Build sign-up, login, password reset pages with Supabase Auth.
- 💻 **Exact AI Prompt:**

  ```
  Create authentication pages for FisCopilot using Next.js 14 App Router and Supabase Auth:
  
  1. src/app/(auth)/layout.tsx - centered layout with FisCopilot logo, no sidebar
  2. src/app/(auth)/login/page.tsx - email/password login form using shadcn/ui Form, Input, Button. Include "Esqueceu a senha?" link and "Criar conta" link.
  3. src/app/(auth)/signup/page.tsx - sign-up form with name, email, password, confirm password. After signup, show "Verifique seu email" message.
  4. src/app/(auth)/forgot-password/page.tsx - email input to trigger password reset
  5. src/app/(auth)/reset-password/page.tsx - new password form (handles the reset callback)
  6. src/app/auth/callback/route.ts - handles Supabase auth callback (code exchange)
  7. src/app/auth/confirm/route.ts - handles email confirmation redirect
  
  Use React Hook Form + zod for validation. All labels and messages in Portuguese (pt-BR).
  Error messages: "Email ou senha inválidos", "Este email já está cadastrado", etc.
  After successful login, redirect to /dashboard.
  After successful signup, redirect to /onboarding.
  
  Use the Supabase client from src/lib/supabase/client.ts for client-side auth and src/lib/supabase/server.ts for server-side checks.
  ```

- 📁 **Expected:**

  ```
  src/app/(auth)/layout.tsx
  src/app/(auth)/login/page.tsx
  src/app/(auth)/signup/page.tsx
  src/app/(auth)/forgot-password/page.tsx
  src/app/(auth)/reset-password/page.tsx
  src/app/auth/callback/route.ts
  src/app/auth/confirm/route.ts
  ```

- 📦 **Commands:**

  ```bash
  npm install react-hook-form @hookform/resolvers
  ```

- ✅ **Validation:** Sign up with test email. Receive confirmation email. Login redirects to `/dashboard`. Unauthenticated access to `/dashboard` redirects to `/login`.
- ⚠️ **Pitfalls:**
  - AI may use `supabase.auth.signUp()` without handling the email confirmation flow. Verify `emailRedirectTo` is set.
  - AI may forget the auth callback route, causing infinite redirect loops after email confirmation.

#### Step 3.2 — Business Onboarding Flow

- 🎯 **Goal:** After first signup, collect business info and create the business + profile records.
- 💻 **Exact AI Prompt:**

  ```
  Create an onboarding flow at src/app/(auth)/onboarding/page.tsx:
  
  Multi-step form (3 steps) using shadcn/ui components:
  
  Step 1 - "Sobre seu negócio":
  - Business name (required)
  - Segment (select from: Salão de beleza, Clínica estética, Consultório, Profissional autônomo, Loja/E-commerce, Serviços gerais, Outro)
  - CNPJ (optional, masked input)
  
  Step 2 - "Pagamento":
  - Pix key (optional)
  - Pix key type (CPF, CNPJ, Email, Telefone, Chave aleatória)
  
  Step 3 - "Tudo pronto!":
  - Summary of entered info
  - "Começar a usar" button
  
  On submit:
  1. Create business record in Supabase
  2. Update the user's profile with business_id and role='owner'
  3. Redirect to /dashboard
  
  Use server action or API route for the database writes.
  Include a progress indicator (Step 1 of 3).
  All text in Portuguese.
  ```

- 📁 **Expected:**

  ```
  src/app/(auth)/onboarding/page.tsx
  src/app/actions/onboarding.ts (server action)
  ```

- ✅ **Validation:** Complete onboarding. Verify business and profile records in Supabase Dashboard.
- ⚠️ **Pitfalls:**
  - AI may not handle the race condition between signup trigger (creates profile) and onboarding (updates profile). Use upsert or check if profile exists.
  - CNPJ mask must follow XX.XXX.XXX/XXXX-XX format.

#### Step 3.3 — Protected Layout & Navigation

- 🎯 **Goal:** Create the authenticated app shell with sidebar navigation matching the MVP navigation structure.
- 💻 **Exact AI Prompt:**

  ```
  Create the authenticated app layout for FisCopilot:
  
  1. src/app/(dashboard)/layout.tsx:
     - Server component that checks auth session (redirect to /login if not authenticated)
     - Fetches user profile and business data
     - Renders sidebar + main content area
     - Responsive: sidebar collapses to sheet on mobile
  
  2. src/components/layout/sidebar.tsx:
     Navigation items (use lucide-react icons):
     - Dashboard (LayoutDashboard)
     - Clientes (Users)
     - Pedidos (ClipboardList)
     - Pix (Wallet)
     - Mensagens (MessageSquare)
     - Tarefas (CheckSquare)
     - Fiscal (FileText)
     - Lucro (TrendingUp)
     - Social Media (Instagram)
     - Relatórios (BarChart3)
     - Configurações (Settings)
     
     Show active state based on current pathname.
     Bottom: user avatar, name, business name, logout button.
  
  3. src/components/layout/header.tsx:
     - Mobile menu trigger (hamburger)
     - Page title (dynamic based on route)
     - Quick actions: search (Cmd+K), notifications bell
  
  4. src/app/(dashboard)/dashboard/page.tsx:
     - Placeholder "Dashboard" heading for now
  
  Use shadcn/ui Sheet for mobile sidebar. Use next/navigation for active states.
  All labels in Portuguese.
  ```

- 📁 **Expected:**

  ```
  src/app/(dashboard)/layout.tsx
  src/app/(dashboard)/dashboard/page.tsx
  src/components/layout/sidebar.tsx
  src/components/layout/header.tsx
  src/components/layout/mobile-nav.tsx
  ```

- 📦 **Commands:**

  ```bash
  npm install lucide-react
  ```

- ✅ **Validation:** Login and see sidebar with all navigation items. Responsive on mobile. Logout works.
- ⚠️ **Pitfalls:**
  - AI may do client-side auth check (flash of content). Ensure server-side check in layout.tsx.
  - AI may forget to pass business context to child routes. Use React context or fetch in layout.

#### Step 3.4 — Middleware Auth Guard

- 🎯 **Goal:** Protect all `/dashboard/*` routes at the middleware level and handle redirects.
- 💻 **Exact AI Prompt:**

  ```
  Update src/middleware.ts to:
  
  1. Refresh the Supabase session on every request (already done in Phase 1)
  2. Add route protection logic:
     - Public routes: /, /login, /signup, /forgot-password, /reset-password, /auth/callback, /auth/confirm
     - Protected routes: everything under /(dashboard)/*
     - If user is authenticated and visits /login or /signup, redirect to /dashboard
     - If user is NOT authenticated and visits a protected route, redirect to /login
     - If user is authenticated but has no business_id in profile, redirect to /onboarding
  
  3. Set the matcher config to exclude static files, images, and api routes that don't need auth
  
  Export the config with matcher: ['/((?!_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp)$).*)']
  ```

- 📁 **Expected:** `src/middleware.ts` (updated)
- ✅ **Validation:** Visit `/dashboard` while logged out → redirected to `/login`. Visit `/login` while logged in → redirected to `/dashboard`.
- ⚠️ **Pitfalls:**
  - AI may query the profile table in middleware (expensive). Cache business_id in session metadata or JWT custom claims instead.
  - Middleware runs on Edge runtime — cannot use Node.js APIs. Verify compatibility.

---

### PHASE 4: Core CRM & Order Pipeline

#### Step 4.1 — Customer CRUD

- 🎯 **Goal:** Full customer management with list, create, edit, view, search, and filter.
- 💻 **Exact AI Prompt:**

  ```
  Build the Customer CRM module for FisCopilot:
  
  1. src/app/(dashboard)/clientes/page.tsx:
     - Server component that fetches customers for the current business
     - Search bar (by name or phone)
     - Filter by tags (multi-select)
     - Table view with columns: Nome, Telefone, Tags, Última interação, Ações
     - "Novo cliente" button that opens a dialog/sheet
     - Each row has: WhatsApp button (opens wa.me link), Edit button, View button
     - Empty state: illustration + "Adicione seu primeiro cliente"
     - Pagination (20 per page)
  
  2. src/app/(dashboard)/clientes/[id]/page.tsx:
     - Customer detail page
     - Profile card: name, phone, email, CPF/CNPJ, tags, notes
     - Tabs: Pedidos (orders for this customer), Pagamentos (payments), Histórico (timeline)
     - Edit button opens edit form
     - WhatsApp button with pre-filled greeting
  
  3. src/components/customers/customer-form.tsx:
     - Reusable form for create/edit
     - Fields: name (required), phone (required, masked), email, cpf_cnpj (masked), address, tags (multi-select from CUSTOMER_TAGS), notes (textarea)
     - Validation with zod schema from lib/validators.ts
  
  4. src/app/actions/customers.ts:
     - Server actions: createCustomer, updateCustomer, deleteCustomer, searchCustomers
     - All actions verify business_id ownership
     - Revalidate path after mutations
  
  Use shadcn/ui Table, Dialog/Sheet, Form, Input, Badge, Command (for tag selection).
  Format phone as (XX) XXXXX-XXXX in display. Store as digits only.
  All text in Portuguese.
  ```

- 📁 **Expected:**

  ```
  src/app/(dashboard)/clientes/page.tsx
  src/app/(dashboard)/clientes/[id]/page.tsx
  src/components/customers/customer-form.tsx
  src/components/customers/customer-table.tsx
  src/components/customers/customer-filters.tsx
  src/app/actions/customers.ts
  ```

- ✅ **Validation:** Create a customer, see it in the list. Edit it. Search by name. Filter by tag. Click WhatsApp button opens `wa.me/55XXXXXXXXXXX`.
- ⚠️ **Pitfalls:**
  - AI may not handle the phone mask properly for both display and storage. Store raw digits, display formatted.
  - AI may forget to update `last_interaction_at` when orders are created for a customer.

#### Step 4.2 — Order Pipeline (Kanban + List)

- 🎯 **Goal:** Order/service management with kanban view and list view, full CRUD.
- 💻 **Exact AI Prompt:**

  ```
  Build the Order Pipeline module for FisCopilot:
  
  1. src/app/(dashboard)/pedidos/page.tsx:
     - Toggle between Kanban view and List view (saved in localStorage)
     - "Novo pedido" button
     - Filters: status, payment_status, customer, date range
  
  2. src/components/orders/order-kanban.tsx:
     - Kanban board with columns for each ORDER_STATUS from constants
     - Each card shows: customer name, title, price (formatted BRL), due_date, payment_status badge
     - Drag-and-drop between columns (use @dnd-kit/core)
     - Dropping on a new column updates the order status
     - Column headers show count
  
  3. src/components/orders/order-list.tsx:
     - Table view with sortable columns
     - Columns: Cliente, Serviço, Valor, Status, Pagamento, Data, Ações
     - Inline status change via dropdown
  
  4. src/components/orders/order-form.tsx:
     - Form fields: customer (searchable select), title, description, price, estimated_cost, status, payment_status, source_channel (select from LEAD_SOURCES), due_date (calendar picker), notes
     - Customer select should allow searching existing customers or creating new inline
  
  5. src/app/(dashboard)/pedidos/[id]/page.tsx:
     - Order detail: all fields displayed
     - Payment section: current payment status, payment history, "Marcar como pago" button
     - WhatsApp actions: send quote, send payment reminder, send confirmation
     - Related: customer link, attached documents
  
  6. src/app/actions/orders.ts:
     - Server actions: createOrder, updateOrder, deleteOrder, updateOrderStatus, getOrdersByStatus
     - When status changes to 'paid', auto-update payment_status
     - Revalidate paths
  
  Use @dnd-kit/core and @dnd-kit/sortable for drag-and-drop.
  All statuses display Portuguese labels from constants.
  Color-code payment status badges (green=paid, yellow=waiting, red=overdue).
  ```

- 📁 **Expected:**

  ```
  src/app/(dashboard)/pedidos/page.tsx
  src/app/(dashboard)/pedidos/[id]/page.tsx
  src/components/orders/order-kanban.tsx
  src/components/orders/order-list.tsx
  src/components/orders/order-form.tsx
  src/components/orders/order-card.tsx
  src/app/actions/orders.ts
  ```

- 📦 **Commands:**

  ```bash
  npm install @dnd-kit/core @dnd-kit/sortable @dnd-kit/utilities
  ```

- ✅ **Validation:** Create an order linked to a customer. Drag it across kanban columns. Verify status updates in DB. Switch to list view and sort by price.
- ⚠️ **Pitfalls:**
  - AI may use react-beautiful-dnd (deprecated/unmaintained). Use @dnd-kit instead.
  - Kanban may have performance issues with many orders. Implement virtualization or limit to recent 50 per column.

#### Step 4.3 — Customer-Order Relationship & History

- 🎯 **Goal:** Connect customers and orders bidirectionally with a timeline view.
- 💻 **Exact AI Prompt:**

  ```
  Enhance the customer detail page and order detail page with relationship views:
  
  1. Update src/app/(dashboard)/clientes/[id]/page.tsx:
     - Add "Pedidos" tab showing all orders for this customer (mini table: title, status, payment, date)
     - Add "Pagamentos" tab showing all payments for this customer
     - Add "Histórico" tab with a timeline showing: order created, status changed, payment received, notes added (query from orders + payments sorted by date)
     - Show summary stats at top: Total gasto (total spent), Pedidos (count), Último pedido (last order date)
  
  2. Update src/app/(dashboard)/pedidos/[id]/page.tsx:
     - Add customer info card on the side (name, phone, WhatsApp button, total orders)
     - Add "Outros pedidos deste cliente" section showing other orders from same customer
  
  3. Create src/components/shared/timeline.tsx:
     - Reusable timeline component
     - Each entry: icon, title, description, date, optional badge
     - Used in both customer detail and order detail
  
  All text in Portuguese. Use relative dates ("há 2 dias", "ontem", "hoje") using date-fns/locale/ptBR.
  ```

- 📁 **Expected:**

  ```
  src/app/(dashboard)/clientes/[id]/page.tsx (updated)
  src/app/(dashboard)/pedidos/[id]/page.tsx (updated)
  src/components/shared/timeline.tsx
  ```

- 📦 **Commands:**

  ```bash
  npm install date-fns
  ```

- ✅ **Validation:** View a customer with multiple orders. See timeline entries. Navigate from customer to order and back.
- ⚠️ **Pitfalls:**
  - AI may create N+1 queries. Use Supabase joins: `.select('*, customers(*)')`.
  - Relative dates need `ptBR` locale from date-fns. Verify "há 2 dias" not "2 days ago".

---

### PHASE 5: Pix Tracker, WhatsApp Templates & Reminders

#### Step 5.1 — Pix Payment Tracker

- 🎯 **Goal:** Dedicated Pix tracking view with pending payments dashboard, proof upload, and quick actions.
- 💻 **Exact AI Prompt:**

  ```
  Build the Pix Payment Tracker module:
  
  1. src/app/(dashboard)/pix/page.tsx:
     - Dashboard showing:
       - Total pendente (sum of all pending/overdue payments in BRL)
       - Recebido este mês (paid this month)
       - Vencidos (overdue count, red)
       - Aguardando (waiting count, yellow)
     - Below stats: table of all payments with status != 'paid'
     - Columns: Cliente, Pedido, Valor, Status, Vencimento, Ações
     - Actions per row: "Marcar pago", "Enviar cobrança" (generates WhatsApp message), "Anexar comprovante"
     - Filter: by payment status, by date range
     - Sort: by due_date (oldest first by default)
  
  2. src/components/payments/payment-proof-upload.tsx:
     - Dialog that allows uploading an image/PDF as payment proof
     - Uploads to Supabase Storage bucket 'payment-proofs'
     - Updates payment record with proof_url and status='paid' and paid_at=now()
     - Shows thumbnail preview after upload
  
  3. src/components/payments/payment-reminder-generator.tsx:
     - Takes a payment record and generates a WhatsApp reminder message
     - Uses the template: "Oi, {nome}! Tudo certo? Passando para lembrar do pagamento de R${valor} referente a {serviço}. Chave Pix: {chave_pix}. Assim que fizer o pagamento, pode me enviar o comprovante por aqui. Obrigado!"
     - "Copiar mensagem" button (copies to clipboard)
     - "Abrir WhatsApp" button (wa.me link with pre-filled message)
     - Tone options: Amigável, Profissional, Direto
  
  4. src/app/actions/payments.ts:
     - Server actions: markAsPaid, uploadProof, createPayment, getOverduePayments, getPendingTotal
  
  5. src/components/payments/daily-checklist.tsx:
     - List of payments due today or overdue
     - Checkbox to mark each as "contacted" or "paid"
     - Shows phone + WhatsApp shortcut per item
  
  All text in Portuguese. Currency in BRL format.
  ```

- 📁 **Expected:**

  ```
  src/app/(dashboard)/pix/page.tsx
  src/components/payments/payment-proof-upload.tsx
  src/components/payments/payment-reminder-generator.tsx
  src/components/payments/daily-checklist.tsx
  src/app/actions/payments.ts
  ```

- ✅ **Validation:** View pending payments. Upload proof. Mark as paid. Generate and copy WhatsApp reminder. Verify proof appears in Supabase Storage.
- ⚠️ **Pitfalls:**
  - File upload may fail if bucket policies aren't correctly set. Test with actual file.
  - AI may encode the WhatsApp message URL incorrectly. Use `encodeURIComponent()` for the message text in wa.me links.

#### Step 5.2 — WhatsApp Message Templates

- 🎯 **Goal:** Template library with variables, AI rewrite, copy/send functionality.
- 💻 **Exact AI Prompt:**

  ```
  Build the WhatsApp Message Templates module:
  
  1. src/app/(dashboard)/mensagens/page.tsx:
     - Grid of message template cards grouped by type (Cobrança, Agendamento, Follow-up, Agradecimento, Orçamento, Promoção, Avaliação, Reagendamento)
     - Each card shows: title, preview (first 80 chars), type badge, "Usar" button
     - "Nova mensagem" button to create custom template
     - Search templates by title or content
  
  2. src/components/messages/template-editor.tsx:
     - Form: title, type (select), content (textarea with variable insertion toolbar)
     - Variable buttons: {nome}, {valor}, {serviço}, {data}, {horário}, {empresa}, {chave_pix}
     - Clicking a variable button inserts it at cursor position
     - Live preview panel showing the message with sample data filled in
     - Save as template checkbox
  
  3. src/components/messages/template-use-dialog.tsx:
     - When user clicks "Usar" on a template:
     - Shows the template with editable variable fields
     - If customer context is provided, auto-fill {nome} and {valor}
     - "Copiar" button (clipboard)
     - "Abrir WhatsApp" button (wa.me link with message)
     - "Reescrever com IA" button (calls AI to rewrite)
  
  4. src/components/messages/ai-rewrite.tsx:
     - Tone selector: Amigável, Profissional, Curto e direto, Mais persuasivo, Mais premium, Mais casual
     - Sends current message + selected tone to AI endpoint
     - Shows rewritten version
     - "Usar esta versão" button replaces current message
  
  5. src/app/api/ai/rewrite/route.ts:
     - API route that takes message + tone + context
     - Calls OpenAI API with system prompt: "You are a Brazilian business communication assistant. Rewrite the following WhatsApp message in {tone} tone. Keep it natural, Brazilian Portuguese, and under 500 characters. Preserve all factual information (names, values, dates)."
     - Returns rewritten message
     - Rate limit: 20 requests per user per day
  
  6. Seed default templates in the database for new businesses (10 templates matching the README list).
  
  All UI in Portuguese. Templates content in Brazilian Portuguese.
  ```

- 📁 **Expected:**

  ```
  src/app/(dashboard)/mensagens/page.tsx
  src/components/messages/template-editor.tsx
  src/components/messages/template-use-dialog.tsx
  src/components/messages/ai-rewrite.tsx
  src/app/api/ai/rewrite/route.ts
  src/lib/ai/prompts.ts
  ```

- 📦 **Commands:**

  ```bash
  npm install openai ai
  ```

- ✅ **Validation:** View templates. Select one. Fill variables. Copy message. Open WhatsApp link. AI rewrite returns a rephrased message in correct tone.
- ⚠️ **Pitfalls:**
  - AI may use the OpenAI SDK incorrectly for streaming. For simple rewrites, non-streaming is fine.
  - Rate limiting must be implemented. Use a simple counter in DB or Supabase Edge Function.

#### Step 5.3 — Tasks & Reminders System

- 🎯 **Goal:** Task management focused on follow-ups, payments, appointments with daily view.
- 💻 **Exact AI Prompt:**

  ```
  Build the Tasks & Reminders module:
  
  1. src/app/(dashboard)/tarefas/page.tsx:
     - Three sections:
       a) "Hoje" - tasks due today (sorted by type priority: payment > appointment > follow_up > fiscal > marketing > other)
       b) "Atrasadas" - overdue tasks (red highlight, sorted oldest first)
       c) "Próximas" - upcoming tasks (next 7 days)
     - Each task card: title, type icon, due_date, related customer name (if any), related order title (if any)
     - Actions: mark done (checkbox), snooze (reschedule to tomorrow/next week), edit, delete
     - "Nova tarefa" button
     - Filter by type
  
  2. src/components/tasks/task-form.tsx:
     - Fields: title, type (select from TASK_TYPES), due_date (date picker), customer (optional searchable select), order (optional, filtered by selected customer), notes
     - Quick-create presets: "Lembrar cobrança", "Confirmar agendamento", "Follow-up pós-orçamento", "Enviar docs para contador"
  
  3. src/components/tasks/task-card.tsx:
     - Compact card with: checkbox, title, type badge (colored), customer name, due date (relative: "hoje", "amanhã", "há 3 dias")
     - Click expands to show full details + actions
     - If has customer: show WhatsApp shortcut
     - If has order: show link to order
  
  4. src/app/actions/tasks.ts:
     - Server actions: createTask, updateTask, markDone, snoozeTask, getTasksDueToday, getOverdueTasks
     - When marking done: update status to 'done'
     - Auto-create tasks: when an order enters 'waiting_pix' status for 24h, create a payment reminder task (this will be a DB trigger or cron - for now just the action)
  
  5. Add task count badge to sidebar navigation (number of overdue + today's tasks)
  
  All text in Portuguese.
  ```

- 📁 **Expected:**

  ```
  src/app/(dashboard)/tarefas/page.tsx
  src/components/tasks/task-form.tsx
  src/components/tasks/task-card.tsx
  src/app/actions/tasks.ts
  src/components/layout/sidebar.tsx (updated with badge)
  ```

- ✅ **Validation:** Create a task for today. See it in "Hoje" section. Mark done. Create overdue task. See it highlighted in red. Badge shows in sidebar.
- ⚠️ **Pitfalls:**
  - Date comparisons must use business timezone (America/Sao_Paulo). Don't use UTC for "today" checks.
  - AI may forget to handle the "snooze" feature (just update due_date).

#### Step 5.4 — MVP Dashboard

- 🎯 **Goal:** Build the main dashboard with key metrics and daily action items.
- 💻 **Exact AI Prompt:**

  ```
  Build the MVP Dashboard at src/app/(dashboard)/dashboard/page.tsx:
  
  Server component that fetches and displays:
  
  1. Stats row (4 cards using shadcn Card):
     - "Receita este mês" - sum of paid orders this month (green, up arrow if > last month)
     - "Pix pendente" - sum of pending/overdue payments (yellow/red)
     - "Pedidos aguardando" - count of orders in waiting_response + waiting_pix status
     - "Tarefas hoje" - count of tasks due today + overdue
  
  2. "Ações de hoje" section:
     - Top 5 tasks due today (compact list with checkboxes)
     - "Ver todas" link to /tarefas
  
  3. "Dinheiro pendente" section:
     - Top 5 overdue/pending payments (customer name, value, days overdue)
     - WhatsApp shortcut per item
     - "Ver todos" link to /pix
  
  4. "Pipeline" section:
     - Mini horizontal bar showing order count per status (color-coded)
     - Click a segment to go to /pedidos filtered by that status
  
  5. "Lucro estimado" card:
     - Revenue this month - expenses this month = estimated profit
     - Profit margin percentage
     - Trend vs last month
  
  6. "Próximos agendamentos" section:
     - Orders with due_date in next 3 days (customer, service, date/time)
  
  Use Recharts for the pipeline bar chart.
  Use skeleton loading states while data fetches.
  All queries should be efficient (use Supabase aggregate functions where possible).
  Responsive: 2-column grid on desktop, single column on mobile.
  All text in Portuguese.
  ```

- 📁 **Expected:**

  ```
  src/app/(dashboard)/dashboard/page.tsx
  src/components/dashboard/stats-cards.tsx
  src/components/dashboard/today-actions.tsx
  src/components/dashboard/pending-money.tsx
  src/components/dashboard/pipeline-chart.tsx
  src/components/dashboard/profit-card.tsx
  src/components/dashboard/upcoming-appointments.tsx
  ```

- ✅ **Validation:** Dashboard loads with real data from seed. Stats are accurate. Links navigate correctly. Mobile layout stacks properly.
- ⚠️ **Pitfalls:**
  - Multiple DB queries on dashboard can be slow. Use Promise.all() for parallel fetches.
  - AI may import Recharts incorrectly in a Server Component. Charts must be Client Components with `'use client'`.

---

### PHASE 6: Fiscal Copilot Lite & Profit Copilot Lite

#### Step 6.1 — Fiscal Document Vault

- 🎯 **Goal:** Upload, organize, and view fiscal documents with categories and month references.
- 💻 **Exact AI Prompt:**

  ```
  Build the Fiscal Document Vault:
  
  1. src/app/(dashboard)/fiscal/page.tsx:
     - Tabs: "Documentos", "Pacote Mensal", "Calendário Fiscal", "Dados Faltantes"
     - Default tab: Documentos
  
  2. src/components/fiscal/document-vault.tsx (Documentos tab):
     - Grid/list view toggle
     - Upload button (drag & drop zone + click to upload)
     - Filter: by category, by month_reference, by file_type
     - Each document card: file icon (based on type), file name, category badge, month, upload date, linked customer/order (if any)
     - Actions: download, delete, edit category, link to order
     - Upload supports: PDF, XML, images (JPG/PNG)
     - On upload: select category from DOCUMENT_CATEGORIES, month_reference (default: current month), optional link to customer/order
  
  3. src/components/fiscal/document-upload.tsx:
     - Drag & drop zone with file type icons
     - After file selected: show preview (PDF icon or image thumbnail)
     - Form: category (required), month (required, YYYY-MM picker), notes (optional), link to customer (optional), link to order (optional)
     - Uploads to Supabase Storage 'fiscal-documents' bucket
     - Creates fiscal_documents record
  
  4. src/app/actions/fiscal.ts:
     - Server actions: uploadDocument, deleteDocument, updateDocument, getDocumentsByMonth, getDocumentStats
  
  Important: show fiscal disclaimer at the bottom of the page:
  "O Fiscal Copilot ajuda a organizar informações e explicar documentos em linguagem simples, mas não substitui a orientação de um contador, advogado ou profissional tributário."
  
  All text in Portuguese.
  ```

- 📁 **Expected:**

  ```
  src/app/(dashboard)/fiscal/page.tsx
  src/components/fiscal/document-vault.tsx
  src/components/fiscal/document-upload.tsx
  src/app/actions/fiscal.ts
  ```

- ✅ **Validation:** Upload a PDF. See it in the vault. Filter by category. Filter by month. Download works.
- ⚠️ **Pitfalls:**
  - File upload size must be validated client-side AND server-side (10MB max).
  - AI may forget to generate a unique filename to prevent collisions. Use `${businessId}/${uuid}_${originalName}`.

#### Step 6.2 — Monthly Accountant Package & Tax Calendar

- 🎯 **Goal:** Generate monthly export for accountant and show tax calendar reminders.
- 💻 **Exact AI Prompt:**

  ```
  Build the Monthly Accountant Package and Tax Calendar:
  
  1. src/components/fiscal/monthly-package.tsx (Pacote Mensal tab):
     - Month selector (dropdown, defaults to previous month)
     - Package summary card showing:
       - Resumo de vendas: count and total of paid orders that month
       - Pedidos não pagos: count and total of unpaid orders
       - Lista de clientes atendidos: count
       - Despesas: count and total
       - Documentos anexados: count
       - Documentos faltantes: count (highlighted red if > 0)
     - "Exportar CSV" button - generates CSV with orders, payments, expenses for that month
     - "Exportar PDF" button - generates a clean PDF summary report
     - Missing documents checklist: list of orders without attached invoices or receipts
  
  2. src/components/fiscal/tax-calendar.tsx (Calendário Fiscal tab):
     - Monthly calendar view showing fiscal deadlines
     - Default reminders (configurable):
       - DAS (dia 20 de cada mês)
       - Prazo do contador (dia 10)
       - Fechamento mensal (último dia útil)
       - Folha/pró-labore (dia 5)
       - Envio de documentos (dia 5)
     - User can add custom reminders
     - Overdue deadlines highlighted in red
     - Upcoming in yellow
     - Completed in green (user can mark done)
  
  3. src/app/api/export/monthly-package/route.ts:
     - API route that generates CSV export
     - Columns: Data, Cliente, Serviço, Valor, Status Pagamento, Categoria Fiscal
     - Include expenses section below
     - Use BOM for UTF-8 CSV (Brazilian characters)
  
  4. src/lib/export/pdf-generator.ts:
     - Generate PDF using @react-pdf/renderer or jspdf
     - Clean layout: business header, month, sections for orders/payments/expenses/documents
  
  All text in Portuguese. Dates in dd/MM/yyyy format.
  ```

- 📁 **Expected:**

  ```
  src/components/fiscal/monthly-package.tsx
  src/components/fiscal/tax-calendar.tsx
  src/app/api/export/monthly-package/route.ts
  src/lib/export/pdf-generator.ts
  ```

- 📦 **Commands:**

  ```bash
  npm install jspdf jspdf-autotable
  ```

- ✅ **Validation:** Select a month. See summary. Export CSV (opens in Excel with correct encoding). Export PDF (readable, well-formatted). Calendar shows deadlines.
- ⚠️ **Pitfalls:**
  - CSV encoding: Brazilian characters (ã, ç, é) need BOM (`\uFEFF` prefix) for Excel compatibility.
  - AI may use `@react-pdf/renderer` which is heavy. `jspdf` + `jspdf-autotable` is lighter for simple reports.

#### Step 6.3 — Expense Tracker & Margin Calculator

- 🎯 **Goal:** Track expenses by category and calculate margins per service.
- 💻 **Exact AI Prompt:**

  ```
  Build the Profit Copilot Lite module:
  
  1. src/app/(dashboard)/lucro/page.tsx:
     - Tabs: "Despesas", "Margem", "Inadimplência", "Sugestões IA"
  
  2. src/components/profit/expense-tracker.tsx (Despesas tab):
     - "Nova despesa" button
     - Table: Título, Valor, Categoria, Tipo (Fixa/Variável), Vencimento, Status (paga/pendente)
     - Filter: by category, by is_fixed, by date range
     - Summary cards: Total fixo/mês, Total variável/mês, Total geral/mês
     - Expense form: title, amount, category (from EXPENSE_CATEGORIES), is_fixed toggle, due_date, paid_at
     - Bulk actions: mark multiple as paid
  
  3. src/components/profit/margin-calculator.tsx (Margem tab):
     - Table of products/services derived from orders (grouped by title)
     - For each: Serviço, Preço médio cobrado, Custo estimado médio, Lucro estimado, Margem %
     - Color code: green (>40%), yellow (20-40%), red (<20%)
     - Calculate from orders where estimated_cost is filled
     - "Preço mínimo sugerido" column (cost * 1.5 for 33% margin minimum)
     - Sortable by margin, revenue, count
  
  4. src/components/profit/unpaid-dashboard.tsx (Inadimplência tab):
     - Cards: Total pendente, Total vencido, Receita perdida (cancelados), Orçamentos não convertidos
     - Table: customers with overdue payments (customer, amount, days overdue, order link, WhatsApp button)
     - "Clientes com atraso recorrente" section: customers who have had 2+ overdue payments
  
  5. src/app/actions/expenses.ts:
     - Server actions: createExpense, updateExpense, deleteExpense, getExpenseSummary, getMarginData
  
  All text in Portuguese. Currency in BRL.
  ```

- 📁 **Expected:**

  ```
  src/app/(dashboard)/lucro/page.tsx
  src/components/profit/expense-tracker.tsx
  src/components/profit/margin-calculator.tsx
  src/components/profit/unpaid-dashboard.tsx
  src/app/actions/expenses.ts
  ```

- ✅ **Validation:** Add expenses. See totals update. View margin calculator (needs orders with estimated_cost). See unpaid dashboard reflect payment data.
- ⚠️ **Pitfalls:**
  - Margin calculation: AI may divide by zero if cost is 0. Guard against this.
  - "Services grouped by title" needs fuzzy matching or normalization (trim, lowercase) since users type free-form.

#### Step 6.4 — AI Fiscal Explainer & Missing Data Checker

- 🎯 **Goal:** AI that explains fiscal messages and flags incomplete data.
- 💻 **Exact AI Prompt:**

  ```
  Build the AI Fiscal Explainer and Missing Data Checker:
  
  1. src/components/fiscal/ai-explainer.tsx (inside Fiscal page):
     - Text area where user can paste a fiscal message/document text
     - Or upload a document image/PDF for text extraction (use OCR or just let user paste)
     - Quick question buttons: "O que isso significa?", "É urgente?", "O que perguntar ao contador?", "Que documentos preciso?", "Que informação está faltando?"
     - AI response area (streaming text display)
     - Always append disclaimer: "Esta é uma explicação simplificada. Consulte seu contador para decisões fiscais."
  
  2. src/app/api/ai/fiscal-explain/route.ts:
     - Takes: text content + question type
     - System prompt: "Você é um assistente fiscal simplificado para pequenos negócios brasileiros. Explique termos fiscais, documentos e obrigações em linguagem simples e acessível. NUNCA dê conselhos definitivos sobre impostos ou questões legais. Sempre recomende consultar um contador. Responda em português brasileiro."
     - Returns streaming response
     - Rate limit: 10 requests/user/day
  
  3. src/components/fiscal/missing-data-checker.tsx (Dados Faltantes tab):
     - Scans all customers and orders for missing critical data
     - Flags:
       - Clientes sem CPF/CNPJ (list with links)
       - Pedidos sem comprovante de pagamento (paid orders without proof)
       - Pedidos sem categoria fiscal
       - Clientes sem endereço
       - Pedidos pagos sem nota fiscal vinculada
     - Each flag: count, expand to see list, quick-fix button (opens edit form)
     - Summary: "X itens precisam de atenção"
  
  Use Vercel AI SDK (ai package) for streaming.
  All text in Portuguese.
  ```

- 📁 **Expected:**

  ```
  src/components/fiscal/ai-explainer.tsx
  src/app/api/ai/fiscal-explain/route.ts
  src/components/fiscal/missing-data-checker.tsx
  ```

- ✅ **Validation:** Paste a fiscal text. Get a Portuguese explanation streamed. Check missing data flags against known incomplete seed data.
- ⚠️ **Pitfalls:**
  - AI streaming requires `'use client'` on the component using `useChat` or `useCompletion` from Vercel AI SDK.
  - Rate limiting: AI may not implement this. Use a simple `ai_usage` table with daily counter.

---

### PHASE 7: Social Media Tracker, AI Features & Polish

#### Step 7.1 — Social Media Tracker Lite

- 🎯 **Goal:** Content calendar, manual post metrics, and lead source tracking.
- 💻 **Exact AI Prompt:**

  ```
  Build the Social Media Tracker Lite module:
  
  1. src/app/(dashboard)/social/page.tsx:
     - Tabs: "Calendário", "Desempenho", "Origem de Leads", "Assistente IA"
  
  2. src/components/social/content-calendar.tsx (Calendário tab):
     - Calendar month view (use shadcn Calendar or build custom)
     - Each day shows post dots (colored by status: gray=idea, blue=draft, yellow=scheduled, green=posted)
     - Click a day to see posts for that day
     - "Nova publicação" button
     - Post form: title, content/caption, platform (select), status, campaign, scheduled date
     - List view below calendar showing all posts (sortable by date)
     - Status badges colored: Ideia (gray), Rascunho (blue), Agendado (yellow), Publicado (green), Reaproveitar (purple)
  
  3. src/components/social/post-performance.tsx (Desempenho tab):
     - Table of posted content with manual metrics columns
     - Columns: Título, Plataforma, Views, Curtidas, Comentários, Compartilhamentos, Salvamentos, DMs, Leads, Vendas
     - Editable cells for manual metric entry (click to edit)
     - Summary row: totals
     - Sort by any metric column
     - Highlight top performers (most leads, most sales)
     - "Melhor conteúdo" card: post with highest leads_generated
  
  4. src/components/social/lead-source.tsx (Origem de Leads tab):
     - Pie chart (Recharts) showing lead source distribution from orders.source_channel
     - Bar chart: revenue per source channel
     - Table: Source, Leads, Conversões, Receita, Taxa de conversão
     - Time period filter: this month, last 30 days, last 90 days, all time
  
  5. src/app/actions/social.ts:
     - createPost, updatePost, deletePost, updatePostMetrics, getLeadSourceStats
  
  All text in Portuguese.
  ```

- 📁 **Expected:**

  ```
  src/app/(dashboard)/social/page.tsx
  src/components/social/content-calendar.tsx
  src/components/social/post-performance.tsx
  src/components/social/lead-source.tsx
  src/app/actions/social.ts
  ```

- ✅ **Validation:** Create a post. See it on calendar. Mark as posted. Enter metrics. View lead source chart reflecting order data.
- ⚠️ **Pitfalls:**
  - Calendar component: shadcn Calendar is a date picker, not a content calendar. May need a custom grid component.
  - Recharts PieChart needs `'use client'`. Ensure it's a client component.

#### Step 7.2 — AI Content Assistant & Note Parser

- 🎯 **Goal:** AI generates social content and parses messy notes into structured orders.
- 💻 **Exact AI Prompt:**

  ```
  Build AI features for content generation and note parsing:
  
  1. src/components/social/ai-content-assistant.tsx (Assistente IA tab in Social):
     - Input: describe what you want to post about (text area)
     - Options: platform (Instagram, WhatsApp, Facebook), type (Legenda, Story, Reels, Promoção), tone (Profissional, Descontraído, Informativo, Persuasivo)
     - "Gerar" button
     - Output: 3 caption options (streaming)
     - "Gerar plano semanal" button: generates 5-7 post ideas for the week
     - "Usar" button per suggestion (creates a draft post in the calendar)
  
  2. src/app/api/ai/content/route.ts:
     - Takes: topic, platform, type, tone, business segment (from profile)
     - System prompt: "Você é um assistente de marketing para pequenos negócios brasileiros. Gere conteúdo para redes sociais em português brasileiro. O conteúdo deve ser autêntico, engajante, e adaptado para {segment}. Inclua emojis quando apropriado. Cada legenda deve ter no máximo 2200 caracteres para Instagram."
     - Returns 3 options or a weekly plan
  
  3. src/components/shared/note-parser.tsx:
     - Accessible from: order creation, quick-add button in header
     - Large textarea: "Cole sua anotação aqui..."
     - Example placeholder: "Maria quer limpeza de pele sexta 15h 180 ainda não pagou"
     - "Interpretar" button
     - AI extracts: customer_name, service, appointment_time, price, payment_status
     - Shows extracted data in a structured form
     - User can edit/confirm each field
     - "Criar pedido" button: creates customer (if new) + order with extracted data
  
  4. src/app/api/ai/parse-note/route.ts:
     - Takes: raw text note
     - System prompt: "Extraia informações estruturadas desta anotação de um pequeno negócio brasileiro. Retorne JSON com os campos: customer_name, service, appointment_date, appointment_time, price, payment_status, notes. Se algum campo não estiver claro, retorne null. payment_status deve ser: 'paid', 'waiting_pix', ou 'not_requested'."
     - Uses structured output (JSON mode) from OpenAI
     - Returns parsed JSON
  
  5. Add a floating "+" button or command palette (Cmd+K) that allows quick note parsing from anywhere in the app.
  
  All text in Portuguese.
  ```

- 📁 **Expected:**

  ```
  src/components/social/ai-content-assistant.tsx
  src/app/api/ai/content/route.ts
  src/components/shared/note-parser.tsx
  src/app/api/ai/parse-note/route.ts
  src/components/shared/command-menu.tsx
  ```

- ✅ **Validation:** Type a messy note → get structured JSON. Confirm → order created. Generate captions → get 3 Portuguese options. Create draft post from suggestion.
- ⚠️ **Pitfalls:**
  - Note parser must handle Brazilian date formats ("sexta", "seg que vem", "dia 15"). Include examples in the prompt.
  - JSON mode requires `response_format: { type: "json_object" }` in OpenAI call. Verify it's set.

#### Step 7.3 — AI Profit Suggestions & Daily Actions

- 🎯 **Goal:** AI analyzes business data and suggests cost cuts, price increases, and daily priorities.
- 💻 **Exact AI Prompt:**

  ```
  Build AI-powered profit suggestions and daily action recommendations:
  
  1. src/components/profit/ai-suggestions.tsx (Sugestões IA tab in Profit page):
     - On load, fetches business summary data and sends to AI
     - Displays 3-5 actionable suggestions as cards
     - Each card: icon, title, description, potential impact (e.g., "+R$500/mês"), action button
     - Example suggestions the AI might generate:
       - "Aumente o preço de {serviço} — margem atual é apenas {X}%"
       - "Cobre {N} pagamentos vencidos — total de R${valor} pendente"
       - "Cancele {subscription} — não teve uso nos últimos 30 dias"
       - "Envie lembrete para {N} clientes — podem gerar R${valor}"
     - "Atualizar sugestões" button (regenerate)
     - Rate limit: 3 regenerations per day
  
  2. src/app/api/ai/profit-suggestions/route.ts:
     - Fetches: expenses summary, margin data, overdue payments, order conversion rate, top/bottom services
     - System prompt: "Você é um consultor financeiro simplificado para pequenos negócios brasileiros. Com base nos dados abaixo, sugira 3-5 ações concretas para melhorar o lucro. Cada sugestão deve ter: título curto, descrição de 1-2 frases, e impacto estimado em reais. Seja específico com números. Não dê conselhos genéricos."
     - Returns structured suggestions
  
  3. src/components/dashboard/ai-daily-actions.tsx:
     - Added to dashboard page
     - Shows AI-generated "3 ações mais importantes para hoje" based on:
       - Overdue tasks
       - Pending payments
       - Upcoming appointments
       - Unanswered quotes
     - Generated once per day, cached in localStorage
     - Compact card format with action links
  
  4. src/app/api/ai/daily-actions/route.ts:
     - Fetches today's tasks, overdue payments, waiting orders
     - Generates 3 prioritized action items in Portuguese
     - Cached response for same day
  
  All text in Portuguese.
  ```

- 📁 **Expected:**

  ```
  src/components/profit/ai-suggestions.tsx
  src/app/api/ai/profit-suggestions/route.ts
  src/components/dashboard/ai-daily-actions.tsx
  src/app/api/ai/daily-actions/route.ts
  ```

- ✅ **Validation:** Load profit page → see suggestions with real numbers from DB. Dashboard shows 3 daily actions. Suggestions are specific (mention actual service names and amounts).
- ⚠️ **Pitfalls:**
  - AI may hallucinate numbers if data is sparse. Add guard: "If insufficient data, say 'Ainda não há dados suficientes para esta sugestão.'"
  - Caching: localStorage date check must use São Paulo timezone, not UTC.

#### Step 7.4 — Onboarding, Empty States & UX Polish

- 🎯 **Goal:** Make the app intuitive for first-time users with guided onboarding and helpful empty states.
- 💻 **Exact AI Prompt:**

  ```
  Add onboarding flow and empty states throughout the app:
  
  1. src/components/onboarding/onboarding-checklist.tsx:
     - Floating card (bottom-right, dismissible) that shows for new businesses
     - Checklist:
       [ ] Adicionar primeiro cliente
       [ ] Criar primeiro pedido
       [ ] Registrar uma despesa
       [ ] Enviar primeira mensagem
       [ ] Subir um documento fiscal
       [ ] Acompanhar um post
     - Each item links to the relevant page
     - Progress bar at top
     - Auto-completes when user performs the action (check DB counts)
     - Dismissible after 50% complete or manually
  
  2. Create empty state components for each main page:
     - src/components/empty-states/no-customers.tsx: illustration + "Adicione seu primeiro cliente" + "Importar" button (future) + "Adicionar manualmente" button
     - src/components/empty-states/no-orders.tsx: illustration + "Crie seu primeiro pedido" + explanation of the pipeline
     - src/components/empty-states/no-payments.tsx: "Nenhum pagamento pendente 🎉" (positive empty state)
     - src/components/empty-states/no-tasks.tsx: "Tudo em dia! Nenhuma tarefa pendente."
     - src/components/empty-states/no-documents.tsx: illustration + "Organize seus documentos fiscais aqui"
     - src/components/empty-states/no-expenses.tsx: "Registre suas despesas para entender seu lucro"
     - src/components/empty-states/no-posts.tsx: "Planeje seu conteúdo e acompanhe resultados"
  
  3. Add loading skeletons to all pages (use shadcn Skeleton component):
     - Customer list skeleton
     - Order kanban skeleton
     - Dashboard cards skeleton
     - Table skeleton (generic, reusable)
  
  4. src/components/shared/page-header.tsx:
     - Reusable page header: title, description, action button(s)
     - Used on every main page for consistency
  
  Use simple SVG illustrations (or lucide-react icons composed creatively) for empty states.
  All text in Portuguese.
  ```

- 📁 **Expected:**

  ```
  src/components/onboarding/onboarding-checklist.tsx
  src/components/empty-states/*.tsx (7 files)
  src/components/shared/loading-skeletons.tsx
  src/components/shared/page-header.tsx
  ```

- ✅ **Validation:** Delete all seed data. Navigate through app — every page shows helpful empty state. Complete one checklist item — see it checked off.
- ⚠️ **Pitfalls:**
  - AI may add complex illustrations that increase bundle size. Use simple icon compositions or CSS art.
  - Onboarding checklist DB queries should be batched (one query to count all entity types, not 6 separate queries).

---

### PHASE 8: Testing, Security, Deployment & Launch

#### Step 8.1 — Testing Setup & Critical Path Tests

- 🎯 **Goal:** Set up testing infrastructure and write tests for critical business logic.
- 💻 **Exact AI Prompt:**

  ```
  Set up testing for FisCopilot:
  
  1. Configure Vitest for unit/integration tests:
     - vitest.config.ts with path aliases matching tsconfig
     - Test setup file with Supabase mock
  
  2. Configure Playwright for E2E tests:
     - playwright.config.ts targeting localhost:3000
     - Auth helper that logs in a test user
  
  3. Write unit tests for:
     - src/lib/format.test.ts: formatCurrency, formatPhone, formatCPF, formatCNPJ, formatWhatsAppLink
     - src/lib/validators.test.ts: all zod schemas with valid and invalid data
  
  4. Write integration tests for server actions:
     - src/app/actions/customers.test.ts: create, update, delete customer
     - src/app/actions/orders.test.ts: create order, update status, cascade payment status
  
  5. Write E2E tests for critical user flows:
     - tests/e2e/auth.spec.ts: signup → onboarding → dashboard redirect
     - tests/e2e/customer-flow.spec.ts: create customer → create order → mark paid
     - tests/e2e/pix-flow.spec.ts: view pending → send reminder → mark paid
  
  Add scripts to package.json: "test", "test:e2e", "test:coverage"
  Target: >80% coverage on lib/ and actions/ directories.
  ```

- 📁 **Expected:**

  ```
  vitest.config.ts
  playwright.config.ts
  src/lib/format.test.ts
  src/lib/validators.test.ts
  src/app/actions/customers.test.ts
  src/app/actions/orders.test.ts
  tests/e2e/auth.spec.ts
  tests/e2e/customer-flow.spec.ts
  tests/e2e/pix-flow.spec.ts
  ```

- 📦 **Commands:**

  ```bash
  npm install -D vitest @vitejs/plugin-react @testing-library/react jsdom
  npm install -D @playwright/test
  npx playwright install
  ```

- ✅ **Validation:** `npm run test` — all unit tests pass. `npm run test:e2e` — all E2E tests pass against local dev.
- ⚠️ **Pitfalls:**
  - AI may try to mock Supabase incorrectly. Use `vi.mock('@supabase/ssr')` and provide typed mocks.
  - Playwright needs a running dev server. Add `webServer` config to playwright.config.ts.

#### Step 8.2 — Security Hardening & LGPD Compliance

- 🎯 **Goal:** Implement security best practices and LGPD requirements.
- 💻 **Exact AI Prompt:**

  ```
  Implement security hardening and LGPD compliance:
  
  1. src/middleware.ts updates:
     - Add rate limiting headers (X-RateLimit-Limit, X-RateLimit-Remaining)
     - Add security headers: X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy
     - CSRF protection for mutations
  
  2. src/lib/security/rate-limit.ts:
     - Simple in-memory rate limiter for API routes (AI endpoints: 20/day, others: 100/min)
     - Uses Map with TTL cleanup
     - For production: note to replace with Redis/Upstash
  
  3. LGPD compliance features:
     - src/app/(dashboard)/configuracoes/privacidade/page.tsx:
       - "Exportar meus dados" button (generates JSON export of all user's business data)
       - "Excluir minha conta" button (with confirmation, deletes all data cascade)
     - src/app/api/lgpd/export/route.ts: exports all business data as JSON
     - src/app/api/lgpd/delete/route.ts: deletes business and all related data
  
  4. Input sanitization:
     - src/lib/security/sanitize.ts: sanitize HTML from all text inputs (prevent XSS in notes/descriptions)
     - Apply to all server actions before DB insert
  
  5. Audit logging:
     - Create audit_logs table (id, business_id, user_id, action, entity_type, entity_id, metadata jsonb, created_at)
     - Log: login, customer delete, data export, account deletion, bulk operations
     - src/lib/security/audit.ts: logAction helper function
  
  6. next.config.js security:
     - Content Security Policy headers
     - Strict Transport Security
     - Remove X-Powered-By
  
  All text in Portuguese where user-facing.
  ```

- 📁 **Expected:**

  ```
  src/lib/security/rate-limit.ts
  src/lib/security/sanitize.ts
  src/lib/security/audit.ts
  src/app/(dashboard)/configuracoes/privacidade/page.tsx
  src/app/api/lgpd/export/route.ts
  src/app/api/lgpd/delete/route.ts
  supabase/migrations/004_audit_logs.sql
  next.config.js (updated)
  ```

- ✅ **Validation:** Test rate limiter (hit API 21 times, get 429). Test data export (download JSON with all entities). Test CSP headers in browser DevTools.
- ⚠️ **Pitfalls:**
  - AI may implement overly strict CSP that blocks Supabase connections or OpenAI. Allow `*.supabase.co` and `api.openai.com`.
  - Data deletion must cascade properly. Test that deleting a business removes ALL related records.

#### Step 8.3 — Production Deployment

- 🎯 **Goal:** Deploy to Vercel + Supabase Cloud with proper environment configuration.
- 💻 **Exact AI Prompt:**

  ```
  Prepare for production deployment:
  
  1. Create vercel.json:
     - Framework: Next.js
     - Build command: npm run build
     - Region: gru1 (São Paulo) for low latency to Brazilian users
     - Environment variables needed (list all with descriptions)
     - Redirects: /app/* -> /(dashboard)/* (if using custom domain paths)
  
  2. Create .env.production.example with ALL required env vars:
     - NEXT_PUBLIC_SUPABASE_URL
     - NEXT_PUBLIC_SUPABASE_ANON_KEY
     - SUPABASE_SERVICE_ROLE_KEY
     - OPENAI_API_KEY
     - NEXT_PUBLIC_APP_URL
     - NEXT_PUBLIC_POSTHOG_KEY
     - NEXT_PUBLIC_POSTHOG_HOST
     - RESEND_API_KEY (for future emails)
  
  3. Update next.config.js for production:
     - Image optimization config (Supabase Storage domain)
     - Security headers
     - Redirect www to non-www (or vice versa)
  
  4. Create GitHub Actions workflow (.github/workflows/ci.yml):
     - Trigger: push to main, PR to main
     - Jobs:
       a) Lint + Type check
       b) Unit tests
       c) Build
       d) E2E tests (against preview deploy)
     - Deploy to Vercel on push to main (use Vercel GitHub integration, not manual deploy)
  
  5. Create .github/workflows/db-migrations.yml:
     - On push to main when supabase/migrations/* changes
     - Runs: supabase db push --linked
     - Uses SUPABASE_ACCESS_TOKEN and SUPABASE_PROJECT_ID secrets
  
  6. Add PostHog analytics initialization:
     - src/lib/analytics/posthog.ts: init PostHog with project key
     - src/app/providers.tsx: PostHog provider wrapper
     - Track: page views, feature usage, conversion events
  
  Document the deployment process in a DEPLOYMENT.md file.
  ```

- 📁 **Expected:**

  ```
  vercel.json
  .env.production.example
  .github/workflows/ci.yml
  .github/workflows/db-migrations.yml
  src/lib/analytics/posthog.ts
  src/app/providers.tsx
  DEPLOYMENT.md
  ```

- 📦 **Commands:**

  ```bash
  npm install posthog-js
  npx vercel link
  npx vercel env pull .env.local
  ```

- ✅ **Validation:** Push to GitHub → CI passes → auto-deploys to Vercel → site accessible at custom domain with valid SSL.
- ⚠️ **Pitfalls:**
  - Vercel region must be `gru1` (São Paulo). Default is `iad1` (US East) which adds 150ms+ latency for Brazilian users.
  - Supabase project should also be in `sa-east-1` region. Cannot change after creation.

#### Step 8.4 — Landing Page & Pricing

- 🎯 **Goal:** Public landing page with product explanation and pricing for conversion.
- 💻 **Exact AI Prompt:**

  ```
  Build a landing page for FisCopilot:
  
  1. src/app/(marketing)/layout.tsx:
     - Marketing layout: nav bar with logo, "Recursos", "Preços", "Entrar", "Começar grátis" CTA
     - Footer: links, legal, social
  
  2. src/app/(marketing)/page.tsx (homepage):
     - Hero: "Gerencie seu negócio no WhatsApp sem caos." + subheadline from README
     - CTA: "Comece a organizar seu negócio" (link to /signup)
     - Secondary: "Veja como funciona" (scroll to features)
     - Feature sections (6 cards with icons):
       - Nunca perca um follow-up
       - Acompanhe Pix pendentes
       - Mensagens melhores com IA
       - Relatórios prontos para o contador
       - Entenda seu lucro real
       - Saiba quais posts geram vendas
     - Social proof section (placeholder for testimonials)
     - How it works (3 steps: Cadastre → Organize → Cresça)
     - Pricing section (anchor link from nav)
     - Final CTA: "Comece grátis hoje"
  
  3. src/app/(marketing)/precos/page.tsx:
     - Pricing cards (3 tiers from README):
       - Grátis: limited features, "Começar grátis"
       - Pro (R$49-79/mês): full features for solo, "Assinar Pro" (highlighted/recommended)
       - Business (R$149-299/mês): teams + advanced, "Falar com vendas"
     - Feature comparison table below
     - FAQ section (5-8 common questions)
  
  4. Use Framer Motion for scroll animations (fade-in on viewport enter).
  5. Optimize for SEO: proper meta tags, og:image, structured data.
  6. Mobile-first responsive design.
  
  All text in Portuguese (pt-BR). Design should feel modern, clean, trustworthy.
  ```

- 📁 **Expected:**

  ```
  src/app/(marketing)/layout.tsx
  src/app/(marketing)/page.tsx
  src/app/(marketing)/precos/page.tsx
  src/components/marketing/hero.tsx
  src/components/marketing/features.tsx
  src/components/marketing/pricing-cards.tsx
  src/components/marketing/footer.tsx
  ```

- ✅ **Validation:** Visit `/` → see landing page. Responsive on mobile. CTA links to `/signup`. Pricing page loads. Lighthouse score > 90.
- ⚠️ **Pitfalls:**
  - Framer Motion can hurt LCP if animations block render. Use `initial={{ opacity: 0 }}` with `whileInView` (not on mount).
  - AI may forget `metadata` export for SEO. Each page needs `export const metadata = { title, description, openGraph }`.

---

## 4. ☁️ DEPLOYMENT & DEVOPS BLUEPRINT

### Infrastructure Overview

```
┌─────────────────────────────────────────────────┐
│                  Vercel (GRU1)                    │
│  ┌───────────────┐  ┌───────────────────────┐   │
│  │ Next.js SSR   │  │ Edge Middleware        │   │
│  │ (Node.js 20)  │  │ (Auth + Rate Limit)   │   │
│  └───────────────┘  └───────────────────────┘   │
│  ┌───────────────┐  ┌───────────────────────┐   │
│  │ API Routes    │  │ Static Assets (CDN)   │   │
│  │ (Serverless)  │  │ (Global Edge Cache)   │   │
│  └───────────────┘  └───────────────────────┘   │
└─────────────────────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────┐
│            Supabase (sa-east-1)                   │
│  ┌──────────┐ ┌──────┐ ┌───────┐ ┌──────────┐  │
│  │PostgreSQL│ │ Auth │ │Storage│ │Edge Funcs│  │
│  │  + RLS   │ │      │ │ (S3)  │ │  (Deno)  │  │
│  └──────────┘ └──────┘ └───────┘ └──────────┘  │
└─────────────────────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────┐
│             External Services                     │
│  ┌────────┐ ┌────────┐ ┌───────┐ ┌──────────┐  │
│  │ OpenAI │ │PostHog │ │Resend │ │MercadoPago│ │
│  └────────┘ └────────┘ └───────┘ └──────────┘  │
└─────────────────────────────────────────────────┘
```

### CI/CD Pipeline (GitHub Actions)

```yaml
# Trigger: Push to main or PR
jobs:
  quality:
    - npm run lint
    - npm run typecheck
    - npm run test
    - npm run build

  e2e:
    needs: quality
    - Deploy preview to Vercel
    - Run Playwright against preview URL

  deploy:
    needs: e2e
    if: github.ref == 'refs/heads/main'
    - Vercel auto-deploys via GitHub integration
    - Supabase migrations via supabase db push
```

### Environment Variable Strategy

| Variable | Where Set | Rotation |
|----------|-----------|----------|
| `NEXT_PUBLIC_SUPABASE_URL` | Vercel env (all) | Never (project-scoped) |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Vercel env (all) | On security incident |
| `SUPABASE_SERVICE_ROLE_KEY` | Vercel env (server only) | Quarterly |
| `OPENAI_API_KEY` | Vercel env (server only) | Monthly or on leak |
| `POSTHOG_KEY` | Vercel env (all) | Never (public) |
| `RESEND_API_KEY` | Vercel env (server only) | Quarterly |

### Domain & SSL

- **Domain:** fiscopilot.com.br (or fiscopilot.app)
- **DNS:** Cloudflare (free plan) → Vercel CNAME
- **SSL:** Auto via Vercel (Let's Encrypt)
- **CDN:** Vercel Edge Network (automatic for static assets)
- **Email domain:** noreply@fiscopilot.com.br (configure SPF/DKIM via Resend)

### Backup Strategy

| What | How | Frequency |
|------|-----|-----------|
| Database | Supabase auto daily backups (Pro plan) | Daily |
| Storage files | Supabase Storage (S3 redundancy) | Continuous |
| Code | GitHub | Every commit |
| Env vars | 1Password team vault | On change |

### Monitoring & Alerting

| Tool | Purpose | Alert On |
|------|---------|----------|
| Vercel Analytics | Core Web Vitals, errors | LCP > 3s, error rate > 1% |
| PostHog | Product analytics, session replay | Activation drop > 20% |
| Supabase Dashboard | DB health, query performance | Connection pool > 80% |
| Sentry (optional) | Error tracking | Any unhandled exception |
| UptimeRobot (free) | Uptime monitoring | Site down > 30s |

### Rollback Strategy

1. **Code rollback:** Vercel instant rollback to previous deployment (one click in dashboard)
2. **Database rollback:** Point-in-time recovery via Supabase (Pro plan, up to 7 days)
3. **Feature flags:** Use PostHog feature flags to disable features without deploy
4. **Zero-downtime:** Vercel deployments are atomic (old version serves until new is ready)

---

## 5. 🤖 AI WORKFLOW OPTIMIZATION GUIDE

### Context Management Strategy

```
Session Start Template:
"I'm building FisCopilot, a Brazilian SMB SaaS. Current state:
- Last commit: [hash]
- Current phase: [N]
- Completed: [list]
- Working on: [current step]
- Key files: [list relevant files for this step]
- Tech: Next.js 14 App Router, Supabase, TypeScript, shadcn/ui, Tailwind
- Language: All UI text in Portuguese (pt-BR)
- Refer to: [paste relevant section of this guide]"
```

### Feeding Steps to AI Without Hitting Context Limits

1. **One step per session.** Copy the exact prompt from this guide into a fresh session.
2. **Include only relevant files.** Before each step, list which files the AI should read/reference.
3. **Use the output of the previous step as context.** Paste file tree + key file contents (not full files — just interfaces and imports).
4. **Never paste the full README.** Only paste the data model section if building DB schema, or the feature section if building UI.
5. **Split large steps.** If a step generates > 500 lines of code, split into sub-steps (e.g., "create the form component" then "create the server action" then "wire them together").

### Git Branching Strategy

```
main (production)
├── develop (staging)
│   ├── feat/phase-1-scaffold
│   ├── feat/phase-2-schema
│   ├── feat/phase-3-auth
│   ├── feat/phase-4-crm
│   ├── feat/phase-4-orders
│   ├── feat/phase-5-pix
│   ├── feat/phase-5-templates
│   ├── feat/phase-5-tasks
│   ├── feat/phase-6-fiscal
│   ├── feat/phase-6-profit
│   ├── feat/phase-7-social
│   ├── feat/phase-7-ai
│   ├── feat/phase-8-testing
│   └── feat/phase-8-deploy
```

**Commit convention:** `feat(module): description` / `fix(module): description`
**PR strategy:** One PR per sub-step, squash merge into develop, merge develop → main for deploy.

### When to Use `// TODO:` vs. Full Implementation

| Use TODO | Implement Fully |
|----------|----------------|
| External API integrations (WhatsApp Business API) | All CRUD operations |
| Payment provider webhooks | Auth flow |
| Push notifications | UI components |
| Email sending (for MVP, just log) | RLS policies |
| Complex AI features beyond MVP | Basic AI endpoints |
| Performance optimizations | Core business logic |
| V2+ features | Validation & error handling |

### Handling AI Hallucinations

| Issue | Detection | Fix |
|-------|-----------|-----|
| Wrong package version | `npm install` fails or shows deprecation | Specify exact version: `npm install package@^X.Y` |
| Deprecated API | Runtime warning in console | Check package changelog/docs before accepting |
| Non-existent Supabase method | TypeScript error | Reference Supabase JS docs v2 |
| Wrong Next.js pattern | Build error about Server/Client component | Verify with Next.js 14 App Router docs |
| Incorrect shadcn component API | Props don't match | Check shadcn/ui docs site |
| Made-up Tailwind class | Class not applied | Check Tailwind CSS docs |

### Dependency Conflict Resolution

```bash
# If npm install fails with peer dependency issues:
npm install --legacy-peer-deps  # Last resort only

# Better: pin versions explicitly
npm install react@18.2.0 react-dom@18.2.0 next@14.2.0

# Check for conflicts:
npm ls <package-name>
```

### Quality Checkpoints Between Phases

Before starting each new phase, verify:

```bash
npm run lint          # Zero warnings
npm run typecheck     # Zero errors
npm run build         # Successful build
npm run test          # All tests pass
git status            # Clean working tree
```

---

## Summary: Estimated Timeline

| Phase | Sessions | Calendar Days (solo dev) |
|-------|----------|---------------------------|
| Phase 1: Scaffold | 1 | 1 day |
| Phase 2: Database | 1 | 1 day |
| Phase 3: Auth | 1 | 1-2 days |
| Phase 4: CRM + Orders | 2 | 3-4 days |
| Phase 5: Pix + Templates + Tasks | 2 | 3-4 days |
| Phase 6: Fiscal + Profit | 2 | 3-4 days |
| Phase 7: Social + AI + Polish | 2 | 3-4 days |
| Phase 8: Testing + Deploy | 2 | 2-3 days |
| **Total** | **~13 sessions** | **~3-4 weeks** |

---

This guide is ready for execution. Shall I begin implementing Phase 1, or would you like to adjust any architectural decisions (e.g., different region, different AI provider, different payment gateway) before we start?

# BookPilot MVP — B2B Accounting SaaS

## TL;DR

> **Quick Summary**: Build a production-grade B2B accounting SaaS MVP on the existing Next.js 15 + Convex + Clerk scaffold. Everything from the Convex schema to the full UI is greenfield — the only things already wired are Clerk auth, ConvexProviderWithClerk, and shadcn config.
>
> **Deliverables**:
>
> - Clerk org-based multi-tenancy with custom RBAC (Owner / Accountant / Viewer)
> - Clerk Billing tier gating (Free / Pro / Business)
> - Full Convex schema with org-scoped data isolation and audit trail
> - Invoicing module (CRUD, PDF, status lifecycle, recurring, public share link)
> - Expense tracking (log, categories, receipt upload via Convex storage)
> - Clients & Contacts directory
> - Dashboard + Reports (shadcn charts / Recharts)
> - App shell: sidebar nav, mobile-responsive layout, org switcher
>
> **Estimated Effort**: XL
> **Parallel Execution**: YES — 5 waves
> **Critical Path**: T1 (schema) → T2 (auth helpers) → T8–T10 (feature backends) → T15–T17 (feature UIs) → T21 (dashboard) → Final Wave

---

## Context

### Original Request

Build a QuickBooks/Xero-style B2B accounting SaaS MVP using the existing Next.js 15 + Convex + Clerk scaffold. Must include Clerk Organizations for multi-tenancy, custom RBAC roles, Clerk Billing for tier gating, invoicing with PDF generation, expense tracking with receipt uploads, client directory, and a dashboard with charts. Mobile responsive throughout. AI features (OCR receipt scanning) are a future afterthought — schema placeholder only.

### Current Project State

- **Already done**: Next.js 15 App Router scaffold, Convex connected (`glad-wolverine-761`), Clerk wired (`ConvexProviderWithClerk` + `ClerkProvider` in root layout), `convex/auth.config.ts` configured with `CLERK_JWT_ISSUER_DOMAIN`, shadcn/ui configured (radix-mira style, zinc base, Tailwind v4), only `components/ui/button.tsx` added
- **Placeholder only**: `convex/schema.ts` (just a `numbers` table), `app/page.tsx` (demo content), `convex/myFunctions.ts` (demo functions)
- **Not yet built**: middleware.ts, any routes, any Convex feature functions, any shadcn components beyond button

### Key Decisions

- **PDF generation**: `react-pdf` library via Convex Node.js action (`"use node"` file) — keeps PDF logic server-side in Convex, no Next.js server action needed
- **Email for invoices**: MVP = generate public link only; no email sending in v1 (avoids needing Resend setup)
- **Public invoice link**: Next.js route at `/invoice/[token]` served as a public page (no auth required), token stored in Convex invoice document
- **Charts**: shadcn chart components (built on Recharts) for all dashboard visualizations
- **Tier gating checks**: Done in Convex mutations via `identity.org_metadata` or Clerk plan feature flags; frontend uses `useOrganization()` + plan data for UI gating
- **Currency**: USD only for MVP (multi-currency placeholder comment in schema)
- **AI OCR**: Schema placeholder field only, no implementation

### Guardrails (from planning review)

- Every Convex query/mutation MUST call `getAuthOrThrow()` helper first — no exceptions
- Every table MUST have `orgId` field and `by_org_id` index — queries always `withIndex`
- Viewers CANNOT call any mutation — throw `ConvexError("Unauthorized")` server-side
- No client-side-only auth enforcement — all role checks in Convex functions
- PDF generation in Convex action only (Node.js runtime) — never in client bundle
- Public invoice route is the ONLY unauthenticated data access path — use a secure random token
- No cross-org data access — every query scoped by `orgId` derived from JWT, never from args
- shadcn components only — no custom CSS component implementations
- No `filter()` in Convex queries — always use indexes
- No `.collect()` without `.take()` bound

---

## Work Objectives

### Core Objective

Implement the complete BookPilot MVP: a multi-tenant B2B accounting SaaS where each Clerk organization represents one business, with full invoicing, expense tracking, client management, and financial reporting — all with org-scoped data isolation enforced server-side.

### Concrete Deliverables

- `middleware.ts` — Clerk route protection + org enforcement
- `convex/schema.ts` — full production schema (users, clients, invoices, invoice_items, expenses, audit_logs, org_settings)
- `convex/lib/auth.ts` — shared auth helper used by every function
- `convex/invoices.ts`, `convex/expenses.ts`, `convex/clients.ts`, `convex/reports.ts`, `convex/files.ts`, `convex/crons.ts`
- `app/(auth)/` — Clerk sign-in/sign-up pages
- `app/(onboarding)/` — org creation + role setup flow
- `app/(app)/` — protected app shell with sidebar, all feature pages
- `app/invoice/[token]/page.tsx` — public invoice view
- All required shadcn components installed and used
- Mobile-responsive layout throughout

### Definition of Done

- [ ] `pnpm build` succeeds with zero TypeScript errors
- [ ] Clerk sign-up → org creation → dashboard flow works end-to-end
- [ ] A Viewer-role user cannot create an invoice (throws server-side)
- [ ] An invoice created by Org A is not visible to Org B
- [ ] A recurring invoice is auto-generated by the Convex cron
- [ ] Public invoice link works without authentication
- [ ] Receipt image uploads and is stored in Convex, scoped to org
- [ ] Dashboard charts render with real data

### Must Have

- Clerk B2B Organizations as multi-tenancy primitive
- Custom org roles: `org:owner`, `org:accountant`, `org:viewer`
- Tier gating: Free (5 clients / 10 invoices / 1 user), Pro (unlimited + recurring + reports), Business (unlimited + AI placeholder + multi-currency placeholder)
- `orgId` on every table, enforced in every Convex function
- Audit log on all create/edit/delete mutations
- Mobile-responsive UI (sidebar collapses to bottom nav or hamburger on mobile)

### Must NOT Have (Guardrails)

- No AI OCR implementation — schema field placeholder only
- No email sending — public link sharing only for v1
- No multi-currency — USD hardcoded, placeholder comment in schema
- No client-side-only auth — all checks in Convex
- No `filter()` in Convex queries — use indexes
- No `as any` or `@ts-ignore` in TypeScript
- No custom CSS component implementations — shadcn only
- No cross-org data reads — every query scoped by `orgId` from JWT
- No userId/orgId accepted as function args for auth — always from `ctx.auth.getUserIdentity()`
- No `.collect()` on unbounded tables — always `.take()` or paginate

---

## Verification Strategy

> **ZERO HUMAN INTERVENTION** — ALL verification is agent-executed.

### Test Decision

- **Infrastructure exists**: NO (no test framework configured yet)
- **Automated tests**: None for MVP (add later)
- **Framework**: N/A
- **Agent-Executed QA**: YES — every task has Playwright/curl/bash scenarios

### QA Policy

- **Frontend/UI**: Playwright — navigate, interact, assert DOM, screenshot
- **API/Backend**: Bash (curl) or Convex dev dashboard checks
- **Auth flows**: Playwright — full sign-in flow
- Evidence saved to `.sisyphus/evidence/task-{N}-{scenario}.{ext}`

---

## Execution Strategy

### Parallel Execution Waves

```
Wave 1 (Foundation — start immediately, all independent):
├── Task 1:  Convex schema (full production schema) [unspecified-high]
├── Task 2:  Clerk org roles + middleware.ts [quick]
├── Task 3:  App shell layout + navigation (sidebar, mobile) [visual-engineering]
├── Task 4:  Install shadcn components needed across app [quick]
├── Task 5:  Auth pages (sign-in, sign-up, org onboarding) [visual-engineering]

Wave 2 (Backend — after Task 1 + 2):
├── Task 6:  Convex auth helper + users table sync [quick]
├── Task 7:  Clients backend (CRUD functions) [quick]
├── Task 8:  Invoices backend (CRUD + status + public token) [unspecified-high]
├── Task 9:  Expenses backend (CRUD + file storage) [unspecified-high]
├── Task 10: Reports/aggregation queries [unspecified-high]
├── Task 11: Org settings backend + tier gating helpers [quick]

Wave 3 (Feature UIs — after Wave 2 + Task 3 + 4):
├── Task 12: Clients UI (directory, detail view, outstanding balance) [visual-engineering]
├── Task 13: Invoices UI (list, create/edit form, detail view) [visual-engineering]
├── Task 14: Expenses UI (list, log form, receipt upload) [visual-engineering]
├── Task 15: Invoice PDF generation (Convex Node action + react-pdf) [unspecified-high]
├── Task 16: Recurring invoices (Convex cron + scheduler) [quick]

Wave 4 (Advanced Features — after Wave 3):
├── Task 17: Public invoice page (app/invoice/[token]) [visual-engineering]
├── Task 18: Dashboard page (charts, KPI cards) [visual-engineering]
├── Task 19: Reports pages (P&L, cash flow, expense breakdown) [visual-engineering]
├── Task 20: Org settings UI (members, roles, billing/plan page) [visual-engineering]
└── Task 21: Clerk Billing webhook → sync plan to Convex org_settings [unspecified-high]

Wave FINAL (after ALL tasks — 4 parallel reviews):
├── Task F1: Plan compliance audit [oracle]
├── Task F2: Code quality + TypeScript check [unspecified-high]
├── Task F3: Real manual QA — full user flows [unspecified-high]
├── Task F4: Security + data isolation audit [deep]
→ Present results → Get explicit user okay
```

### Dependency Matrix

| Task | Depends On | Blocks               |
| ---- | ---------- | -------------------- |
| 1    | —          | 6,7,8,9,10,11        |
| 2    | —          | 6,7,8,9,10,11        |
| 3    | —          | 12,13,14,17,18,19,20 |
| 4    | —          | 12,13,14,17,18,19,20 |
| 5    | 2          | —                    |
| 6    | 1,2        | 7,8,9,10,11,12,13,14 |
| 7    | 1,2,6      | 12                   |
| 8    | 1,2,6      | 13,15,16,17          |
| 9    | 1,2,6      | 14                   |
| 10   | 1,2,6      | 18,19                |
| 11   | 1,2,6      | 20                   |
| 12   | 3,4,6,7    | F3                   |
| 13   | 3,4,6,8    | 15,16,17,F3          |
| 14   | 3,4,6,9    | F3                   |
| 15   | 8,13       | 17                   |
| 16   | 8,13       | F3                   |
| 17   | 3,4,15     | F3                   |
| 18   | 3,4,10     | F3                   |
| 19   | 3,4,10     | F3                   |
| 20   | 3,4,11     | F3                   |
| 21   | 11         | 20                   |

### Agent Dispatch Summary

- **Wave 1** (5 tasks): T1→`unspecified-high`, T2→`quick`, T3→`visual-engineering`, T4→`quick`, T5→`visual-engineering`
- **Wave 2** (6 tasks): T6→`quick`, T7→`quick`, T8→`unspecified-high`, T9→`unspecified-high`, T10→`unspecified-high`, T11→`quick`
- **Wave 3** (5 tasks): T12→`visual-engineering`, T13→`visual-engineering`, T14→`visual-engineering`, T15→`unspecified-high`, T16→`quick`
- **Wave 4** (5 tasks): T17→`visual-engineering`, T18→`visual-engineering`, T19→`visual-engineering`, T20→`visual-engineering`, T21→`unspecified-high`
- **Final** (4 tasks): F1→`oracle`, F2→`unspecified-high`, F3→`unspecified-high`[+`playwright`], F4→`deep`

---

## TODOs

- [ ] 1. Full Convex Production Schema

  **What to do**:
  - Replace the placeholder `convex/schema.ts` entirely
  - Delete the `numbers` table
  - Define ALL tables with proper validators, indexes, and orgId isolation:
    ```
    users          — tokenIdentifier, orgId, name, email, role, createdAt
    org_settings   — orgId (unique), companyName, companyEmail, companyAddress, logoStorageId?, taxRate, currency("USD"), plan("free"|"pro"|"business")
    clients        — orgId, name, email, phone?, address?, notes?, createdAt, createdBy
    invoices       — orgId, clientId, invoiceNumber, status("draft"|"sent"|"viewed"|"paid"|"overdue"), issueDate, dueDate, subtotal, taxRate, taxAmount, total, notes?, publicToken (unique random string), isRecurring, recurringInterval?("weekly"|"monthly"), nextRecurringDate?, createdAt, createdBy, updatedAt
    invoice_items  — orgId, invoiceId, description, quantity, unitPrice, amount
    expenses       — orgId, amount, currency("USD"), category, description, date, receiptStorageId?, receiptScanned(false), aiExtractedData?(null placeholder), createdAt, createdBy
    audit_logs     — orgId, userId, action, entityType, entityId, metadata, timestamp
    ```
  - Add correct indexes:
    - All tables: `.index("by_org_id", ["orgId"])`
    - users: `.index("by_token_identifier", ["tokenIdentifier"])`, `.index("by_org_and_token", ["orgId", "tokenIdentifier"])`
    - clients: `.index("by_org_id", ["orgId"])`
    - invoices: `.index("by_org_id", ["orgId"])`, `.index("by_org_and_client", ["orgId", "clientId"])`, `.index("by_org_and_status", ["orgId", "status"])`, `.index("by_public_token", ["publicToken"])`, `.index("by_recurring", ["isRecurring", "nextRecurringDate"])`
    - invoice_items: `.index("by_invoice", ["invoiceId"])`, `.index("by_org_id", ["orgId"])`
    - expenses: `.index("by_org_id", ["orgId"])`, `.index("by_org_and_date", ["orgId", "date"])`
    - audit_logs: `.index("by_org_id", ["orgId"])`, `.index("by_org_and_entity", ["orgId", "entityType", "entityId"])`
  - Delete `convex/myFunctions.ts` (it's a demo placeholder)

  **Must NOT do**:
  - Do NOT use `v.array()` for line items inside the invoice document — they are a separate `invoice_items` table
  - Do NOT add `filter()` — all queries use indexes
  - Do NOT add any AI OCR implementation — `aiExtractedData` is a `v.optional(v.null())` placeholder only
  - Do NOT add userId or orgId as auth arguments — they come from JWT

  **Recommended Agent Profile**:
  - **Category**: `quick`
    - Reason: Schema writing is a well-defined, single-file task with clear structure
  - **Skills**: [`convex-setup-auth`]
    - `convex-setup-auth`: Contains Convex guidelines for correct schema patterns, index naming conventions, and type validators

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1 (with Tasks 2, 3, 4, 5)
  - **Blocks**: Tasks 6, 7, 8, 9, 10, 11 (all backend functions depend on schema)
  - **Blocked By**: None (can start immediately)

  **References**:
  - `convex/_generated/ai/guidelines.md` — Convex schema guidelines, validator types, index naming rules (lines 134–141)
  - `convex/schema.ts` — current placeholder to replace entirely
  - `convex/myFunctions.ts` — delete this file, it's demo-only

  **Acceptance Criteria**:
  - [ ] `convex/schema.ts` exports a schema with all 7 tables defined
  - [ ] Every table has `orgId: v.string()` field
  - [ ] Every table has at minimum a `by_org_id` index
  - [ ] `invoices` table has `publicToken` field with `by_public_token` index
  - [ ] `invoice_items` is a separate table (not array inside invoice)
  - [ ] `convex/myFunctions.ts` is deleted
  - [ ] `pnpm build` passes after schema change (Convex redeploys cleanly)

  **QA Scenarios**:

  ```
  Scenario: Schema deploys without errors
    Tool: Bash
    Steps:
      1. Run: npx convex dev --until-success (or check convex dashboard)
      2. Assert: no schema validation errors in output
    Expected Result: All 7 tables visible in Convex dashboard
    Evidence: .sisyphus/evidence/task-1-schema-deploy.txt

  Scenario: TypeScript types are correct
    Tool: Bash
    Steps:
      1. Run: pnpm build
      2. Assert: exit code 0, no TypeScript errors
    Expected Result: Build succeeds
    Evidence: .sisyphus/evidence/task-1-tsc.txt
  ```

  **Commit**: YES (Wave 1 group)
  - Message: `feat(schema): define full production Convex schema with org isolation`
  - Files: `convex/schema.ts`, deleted `convex/myFunctions.ts`

- [ ] 2. Clerk Middleware + Route Protection + Org Roles Setup

  **What to do**:
  - Create `middleware.ts` at project root with Clerk's `clerkMiddleware`:
    ```typescript
    import { clerkMiddleware, createRouteMatcher } from "@clerk/nextjs/server";
    const isPublicRoute = createRouteMatcher([
      "/",
      "/sign-in(.*)",
      "/sign-up(.*)",
      "/invoice/(.*)",
    ]);
    export default clerkMiddleware(async (auth, req) => {
      if (!isPublicRoute(req)) await auth.protect();
    });
    export const config = {
      matcher: [
        "/((?!_next|[^?]*\\.(?:html?|css|js(?!on)|jpe?g|webp|png|gif|svg|ttf|woff2?|ico|csv|docx?|xlsx?|zip|webmanifest)).*)",
        "/(api|trpc)(.*)",
      ],
    };
    ```
  - Document (in plan comments) the manual Clerk Dashboard steps needed:
    1. In Clerk Dashboard → Organizations → Enable Organizations
    2. Create custom roles: `org:owner`, `org:accountant`, `org:viewer`
    3. Create permissions: `org:invoice:manage`, `org:expense:manage`, `org:client:manage`, `org:reports:view`, `org:members:manage`
    4. Assign permissions to roles (Owner gets all, Accountant gets manage perms, Viewer gets reports:view only)
    5. In Clerk Dashboard → JWT Templates → Create "convex" template that includes `org_id`, `org_role`, `org_permissions` in claims
  - Update `app/layout.tsx` to add `afterSignInUrl="/dashboard"` and `afterSignUpUrl="/onboarding"` to ClerkProvider
  - Create `lib/clerk.ts` with role-check constants:
    ```typescript
    export const ROLES = {
      OWNER: "org:owner",
      ACCOUNTANT: "org:accountant",
      VIEWER: "org:viewer",
    } as const;
    export const PERMISSIONS = {
      INVOICE_MANAGE: "org:invoice:manage",
      EXPENSE_MANAGE: "org:expense:manage",
      CLIENT_MANAGE: "org:client:manage",
      REPORTS_VIEW: "org:reports:view",
      MEMBERS_MANAGE: "org:members:manage",
    } as const;
    ```

  **Must NOT do**:
  - Do NOT implement role checks client-side only — this task sets up the Clerk Dashboard config and middleware, Convex enforces server-side
  - Do NOT protect `/invoice/[token]` route — it must be public
  - Do NOT add `CLERK_WEBHOOK_SECRET` setup — not needed for MVP

  **Recommended Agent Profile**:
  - **Category**: `quick`
    - Reason: Single file creation (middleware.ts) + small updates to existing files + documentation of manual steps
  - **Skills**: [`convex-setup-auth`]
    - `convex-setup-auth`: References Clerk integration patterns and gotchas

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1 (with Tasks 1, 3, 4, 5)
  - **Blocks**: Tasks 5, 6, 7, 8, 9, 10, 11
  - **Blocked By**: None

  **References**:
  - `app/layout.tsx` — update ClerkProvider props (afterSignInUrl, afterSignUpUrl)
  - `.agents/skills/convex-setup-auth/references/clerk.md` — Clerk + Convex integration patterns and gotchas
  - Official Clerk middleware docs: https://clerk.com/docs/references/nextjs/clerk-middleware
  - Official Clerk org roles docs: https://clerk.com/docs/organizations/roles-permissions

  **Acceptance Criteria**:
  - [ ] `middleware.ts` exists at project root
  - [ ] Navigating to `/dashboard` without auth redirects to sign-in
  - [ ] Navigating to `/invoice/anything` does NOT redirect (public)
  - [ ] `lib/clerk.ts` exports ROLES and PERMISSIONS constants
  - [ ] `app/layout.tsx` updated with afterSignInUrl and afterSignUpUrl

  **QA Scenarios**:

  ```
  Scenario: Unauthenticated user is redirected from protected route
    Tool: Bash (curl)
    Steps:
      1. curl -I http://localhost:3000/dashboard (no auth cookie)
      2. Assert: response is 307 redirect to /sign-in
    Expected Result: HTTP 307 with Location: /sign-in
    Evidence: .sisyphus/evidence/task-2-middleware-redirect.txt

  Scenario: Public invoice route is accessible without auth
    Tool: Bash (curl)
    Steps:
      1. curl -I http://localhost:3000/invoice/some-token
      2. Assert: response is NOT a redirect to /sign-in (200 or page render)
    Expected Result: HTTP 200 (even if page shows "invoice not found")
    Evidence: .sisyphus/evidence/task-2-public-route.txt
  ```

  **Commit**: YES (Wave 1 group)
  - Message: `feat(auth): add Clerk middleware, route protection, role constants`
  - Files: `middleware.ts`, `lib/clerk.ts`, `app/layout.tsx`

- [ ] 3. App Shell Layout + Navigation (Sidebar + Mobile Responsive)

  **What to do**:
  - Create `app/(app)/layout.tsx` — the protected app shell route group
  - Create `components/layout/sidebar.tsx` — desktop sidebar with:
    - BookPilot logo/brand at top
    - Org switcher (Clerk `<OrganizationSwitcher />`)
    - Nav links: Dashboard, Invoices, Expenses, Clients, Reports, Settings
    - User button at bottom (`<UserButton />`)
    - Active state highlighting
  - Create `components/layout/mobile-nav.tsx` — mobile bottom tab bar (visible on <768px):
    - Icons + labels for: Dashboard, Invoices, Expenses, Clients, More (sheet for Settings/Reports)
  - Create `components/layout/header.tsx` — top header bar (mobile: hamburger + title; desktop: hidden or breadcrumb)
  - The `(app)/layout.tsx` should use CSS grid: sidebar (fixed, 240px) + main content area
  - On mobile (`md:` breakpoint): sidebar hidden, bottom nav visible
  - All navigation items with lucide-react icons
  - Placeholder pages for each route: `app/(app)/dashboard/page.tsx`, `app/(app)/invoices/page.tsx`, `app/(app)/expenses/page.tsx`, `app/(app)/clients/page.tsx`, `app/(app)/reports/page.tsx`, `app/(app)/settings/page.tsx` — each just renders `<h1>Page Name</h1>` as placeholder (will be replaced in later tasks)

  **Must NOT do**:
  - Do NOT implement the actual page content (that's tasks 12–20)
  - Do NOT use custom CSS — use Tailwind utility classes and shadcn components only
  - Do NOT add auth checks here (middleware handles routing, Clerk components handle state)

  **Recommended Agent Profile**:
  - **Category**: `visual-engineering`
    - Reason: UI layout, responsive design, navigation component architecture
  - **Skills**: [`frontend-design`]
    - `frontend-design`: Design quality and mobile-responsive layout patterns

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1 (with Tasks 1, 2, 4, 5)
  - **Blocks**: Tasks 12, 13, 14, 17, 18, 19, 20
  - **Blocked By**: None

  **References**:
  - `components.json` — shadcn config (zinc base color, radix-mira style, Tailwind v4, aliases)
  - `app/layout.tsx` — root layout with ClerkProvider + ConvexClientProvider (do not modify, just inherit)
  - `components/ui/button.tsx` — existing button component (pattern reference)
  - Clerk components: `<OrganizationSwitcher />`, `<UserButton />` from `@clerk/nextjs`
  - shadcn Sheet component for mobile "More" menu

  **Acceptance Criteria**:
  - [ ] `app/(app)/layout.tsx` renders sidebar on desktop
  - [ ] Sidebar has all 6 nav items with lucide icons
  - [ ] Org switcher visible in sidebar
  - [ ] On 375px viewport: sidebar is hidden, bottom nav bar is visible
  - [ ] All 6 placeholder route pages render without error
  - [ ] Active nav item is visually highlighted

  **QA Scenarios**:

  ```
  Scenario: Desktop sidebar renders correctly
    Tool: Playwright
    Steps:
      1. Sign in with Clerk (use test credentials)
      2. Navigate to http://localhost:3000/dashboard
      3. Assert: element with data-testid="sidebar" or .sidebar class is visible
      4. Assert: text "Dashboard", "Invoices", "Expenses", "Clients", "Reports", "Settings" all visible
      5. Screenshot: full page
    Expected Result: Sidebar visible with all 6 nav items
    Evidence: .sisyphus/evidence/task-3-desktop-sidebar.png

  Scenario: Mobile bottom nav renders on small viewport
    Tool: Playwright
    Steps:
      1. Set viewport to 375x812 (iPhone SE)
      2. Navigate to http://localhost:3000/dashboard (signed in)
      3. Assert: sidebar element is NOT visible (display: none or hidden)
      4. Assert: bottom nav bar IS visible with Dashboard, Invoices, Expenses, Clients icons
      5. Screenshot
    Expected Result: Bottom nav visible, sidebar hidden
    Evidence: .sisyphus/evidence/task-3-mobile-nav.png
  ```

  **Commit**: YES (Wave 1 group)
  - Message: `feat(shell): app shell layout with sidebar, mobile bottom nav, placeholder pages`
  - Files: `app/(app)/layout.tsx`, `components/layout/sidebar.tsx`, `components/layout/mobile-nav.tsx`, `components/layout/header.tsx`, `app/(app)/*/page.tsx` (6 placeholder pages)

- [ ] 4. Install Required shadcn Components

  **What to do**:
  - Install the following shadcn components using `pnpm dlx shadcn@latest add <name>`:
    - `card` — dashboard KPI cards, data display panels
    - `dialog` — modals for create/edit forms
    - `sheet` — mobile slide-over panels, mobile "more" menu
    - `table` — invoices list, clients list, expenses list
    - `form` — all create/edit forms (react-hook-form integration)
    - `input` — form inputs
    - `select` — dropdowns (status, category, role)
    - `badge` — invoice status badges
    - `tabs` — dashboard tabs (monthly/quarterly/yearly)
    - `dropdown-menu` — row action menus (edit, delete, view)
    - `avatar` — user avatars in org member list
    - `separator` — layout separators
    - `skeleton` — loading states
    - `toast` (sonner) — success/error notifications
    - `chart` — shadcn chart wrapper (Recharts) for dashboard
    - `calendar` — date picker for invoice/expense dates
    - `popover` — used by calendar/date picker
    - `command` — used by combobox for client search
    - `label` — form labels
    - `textarea` — notes fields
    - `alert` — tier limit warnings, error states
    - `progress` — tier usage indicators
  - After install, verify all components exist in `components/ui/`
  - Note: shadcn chart requires `recharts` — install if not already: `pnpm add recharts`
  - Note: shadcn form requires `react-hook-form` and `zod` — install: `pnpm add react-hook-form @hookform/resolvers zod`

  **Must NOT do**:
  - Do NOT modify shadcn component internals — use them as-is
  - Do NOT install Recharts directly/manually — let shadcn handle the chart component
  - Do NOT install date-fns unless shadcn requires it (check after install)

  **Recommended Agent Profile**:
  - **Category**: `quick`
    - Reason: Pure package installation via CLI commands
  - **Skills**: []

  **Parallelization**:
  - **Can Run In Parallel**: YES
  - **Parallel Group**: Wave 1 (with Tasks 1, 2, 3, 5)
  - **Blocks**: Tasks 12, 13, 14, 17, 18, 19, 20
  - **Blocked By**: None

  **References**:
  - `components.json` — shadcn config (style: radix-mira, aliases)
  - `components/ui/button.tsx` — existing component (shows correct format)
  - shadcn docs: https://ui.shadcn.com/docs/components

  **Acceptance Criteria**:
  - [ ] All listed components exist in `components/ui/`
  - [ ] `recharts` in dependencies
  - [ ] `react-hook-form`, `@hookform/resolvers`, `zod` in dependencies
  - [ ] `pnpm build` still passes after installs

  **QA Scenarios**:

  ```
  Scenario: All shadcn components installed
    Tool: Bash
    Steps:
      1. ls components/ui/ | wc -l
      2. Assert: at least 21 files (button + 20 new)
    Expected Result: 21+ component files in components/ui/
    Evidence: .sisyphus/evidence/task-4-components.txt

  Scenario: Build passes after installs
    Tool: Bash
    Steps:
      1. pnpm build
      2. Assert: exit code 0
    Expected Result: Build succeeds
    Evidence: .sisyphus/evidence/task-4-build.txt
  ```

  **Commit**: YES (Wave 1 group)
  - Message: `feat(ui): install all required shadcn components and form/chart dependencies`
  - Files: `components/ui/*` (new files), `package.json`, `pnpm-lock.yaml`

- [ ] 5. Auth Pages (Sign-in, Sign-up, Org Onboarding)

  **What to do**:
  - Create `app/(auth)/sign-in/[[...sign-in]]/page.tsx` — Clerk `<SignIn />` component centered on page, BookPilot branding
  - Create `app/(auth)/sign-up/[[...sign-up]]/page.tsx` — Clerk `<SignUp />` component, BookPilot branding
  - Create `app/(auth)/layout.tsx` — centered layout for auth pages (full-height centered card)
  - Create `app/(onboarding)/onboarding/page.tsx` — org creation flow:
    - If user has no org: show "Create your organization" form (company name input)
    - On submit: use Clerk `useOrganizationList().createOrganization()` then redirect to `/dashboard`
    - If user already has org: redirect to `/dashboard`
    - Style: clean centered card, BookPilot branding
  - Create `app/(onboarding)/layout.tsx` — same centered layout
  - Update `next.config.ts` with Clerk env variable patterns if needed
  - Add `NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in`, `NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up`, `NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/dashboard`, `NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/onboarding` to `.env.local`

  **Must NOT do**:
  - Do NOT build a custom auth form — use Clerk's hosted components
  - Do NOT implement org membership logic beyond creation — Clerk handles invites natively

  **Recommended Agent Profile**:
  - **Category**: `visual-engineering`
    - Reason: Auth page styling and onboarding UX
  - **Skills**: [`convex-setup-auth`]
    - `convex-setup-auth`: Clerk Next.js auth page patterns and env var setup

  **Parallelization**:
  - **Can Run In Parallel**: YES (after Task 2 sets middleware)
  - **Parallel Group**: Wave 1 (with Tasks 1, 2, 3, 4) — can start same wave since middleware is also Wave 1
  - **Blocks**: — (standalone, no dependents blocked by this)
  - **Blocked By**: Task 2 (middleware must define public routes first)

  **References**:
  - `.agents/skills/convex-setup-auth/references/clerk.md` — Clerk Next.js page patterns
  - `app/layout.tsx` — root layout with ClerkProvider (inherited)
  - Clerk Next.js docs: https://clerk.com/docs/references/nextjs/overview
  - Clerk `<SignIn />` component docs: https://clerk.com/docs/components/authentication/sign-in

  **Acceptance Criteria**:
  - [ ] `/sign-in` renders Clerk SignIn component without error
  - [ ] `/sign-up` renders Clerk SignUp component without error
  - [ ] `/onboarding` redirects to `/dashboard` if user already has an org
  - [ ] `/onboarding` shows org creation form if user has no org
  - [ ] Clerk env vars for URL routing added to `.env.local`

  **QA Scenarios**:

  ```
  Scenario: Sign-in page renders
    Tool: Playwright
    Steps:
      1. Navigate to http://localhost:3000/sign-in
      2. Assert: Clerk SignIn component visible (look for email input or social login buttons)
      3. Screenshot
    Expected Result: Sign-in form visible with BookPilot branding
    Evidence: .sisyphus/evidence/task-5-signin.png

  Scenario: Onboarding redirects authenticated user with org
    Tool: Playwright
    Steps:
      1. Sign in with a user that already has an org
      2. Navigate to http://localhost:3000/onboarding
      3. Assert: redirected to /dashboard
    Expected Result: URL is /dashboard after navigation
    Evidence: .sisyphus/evidence/task-5-onboarding-redirect.png
  ```

  **Commit**: YES (Wave 1 group)
  - Message: `feat(auth): sign-in, sign-up, and org onboarding pages`
  - Files: `app/(auth)/`, `app/(onboarding)/`, `.env.local` (env var additions only)

- [ ] 6. Convex Auth Helper + Users Table Sync

  **What to do**:
  - Create `convex/lib/auth.ts` — shared auth helpers used by EVERY Convex function:

    ```typescript
    // getAuthOrThrow: validates user is authenticated AND part of an org
    // Returns { userId (tokenIdentifier), orgId, orgRole }
    // Throws ConvexError if not authenticated or no org context
    export async function getAuthOrThrow(ctx: QueryCtx | MutationCtx) { ... }

    // requirePermission: checks org role against required permission
    // Throws ConvexError("Unauthorized") if role lacks permission
    export async function requirePermission(ctx: MutationCtx, permission: string) { ... }

    // logAudit: writes to audit_logs table
    export async function logAudit(ctx: MutationCtx, args: {
      orgId: string, userId: string, action: string,
      entityType: string, entityId: string, metadata?: Record<string, string>
    }) { ... }
    ```

  - The `orgId` comes from `identity.org_id` in the JWT claims (set by Clerk JWT template)
  - The `orgRole` comes from `identity.org_role` in the JWT claims
  - Create `convex/users.ts` — user sync functions:
    - `getOrCreateUser` mutation: called from frontend after auth, upserts user record into `users` table using `tokenIdentifier`
    - `getCurrentUser` query: returns current user's Convex document
    - `listOrgMembers` query: returns all users for the authenticated org (for settings page)
  - Create `convex/lib/tier.ts` — tier gating helpers:

    ```typescript
    // checkTierLimit: queries org_settings for plan, checks against limits
    // Throws ConvexError with upgrade message if over limit
    export async function checkInvoiceLimit(ctx: MutationCtx, orgId: string) { ... }
    export async function checkClientLimit(ctx: MutationCtx, orgId: string) { ... }
    export async function checkUserLimit(ctx: MutationCtx, orgId: string) { ... }
    ```

    - Free limits: 5 clients, 10 invoices/month, 1 user
    - Pro limits: unlimited, 5 users
    - Business: unlimited all

  **Must NOT do**:
  - Do NOT accept `userId` or `orgId` as function arguments for auth — always from `ctx.auth.getUserIdentity()`
  - Do NOT use `identity.subject` alone — use `identity.tokenIdentifier`
  - Do NOT put tier checking in client code — server-side only

  **Recommended Agent Profile**:
  - **Category**: `quick`
    - Reason: Well-defined helper functions with clear signatures
  - **Skills**: [`convex-setup-auth`]
    - `convex-setup-auth`: Exact patterns for getUserIdentity(), tokenIdentifier usage, and auth helper design

  **Parallelization**:
  - **Can Run In Parallel**: NO — must wait for schema
  - **Parallel Group**: Wave 2 (first task, blocks all others in wave)
  - **Blocks**: Tasks 7, 8, 9, 10, 11, 12, 13, 14
  - **Blocked By**: Tasks 1 (schema), 2 (middleware/roles constants)

  **References**:
  - `convex/_generated/ai/guidelines.md:143-178` — Auth guidelines, tokenIdentifier usage, ConvexError patterns
  - `convex/schema.ts` (Task 1 output) — users, audit_logs table shapes
  - `lib/clerk.ts` (Task 2 output) — PERMISSIONS constants to reference
  - `.agents/skills/convex-setup-auth/references/clerk.md` — orgId from JWT claims pattern

  **Acceptance Criteria**:
  - [ ] `convex/lib/auth.ts` exports `getAuthOrThrow`, `requirePermission`, `logAudit`
  - [ ] `convex/lib/tier.ts` exports tier checking helpers
  - [ ] `convex/users.ts` exports `getOrCreateUser`, `getCurrentUser`, `listOrgMembers`
  - [ ] All functions have argument validators
  - [ ] `getAuthOrThrow` throws `ConvexError` (not plain Error) when unauthenticated

  **QA Scenarios**:

  ```
  Scenario: getAuthOrThrow rejects unauthenticated calls
    Tool: Bash (Convex dev console or test)
    Steps:
      1. Call getCurrentUser without auth token
      2. Assert: ConvexError thrown with "Not authenticated" message
    Expected Result: ConvexError thrown, not a silent null
    Evidence: .sisyphus/evidence/task-6-auth-error.txt

  Scenario: User is upserted on first sign-in
    Tool: Playwright
    Steps:
      1. Sign in with a fresh Clerk test account
      2. Trigger getOrCreateUser from frontend
      3. Check Convex dashboard: users table has a record for this tokenIdentifier
    Expected Result: User document exists in Convex users table
    Evidence: .sisyphus/evidence/task-6-user-sync.png
  ```

  **Commit**: YES (Wave 2 group)
  - Message: `feat(auth): Convex auth helpers, user sync, and tier gating functions`
  - Files: `convex/lib/auth.ts`, `convex/lib/tier.ts`, `convex/users.ts`

- [ ] 7. Clients Backend (Convex CRUD Functions)

  **What to do**:
  - Create `convex/clients.ts` with full CRUD:
    - `listClients` query: returns paginated clients for org, sorted by name. Uses `withIndex("by_org_id")`
    - `getClient` query: returns single client by ID, validates orgId matches
    - `createClient` mutation: validates Owner/Accountant role, checks Free tier 5-client limit, inserts client, logs audit
    - `updateClient` mutation: validates Owner/Accountant role, patches client, logs audit
    - `deleteClient` mutation: validates Owner role only (not Accountant), checks no outstanding invoices, logs audit
    - `getClientStats` query: returns `{ totalInvoices, totalRevenue, outstandingBalance }` for a client by summing invoice totals
  - All functions call `getAuthOrThrow()` first
  - All queries filter by `orgId` from auth
  - `createClient` calls `checkClientLimit()` from tier helpers

  **Must NOT do**:
  - Do NOT use `.collect()` without `.take()` bound — use pagination or `.take(100)` max
  - Do NOT use `.filter()` — use `withIndex`
  - Do NOT accept orgId as an arg — derive from auth

  **Recommended Agent Profile**:
  - **Category**: `quick`
    - Reason: Standard CRUD pattern with well-defined schema
  - **Skills**: [`convex-setup-auth`]
    - `convex-setup-auth`: Auth helper usage patterns, orgId isolation patterns

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 8, 9, 10, 11 in Wave 2)
  - **Parallel Group**: Wave 2
  - **Blocks**: Task 12 (Clients UI)
  - **Blocked By**: Tasks 1, 2, 6

  **References**:
  - `convex/_generated/ai/guidelines.md:212-224` — Query guidelines (no filter, withIndex, take vs collect)
  - `convex/schema.ts` (Task 1) — clients, invoices table shapes for stats query
  - `convex/lib/auth.ts` (Task 6) — getAuthOrThrow, requirePermission, logAudit
  - `convex/lib/tier.ts` (Task 6) — checkClientLimit

  **Acceptance Criteria**:
  - [ ] `convex/clients.ts` exports 6 functions with argument validators
  - [ ] `listClients` is paginated (uses `paginationOptsValidator`)
  - [ ] `createClient` rejects if Free tier already has 5 clients
  - [ ] `deleteClient` throws if Accountant role (only Owner can delete)
  - [ ] All mutations write to audit_logs

  **QA Scenarios**:

  ```
  Scenario: Viewer cannot create a client
    Tool: Bash (curl to Convex HTTP API or Convex test)
    Steps:
      1. Get auth token for a Viewer-role user
      2. Call createClient mutation
      3. Assert: ConvexError thrown with "Unauthorized"
    Expected Result: Permission denied error
    Evidence: .sisyphus/evidence/task-7-viewer-blocked.txt

  Scenario: Free tier client limit enforced
    Tool: Bash
    Steps:
      1. Set org plan to "free" in org_settings
      2. Create 5 clients successfully
      3. Attempt to create 6th client
      4. Assert: ConvexError with tier limit message
    Expected Result: 6th client creation blocked with upgrade prompt
    Evidence: .sisyphus/evidence/task-7-tier-limit.txt
  ```

  **Commit**: YES (Wave 2 group)
  - Message: `feat(backend): clients CRUD with org isolation, RBAC, and tier gating`
  - Files: `convex/clients.ts`

- [ ] 8. Invoices Backend (CRUD + Status + Public Token + Invoice Numbers)

  **What to do**:
  - Create `convex/invoices.ts`:
    - `listInvoices` query: paginated, filterable by status. `withIndex("by_org_and_status")` or `by_org_id`
    - `getInvoice` query: by ID, validates orgId
    - `getInvoiceByToken` query: **no auth required** — looks up invoice by `publicToken` using `by_public_token` index, returns invoice + line items + client info for public view
    - `createInvoice` mutation: validates Owner/Accountant, checks invoice limit (Free: 10/month), auto-generates invoice number (format: `INV-{year}-{sequential}`), generates `publicToken` (use `crypto.randomUUID()`), inserts invoice + line items, logs audit
    - `updateInvoice` mutation: validates Owner/Accountant, patches invoice + replaces line items, logs audit. Cannot update if status is "paid"
    - `deleteInvoice` mutation: validates Owner only. Cannot delete "paid" invoices
    - `updateInvoiceStatus` mutation: validates Owner/Accountant, transitions status (state machine: draft→sent, sent→viewed, sent→paid, sent→overdue, viewed→paid, viewed→overdue, overdue→paid). Logs audit.
    - `listInvoiceItems` query: returns items for an invoice (validates orgId)
    - Helper function `generateInvoiceNumber(ctx, orgId)`: counts existing invoices for org+year and returns next number
  - Invoice number auto-increment: query count of invoices for this org in current year, return `INV-${year}-${String(count + 1).padStart(4, '0')}`
  - `publicToken` must be a UUID generated at creation time

  **Must NOT do**:
  - Do NOT store line items as array in invoice document — they are in separate `invoice_items` table
  - Do NOT allow status transitions that skip states (no draft→paid directly)
  - Do NOT require auth for `getInvoiceByToken` — this is the public access path
  - Do NOT use `.collect()` without bounds

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
    - Reason: Complex state machine, public token logic, invoice numbering, multiple interacting functions
  - **Skills**: [`convex-setup-auth`]
    - `convex-setup-auth`: Auth patterns, orgId isolation

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 7, 9, 10, 11)
  - **Parallel Group**: Wave 2
  - **Blocks**: Tasks 13 (Invoices UI), 15 (PDF), 16 (Recurring), 17 (Public page)
  - **Blocked By**: Tasks 1, 2, 6

  **References**:
  - `convex/_generated/ai/guidelines.md:212-228` — Query + mutation guidelines
  - `convex/schema.ts` (Task 1) — invoices, invoice_items table shapes
  - `convex/lib/auth.ts` (Task 6) — getAuthOrThrow, requirePermission, logAudit
  - `convex/lib/tier.ts` (Task 6) — checkInvoiceLimit

  **Acceptance Criteria**:
  - [ ] `getInvoiceByToken` works without authentication
  - [ ] `createInvoice` generates unique `publicToken` (UUID)
  - [ ] Invoice numbers are sequential (INV-2026-0001 format)
  - [ ] Invalid status transitions are rejected (e.g. draft→paid throws error)
  - [ ] Line items are stored in `invoice_items` table, not as array in invoice
  - [ ] Free tier: 11th invoice in a month is rejected

  **QA Scenarios**:

  ```
  Scenario: Public token lookup works without auth
    Tool: Bash (curl)
    Steps:
      1. Create an invoice (authenticated), get its publicToken
      2. Call getInvoiceByToken with that token (no auth header)
      3. Assert: invoice data returned with client name, line items, totals
    Expected Result: Invoice data returned without auth
    Evidence: .sisyphus/evidence/task-8-public-token.txt

  Scenario: Invalid status transition rejected
    Tool: Bash
    Steps:
      1. Create invoice (status: draft)
      2. Call updateInvoiceStatus with status "paid" (skipping sent)
      3. Assert: ConvexError thrown
    Expected Result: Status transition rejected
    Evidence: .sisyphus/evidence/task-8-status-machine.txt
  ```

  **Commit**: YES (Wave 2 group)
  - Message: `feat(backend): invoices CRUD, status machine, public token, invoice numbering`
  - Files: `convex/invoices.ts`

- [ ] 9. Expenses Backend (CRUD + Convex File Storage)

  **What to do**:
  - Create `convex/expenses.ts`:
    - `listExpenses` query: paginated, filterable by category and date range. `withIndex("by_org_and_date")`
    - `getExpense` query: by ID, validates orgId
    - `createExpense` mutation: validates Owner/Accountant, inserts expense, logs audit
    - `updateExpense` mutation: validates Owner/Accountant, patches expense, logs audit
    - `deleteExpense` mutation: validates Owner/Accountant, if has receiptStorageId delete from storage too, logs audit
    - `generateUploadUrl` mutation: validates auth + Owner/Accountant role, calls `ctx.storage.generateUploadUrl()`, returns URL for direct-to-Convex upload
    - `saveReceiptStorageId` mutation: after client uploads receipt to the URL, saves the `storageId` to the expense record
    - `getReceiptUrl` query: validates orgId, calls `ctx.storage.getUrl(storageId)` and returns signed URL
  - Expense categories (as string enum in schema notes, not enforced by Convex — use v.string()):
    `rent | utilities | software | travel | meals | equipment | marketing | payroll | other`
  - The upload flow: frontend calls `generateUploadUrl` → uploads file directly → calls `saveReceiptStorageId`

  **Must NOT do**:
  - Do NOT store receipt file contents in the expense document — use Convex storage
  - Do NOT expose storage URLs without validating orgId first
  - Do NOT implement AI OCR — `aiExtractedData` field stays null

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
    - Reason: Convex file storage upload flow is non-trivial
  - **Skills**: [`convex-setup-auth`]
    - `convex-setup-auth`: Auth helpers, orgId isolation

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 7, 8, 10, 11)
  - **Parallel Group**: Wave 2
  - **Blocks**: Task 14 (Expenses UI)
  - **Blocked By**: Tasks 1, 2, 6

  **References**:
  - `convex/_generated/ai/guidelines.md:298-324` — File storage guidelines (getUrl, \_storage system table, Blob)
  - `convex/schema.ts` (Task 1) — expenses table shape
  - `convex/lib/auth.ts` (Task 6) — getAuthOrThrow, requirePermission, logAudit

  **Acceptance Criteria**:
  - [ ] `generateUploadUrl` requires authentication and Owner/Accountant role
  - [ ] `getReceiptUrl` validates orgId before returning URL
  - [ ] Receipt upload/delete flow works end-to-end
  - [ ] Expense categories stored as strings, not enum
  - [ ] Deleting an expense with a receipt also deletes the storage object

  **QA Scenarios**:

  ```
  Scenario: Receipt upload flow works
    Tool: Bash (curl)
    Steps:
      1. Call generateUploadUrl (authenticated, Accountant role)
      2. Assert: URL returned (starts with https://...convex.cloud)
      3. PUT a small test image to the returned URL
      4. Call saveReceiptStorageId with the storageId
      5. Call getReceiptUrl — assert a signed URL is returned
    Expected Result: Full upload flow completes, signed URL returned
    Evidence: .sisyphus/evidence/task-9-receipt-upload.txt

  Scenario: Viewer cannot log an expense
    Tool: Bash
    Steps:
      1. Call createExpense with Viewer auth token
      2. Assert: ConvexError("Unauthorized")
    Expected Result: Permission denied
    Evidence: .sisyphus/evidence/task-9-viewer-blocked.txt
  ```

  **Commit**: YES (Wave 2 group)
  - Message: `feat(backend): expenses CRUD with Convex file storage for receipts`
  - Files: `convex/expenses.ts`

- [ ] 10. Reports + Aggregation Queries

  **What to do**:
  - Create `convex/reports.ts`:
    - `getRevenueOverview` query: returns `{ totalRevenue, collectedRevenue, outstandingRevenue, overdueRevenue }` for a given period (month/quarter/year). Groups paid invoices by their payment date, sums totals
    - `getRevenueByMonth` query: returns array of `{ month: string, revenue: number }` for the past 12 months — for the revenue chart
    - `getProfitLoss` query: returns `{ totalRevenue, totalExpenses, netProfit }` for a period
    - `getExpensesByCategory` query: returns `{ category: string, total: number, count: number }[]` for a period — for the pie/donut chart
    - `getCashFlow` query: returns monthly `{ month, inflow, outflow }[]` for past 12 months
    - `getDashboardKPIs` query: single efficient query returning all KPI numbers for the dashboard header cards: `{ totalRevenue30d, invoicesPaid30d, invoicesOutstanding, invoicesOverdue, totalClients, totalExpenses30d }`
  - All queries use `withIndex` — no `.filter()`, no `.collect()` on large sets
  - For month grouping: convert `_creationTime` or `issueDate` to `YYYY-MM` string format
  - Note: Convex has no GROUP BY — implement aggregation in the handler using JS reduce() on a bounded `.take(1000)` or using a date-range index

  **Must NOT do**:
  - Do NOT use `.collect()` without bounds — use `.take(1000)` max for aggregations
  - Do NOT use `.filter()` — use date range indexes
  - Do NOT return unbounded arrays to the client

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
    - Reason: Aggregation logic without GROUP BY requires careful implementation
  - **Skills**: [`convex-setup-auth`]
    - `convex-setup-auth`: orgId isolation in queries

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 7, 8, 9, 11)
  - **Parallel Group**: Wave 2
  - **Blocks**: Tasks 18 (Dashboard UI), 19 (Reports UI)
  - **Blocked By**: Tasks 1, 2, 6

  **References**:
  - `convex/_generated/ai/guidelines.md:212-224` — Query guidelines, no filter, take bounds
  - `convex/schema.ts` (Task 1) — invoices (status, total, issueDate), expenses (amount, date, category) shapes
  - `convex/lib/auth.ts` (Task 6) — getAuthOrThrow

  **Acceptance Criteria**:
  - [ ] `getDashboardKPIs` returns all 6 KPI fields
  - [ ] `getRevenueByMonth` returns 12 data points
  - [ ] `getExpensesByCategory` returns grouped totals by category
  - [ ] All queries use `withIndex`, not `.filter()`
  - [ ] Pro tier check: reports queries throw for Free tier org (reports gated to Pro+)

  **QA Scenarios**:

  ```
  Scenario: getDashboardKPIs returns correct data
    Tool: Bash (Convex function call)
    Steps:
      1. Create 2 paid invoices ($100 each), 1 outstanding invoice ($50), 3 clients
      2. Call getDashboardKPIs
      3. Assert: totalRevenue30d >= 200, invoicesPaid30d >= 2, totalClients >= 3
    Expected Result: KPIs reflect inserted data
    Evidence: .sisyphus/evidence/task-10-kpis.txt

  Scenario: Free tier blocked from reports
    Tool: Bash
    Steps:
      1. Set org plan to "free"
      2. Call getRevenueByMonth
      3. Assert: ConvexError with tier upgrade message
    Expected Result: Reports blocked for Free tier
    Evidence: .sisyphus/evidence/task-10-tier-gate.txt
  ```

  **Commit**: YES (Wave 2 group)
  - Message: `feat(backend): reports and aggregation queries for dashboard and reports pages`
  - Files: `convex/reports.ts`

- [ ] 11. Org Settings Backend + Tier Gating Store

  **What to do**:
  - Create `convex/orgSettings.ts`:
    - `getOrgSettings` query: returns org_settings document for the current org (validated by orgId from auth). If none exists, return defaults.
    - `createOrgSettings` mutation: called during onboarding, inserts org_settings with companyName, plan defaults to "free"
    - `updateOrgSettings` mutation: validates Owner role only. Allows updating companyName, companyEmail, companyAddress, taxRate, logoStorageId
    - `generateLogoUploadUrl` mutation: validates Owner role, `ctx.storage.generateUploadUrl()` for logo upload
    - `saveLogoStorageId` mutation: saves logo storageId to org_settings after upload
    - `getLogoUrl` query: returns signed URL for org logo from storage
  - Note: `plan` field in org_settings is updated externally (by Clerk Billing webhook or manually). Do NOT allow mutation of `plan` from the app — it should only be set via a trusted internal mutation that would be called by a webhook handler in a future task.

  **Must NOT do**:
  - Do NOT allow clients to update their own `plan` field via a public mutation
  - Do NOT hardcode plan limits here — they are in `convex/lib/tier.ts` (Task 6)

  **Recommended Agent Profile**:
  - **Category**: `quick`
    - Reason: Simple CRUD for a single-document settings store
  - **Skills**: [`convex-setup-auth`]

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 7, 8, 9, 10)
  - **Parallel Group**: Wave 2
  - **Blocks**: Task 20 (Org Settings UI)
  - **Blocked By**: Tasks 1, 2, 6

  **References**:
  - `convex/schema.ts` (Task 1) — org_settings table shape
  - `convex/lib/auth.ts` (Task 6) — getAuthOrThrow, requirePermission
  - `convex/_generated/ai/guidelines.md:298-324` — file storage for logo

  **Acceptance Criteria**:
  - [ ] `getOrgSettings` returns null/defaults if no settings doc exists (no crash)
  - [ ] `updateOrgSettings` throws for non-Owner role
  - [ ] Logo upload/retrieve flow works (generateUrl → upload → save → getUrl)
  - [ ] `plan` field cannot be mutated through `updateOrgSettings`

  **QA Scenarios**:

  ```
  Scenario: Accountant cannot update org settings
    Tool: Bash
    Steps:
      1. Call updateOrgSettings with Accountant auth token
      2. Assert: ConvexError("Unauthorized")
    Expected Result: Permission denied
    Evidence: .sisyphus/evidence/task-11-settings-rbac.txt

  Scenario: getOrgSettings returns defaults for new org
    Tool: Bash
    Steps:
      1. Create a fresh org with no settings document
      2. Call getOrgSettings
      3. Assert: returns object with plan: "free" and empty company fields
    Expected Result: Safe defaults returned, no null pointer error
    Evidence: .sisyphus/evidence/task-11-defaults.txt
  ```

  **Commit**: YES (Wave 2 group)
  - Message: `feat(backend): org settings CRUD with logo upload and Owner-only protection`
  - Files: `convex/orgSettings.ts`

- [ ] 12. Clients UI (Directory, Detail View, Outstanding Balance)

  **What to do**:
  - Replace `app/(app)/clients/page.tsx` with full clients list:
    - Data table using shadcn `<Table>` component
    - Columns: Name, Email, Phone, Outstanding Balance, Total Invoices, Actions
    - "New Client" button (opens `<Dialog>` with create form) — hidden for Viewer role
    - Row action dropdown: View, Edit, Delete — Edit/Delete hidden for Viewer
    - Search input to filter clients by name (client-side filter on loaded data)
    - Empty state when no clients
    - Free tier: show progress bar "3/5 clients used" when approaching limit
  - Create `app/(app)/clients/[clientId]/page.tsx` — client detail:
    - Client info card (name, email, phone, address, notes)
    - Outstanding balance card with total owed
    - Invoice history table for this client (past invoices, status badges)
    - Edit button → same Dialog form as create (pre-filled)
  - Create `components/clients/client-form.tsx` — reusable form (create + edit):
    - Fields: name\*, email, phone, address, notes
    - Uses shadcn Form + react-hook-form + zod validation
  - Create `components/clients/client-status-card.tsx` — outstanding balance card
  - Status badges using shadcn `<Badge>` with color variants

  **Must NOT do**:
  - Do NOT show create/edit/delete buttons to Viewer role users (use `useOrganization()` to check role)
  - Do NOT implement server-side search — client-side filter only for MVP

  **Recommended Agent Profile**:
  - **Category**: `visual-engineering`
    - Reason: Data table, forms, responsive layout, status badges
  - **Skills**: [`frontend-design`]
    - `frontend-design`: High-quality table and form UI patterns

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 13, 14)
  - **Parallel Group**: Wave 3
  - **Blocks**: Final QA
  - **Blocked By**: Tasks 3, 4, 6, 7

  **References**:
  - `convex/clients.ts` (Task 7) — listClients, createClient, updateClient, deleteClient, getClientStats API
  - `convex/invoices.ts` (Task 8) — listInvoices for client detail page (filter by clientId)
  - `components/ui/` — table, dialog, form, input, badge, skeleton, alert, progress (Task 4 installs)
  - `app/(app)/layout.tsx` (Task 3) — app shell to render within
  - Clerk `useOrganization()` hook for role-based UI

  **Acceptance Criteria**:
  - [ ] Clients list renders with data table + columns
  - [ ] "New Client" dialog opens and submits successfully
  - [ ] Client detail page shows invoice history and outstanding balance
  - [ ] Viewer role user cannot see create/edit/delete controls
  - [ ] Free tier shows usage progress bar
  - [ ] Empty state shown when no clients
  - [ ] Mobile responsive: table scrolls horizontally on small screens

  **QA Scenarios**:

  ```
  Scenario: Create client flow works
    Tool: Playwright
    Steps:
      1. Navigate to /clients (signed in as Accountant)
      2. Click "New Client" button
      3. Fill form: name="Acme Corp", email="acme@test.com"
      4. Submit
      5. Assert: new client appears in table
      6. Screenshot
    Expected Result: Client visible in table after creation
    Evidence: .sisyphus/evidence/task-12-create-client.png

  Scenario: Viewer cannot see action buttons
    Tool: Playwright
    Steps:
      1. Sign in as Viewer role user
      2. Navigate to /clients
      3. Assert: "New Client" button NOT in DOM
      4. Assert: Edit and Delete buttons NOT in row actions
    Expected Result: No mutation buttons visible for Viewer
    Evidence: .sisyphus/evidence/task-12-viewer-ui.png
  ```

  **Commit**: YES (Wave 3 group)
  - Message: `feat(ui): clients directory, detail view, and outstanding balance`
  - Files: `app/(app)/clients/page.tsx`, `app/(app)/clients/[clientId]/page.tsx`, `components/clients/`

- [ ] 13. Invoices UI (List, Create/Edit Form, Detail View, Status Management)

  **What to do**:
  - Replace `app/(app)/invoices/page.tsx` with full invoices list:
    - Data table: Invoice #, Client, Issue Date, Due Date, Amount, Status, Actions
    - Status filter tabs: All | Draft | Sent | Viewed | Paid | Overdue
    - "New Invoice" button (Owner/Accountant only)
    - Status badge with color coding: draft=gray, sent=blue, viewed=purple, paid=green, overdue=red
    - Row actions: View, Edit (if not paid), Change Status, Delete (Owner only)
  - Create `app/(app)/invoices/new/page.tsx` — invoice creation form:
    - Client selector (combobox/select from client list)
    - Issue date, due date (shadcn Calendar/date picker)
    - Line items table: add/remove rows (description, qty, unit price → auto-calculated amount)
    - Tax rate field → auto-calculated tax amount + total
    - Notes field
    - Subtotal / Tax / Total summary card
    - "Save as Draft" + "Save & Send" actions (send = status set to "sent")
    - Recurring toggle: enable → select interval (weekly/monthly) → set next date
  - Create `app/(app)/invoices/[invoiceId]/page.tsx` — invoice detail:
    - Invoice header (number, dates, status badge)
    - Client info card
    - Line items table (read-only)
    - Tax + total summary
    - Status change button (dropdown with valid next states)
    - "Download PDF" button → calls PDF generation action, downloads blob
    - "Copy Public Link" button → copies `/invoice/{token}` URL to clipboard
    - Recurring info card (if recurring)
  - Create `components/invoices/invoice-form.tsx` — reusable line items form
  - Create `components/invoices/status-badge.tsx` — status badge with variants
  - Create `components/invoices/line-items-table.tsx` — dynamic add/remove rows

  **Must NOT do**:
  - Do NOT implement PDF rendering in the browser — the PDF download button calls the Convex action (Task 15)
  - Do NOT allow status transitions not defined in the state machine (validate client-side too)
  - Do NOT show edit/delete for paid invoices

  **Recommended Agent Profile**:
  - **Category**: `visual-engineering`
    - Reason: Complex form with dynamic line items, date pickers, multi-step state
  - **Skills**: [`frontend-design`]
    - `frontend-design`: Complex form patterns, data table design

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 12, 14)
  - **Parallel Group**: Wave 3
  - **Blocks**: Tasks 15, 16, 17
  - **Blocked By**: Tasks 3, 4, 6, 8

  **References**:
  - `convex/invoices.ts` (Task 8) — all invoice API functions
  - `convex/clients.ts` (Task 7) — listClients for the client selector
  - `components/ui/` — table, dialog, form, input, select, badge, calendar, popover, command, tabs (Task 4)
  - `components/layout/` (Task 3) — app shell

  **Acceptance Criteria**:
  - [ ] Invoice list renders with status filter tabs
  - [ ] New invoice form: line items can be added/removed dynamically
  - [ ] Tax and total auto-calculate when line items change
  - [ ] Status transitions only show valid next states
  - [ ] "Copy Public Link" copies correct `/invoice/{token}` URL
  - [ ] Recurring toggle shows interval selector when enabled
  - [ ] Mobile: invoice form is scrollable, line items work on touch

  **QA Scenarios**:

  ```
  Scenario: Create invoice with line items
    Tool: Playwright
    Steps:
      1. Navigate to /invoices/new
      2. Select client "Acme Corp"
      3. Add line item: "Web Design", qty 1, price $500
      4. Add line item: "Hosting", qty 12, price $10
      5. Set tax rate 10%
      6. Assert: subtotal shows $620, tax shows $62, total shows $682
      7. Click "Save as Draft"
      8. Assert: redirected to invoice detail, status shows "Draft"
    Expected Result: Invoice created with correct totals
    Evidence: .sisyphus/evidence/task-13-create-invoice.png

  Scenario: Status change flow
    Tool: Playwright
    Steps:
      1. Open a Draft invoice
      2. Click "Change Status" → select "Sent"
      3. Assert: status badge updates to "Sent" (blue)
      4. Click "Change Status" → assert "Draft" is NOT in options (can't go back)
    Expected Result: Status updates correctly, invalid transitions hidden
    Evidence: .sisyphus/evidence/task-13-status-change.png
  ```

  **Commit**: YES (Wave 3 group)
  - Message: `feat(ui): invoices list, create/edit form, detail view, status management`
  - Files: `app/(app)/invoices/`, `components/invoices/`

- [ ] 14. Expenses UI (List, Log Form, Receipt Upload)

  **What to do**:
  - Replace `app/(app)/expenses/page.tsx` with full expenses list:
    - Data table: Date, Description, Category, Amount, Receipt, Actions
    - Category filter (select dropdown)
    - Month filter (select: current month / last 3 months / this year)
    - "Log Expense" button → opens Dialog form (Owner/Accountant only)
    - Row actions: Edit, Delete
    - Total expenses summary card at top
  - Create `components/expenses/expense-form.tsx`:
    - Amount, currency (USD, locked for MVP)
    - Category (select: rent, utilities, software, travel, meals, equipment, marketing, payroll, other)
    - Description (textarea)
    - Date (calendar date picker)
    - Receipt upload: `<input type="file">` styled as drag-drop zone, accepts image/\* and application/pdf
    - Upload flow: call `generateUploadUrl` → upload file → call `saveReceiptStorageId`
    - Show upload progress indicator during upload
    - Show receipt thumbnail after upload
  - Create `components/expenses/receipt-preview.tsx`:
    - If expense has receipt: show thumbnail image or PDF icon with "View Receipt" link (opens signed URL in new tab)
    - AI OCR placeholder: small badge "AI Scan available on Business plan" (disabled, no functionality)

  **Must NOT do**:
  - Do NOT implement AI OCR — show a disabled "Business tier" badge only
  - Do NOT allow Viewer role to access the log form
  - Do NOT store the file as base64 in Convex document — use Convex storage

  **Recommended Agent Profile**:
  - **Category**: `visual-engineering`
    - Reason: File upload UX, receipt preview, category filters
  - **Skills**: [`frontend-design`]

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 12, 13)
  - **Parallel Group**: Wave 3
  - **Blocks**: Final QA
  - **Blocked By**: Tasks 3, 4, 6, 9

  **References**:
  - `convex/expenses.ts` (Task 9) — all expense API functions including upload flow
  - `components/ui/` — table, dialog, form, select, calendar, skeleton (Task 4)
  - Convex file storage upload pattern: generateUploadUrl → fetch PUT → saveStorageId

  **Acceptance Criteria**:
  - [ ] Expense list renders with category and month filters
  - [ ] Log expense form: all fields present and validate correctly
  - [ ] File upload: can select image, upload to Convex storage, receipt appears in row
  - [ ] Receipt thumbnail shown in table for expenses with receipts
  - [ ] AI scan placeholder shown but disabled
  - [ ] Viewer cannot see "Log Expense" button

  **QA Scenarios**:

  ```
  Scenario: Log expense with receipt upload
    Tool: Playwright
    Steps:
      1. Navigate to /expenses (Accountant role)
      2. Click "Log Expense"
      3. Fill: amount=250, category=software, description="GitHub Pro", date=today
      4. Upload a small PNG as receipt (use a fixture image)
      5. Submit form
      6. Assert: expense appears in table with receipt indicator
    Expected Result: Expense logged with receipt attached
    Evidence: .sisyphus/evidence/task-14-log-expense.png

  Scenario: Category filter works
    Tool: Playwright
    Steps:
      1. Create expenses in categories: software, travel, meals
      2. Select "software" in category filter
      3. Assert: only software expenses visible in table
    Expected Result: Filtered view shows only matching category
    Evidence: .sisyphus/evidence/task-14-filter.png
  ```

  **Commit**: YES (Wave 3 group)
  - Message: `feat(ui): expenses list, log form, and receipt upload`
  - Files: `app/(app)/expenses/page.tsx`, `components/expenses/`

- [ ] 15. Invoice PDF Generation (Convex Node.js Action + react-pdf)

  **What to do**:
  - Install `@react-pdf/renderer` package: `pnpm add @react-pdf/renderer`
  - Create `convex/pdf.ts` with `"use node"` directive at top (Node.js runtime required for react-pdf):
    - `generateInvoicePdf` action:
      - Args: `{ invoiceId: v.id("invoices") }`
      - Validates auth (getAuthOrThrow from ctx.runQuery equivalent — use internal query)
      - Fetches invoice, line items, client, and org settings (company name, address, logo URL)
      - Generates PDF using `@react-pdf/renderer` with `renderToBuffer()`
      - Returns the PDF as a base64 string (Convex can't return Blob from action to client)
      - PDF template includes: BookPilot/company logo, company name+address, invoice number, dates, client info, line items table, subtotal/tax/total, notes, payment terms
  - In the invoice detail page (Task 13): "Download PDF" button calls `generateInvoicePdf` action via `useAction()`, receives base64, converts to Blob, triggers browser download
  - Create `convex/pdf/template.tsx` — the react-pdf template component (separate file for the JSX)

  **Must NOT do**:
  - Do NOT put the action in the same file as queries/mutations (Node.js runtime restriction)
  - Do NOT return a raw Blob from the action — return base64 string
  - Do NOT use `ctx.db` inside the action — use `ctx.runQuery(internal.pdf.getInvoiceData, ...)`
  - Do NOT add `"use node"` to any file that also exports queries or mutations

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
    - Reason: Node.js action, react-pdf setup, base64 encoding, cross-runtime data fetching
  - **Skills**: [`convex-setup-auth`]

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Task 16)
  - **Parallel Group**: Wave 3 (after Task 8 backend and Task 13 UI scaffold)
  - **Blocks**: Task 17 (public invoice needs PDF download too)
  - **Blocked By**: Tasks 8, 13

  **References**:
  - `convex/_generated/ai/guidelines.md:230-246` — Action guidelines, "use node", no ctx.db in actions
  - `convex/_generated/ai/guidelines.md:75-98` — ctx.runQuery from actions
  - `convex/schema.ts` (Task 1) — invoices, invoice_items, clients, org_settings shapes
  - `convex/lib/auth.ts` (Task 6) — getAuthOrThrow pattern (adapt for action context)
  - react-pdf docs: https://react-pdf.org/

  **Acceptance Criteria**:
  - [ ] `convex/pdf.ts` has `"use node"` at top
  - [ ] `generateInvoicePdf` returns base64 string
  - [ ] PDF contains: invoice number, client name, line items, tax, total
  - [ ] "Download PDF" button in invoice detail page triggers download
  - [ ] Downloaded PDF opens correctly in a PDF viewer

  **QA Scenarios**:

  ```
  Scenario: PDF generates and downloads
    Tool: Playwright
    Steps:
      1. Navigate to an existing invoice detail page
      2. Click "Download PDF"
      3. Assert: download starts (listen for download event)
      4. Assert: downloaded file has .pdf extension
    Expected Result: PDF file downloaded successfully
    Evidence: .sisyphus/evidence/task-15-pdf-download.png

  Scenario: PDF contains correct invoice data
    Tool: Bash (manual verification)
    Steps:
      1. Call generateInvoicePdf action for invoice INV-2026-0001
      2. Decode base64, save as test.pdf
      3. Assert file size > 5KB (non-empty PDF)
    Expected Result: Valid PDF file produced
    Evidence: .sisyphus/evidence/task-15-pdf-file.txt
  ```

  **Commit**: YES (Wave 3 group)
  - Message: `feat(pdf): invoice PDF generation via Convex Node action and react-pdf`
  - Files: `convex/pdf.ts`, `convex/pdf/template.tsx`, `package.json`

- [ ] 16. Recurring Invoices (Convex Cron + Scheduler)

  **What to do**:
  - Create `convex/crons.ts`:
    - Define a cron job that runs daily (e.g. every 24 hours) using `crons.interval`
    - The cron calls `internal.recurring.processRecurringInvoices`
  - Create `convex/recurring.ts`:
    - `processRecurringInvoices` internalMutation:
      - Queries all invoices where `isRecurring: true` AND `nextRecurringDate <= now`
      - For each: create a NEW invoice document (copy of original but with new dates, status: "draft", new invoice number, new publicToken)
      - Copy all invoice_items from the original to the new invoice
      - Update the original invoice's `nextRecurringDate` to the next interval date
      - Log audit event for each generated invoice
    - Process in batches using `.take(50)` to avoid transaction limits
    - If more than 50 pending, schedule itself to continue: `ctx.scheduler.runAfter(0, internal.recurring.processRecurringInvoices, {})`
  - Update `convex/invoices.ts` (Task 8): when creating an invoice with `isRecurring: true`, require Pro/Business tier check

  **Must NOT do**:
  - Do NOT use `crons.daily` or `crons.weekly` helpers — use `crons.interval` only (per Convex guidelines)
  - Do NOT pass the cron function directly — use FunctionReference (`internal.recurring.processRecurringInvoices`)
  - Do NOT process unbounded sets in one transaction — use `.take(50)` + scheduler continuation

  **Recommended Agent Profile**:
  - **Category**: `quick`
    - Reason: Well-defined cron pattern with clear batch processing logic
  - **Skills**: [`convex-setup-auth`]
    - `convex-setup-auth`: Internal function patterns, Convex guidelines for crons

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Task 15)
  - **Parallel Group**: Wave 3
  - **Blocks**: Final QA
  - **Blocked By**: Tasks 8, 13

  **References**:
  - `convex/_generated/ai/guidelines.md:248-273` — Cron guidelines (interval only, FunctionReference, registration pattern)
  - `convex/_generated/ai/guidelines.md:215-217` — Batch processing with scheduler.runAfter
  - `convex/schema.ts` (Task 1) — invoices (isRecurring, recurringInterval, nextRecurringDate), invoice_items shapes
  - `convex/lib/auth.ts` (Task 6) — logAudit helper

  **Acceptance Criteria**:
  - [ ] `convex/crons.ts` exports default crons object with daily interval
  - [ ] `processRecurringInvoices` is an `internalMutation` (not public)
  - [ ] New invoice is created with a new invoice number and new publicToken
  - [ ] Original invoice's `nextRecurringDate` is advanced by interval
  - [ ] Recurring requires Pro/Business tier (Free tier throws)

  **QA Scenarios**:

  ```
  Scenario: Recurring invoice is generated
    Tool: Bash (Convex dev console — manually trigger internal mutation)
    Steps:
      1. Create an invoice with isRecurring=true, recurringInterval="monthly", nextRecurringDate=now-1day
      2. Manually call internal.recurring.processRecurringInvoices via Convex dashboard
      3. Assert: new invoice document created with status="draft", new invoiceNumber
      4. Assert: original invoice's nextRecurringDate advanced by 1 month
    Expected Result: New invoice generated, original date updated
    Evidence: .sisyphus/evidence/task-16-recurring.txt

  Scenario: Cron job is registered
    Tool: Bash
    Steps:
      1. npx convex dev --until-success
      2. Check Convex dashboard → Scheduled Functions → assert cron visible
    Expected Result: Cron appears in Convex dashboard
    Evidence: .sisyphus/evidence/task-16-cron.png
  ```

  **Commit**: YES (Wave 3 group)
  - Message: `feat(recurring): Convex cron for automatic recurring invoice generation`
  - Files: `convex/crons.ts`, `convex/recurring.ts`

- [ ] 17. Public Invoice Page (No Auth Required)

  **What to do**:
  - Create `app/invoice/[token]/page.tsx` — a fully public (no auth required) invoice view:
    - Fetches invoice data via `getInvoiceByToken(token)` — no auth needed
    - If token not found: show "Invoice not found" 404-style page
    - If found: render a read-only, print-friendly invoice view:
      - Company name + logo (from org settings)
      - Invoice number, issue date, due date
      - "From" (company info) + "To" (client info) sections
      - Line items table
      - Subtotal / Tax / Total
      - Status badge (Draft/Sent/Paid/Overdue)
      - Notes
      - "Download PDF" button → calls `generateInvoicePdf` (needs auth? use the token to fetch, not auth)
    - Page has clean, professional styling (no app sidebar/nav)
    - Responsive: looks good on mobile for clients viewing on phone
    - Add Open Graph meta tags: "Invoice #{number} from {company}"
  - Note: PDF download from public page needs special handling — the generateInvoicePdf action requires auth. Solution: make a separate `generatePublicInvoicePdf` action that takes a `publicToken` instead of `invoiceId` and does not require auth. Mark it carefully.
  - This page is excluded from middleware protection (already handled in Task 2)

  **Must NOT do**:
  - Do NOT require Clerk authentication for this page
  - Do NOT expose org settings or other org data beyond what's needed for the invoice display
  - Do NOT show the app sidebar/nav on this page

  **Recommended Agent Profile**:
  - **Category**: `visual-engineering`
    - Reason: Professional invoice display, print-friendly styling, OG meta tags
  - **Skills**: [`frontend-design`]

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 18, 19, 20)
  - **Parallel Group**: Wave 4
  - **Blocks**: Final QA
  - **Blocked By**: Tasks 3, 4, 15 (PDF action)

  **References**:
  - `convex/invoices.ts` (Task 8) — `getInvoiceByToken` query (public, no auth)
  - `convex/pdf.ts` (Task 15) — `generateInvoicePdf` action (adapt for public token)
  - `middleware.ts` (Task 2) — `/invoice/(.*)` is in the public routes list
  - `app/(app)/invoices/[invoiceId]/page.tsx` (Task 13) — reference for invoice data structure

  **Acceptance Criteria**:
  - [ ] `/invoice/{valid-token}` renders invoice without requiring sign-in
  - [ ] `/invoice/{invalid-token}` renders "Invoice not found" gracefully
  - [ ] No app sidebar/nav visible on public page
  - [ ] Page is mobile responsive
  - [ ] Open Graph meta tags present with invoice number + company name
  - [ ] "Download PDF" works on public page

  **QA Scenarios**:

  ```
  Scenario: Public invoice renders without auth
    Tool: Playwright (incognito/no-cookies context)
    Steps:
      1. Get publicToken from an existing invoice
      2. Open new incognito browser tab
      3. Navigate to http://localhost:3000/invoice/{token}
      4. Assert: invoice content renders (invoice number, client name, line items visible)
      5. Assert: no redirect to /sign-in
      6. Screenshot
    Expected Result: Invoice visible without authentication
    Evidence: .sisyphus/evidence/task-17-public-invoice.png

  Scenario: Invalid token shows 404
    Tool: Playwright
    Steps:
      1. Navigate to http://localhost:3000/invoice/invalid-token-xyz
      2. Assert: "Invoice not found" message visible
      3. Assert: no error thrown (graceful handling)
    Expected Result: 404-style message, no crash
    Evidence: .sisyphus/evidence/task-17-404.png
  ```

  **Commit**: YES (Wave 4 group)
  - Message: `feat(public): public invoice view page with PDF download`
  - Files: `app/invoice/[token]/page.tsx`, `convex/pdf.ts` (updated for public PDF)

- [ ] 18. Dashboard Page (Charts, KPI Cards, Revenue Overview)

  **What to do**:
  - Replace `app/(app)/dashboard/page.tsx` with full dashboard:
    - Page title: "Dashboard" + org name
    - **KPI Cards row** (using shadcn `<Card>`): 4 cards:
      - Revenue this month (total paid invoices)
      - Outstanding (total sent/viewed invoices)
      - Overdue (total overdue invoices, red highlight)
      - Total Clients
    - **Revenue Chart** (shadcn `<ChartContainer>` → Recharts AreaChart):
      - 12-month revenue trend (area chart, monthly data from `getRevenueByMonth`)
      - Toggle: Monthly / Quarterly / Yearly (shadcn Tabs)
      - Pro/Business only — show upgrade prompt card for Free tier
    - **Outstanding vs Collected** (Recharts BarChart via shadcn Chart):
      - Side-by-side bars per month
    - **Recent Invoices** table (last 5 invoices with status):
      - Mini table: Invoice #, Client, Amount, Status
      - "View all" link to /invoices
    - **Top Clients** (by revenue): simple list card, top 5
    - Loading skeletons while data fetches
    - Mobile: cards stack vertically, charts are scrollable horizontally

  **Must NOT do**:
  - Do NOT hard-code chart data — all data from Convex queries
  - Do NOT show Revenue/Reports charts to Free tier users — show upgrade prompt

  **Recommended Agent Profile**:
  - **Category**: `visual-engineering`
    - Reason: Multiple chart types, KPI cards, complex dashboard layout
  - **Skills**: [`frontend-design`]

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 17, 19, 20)
  - **Parallel Group**: Wave 4
  - **Blocks**: Final QA
  - **Blocked By**: Tasks 3, 4, 10

  **References**:
  - `convex/reports.ts` (Task 10) — getDashboardKPIs, getRevenueByMonth, queries
  - `components/ui/chart` (Task 4) — shadcn chart component (Recharts wrapper)
  - `components/ui/card`, `tabs`, `skeleton`, `badge` (Task 4)
  - shadcn chart docs: https://ui.shadcn.com/docs/components/chart

  **Acceptance Criteria**:
  - [ ] 4 KPI cards render with real data (not hardcoded)
  - [ ] Revenue area chart renders with 12 months of data
  - [ ] Free tier sees upgrade prompt instead of charts
  - [ ] Loading skeletons shown while data loads
  - [ ] Mobile: all cards visible without horizontal overflow

  **QA Scenarios**:

  ```
  Scenario: Dashboard renders with data
    Tool: Playwright
    Steps:
      1. Sign in as Owner (Pro plan org with existing invoices)
      2. Navigate to /dashboard
      3. Wait for loading skeletons to disappear
      4. Assert: 4 KPI cards visible with non-zero values
      5. Assert: revenue chart renders (canvas element present)
      6. Screenshot full page
    Expected Result: All dashboard sections visible with real data
    Evidence: .sisyphus/evidence/task-18-dashboard.png

  Scenario: Free tier sees upgrade prompt for charts
    Tool: Playwright
    Steps:
      1. Sign in as Owner (Free plan org)
      2. Navigate to /dashboard
      3. Assert: revenue chart area shows "Upgrade to Pro" card instead of chart
    Expected Result: Upgrade prompt shown for Free users
    Evidence: .sisyphus/evidence/task-18-free-tier.png
  ```

  **Commit**: YES (Wave 4 group)
  - Message: `feat(dashboard): KPI cards, revenue charts, and recent activity`
  - Files: `app/(app)/dashboard/page.tsx`, `components/dashboard/`

- [ ] 19. Reports Pages (P&L, Cash Flow, Expense Breakdown)

  **What to do**:
  - Replace `app/(app)/reports/page.tsx` with reports hub:
    - **Tier gate**: if Free plan, show full-page upgrade prompt (Pro+ required for all reports)
    - Date range filter: This Month / Last 3 Months / This Year / Custom Range
    - Report tabs (shadcn Tabs): P&L | Cash Flow | Expense Breakdown | Invoice Summary
  - **Profit & Loss tab**:
    - Two metric cards: Total Revenue | Total Expenses
    - Net Profit card (revenue - expenses, green if positive, red if negative)
    - Simple bar chart: Revenue vs Expenses side-by-side by month
  - **Cash Flow tab**:
    - Area chart with two series: Cash In (invoice payments) + Cash Out (expenses) by month
    - Net cash flow summary card
  - **Expense Breakdown tab**:
    - Donut/pie chart by category (shadcn Chart → Recharts PieChart)
    - Table below: category | total | % of all expenses | count
  - **Invoice Summary tab**:
    - Summary stats: total invoiced, % paid, average payment time
    - Status breakdown bar chart

  **Must NOT do**:
  - Do NOT build this for Free tier — show upgrade gate
  - Do NOT hard-code chart data
  - Do NOT implement export to CSV/Excel — MVP has no export

  **Recommended Agent Profile**:
  - **Category**: `visual-engineering`
    - Reason: Multiple report tabs, chart types, date filtering
  - **Skills**: [`frontend-design`]

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 17, 18, 20)
  - **Parallel Group**: Wave 4
  - **Blocks**: Final QA
  - **Blocked By**: Tasks 3, 4, 10

  **References**:
  - `convex/reports.ts` (Task 10) — getProfitLoss, getCashFlow, getExpensesByCategory queries
  - `components/ui/chart`, `tabs`, `card`, `select` (Task 4)
  - Recharts PieChart for expense donut chart

  **Acceptance Criteria**:
  - [ ] Free tier sees upgrade gate (no chart content)
  - [ ] All 4 report tabs render without error
  - [ ] P&L shows correct net profit calculation
  - [ ] Expense donut chart shows categories with correct proportions
  - [ ] Date range filter changes all charts simultaneously

  **QA Scenarios**:

  ```
  Scenario: P&L report shows correct data
    Tool: Playwright
    Steps:
      1. Sign in as Owner (Pro plan)
      2. Navigate to /reports
      3. Click "P&L" tab
      4. Assert: Revenue card shows correct total (match Convex data)
      5. Assert: Expenses card shows correct total
      6. Screenshot
    Expected Result: P&L data matches inserted records
    Evidence: .sisyphus/evidence/task-19-pl.png

  Scenario: Free tier sees upgrade gate
    Tool: Playwright
    Steps:
      1. Sign in as Owner (Free plan)
      2. Navigate to /reports
      3. Assert: upgrade prompt visible, report content NOT visible
    Expected Result: Full-page upgrade prompt for Free tier
    Evidence: .sisyphus/evidence/task-19-upgrade-gate.png
  ```

  **Commit**: YES (Wave 4 group)
  - Message: `feat(reports): P&L, cash flow, expense breakdown, and invoice summary reports`
  - Files: `app/(app)/reports/page.tsx`, `components/reports/`

- [ ] 20. Org Settings UI (Members, Billing, Company Profile)

  **What to do**:
  - Replace `app/(app)/settings/page.tsx` with settings layout:
    - Settings tabs (shadcn Tabs): Company Profile | Team Members | Billing
  - **Company Profile tab** (Owner only):
    - Company name, email, address fields (pre-filled from org_settings)
    - Tax rate input (% — applied by default to new invoices)
    - Company logo upload (file input → Convex storage → save logoStorageId)
    - Save button
    - If Accountant/Viewer: read-only view
  - **Team Members tab** (Owner only for management):
    - List all org members (from Clerk `<OrganizationMemberList />` or `useOrganizationList()`)
    - Each member: avatar, name, email, role badge, "Change Role" dropdown (Owner only), "Remove" button (Owner only)
    - "Invite Member" button → opens Clerk `<OrganizationInvitationModal />` or custom invite flow using `useOrganizationList().inviteOrganizationMember()`
    - Show tier limit: Free = 1 user (show "Upgrade for more"), Pro = 5 users
    - If Accountant/Viewer: read-only list, no management controls
  - **Billing tab**:
    - Current plan card: Free / Pro / Business with features list
    - Upgrade button → links to Clerk Billing portal or Clerk hosted billing page
    - Usage indicators: clients used / limit, invoices this month / limit
    - Note: Actual payment processing handled by Clerk Billing — just link to Clerk's portal

  **Must NOT do**:
  - Do NOT build custom payment processing — link to Clerk Billing portal
  - Do NOT allow non-Owner to change roles or invite members
  - Do NOT implement custom invite UI if Clerk provides one — use Clerk components

  **Recommended Agent Profile**:
  - **Category**: `visual-engineering`
    - Reason: Multi-tab settings, org management, billing UI
  - **Skills**: [`frontend-design`]

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 17, 18, 19)
  - **Parallel Group**: Wave 4
  - **Blocks**: Final QA
  - **Blocked By**: Tasks 3, 4, 11

  **References**:
  - `convex/orgSettings.ts` (Task 11) — getOrgSettings, updateOrgSettings, logo upload API
  - `convex/users.ts` (Task 6) — listOrgMembers
  - Clerk `useOrganization()`, `<OrganizationSwitcher />`, org invite API
  - Clerk Billing docs: https://clerk.com/docs/billing/overview
  - `components/ui/tabs`, `card`, `avatar`, `dialog`, `form`, `badge` (Task 4)

  **Acceptance Criteria**:
  - [ ] All 3 settings tabs render without error
  - [ ] Company profile saves successfully (Owner role)
  - [ ] Logo upload flow works: select file → upload → logo shown
  - [ ] Team members list shows all org members with roles
  - [ ] "Invite Member" opens invite flow
  - [ ] Billing tab shows current plan with usage indicators
  - [ ] Accountant/Viewer sees read-only view (no save/manage buttons)

  **QA Scenarios**:

  ```
  Scenario: Owner updates company profile
    Tool: Playwright
    Steps:
      1. Sign in as Owner
      2. Navigate to /settings
      3. Update company name to "Acme Corp Ltd"
      4. Click Save
      5. Refresh page
      6. Assert: company name shows "Acme Corp Ltd" (persisted)
    Expected Result: Settings persisted to Convex
    Evidence: .sisyphus/evidence/task-20-settings-save.png

  Scenario: Accountant sees read-only settings
    Tool: Playwright
    Steps:
      1. Sign in as Accountant
      2. Navigate to /settings
      3. Assert: Save button NOT present in Company Profile tab
      4. Assert: "Invite Member" button NOT present in Team tab
    Expected Result: No management controls for Accountant
    Evidence: .sisyphus/evidence/task-20-accountant-readonly.png
  ```

  **Commit**: YES (Wave 4 group)
  - Message: `feat(settings): org settings UI with company profile, team management, and billing`
  - Files: `app/(app)/settings/page.tsx`, `components/settings/`

- [ ] 21. Clerk Billing Webhook → Sync Plan to Convex org_settings

  **What to do**:
  - Add `CLERK_WEBHOOK_SECRET` to `.env.local` (user must generate it in Clerk Dashboard → Webhooks)
  - Install `svix` for Clerk webhook signature verification: `pnpm add svix`
  - Create `convex/http.ts` — Convex HTTP router with a webhook endpoint:
    ```typescript
    import { httpRouter } from "convex/server";
    import { httpAction } from "./_generated/server";
    const http = httpRouter();
    http.route({
      path: "/clerk-webhook",
      method: "POST",
      handler: httpAction(async (ctx, req) => { ... })
    });
    export default http;
    ```
  - In the handler:
    1. Verify Clerk webhook signature using `svix` Webhook SDK:
       ```typescript
       import { Webhook } from "svix";
       const wh = new Webhook(process.env.CLERK_WEBHOOK_SECRET!);
       const payload = await wh.verify(body, headers); // throws if invalid
       ```
    2. Listen for these Clerk Billing event types:
       - `organizationMembership.created` / `organizationMembership.updated` — sync member count if needed
       - `subscription.created`, `subscription.updated`, `subscription.deleted` — the key events for plan sync
    3. On subscription events: extract `org_id` and `plan_id` (or `plan_name`) from the event payload. Map Clerk plan IDs to internal plan names: `free` / `pro` / `business`
    4. Call `ctx.runMutation(internal.orgSettings.updatePlanFromWebhook, { orgId, plan })` to update `org_settings.plan`
  - Create `convex/orgSettings.ts` addition — `updatePlanFromWebhook` internalMutation:
    - Args: `{ orgId: v.string(), plan: v.union(v.literal("free"), v.literal("pro"), v.literal("business")) }`
    - Upserts `org_settings` document for the org with new plan value
    - This is an `internalMutation` (not public) — only callable from the HTTP action
  - In Clerk Dashboard → Webhooks: create a new webhook pointing to `https://{CONVEX_SITE_URL}/clerk-webhook`, subscribe to `subscription.*` events
  - Document the manual setup steps clearly in a comment in `convex/http.ts`

  **Must NOT do**:
  - Do NOT make `updatePlanFromWebhook` a public mutation — it must be `internalMutation` only
  - Do NOT skip signature verification — reject requests without valid `svix-id`, `svix-timestamp`, `svix-signature` headers
  - Do NOT trust the `orgId` from the webhook payload without signature verification first
  - Do NOT use `"use node"` in `convex/http.ts` — `fetch()` is available in default Convex runtime and svix verification works without Node.js

  **Recommended Agent Profile**:
  - **Category**: `unspecified-high`
    - Reason: Webhook signature verification, Convex HTTP action setup, event mapping logic
  - **Skills**: [`convex-setup-auth`]
    - `convex-setup-auth`: Convex HTTP action patterns, internal mutation patterns

  **Parallelization**:
  - **Can Run In Parallel**: YES (with Tasks 17, 18, 19 in Wave 4 — only needs Task 11 backend)
  - **Parallel Group**: Wave 4
  - **Blocks**: Task 20 (Billing tab in settings can now show live plan from Clerk)
  - **Blocked By**: Task 11 (org_settings backend must exist)

  **References**:
  - `convex/_generated/ai/guidelines.md:3-17` — HTTP endpoint syntax (`httpRouter`, `httpAction`)
  - `convex/_generated/ai/guidelines.md:70-71` — `internalMutation` for private functions
  - `convex/orgSettings.ts` (Task 11) — existing org_settings functions to extend
  - `convex/schema.ts` (Task 1) — org_settings table shape (plan field)
  - `.env.local` — `NEXT_PUBLIC_CONVEX_SITE_URL` already present (use as webhook base URL)
  - Clerk webhook docs: https://clerk.com/docs/webhooks/overview
  - Clerk Billing events: https://clerk.com/docs/billing/webhooks
  - svix verification: https://docs.svix.com/receiving/verifying-payloads/how

  **Acceptance Criteria**:
  - [ ] `convex/http.ts` exists and exports a router with `/clerk-webhook` POST route
  - [ ] Webhook rejects requests with invalid or missing svix signature (returns HTTP 400)
  - [ ] `updatePlanFromWebhook` is an `internalMutation` (not exported as public)
  - [ ] On valid `subscription.updated` event: org's plan in `org_settings` updates correctly
  - [ ] Webhook URL documented in plan comments for Clerk Dashboard setup

  **QA Scenarios**:

  ```
  Scenario: Webhook rejects invalid signature
    Tool: Bash (curl)
    Steps:
      1. POST to https://{CONVEX_SITE_URL}/clerk-webhook with fake body, no svix headers
      2. Assert: HTTP 400 response
    Expected Result: Webhook rejects unsigned requests
    Evidence: .sisyphus/evidence/task-21-webhook-reject.txt

  Scenario: Valid subscription event updates plan
    Tool: Bash (curl — simulate Clerk webhook payload with correct svix signature)
    Steps:
      1. Generate a test webhook payload: { type: "subscription.updated", data: { org_id: "{testOrgId}", plan: "pro" } }
      2. Sign with CLERK_WEBHOOK_SECRET using svix test utility
      3. POST to /clerk-webhook with correct headers
      4. Assert: HTTP 200 response
      5. Query org_settings in Convex — assert plan is now "pro"
    Expected Result: Plan updated to "pro" in org_settings
    Evidence: .sisyphus/evidence/task-21-plan-sync.txt
  ```

  **Commit**: YES (Wave 4 group)
  - Message: `feat(billing): Clerk webhook handler to sync subscription plan to Convex`
  - Files: `convex/http.ts`, `convex/orgSettings.ts` (updated with internalMutation), `package.json` (svix added), `.env.local` (CLERK_WEBHOOK_SECRET placeholder)

---

## Final Verification Wave

> 4 review agents run in PARALLEL. ALL must APPROVE. Present consolidated results to user and get explicit "okay" before completing.

- [ ] F1. **Plan Compliance Audit** — `oracle`
      Read plan end-to-end. Verify every Must Have is implemented. Search for any Must NOT Have violations (filter() usage, as any, cross-org reads). Check evidence files exist in .sisyphus/evidence/. Compare all deliverables against plan.
      Output: `Must Have [N/N] | Must NOT Have [N/N] | Tasks [N/N] | VERDICT: APPROVE/REJECT`

- [ ] F2. **Code Quality Review** — `unspecified-high`
      Run `pnpm build` (tsc --noEmit). Check all convex functions have argument validators. Verify every table has orgId + by_org_id index. Check for console.log in prod code, commented-out code, unused imports, `as any`, `@ts-ignore`. Verify no `.filter()` used in Convex queries. Verify no `.collect()` without bounds.
      Output: `Build [PASS/FAIL] | Convex validators [N/N] | orgId isolation [N/N] | VERDICT`

- [ ] F3. **Real Manual QA** — `unspecified-high` + `playwright`
      Start dev server. Run full flows: Sign up → create org → invite member → set role → create client → create invoice → change status → generate PDF → view public link → log expense + upload receipt → view dashboard. Test role enforcement: sign in as Viewer → attempt to create invoice → assert server error. Test tier gating: assert Free plan blocks >5 clients. Save screenshots to .sisyphus/evidence/final-qa/.
      Output: `Flows [N/N pass] | Role enforcement [PASS/FAIL] | Tier gating [PASS/FAIL] | VERDICT`

- [ ] F4. **Security + Data Isolation Audit** — `deep`
      For every Convex function: verify it calls getAuthOrThrow() before any db access. Verify no function accepts userId/orgId as args for auth. Verify public invoice route uses token lookup only (no auth). Check audit_logs table is written on every create/update/delete. Verify Convex storage upload URL requires auth. Check no org's data is accessible from another org.
      Output: `Auth checks [N/N] | Org isolation [N/N] | Audit trail [N/N] | VERDICT`

---

## Commit Strategy

- **Wave 1**: `feat(foundation): schema, middleware, app shell, shadcn setup`
- **Wave 2**: `feat(backend): Convex functions for clients, invoices, expenses, reports`
- **Wave 3**: `feat(features): client/invoice/expense UIs, PDF generation, recurring invoices`
- **Wave 4**: `feat(dashboard): public invoice, dashboard charts, reports, org settings, billing webhook`
- **Final**: `chore(qa): fix issues from final verification wave`

---

## Success Criteria

### Verification Commands

```bash
pnpm build                          # Expected: Build successful, 0 errors
pnpm lint                           # Expected: 0 errors
# In Convex dashboard: check all functions have validators
# curl the public invoice URL without auth cookies → expect 200 with invoice data
```

### Final Checklist

- [ ] All "Must Have" features present and working
- [ ] All "Must NOT Have" guardrails verified absent
- [ ] `pnpm build` passes with zero TypeScript errors
- [ ] Org-scoped data isolation confirmed (Org A cannot see Org B data)
- [ ] Role enforcement confirmed server-side (Viewer cannot mutate)
- [ ] Tier gating enforced (Free plan blocks >5 clients)
- [ ] All shadcn chart components rendering real data
- [ ] Mobile responsive layout confirmed on 375px viewport

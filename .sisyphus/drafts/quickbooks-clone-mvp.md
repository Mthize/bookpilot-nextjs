# QuickBooks/Xero Clone - MVP Planning

## Project Overview

- **Project Name**: BookPilot
- **Type**: B2B Accounting SaaS (Multi-tenant)
- **Stack**: Next.js 16 + Convex + Clerk + shadcn/ui + Tailwind 4
- **Goal**: MVP with auth, RBAC, invoicing, expenses, clients, dashboard

---

## Phase 1: Discovery

### Current State (from exploration)

- Next.js 16 + React 19 + Tailwind 4
- Clerk provider in layout.tsx (partially configured)
- Convex with basic schema (numbers table as demo)
- shadcn installed but NOT initialized
- Basic auth flow in page.tsx (demo)

### Key Decisions Needed

1. **Organization Model**: Clerk Organizations vs custom org table?
2. **RBAC Implementation**: Store roles in Clerk metadata or Convex table?
3. **Data Isolation Strategy**: All queries filter by orgId
4. **Tier Gating**: Use Clerk Plans feature flags

### Exploration Findings

- **Stack**: Next.js 16, React 19, Tailwind 4, Convex 1.33.1, Clerk 6.x
- **shadcn**: Installed but NOT initialized (no components.json)
- **Convex**: Auth config exists but Clerk provider not fully enabled
- **No lib/components directories** - need to create

---

## Feature Categories

### Phase 1: Foundation (Must Have)

- [ ] Complete Clerk + Convex auth setup
- [ ] Enable Clerk Organizations
- [ ] Implement org-scoped data access
- [ ] RBAC (Owner, Accountant, Viewer)
- [ ] Initialize shadcn + core components

### Phase 2: Core Features

- [ ] Clients/Contacts management
- [ ] Invoicing (CRUD, PDF, templates)
- [ ] Expense tracking with categories
- [ ] Dashboard with charts

### Phase 3: Advanced

- [ ] Recurring invoices
- [ ] Public invoice links
- [ ] Tier-gating via Clerk Plans
- [ ] AI receipt scanning (placeholder)

---

## Open Questions (ANSWERED)

| Question                          | Options                       | Status               |
| --------------------------------- | ----------------------------- | -------------------- |
| Where to store org roles?         | Clerk metadata / Convex table | ✅ Convex Table      |
| How to sync Clerk orgs to Convex? | Webhooks / On-demand          | ✅ Clerk Webhooks    |
| How to enforce tier limits?       | Convex-based / Clerk Plans    | ✅ Clerk Plans       |
| Implement tier-gating in MVP?     | Yes / No                      | ✅ Defer until later |

### Confirmed Architecture

**RBAC**: Store roles in Convex `organizationMembers` table with fields: userId, orgId, role (Owner|Accountant|Viewer)

**Org Sync**: Use Clerk webhooks to sync organizations to Convex on create/update/delete events

**Tier Gating**: Use Clerk Plans feature flags (defer implementation)

**Data Isolation**:

- Every table has `orgId` field
- All queries filter by `ctx.auth.getOrganizationId()`
- Server-side enforcement via Convex functions
- Viewer role = read-only (no mutations)

---

## Notes

- Leaving AI features as afterthought (per user request)
- Mobile responsive required
- Use shadcn for all UI components

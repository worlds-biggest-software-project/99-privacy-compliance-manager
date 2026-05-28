# Privacy Compliance Manager — Development Plan

> Project: Privacy Compliance Manager (Candidate #99)
> Created: 2026-05-25
> Status: Phased development plan — ready for implementation

---

## Technology Decisions & Rationale

### Language & Runtime: TypeScript on Node.js (v22 LTS)

**Rationale:** The platform spans a REST/GraphQL API, a web-based compliance dashboard, a cookie consent banner SDK, background job workers, and data-system connectors. TypeScript provides full-stack type safety across all of these. The privacy compliance buyer persona includes both compliance teams (who need a polished UI) and engineering teams (who need an API-first integration experience). Node.js is the most natural runtime for this combination: server-side rendering for the dashboard, npm distribution for the consent SDK, and strong async I/O for concurrent data-system connector queries during DSR fulfillment.

Alternatives considered:
- **Go** — better raw performance for connector workers, but weaker ecosystem for full-stack web UI and SDK distribution. Could be used selectively for high-throughput connectors in later phases.
- **Python** — stronger ML/AI ecosystem for data classification, but weaker type safety and web framework maturity. AI classification will run as a separate service where Python is appropriate.

### Database: PostgreSQL 16

**Rationale:** All four data model suggestions converge on PostgreSQL as the primary store. The platform requires relational integrity for consent records and DSR audit trails, JSONB flexibility for multi-jurisdiction regulatory metadata, and mature Row Level Security for multi-tenant isolation. PostgreSQL's GIN indexes on JSONB columns enable performant queries on regulation-specific fields without schema migrations for each new jurisdiction.

**Data Model Choice: Hybrid Relational + JSONB (Suggestion 3) with selective Event Sourcing (from Suggestion 2) and Graph Layer (from Suggestion 4).**

Rationale for the hybrid approach:
- **Suggestion 3 (JSONB Hybrid) as the foundation** — ~20 tables, fastest path to MVP, handles multi-jurisdiction variability without schema migrations. The JSONB `regulation_metadata` pattern on consent records, DSR requests, and processing activities is the right trade-off for a platform that must support 130+ jurisdictions.
- **Suggestion 2 (Event Sourcing) selectively for consent and DSR** — consent records are already append-only by design (GDPR Article 7(1) proof). DSR lifecycle events are a natural event stream. Rather than full CQRS across the entire system, we apply event-sourcing principles to these two domains: consent records are immutable events, and DSR state transitions are recorded as events with the current state materialized in the dsr_request table. This provides the audit-trail guarantees of Suggestion 2 without the implementation complexity.
- **Suggestion 4 (Graph Layer) deferred to Phase 7** — the graph_node/graph_edge tables for data flow visualization and consent propagation tracing are valuable but not MVP. They will be added when data flow mapping and visual RoPA diagrams are built.
- **Suggestion 1 (Normalized Relational) avoided** — ~30 tables with junction tables for every many-to-many relationship is over-normalized for this domain. The JSONB hybrid achieves the same functionality with fewer tables and more flexibility.

### Web Framework: Next.js 15 (App Router)

**Rationale:** The compliance dashboard requires server-side rendering (SEO for public-facing privacy policy pages, fast initial load for compliance teams), API routes (REST endpoints for the consent SDK and OpenDSR interoperability), and React for the interactive dashboard. Next.js App Router provides all three in a single framework with strong TypeScript support.

### API Layer: tRPC + OpenAPI (via REST routes)

**Rationale:** tRPC provides end-to-end type safety between the Next.js frontend and backend for the dashboard. Separate REST routes with OpenAPI documentation serve the public API (consent SDK, OpenDSR, third-party integrations). This dual approach matches the two buyer personas: compliance teams get a polished type-safe UI, engineering teams get a standards-compliant REST API.

### Background Jobs: BullMQ on Redis

**Rationale:** DSR fulfillment requires coordinating parallel queries across multiple data systems with timeout handling, retry logic, and progress tracking. BullMQ provides exactly this: named queues, job progress events, configurable retries, and Redis-backed persistence. The DSR workflow engine dispatches one job per connected data system and aggregates results.

### Authentication: NextAuth.js v5 with OIDC

**Rationale:** Multi-tenant SaaS authentication with support for SSO (enterprise customers expect SAML/OIDC), magic link (compliance teams), and API keys (engineering integrations). NextAuth.js v5 provides this with minimal custom code. OIDC support aligns with the ISO/IEC 27701:2025 PIMS requirements for access control.

### Cookie Consent SDK: Vanilla JavaScript

**Rationale:** The consent banner must work on any website regardless of framework. It ships as a `<script>` tag that renders a configurable banner, manages IAB TCF v2.3 consent strings, detects W3C GPC signals, and communicates consent state to the platform API. Vanilla JS with no framework dependency ensures maximum compatibility and minimal bundle size.

### AI/ML Classification Service: Python (FastAPI)

**Rationale:** PII data classification in connected systems requires NLP and ML capabilities. Python's ecosystem (spaCy, Hugging Face transformers, scikit-learn) is unmatched for this. The classification service runs as a separate microservice that the Node.js connectors call via REST when scanning data systems. This isolates the ML dependency from the main application.

### Infrastructure & Deployment

- **Container-first:** Docker Compose for local development, Kubernetes manifests for production. Self-hosted-first positioning requires a clean container deployment story.
- **Object Storage:** S3-compatible (MinIO for self-hosted) for DSR response packages, document storage, and data exports.
- **Encryption:** AES-256-GCM for data-system connection credentials, with per-organization encryption keys stored in a separate key management service.
- **Testing:** Vitest for unit tests, Playwright for E2E, supertest for API integration tests.

---

## Project Structure

```
privacy-compliance-manager/
├── apps/
│   ├── web/                          # Next.js 15 dashboard application
│   │   ├── src/
│   │   │   ├── app/                  # App Router pages and layouts
│   │   │   │   ├── (auth)/           # Login, SSO, magic link
│   │   │   │   ├── (dashboard)/      # Protected dashboard routes
│   │   │   │   │   ├── consent/      # Consent management UI
│   │   │   │   │   ├── dsr/          # DSR workflow UI
│   │   │   │   │   ├── inventory/    # Data inventory & RoPA
│   │   │   │   │   ├── vendors/      # Vendor management
│   │   │   │   │   ├── assessments/  # PIA/DPIA workflows
│   │   │   │   │   ├── ai-systems/   # AI governance
│   │   │   │   │   ├── notices/      # Privacy notices
│   │   │   │   │   └── settings/     # Org settings
│   │   │   │   ├── (public)/         # Public routes
│   │   │   │   │   ├── dsr-portal/   # Data subject request portal
│   │   │   │   │   └── privacy/      # Published privacy notices
│   │   │   │   └── api/              # REST API routes
│   │   │   │       ├── v1/
│   │   │   │       │   ├── consent/  # Consent SDK endpoints
│   │   │   │       │   ├── dsr/      # DSR/OpenDSR endpoints
│   │   │   │       │   ├── opendsr/  # OpenDSR v3 interop
│   │   │   │       │   └── webhooks/ # Callback endpoints
│   │   │   │       └── trpc/         # tRPC router
│   │   │   ├── components/           # React components
│   │   │   ├── hooks/                # React hooks
│   │   │   └── lib/                  # Client utilities
│   │   └── public/
│   │
│   ├── consent-sdk/                  # Vanilla JS cookie consent banner
│   │   ├── src/
│   │   │   ├── banner.ts            # Banner rendering
│   │   │   ├── tcf.ts               # IAB TCF v2.3 string encoding
│   │   │   ├── gpc.ts               # W3C GPC signal detection
│   │   │   ├── api.ts               # Platform API communication
│   │   │   └── index.ts             # SDK entry point
│   │   └── rollup.config.js
│   │
│   └── classifier/                   # Python PII classification service
│       ├── src/
│       │   ├── main.py              # FastAPI application
│       │   ├── classifiers/         # PII detection models
│       │   ├── connectors/          # Data system connectors
│       │   └── schemas/             # Pydantic models
│       ├── requirements.txt
│       └── Dockerfile
│
├── packages/
│   ├── db/                           # Database schema, migrations, client
│   │   ├── migrations/              # SQL migration files
│   │   ├── seed/                    # Seed data (jurisdictions, regulations)
│   │   └── src/
│   │       ├── schema.ts            # Drizzle ORM schema definitions
│   │       ├── client.ts            # Database client
│   │       └── types.ts             # Generated types
│   │
│   ├── core/                         # Shared business logic
│   │   └── src/
│   │       ├── consent/             # Consent domain logic
│   │       ├── dsr/                 # DSR domain logic
│   │       ├── inventory/           # Data inventory logic
│   │       ├── jurisdiction/        # Jurisdiction & regulation logic
│   │       └── vendor/              # Vendor management logic
│   │
│   ├── connectors/                   # Data system connector library
│   │   └── src/
│   │       ├── base.ts              # Base connector interface
│   │       ├── postgresql.ts        # PostgreSQL connector
│   │       ├── mysql.ts             # MySQL connector
│   │       ├── salesforce.ts        # Salesforce connector
│   │       ├── aws-s3.ts            # AWS S3 connector
│   │       └── snowflake.ts         # Snowflake connector
│   │
│   ├── queue/                        # BullMQ job definitions
│   │   └── src/
│   │       ├── dsr-worker.ts        # DSR fulfillment worker
│   │       ├── scan-worker.ts       # Data system scan worker
│   │       └── consent-worker.ts    # Consent propagation worker
│   │
│   └── shared/                       # Shared types, constants, utilities
│       └── src/
│           ├── types/               # Shared TypeScript types
│           ├── constants/           # Regulation codes, jurisdiction data
│           └── validation/          # Zod schemas for JSONB validation
│
├── docker-compose.yml                # Local development environment
├── docker-compose.prod.yml           # Production compose
├── turbo.json                        # Turborepo configuration
├── package.json                      # Root package.json (workspaces)
└── tsconfig.base.json               # Shared TypeScript config
```

---

## Phase Dependency Graph

```
Phase 1: Foundation & Auth
    │
    ├──► Phase 2: Consent Management
    │       │
    │       └──► Phase 5: Consent SDK & TCF
    │
    ├──► Phase 3: DSR Workflow
    │       │
    │       └──► Phase 6: Data System Connectors & Discovery
    │               │
    │               └──► Phase 8: AI Classification Service
    │
    ├──► Phase 4: Data Inventory & RoPA
    │       │
    │       └──► Phase 7: Data Flow Graph & Visualization
    │
    ├──► Phase 9: Assessments & Vendor Risk
    │
    └──► Phase 10: AI Governance & Multi-Regulation Dashboard

    Phase 11: OpenDSR Interoperability & API Hardening
        (depends on: Phase 3, Phase 6)

    Phase 12: Self-Hosted Deployment & Production Readiness
        (depends on: all prior phases)
```

---

## Phase 1: Foundation, Auth & Multi-Tenancy

**Goal:** Establish the monorepo, database schema foundation, authentication, multi-tenant isolation, and the dashboard shell. After this phase, a user can sign up, create an organization, invite team members, and see an empty dashboard.

**Duration:** 3-4 weeks

### Task 1.1: Monorepo Scaffolding

**What:** Initialize the Turborepo monorepo with workspace configuration, shared TypeScript config, ESLint, Prettier, and the directory structure defined above. Create the `apps/web`, `packages/db`, `packages/core`, and `packages/shared` workspaces.

**Design:**
```json
// turbo.json
{
  "$schema": "https://turbo.build/schema.json",
  "pipeline": {
    "build": { "dependsOn": ["^build"], "outputs": [".next/**", "dist/**"] },
    "dev": { "cache": false, "persistent": true },
    "test": { "dependsOn": ["build"] },
    "lint": {},
    "db:migrate": { "cache": false }
  }
}
```

```json
// package.json (root)
{
  "private": true,
  "workspaces": ["apps/*", "packages/*"],
  "devDependencies": {
    "turbo": "^2.4.0",
    "typescript": "^5.6.0"
  },
  "scripts": {
    "dev": "turbo dev",
    "build": "turbo build",
    "test": "turbo test",
    "lint": "turbo lint",
    "db:migrate": "turbo db:migrate --filter=@pcm/db"
  }
}
```

**Testing:**
- [ ] `pnpm install` completes without errors
- [ ] `pnpm turbo build` builds all workspaces in dependency order
- [ ] `pnpm turbo lint` runs ESLint across all workspaces
- [ ] TypeScript paths resolve correctly between workspaces (import from `@pcm/shared` works in `@pcm/core`)
- [ ] CI pipeline (GitHub Actions) runs build, lint, and test on push

### Task 1.2: Database Schema & Migrations

**What:** Create the PostgreSQL schema for the foundation tables: `organization`, `org_user`, `jurisdiction`, `regulation`, `data_category`, and `audit_log`. Use Drizzle ORM for schema definition and migrations. Seed jurisdiction data (ISO 3166-1 alpha-2 + US state codes) and core regulations (GDPR, CCPA/CPRA, LGPD, India DPDP, 25+ US state laws).

**Design:**
```typescript
// packages/db/src/schema/organization.ts
import { pgTable, uuid, text, boolean, jsonb, timestamp } from 'drizzle-orm/pg-core';

export const organization = pgTable('organization', {
  id: uuid('id').primaryKey().defaultRandom(),
  name: text('name').notNull(),
  slug: text('slug').notNull().unique(),
  domain: text('domain'),
  lei: text('lei'),
  dpoEmail: text('dpo_email'),
  dpoName: text('dpo_name'),
  settings: jsonb('settings').notNull().default({}),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
});

export const orgUser = pgTable('org_user', {
  id: uuid('id').primaryKey().defaultRandom(),
  orgId: uuid('org_id').notNull().references(() => organization.id),
  email: text('email').notNull(),
  name: text('name').notNull(),
  role: text('role').notNull(), // 'admin' | 'privacy_officer' | 'analyst' | 'viewer'
  permissions: jsonb('permissions').notNull().default([]),
  isActive: boolean('is_active').notNull().default(true),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => ({
  uniqueOrgEmail: unique().on(table.orgId, table.email),
}));
```

```typescript
// packages/db/seed/jurisdictions.ts
export const jurisdictions = [
  { code: 'EU', name: 'European Union', region: 'EU', parentCode: null },
  { code: 'DE', name: 'Germany', region: 'EU', parentCode: 'EU' },
  { code: 'FR', name: 'France', region: 'EU', parentCode: 'EU' },
  // ... all EU member states
  { code: 'US', name: 'United States', region: 'Americas', parentCode: null },
  { code: 'US-CA', name: 'California', region: 'Americas', parentCode: 'US' },
  { code: 'US-VA', name: 'Virginia', region: 'Americas', parentCode: 'US' },
  { code: 'US-CO', name: 'Colorado', region: 'Americas', parentCode: 'US' },
  // ... all 25+ US states with privacy laws
  { code: 'BR', name: 'Brazil', region: 'Americas', parentCode: null },
  { code: 'CA', name: 'Canada', region: 'Americas', parentCode: null },
  { code: 'IN', name: 'India', region: 'APAC', parentCode: null },
  // ... 130+ jurisdictions
];

export const regulations = [
  {
    code: 'GDPR', name: 'GDPR', fullName: 'General Data Protection Regulation (EU) 2016/679',
    effectiveDate: '2018-05-25', dsrDeadlineDays: 30,
    requiresDpo: true, requiresDpia: true, requiresRopa: true,
    details: {
      dsrTypes: ['access', 'deletion', 'rectification', 'portability', 'restriction', 'objection'],
      specialCategories: ['racial_ethnic', 'political', 'religious', 'trade_union', 'genetic', 'biometric', 'health', 'sex_life', 'criminal'],
      fines: { maxPercentage: 4, maxAmountEur: 20000000 },
    },
  },
  {
    code: 'CCPA', name: 'CCPA/CPRA', fullName: 'California Consumer Privacy Act / California Privacy Rights Act',
    effectiveDate: '2020-01-01', dsrDeadlineDays: 45,
    requiresDpo: false, requiresDpia: false, requiresRopa: false,
    details: {
      dsrTypes: ['access', 'deletion', 'correction', 'portability', 'opt_out_sale', 'opt_out_sharing', 'limit_sensitive'],
      sensitiveDataCategories: ['ssn', 'financial', 'geolocation', 'racial_ethnic', 'biometric', 'health', 'sex_life', 'mail_email_text'],
    },
  },
  // ... LGPD, DPDP, VCDPA, CPA, and others
];
```

**Testing:**
- [ ] `pnpm db:migrate` applies all migrations without errors on a clean PostgreSQL 16 database
- [ ] `pnpm db:seed` populates jurisdictions (verify 130+ rows) and regulations (verify GDPR, CCPA, LGPD, DPDP, 25+ US state laws)
- [ ] Jurisdiction hierarchy queries work: `SELECT * FROM jurisdiction WHERE parent_code = 'US'` returns all US states
- [ ] Regulation JSONB queries work: query for regulations with `dsrTypes` containing 'deletion' returns GDPR and CCPA
- [ ] Row Level Security policy on `organization` prevents cross-tenant data access
- [ ] `pnpm db:migrate` is idempotent — running twice produces no errors or duplicate migrations

### Task 1.3: Authentication & Multi-Tenancy

**What:** Implement NextAuth.js v5 with email magic link (primary), Google OAuth (convenience), and API key authentication (for REST API). Create the organization creation flow, user invitation, and role-based access control middleware.

**Design:**
```typescript
// apps/web/src/app/api/auth/[...nextauth]/route.ts
import NextAuth from 'next-auth';
import { DrizzleAdapter } from '@auth/drizzle-adapter';
import EmailProvider from 'next-auth/providers/email';
import GoogleProvider from 'next-auth/providers/google';
import { db } from '@pcm/db';

export const { handlers, auth, signIn, signOut } = NextAuth({
  adapter: DrizzleAdapter(db),
  providers: [
    EmailProvider({ server: process.env.EMAIL_SERVER, from: process.env.EMAIL_FROM }),
    GoogleProvider({ clientId: process.env.GOOGLE_CLIENT_ID!, clientSecret: process.env.GOOGLE_CLIENT_SECRET! }),
  ],
  callbacks: {
    async session({ session, user }) {
      // Attach org_id and role to session
      const orgUser = await db.query.orgUser.findFirst({
        where: eq(orgUser.email, user.email),
      });
      session.orgId = orgUser?.orgId;
      session.role = orgUser?.role;
      return session;
    },
  },
});
```

```typescript
// packages/core/src/auth/rbac.ts
export const PERMISSIONS = {
  admin: ['*'],
  privacy_officer: ['consent:*', 'dsr:*', 'ropa:*', 'vendor:*', 'assessment:*', 'notice:*', 'ai_system:*'],
  analyst: ['consent:view', 'dsr:view', 'ropa:view', 'vendor:view', 'assessment:view'],
  viewer: ['consent:view', 'dsr:view', 'ropa:view'],
} as const;

export function hasPermission(role: string, permission: string): boolean {
  const rolePerms = PERMISSIONS[role as keyof typeof PERMISSIONS];
  if (!rolePerms) return false;
  if (rolePerms.includes('*')) return true;
  return rolePerms.some(p =>
    p === permission || (p.endsWith(':*') && permission.startsWith(p.replace(':*', ':')))
  );
}
```

**Testing:**
- [ ] Magic link email is sent on sign-up; clicking the link authenticates the user
- [ ] Google OAuth flow creates a new user and associates them with a session
- [ ] Organization creation flow: user creates org with name and slug; slug must be unique
- [ ] User invitation: admin invites user by email; invitee receives email and can join the org
- [ ] RBAC: viewer role cannot access DSR management endpoints (returns 403)
- [ ] RBAC: privacy_officer role can create DSR requests but cannot manage org settings
- [ ] API key authentication: valid API key in `Authorization: Bearer <key>` header returns authenticated response
- [ ] API key authentication: invalid key returns 401
- [ ] Multi-tenant isolation: User A in Org 1 cannot see data from Org 2 via API
- [ ] Session includes `orgId` and `role` fields

### Task 1.4: Dashboard Shell & Navigation

**What:** Build the authenticated dashboard layout with sidebar navigation, organization switcher, and placeholder pages for all main sections (Consent, DSR, Data Inventory, Vendors, Assessments, AI Systems, Notices, Settings).

**Design:**
```tsx
// apps/web/src/app/(dashboard)/layout.tsx
import { Sidebar } from '@/components/sidebar';
import { OrgSwitcher } from '@/components/org-switcher';

export default function DashboardLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="flex h-screen">
      <Sidebar>
        <OrgSwitcher />
        <NavItem href="/consent" icon={ShieldCheck} label="Consent" />
        <NavItem href="/dsr" icon={FileText} label="DSR Requests" />
        <NavItem href="/inventory" icon={Database} label="Data Inventory" />
        <NavItem href="/vendors" icon={Building2} label="Vendors" />
        <NavItem href="/assessments" icon={ClipboardCheck} label="Assessments" />
        <NavItem href="/ai-systems" icon={Brain} label="AI Systems" />
        <NavItem href="/notices" icon={ScrollText} label="Notices" />
        <NavItem href="/settings" icon={Settings} label="Settings" />
      </Sidebar>
      <main className="flex-1 overflow-auto p-6">{children}</main>
    </div>
  );
}
```

**Testing:**
- [ ] Unauthenticated users are redirected to the login page
- [ ] Authenticated users see the dashboard with sidebar navigation
- [ ] All navigation links render their placeholder pages without errors
- [ ] Organization switcher displays the current org name
- [ ] Responsive: sidebar collapses on mobile viewports
- [ ] Accessibility: all navigation items are keyboard-navigable and have ARIA labels
- [ ] Playwright E2E: login flow completes and dashboard renders

### Definition of Done — Phase 1:
- [ ] Monorepo builds and tests pass in CI
- [ ] PostgreSQL schema deployed with all foundation tables
- [ ] 130+ jurisdictions and core regulations seeded
- [ ] Authentication works via magic link, Google OAuth, and API key
- [ ] RBAC enforced on all dashboard routes and API endpoints
- [ ] Multi-tenant data isolation verified with integration tests
- [ ] Dashboard shell renders with navigation to all sections
- [ ] Docker Compose brings up the full local development environment (web, db, redis)
- [ ] README with local setup instructions

---

## Phase 2: Consent Management

**Goal:** Build the core consent management system: consent purpose configuration, the consent record append-only audit trail, consent state queries, and the preference centre API. After this phase, an organization can define consent purposes, record consent events, and query current consent status for any data subject.

**Duration:** 3-4 weeks

### Task 2.1: Consent Purpose CRUD

**What:** Implement the consent purpose management UI and API. An organization defines purposes (e.g., "analytics", "marketing", "functional") with legal basis, description, and per-jurisdiction configuration.

**Design:**
```typescript
// packages/core/src/consent/purpose.ts
import { z } from 'zod';

export const consentPurposeSchema = z.object({
  code: z.string().min(1).max(50).regex(/^[a-z_]+$/),
  name: z.string().min(1).max(200),
  description: z.string().optional(),
  legalBasis: z.enum(['consent', 'contract', 'legal_obligation', 'vital_interest', 'public_task', 'legitimate_interest']),
  jurisdictionConfig: z.record(z.string(), z.object({
    requiresExplicitConsent: z.boolean().optional(),
    tcfPurposeId: z.number().optional(),
    optOutApplicable: z.boolean().optional(),
  })).default({}),
});

export async function createConsentPurpose(orgId: string, input: z.infer<typeof consentPurposeSchema>) {
  return db.insert(consentPurpose).values({ orgId, ...input }).returning();
}
```

**Testing:**
- [ ] Create a consent purpose with code "analytics", legal basis "consent" — verify it appears in the database
- [ ] Attempt to create a duplicate purpose code within the same org — returns 409 Conflict
- [ ] Purpose codes across different orgs can be identical (no cross-org uniqueness)
- [ ] Update a purpose name — verify the change persists
- [ ] Deactivate a purpose — verify `is_active` becomes false
- [ ] List purposes for an org — returns only that org's purposes
- [ ] Jurisdiction config JSONB stores and retrieves correctly (GDPR requires explicit consent, CCPA opt-out applicable)

### Task 2.2: Consent Record Append-Only Store

**What:** Implement the immutable consent record table and API. Every consent grant, withdrawal, or update creates a new append-only row. The API accepts consent events and stores them with full audit metadata (IP, user agent, timestamp, source domain, GPC signal detection).

**Design:**
```typescript
// packages/core/src/consent/record.ts
export const consentEventSchema = z.object({
  dataSubjectId: z.string().uuid(),
  purposeId: z.string().uuid(),
  action: z.enum(['grant', 'withdraw', 'update']),
  collectedVia: z.enum(['cookie_banner', 'preference_centre', 'api', 'form']).optional(),
  gpcSignalDetected: z.boolean().default(false),
  sourceDomain: z.string().optional(),
  tcfData: z.object({
    tcString: z.string(),
    vendorListVersion: z.number(),
    purposeConsents: z.array(z.number()),
  }).optional(),
  regulationMetadata: z.record(z.unknown()).default({}),
  expiresAt: z.string().datetime().optional(),
});

export async function recordConsentEvent(orgId: string, event: ConsentEvent, context: RequestContext) {
  const status = event.action === 'withdraw' ? 'withdrawn' : 'active';
  return db.insert(consentRecord).values({
    orgId,
    dataSubjectId: event.dataSubjectId,
    purposeId: event.purposeId,
    action: event.action,
    status,
    collectedVia: event.collectedVia,
    gpcSignalDetected: event.gpcSignalDetected,
    sourceDomain: event.sourceDomain,
    ipAddress: context.ipAddress,
    userAgent: context.userAgent,
    tcfData: event.tcfData,
    regulationMetadata: event.regulationMetadata,
    grantedAt: event.action === 'grant' ? new Date() : null,
    withdrawnAt: event.action === 'withdraw' ? new Date() : null,
    expiresAt: event.expiresAt ? new Date(event.expiresAt) : null,
  }).returning();
}
```

**Testing:**
- [ ] Record a consent grant — verify row created with `action='grant'`, `status='active'`
- [ ] Record a consent withdrawal — verify new row with `action='withdraw'`, `status='withdrawn'`
- [ ] Consent records are never updated (verify no UPDATE queries are issued)
- [ ] IP address and user agent are stored from the request context
- [ ] GPC signal detection is recorded correctly
- [ ] TCF data JSONB stores a valid TC string and purpose consents array
- [ ] Querying consent records by data subject returns all events in chronological order
- [ ] Consent record audit trail for a single subject+purpose shows the full history: grant -> withdraw -> grant

### Task 2.3: Current Consent State Query

**What:** Implement a query that returns the current consent status for a data subject across all purposes. This is the read model — it derives current state from the latest consent record per purpose.

**Design:**
```typescript
// packages/core/src/consent/state.ts
export async function getCurrentConsentState(orgId: string, dataSubjectId: string) {
  // Get the latest consent record per purpose for this subject
  return db.execute(sql`
    SELECT DISTINCT ON (purpose_id)
      cr.purpose_id,
      cp.code AS purpose_code,
      cp.name AS purpose_name,
      cr.status,
      cr.action,
      cr.granted_at,
      cr.withdrawn_at,
      cr.expires_at,
      cr.gpc_signal_detected,
      cr.tcf_data,
      cr.created_at
    FROM consent_record cr
    JOIN consent_purpose cp ON cp.id = cr.purpose_id
    WHERE cr.org_id = ${orgId}
      AND cr.data_subject_id = ${dataSubjectId}
    ORDER BY cr.purpose_id, cr.created_at DESC
  `);
}
```

**Testing:**
- [ ] Subject with one grant returns status 'active' for that purpose
- [ ] Subject who granted then withdrew returns status 'withdrawn'
- [ ] Subject with no consent records returns empty result set
- [ ] Subject with consent for 3 purposes returns 3 rows with correct statuses
- [ ] Expired consent (expires_at in the past) returns status 'expired'
- [ ] Performance: query returns in <50ms for a subject with 100+ consent records

### Task 2.4: Consent Management Dashboard UI

**What:** Build the consent management section of the dashboard: purpose configuration page, consent records search/browse, and consent analytics (consent rate by purpose, withdrawal trends).

**Design:**
```tsx
// apps/web/src/app/(dashboard)/consent/page.tsx
// Consent dashboard with tabs: Purposes | Records | Analytics
// - Purposes tab: CRUD table with add/edit modal
// - Records tab: searchable/filterable table (by subject, purpose, status, date range)
// - Analytics tab: charts showing consent rate over time, withdrawal rate, GPC signal frequency
```

**Testing:**
- [ ] Purposes tab displays all configured purposes with name, code, legal basis, status
- [ ] Add Purpose modal validates required fields and creates a new purpose
- [ ] Records tab displays consent records with pagination (25 per page)
- [ ] Records tab filters by status (active/withdrawn/expired) and purpose
- [ ] Records tab search by data subject email or ID returns matching records
- [ ] Analytics tab shows consent grant rate chart (line chart, past 30 days)
- [ ] Analytics tab shows top-5 purposes by consent volume

### Definition of Done — Phase 2:
- [ ] Consent purposes can be created, updated, deactivated via UI and API
- [ ] Consent events (grant/withdraw/update) are recorded as immutable append-only records
- [ ] Current consent state is queryable per data subject
- [ ] Consent audit trail is complete and chronological
- [ ] GPC signal detection and TCF data storage work correctly
- [ ] Dashboard consent section is functional with search, filter, and analytics
- [ ] All consent API endpoints have integration tests

---

## Phase 3: DSR Workflow Engine

**Goal:** Build the Data Subject Request lifecycle: intake portal, request routing, assignment, deadline tracking, manual fulfillment workflow, and response delivery. After this phase, data subjects can submit requests, and compliance teams can process them through to completion with full audit trail.

**Duration:** 4-5 weeks

### Task 3.1: Data Subject Management

**What:** Implement the data subject entity: creation (from DSR submission or consent event), identity verification flow, pseudonymized matching via email hash, and CRUD operations.

**Design:**
```typescript
// packages/core/src/dsr/data-subject.ts
export async function findOrCreateDataSubject(orgId: string, input: {
  email?: string;
  externalId?: string;
  name?: string;
  jurisdictionCode?: string;
}) {
  const emailHash = input.email ? sha256(input.email.toLowerCase().trim()) : null;

  // Try to match by email hash first (pseudonymized lookup)
  if (emailHash) {
    const existing = await db.query.dataSubject.findFirst({
      where: and(eq(dataSubject.orgId, orgId), eq(dataSubject.emailHash, emailHash)),
    });
    if (existing) return existing;
  }

  // Create new data subject
  return db.insert(dataSubject).values({
    orgId,
    email: input.email,
    emailHash,
    externalId: input.externalId,
    name: input.name,
    jurisdictionCode: input.jurisdictionCode,
  }).returning();
}
```

**Testing:**
- [ ] Creating a data subject stores email and SHA-256 email hash
- [ ] Finding by email hash matches case-insensitively (lowercased before hashing)
- [ ] Same email in the same org returns existing subject (no duplicate)
- [ ] Same email in different orgs creates separate subjects
- [ ] External ID lookup works correctly
- [ ] Data subject without email (anonymous) can be created

### Task 3.2: DSR Intake Portal

**What:** Build the public-facing DSR submission portal. Data subjects can submit access, deletion, rectification, portability, restriction, objection, and opt-out-of-sale requests. The portal supports identity verification and determines the applicable jurisdiction and statutory deadline.

**Design:**
```tsx
// apps/web/src/app/(public)/dsr-portal/[orgSlug]/page.tsx
// Public page branded per organization
// Form fields: request type, name, email, jurisdiction (auto-detected or selected),
//              identity proof upload, additional details
// On submit: creates dsr_request with status 'pending'
```

```typescript
// packages/core/src/dsr/intake.ts
export async function submitDSR(orgId: string, input: DSRSubmission): Promise<DSRRequest> {
  const dataSubject = await findOrCreateDataSubject(orgId, { email: input.email, name: input.name });

  // Determine jurisdiction and applicable regulation
  const jurisdiction = await resolveJurisdiction(input.jurisdictionCode || input.ipGeoLocation);
  const regulation = await findApplicableRegulation(jurisdiction.code);
  const deadline = addDays(new Date(), regulation.dsrDeadlineDays);

  return db.insert(dsrRequest).values({
    orgId,
    dataSubjectId: dataSubject.id,
    subjectRequestId: `dsr-${nanoid()}`,
    requestType: input.requestType,
    status: 'pending',
    jurisdictionCode: jurisdiction.code,
    regulationCode: regulation.code,
    statutoryDeadline: deadline,
    requesterEmail: input.email,
    requesterName: input.name,
    source: 'portal',
    regulationMetadata: buildRegulationMetadata(regulation, input),
  }).returning();
}
```

**Testing:**
- [ ] Submit an access request with email and name — DSR created with status 'pending'
- [ ] Statutory deadline calculated correctly: GDPR = 30 days, CCPA = 45 days
- [ ] Jurisdiction auto-detection from IP geolocation sets correct regulation
- [ ] Manual jurisdiction selection overrides auto-detection
- [ ] Identity verification document can be uploaded and referenced
- [ ] DSR portal renders with organization branding (logo, colors from org settings)
- [ ] Invalid email format returns validation error
- [ ] Rate limiting: more than 5 submissions from same IP in 1 hour returns 429

### Task 3.3: DSR Lifecycle Workflow

**What:** Implement the DSR state machine: pending -> identity_verification -> in_progress -> awaiting_review -> completed/denied. Build the compliance team workflow UI for processing requests: view details, verify identity, assign to team member, add notes, approve/deny.

**Design:**
```typescript
// packages/core/src/dsr/workflow.ts
export const DSR_TRANSITIONS: Record<string, string[]> = {
  pending: ['identity_verification', 'in_progress', 'cancelled'],
  identity_verification: ['in_progress', 'denied', 'cancelled'],
  in_progress: ['awaiting_review', 'completed', 'denied'],
  awaiting_review: ['completed', 'denied', 'in_progress'], // reject back to in_progress
  completed: [],  // terminal
  denied: [],     // terminal
  cancelled: [],  // terminal
};

export async function transitionDSR(dsrId: string, newStatus: string, actor: OrgUser, metadata?: Record<string, unknown>) {
  const dsr = await db.query.dsrRequest.findFirst({ where: eq(dsrRequest.id, dsrId) });
  if (!dsr) throw new NotFoundError('DSR not found');

  const allowedTransitions = DSR_TRANSITIONS[dsr.status];
  if (!allowedTransitions?.includes(newStatus)) {
    throw new InvalidTransitionError(`Cannot transition from ${dsr.status} to ${newStatus}`);
  }

  const updates: Partial<DSRRequest> = { status: newStatus, updatedAt: new Date() };
  if (newStatus === 'completed') updates.completedAt = new Date();
  if (newStatus === 'denied') updates.denialReason = metadata?.reason as string;
  if (newStatus === 'identity_verification') updates.verifiedAt = null;
  if (newStatus === 'in_progress' && !dsr.assignedTo) updates.assignedTo = actor.id;

  await db.update(dsrRequest).set(updates).where(eq(dsrRequest.id, dsrId));

  // Record audit event
  await db.insert(auditLog).values({
    orgId: dsr.orgId,
    actorId: actor.id,
    actorType: 'user',
    action: `dsr.${newStatus}`,
    entityType: 'dsr_request',
    entityId: dsrId,
    changes: { old: { status: dsr.status }, new: { status: newStatus } },
    context: metadata || {},
  });
}
```

**Testing:**
- [ ] Transition pending -> identity_verification succeeds
- [ ] Transition pending -> completed fails (invalid transition)
- [ ] Transition in_progress -> completed sets completedAt timestamp
- [ ] Transition to denied requires a denial reason
- [ ] Every transition creates an audit_log entry
- [ ] Completed and denied are terminal — no further transitions allowed
- [ ] Assignment: transitioning to in_progress assigns to current user if unassigned
- [ ] Concurrent transition attempts: only one succeeds (optimistic locking)

### Task 3.4: DSR Dashboard & Deadline Tracking

**What:** Build the DSR management section of the dashboard: request list with status filters, request detail view with workflow actions, deadline indicators (days remaining, overdue highlighting), and assignment management.

**Design:**
```tsx
// apps/web/src/app/(dashboard)/dsr/page.tsx
// DSR list with columns: ID, Type, Subject, Status, Deadline, Assigned To, Submitted
// Filters: status, request type, assigned to, overdue only
// Deadline column: green (>7 days), yellow (3-7 days), red (<3 days), black (overdue)
// Click row -> detail view with timeline, workflow actions, notes
```

**Testing:**
- [ ] DSR list displays all requests for the current organization
- [ ] Status filter shows only requests matching the selected status
- [ ] "Overdue only" filter shows requests past statutory deadline that are not completed/denied
- [ ] Deadline indicator colors are correct: green/yellow/red/overdue
- [ ] Detail view shows full timeline of status transitions with timestamps and actors
- [ ] Workflow action buttons only show valid transitions for current status
- [ ] Assignment dropdown lists all org users with privacy_officer or admin role
- [ ] Pagination works correctly for orgs with 100+ DSR requests

### Task 3.5: DSR Response Assembly & Delivery

**What:** Implement response package assembly (for access/portability requests) and secure delivery. The compliance team can upload data files, apply redaction notes, assemble a response package, and deliver it to the data subject via secure download link or email.

**Design:**
```typescript
// packages/core/src/dsr/response.ts
export async function createDSRResponse(dsrId: string, input: {
  responseType: 'data_package' | 'confirmation' | 'denial' | 'extension_notice';
  files?: UploadedFile[];
  redactionApplied?: boolean;
  deliveryMethod: 'email' | 'portal_download';
}) {
  // Upload files to S3-compatible storage
  const fileReference = input.files
    ? await uploadToStorage(`dsr/${dsrId}/response`, input.files)
    : null;

  const response = await db.insert(dsrResponse).values({
    dsrRequestId: dsrId,
    responseType: input.responseType,
    fileReference,
    redactionApplied: input.redactionApplied || false,
    deliveryMethod: input.deliveryMethod,
  }).returning();

  // Send notification to data subject
  if (input.deliveryMethod === 'email') {
    await sendDSRResponseEmail(dsrId, response.id);
  }

  return response;
}
```

**Testing:**
- [ ] Create a data_package response with uploaded files — files stored in S3
- [ ] Secure download link expires after 7 days
- [ ] Email delivery sends a notification with a secure link
- [ ] Confirmation response (for deletion requests) sends a text-only confirmation
- [ ] Denial response includes the denial reason from the DSR request
- [ ] Extension notice is sent when GDPR 2-month extension is applied
- [ ] Multiple responses can be attached to a single DSR (extension notice + final data package)

### Definition of Done — Phase 3:
- [ ] Data subjects can submit DSR requests via public portal
- [ ] Jurisdiction and regulation auto-detection works
- [ ] DSR lifecycle state machine enforces valid transitions
- [ ] Statutory deadline tracking with visual indicators
- [ ] Full audit trail of all DSR status changes
- [ ] Response assembly with file upload and secure delivery
- [ ] DSR dashboard with filtering, search, and assignment
- [ ] Integration tests for all DSR API endpoints
- [ ] E2E test: submit DSR via portal -> process through to completion

---

## Phase 4: Data Inventory & RoPA

**Goal:** Build the manual data inventory and Record of Processing Activities (RoPA) management aligned to GDPR Article 30. After this phase, compliance teams can document their processing activities, data systems, and data categories with jurisdiction-specific metadata.

**Duration:** 3-4 weeks

### Task 4.1: Data System Registry

**What:** Implement the data system registry: organizations register their data systems (databases, SaaS applications, cloud storage) with connection metadata, health status tracking, and PII field inventory.

**Design:**
```typescript
// packages/db/src/schema/data-system.ts
export const dataSystem = pgTable('data_system', {
  id: uuid('id').primaryKey().defaultRandom(),
  orgId: uuid('org_id').notNull().references(() => organization.id),
  name: text('name').notNull(),
  systemType: text('system_type').notNull(), // 'postgresql', 'salesforce', 'aws_s3', etc.
  description: text('description'),
  healthStatus: text('health_status').default('unknown'),
  lastScanAt: timestamp('last_scan_at', { withTimezone: true }),
  isActive: boolean('is_active').notNull().default(true),
  connectionConfig: jsonb('connection_config'), // encrypted at app layer
  systemMetadata: jsonb('system_metadata').notNull().default({}),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
});
```

**Testing:**
- [ ] Register a PostgreSQL data system with name, type, and description
- [ ] Connection config JSONB stores host, port, database, SSL settings
- [ ] Connection config is encrypted at rest (verify ciphertext in database, plaintext via API)
- [ ] Health status can be updated (healthy, degraded, unreachable)
- [ ] List data systems for an org returns only that org's systems
- [ ] Deactivate a data system — verify `is_active` becomes false
- [ ] System types: postgresql, mysql, mongodb, salesforce, snowflake, bigquery, aws_s3, sharepoint are valid

### Task 4.2: Processing Activity (RoPA) Management

**What:** Implement the processing activity CRUD aligned to GDPR Article 30(1) requirements: purposes, legal basis, data subject categories, data categories, retention periods, cross-border transfers, transfer safeguards, and security measures. Include jurisdiction-specific metadata via JSONB.

**Design:**
```typescript
// packages/core/src/inventory/processing-activity.ts
export const processingActivitySchema = z.object({
  name: z.string().min(1),
  description: z.string().optional(),
  purposes: z.array(z.string()).min(1),
  legalBasis: z.enum(['consent', 'contract', 'legal_obligation', 'vital_interest', 'public_task', 'legitimate_interest']),
  dataSubjectCategories: z.array(z.string()).min(1), // ['customers', 'employees', 'website_visitors']
  dataCategories: z.array(z.string()).min(1),         // ['contact_info', 'financial', 'health']
  crossBorderTransfers: z.boolean().default(false),
  transferSafeguards: z.enum(['SCC', 'BCR', 'adequacy_decision', 'consent', 'derogation']).optional(),
  retentionPeriod: z.string().optional(),              // '3 years'
  retentionDays: z.number().optional(),
  securityMeasures: z.string().optional(),
  regulationMetadata: z.record(z.unknown()).default({}),
  connectedSystems: z.array(z.object({
    id: z.string().uuid(),
    role: z.enum(['source', 'destination', 'processing']),
  })).default([]),
  connectedVendors: z.array(z.object({
    id: z.string().uuid(),
    role: z.enum(['processor', 'sub_processor', 'recipient']),
  })).default([]),
});
```

**Testing:**
- [ ] Create a processing activity with all Art. 30(1) fields populated
- [ ] Legal basis validation: only valid GDPR legal bases accepted
- [ ] Connected systems stored in JSONB array with correct roles
- [ ] Connected vendors stored in JSONB array with correct roles
- [ ] Regulation metadata stores GDPR-specific and CCPA-specific fields simultaneously
- [ ] Status transitions: draft -> active -> under_review -> archived
- [ ] Owner assignment associates an org_user
- [ ] Retention period and retention_days are both stored
- [ ] Cross-border transfer flag and safeguards are linked
- [ ] Clone a processing activity — creates a new draft with same field values

### Task 4.3: RoPA Dashboard & Export

**What:** Build the data inventory section of the dashboard: processing activity list, detail view with all Art. 30 fields, data system registry, and RoPA export (PDF and CSV formats suitable for supervisory authority submission).

**Design:**
```tsx
// apps/web/src/app/(dashboard)/inventory/page.tsx
// Tabs: Processing Activities | Data Systems | RoPA Export
// Processing Activities: table with name, legal basis, status, owner, last reviewed
// Data Systems: table with name, type, health status, PII field count
// RoPA Export: generate Article 30-compliant document in PDF/CSV
```

**Testing:**
- [ ] Processing activity list displays all activities with sortable columns
- [ ] Detail view shows all Art. 30(1) fields in organized sections
- [ ] Data system list shows health status indicators
- [ ] RoPA export generates a PDF with all Art. 30(1) required fields per activity
- [ ] RoPA export CSV includes all activities with one row per activity
- [ ] RoPA export includes a generation timestamp and organization name
- [ ] Filter processing activities by status, legal basis, and owner

### Definition of Done — Phase 4:
- [ ] Data systems can be registered and managed
- [ ] Processing activities cover all GDPR Article 30(1) requirements
- [ ] Jurisdiction-specific metadata (GDPR, CCPA, LGPD) stored in JSONB
- [ ] RoPA export generates supervisory-authority-ready documents
- [ ] Dashboard data inventory section is fully functional
- [ ] Integration tests for all processing activity and data system endpoints

---

## Phase 5: Cookie Consent SDK & TCF Integration

**Goal:** Build and ship the cookie consent JavaScript SDK: auto-domain scanning, configurable banner, IAB TCF v2.3 consent string management, W3C GPC signal detection, and consent event communication with the platform API.

**Duration:** 4-5 weeks

### Task 5.1: Cookie Domain Scanning

**What:** Implement automatic cookie scanning for registered domains. The scanner loads the domain page, inventories all cookies set (first-party and third-party), categorizes them (strictly necessary, functional, analytics, advertising), and stores the results.

**Design:**
```typescript
// packages/core/src/consent/cookie-scanner.ts
import { chromium } from 'playwright';

export async function scanDomain(domainId: string) {
  const domain = await db.query.cookieDomain.findFirst({ where: eq(cookieDomain.id, domainId) });
  const browser = await chromium.launch({ headless: true });
  const context = await browser.newContext();
  const page = await context.newPage();

  await page.goto(`https://${domain.domain}`, { waitUntil: 'networkidle' });
  const cookies = await context.cookies();

  for (const cookie of cookies) {
    await db.insert(cookieTable).values({
      domainId,
      cookieName: cookie.name,
      cookieDomain: cookie.domain,
      category: classifyCookie(cookie),
      durationSeconds: cookie.expires ? Math.floor(cookie.expires - Date.now() / 1000) : null,
      isFirstParty: cookie.domain === domain.domain || cookie.domain === `.${domain.domain}`,
      metadata: { sameSite: cookie.sameSite, secure: cookie.secure, httpOnly: cookie.httpOnly },
    }).onConflictDoUpdate({ /* update existing cookies */ });
  }

  await browser.close();
}
```

**Testing:**
- [ ] Scanning a test domain discovers all cookies set during page load
- [ ] First-party vs third-party classification is correct
- [ ] Cookie categorization assigns categories based on known cookie databases
- [ ] Scan results are stored in the database with correct domain association
- [ ] Scan status transitions: pending -> scanning -> complete/error
- [ ] Re-scanning a domain updates existing cookies and adds new ones
- [ ] Scanning an unreachable domain sets status to 'error' with error message

### Task 5.2: Consent Banner SDK

**What:** Build the vanilla JavaScript SDK that website operators embed via a `<script>` tag. The SDK renders a configurable consent banner, manages cookie categories, and communicates consent decisions to the platform API.

**Design:**
```typescript
// apps/consent-sdk/src/index.ts
interface PCMConsentConfig {
  apiUrl: string;
  orgId: string;
  domainId: string;
  position: 'bottom' | 'top' | 'center';
  theme: { primaryColor: string; textColor: string; backgroundColor: string };
  purposes: Array<{ code: string; name: string; description: string; required: boolean }>;
  gpcEnabled: boolean;
  tcfEnabled: boolean;
}

class PCMConsent {
  constructor(config: PCMConsentConfig) { /* ... */ }

  async init(): Promise<void> {
    // 1. Check for existing consent in localStorage/cookies
    // 2. Detect GPC signal (navigator.globalPrivacyControl)
    // 3. If GPC detected and gpcEnabled, auto-apply opt-out
    // 4. If no existing consent, render banner
    // 5. On user interaction, record consent via API
  }

  renderBanner(): void { /* Shadow DOM banner rendering */ }
  acceptAll(): void { /* Grant consent for all non-required purposes */ }
  rejectAll(): void { /* Withdraw/deny all non-required purposes */ }
  savePreferences(selections: Record<string, boolean>): void { /* Granular consent */ }
  openPreferenceCenter(): void { /* Open detailed preference modal */ }
}

// Auto-init from script tag data attributes
const script = document.currentScript as HTMLScriptElement;
if (script?.dataset.orgId) {
  new PCMConsent({
    apiUrl: script.dataset.apiUrl || 'https://api.pcm.example.com',
    orgId: script.dataset.orgId,
    domainId: script.dataset.domainId || '',
    // ... defaults
  }).init();
}
```

**Testing:**
- [ ] SDK loads via `<script>` tag and renders banner on page load
- [ ] Banner does not render if existing consent is present in localStorage
- [ ] "Accept All" grants consent for all purposes and stores in localStorage + API
- [ ] "Reject All" denies all non-required purposes
- [ ] Preference center shows per-purpose toggles with descriptions
- [ ] GPC signal detected: banner auto-applies opt-out for advertising/sale purposes
- [ ] Banner is rendered in Shadow DOM to avoid CSS conflicts with host page
- [ ] SDK bundle size is under 30KB gzipped
- [ ] SDK works in Chrome, Firefox, Safari, Edge (latest 2 versions each)
- [ ] Consent state persists across page loads via localStorage
- [ ] API call to record consent event succeeds and returns consent record ID

### Task 5.3: IAB TCF v2.3 Integration

**What:** Implement IAB TCF v2.3 consent string encoding/decoding and the CMP API (`__tcfapi`). The SDK must register as a CMP, generate valid TC strings, and respond to vendor consent queries via the standard TCF API.

**Design:**
```typescript
// apps/consent-sdk/src/tcf.ts
import { TCModel, TCString } from '@iabtechlab/iabtcf-es';

export function encodeTCString(consentState: ConsentState): string {
  const tcModel = new TCModel();
  tcModel.cmpId = PCM_CMP_ID; // registered with IAB
  tcModel.cmpVersion = 1;
  tcModel.vendorListVersion = consentState.vendorListVersion;

  for (const purposeId of consentState.purposeConsents) {
    tcModel.purposeConsents.set(purposeId);
  }
  for (const vendorId of consentState.vendorConsents) {
    tcModel.vendorConsents.set(vendorId);
  }

  return TCString.encode(tcModel);
}

export function registerCMPAPI() {
  // Implement __tcfapi(command, version, callback, parameter) per TCF spec
  window.__tcfapi = function(command: string, version: number, callback: Function, parameter?: any) {
    switch (command) {
      case 'getTCData': return callback(getTCData(), true);
      case 'ping': return callback(getPingResponse(), true);
      case 'addEventListener': return addConsentListener(callback);
      case 'removeEventListener': return removeConsentListener(parameter);
    }
  };
}
```

**Testing:**
- [ ] TC string generated is a valid TCF v2.3 string (decodable by @iabtechlab/iabtcf-es)
- [ ] `__tcfapi('ping')` returns correct CMP status
- [ ] `__tcfapi('getTCData')` returns TC data with consent state for all purposes
- [ ] `__tcfapi('addEventListener')` fires callback on consent state change
- [ ] Purpose consents are correctly encoded in the TC string
- [ ] Vendor consents are correctly encoded in the TC string
- [ ] TC string is stored in the consent record as `tcf_data.tcString`
- [ ] TC string is sent in HTTP headers for downstream vendor integration

### Task 5.4: W3C GPC Signal Detection

**What:** Implement Global Privacy Control signal detection per the W3C GPC specification. When `navigator.globalPrivacyControl` is `true` or the `Sec-GPC: 1` header is present, the SDK records this and applies opt-out for applicable purposes.

**Design:**
```typescript
// apps/consent-sdk/src/gpc.ts
export function detectGPC(): boolean {
  return navigator.globalPrivacyControl === true;
}

export function applyGPCOptOut(config: PCMConsentConfig): ConsentDecisions {
  // GPC = universal opt-out of sale/sharing per CCPA, Colorado, Connecticut, etc.
  const decisions: Record<string, boolean> = {};
  for (const purpose of config.purposes) {
    if (purpose.code === 'advertising' || purpose.code === 'sale_of_data' || purpose.code === 'data_sharing') {
      decisions[purpose.code] = false; // opt out
    } else if (purpose.required) {
      decisions[purpose.code] = true; // strictly necessary
    }
    // Other purposes: no change (user must still consent)
  }
  return decisions;
}
```

**Testing:**
- [ ] When `navigator.globalPrivacyControl === true`, GPC is detected
- [ ] GPC detection sets `gpcSignalDetected = true` on the consent record
- [ ] GPC opt-out is applied to advertising and data_sharing purposes
- [ ] GPC does not affect strictly_necessary purposes
- [ ] GPC signal is logged in the consent audit trail
- [ ] GPC and TCF work together: GPC opt-out overrides TCF advertising consent

### Definition of Done — Phase 5:
- [ ] Cookie scanning discovers and categorizes cookies on registered domains
- [ ] Consent SDK renders configurable banner and preference center
- [ ] IAB TCF v2.3 consent strings are correctly encoded and decoded
- [ ] CMP API (`__tcfapi`) responds correctly to all standard commands
- [ ] GPC signal detection and opt-out application work correctly
- [ ] SDK is published as a standalone JavaScript bundle under 30KB gzipped
- [ ] SDK integration test: load on test page, grant consent, verify API call, reload, verify no banner

---

## Phase 6: Data System Connectors & Automated Discovery

**Goal:** Build the pluggable connector library for common data systems and the automated PII discovery engine. After this phase, the platform can connect to PostgreSQL, MySQL, Salesforce, and AWS S3, scan for personal data, classify fields by PII type, and maintain a live data inventory.

**Duration:** 4-5 weeks

### Task 6.1: Connector Base Interface

**What:** Define the abstract connector interface that all data system connectors implement: connect, test connection, scan schema, discover PII fields, execute DSR queries (find records, delete records, export records).

**Design:**
```typescript
// packages/connectors/src/base.ts
export interface DataConnector {
  readonly type: string;

  // Connection management
  connect(config: Record<string, unknown>): Promise<void>;
  testConnection(): Promise<{ success: boolean; error?: string }>;
  disconnect(): Promise<void>;

  // Schema discovery
  discoverSchema(): Promise<SchemaDiscoveryResult>;

  // PII field scanning (returns fields with metadata for AI classification)
  scanForPII(options?: ScanOptions): Promise<DiscoveredField[]>;

  // DSR operations
  findSubjectRecords(identifier: SubjectIdentifier): Promise<SubjectRecordSet>;
  deleteSubjectRecords(identifier: SubjectIdentifier): Promise<DeletionResult>;
  exportSubjectRecords(identifier: SubjectIdentifier, format: 'json' | 'csv'): Promise<ExportResult>;
  rectifySubjectRecords(identifier: SubjectIdentifier, corrections: Record<string, unknown>): Promise<RectificationResult>;
}

export interface DiscoveredField {
  tableOrObject: string;
  fieldName: string;
  fieldType: string;
  sampleValues?: string[];  // redacted/masked samples for classification
  recordCount: number;
}
```

**Testing:**
- [ ] Connector interface compiles without errors
- [ ] Type definitions are exported correctly from the package
- [ ] A mock connector implementing the interface passes all type checks
- [ ] SchemaDiscoveryResult, SubjectIdentifier, and DeletionResult types are complete

### Task 6.2: PostgreSQL & MySQL Connectors

**What:** Implement the PostgreSQL and MySQL connectors. These connectors scan the database schema, discover tables and columns, sample data for PII classification, and execute DSR operations (SELECT, DELETE, UPDATE by subject identifier).

**Design:**
```typescript
// packages/connectors/src/postgresql.ts
export class PostgreSQLConnector implements DataConnector {
  readonly type = 'postgresql';
  private pool: Pool;

  async connect(config: PostgreSQLConfig): Promise<void> {
    this.pool = new Pool({
      host: config.host, port: config.port,
      database: config.database, user: config.user,
      password: config.password, ssl: config.ssl ? { rejectUnauthorized: true } : false,
    });
  }

  async discoverSchema(): Promise<SchemaDiscoveryResult> {
    const result = await this.pool.query(`
      SELECT table_schema, table_name, column_name, data_type, is_nullable
      FROM information_schema.columns
      WHERE table_schema NOT IN ('pg_catalog', 'information_schema')
      ORDER BY table_schema, table_name, ordinal_position
    `);
    return groupByTable(result.rows);
  }

  async scanForPII(options?: ScanOptions): Promise<DiscoveredField[]> {
    const schema = await this.discoverSchema();
    const fields: DiscoveredField[] = [];

    for (const table of schema.tables) {
      for (const column of table.columns) {
        // Sample up to 100 values for classification
        const samples = await this.pool.query(
          `SELECT DISTINCT "${column.name}" FROM "${table.schema}"."${table.name}" WHERE "${column.name}" IS NOT NULL LIMIT 100`
        );
        fields.push({
          tableOrObject: `${table.schema}.${table.name}`,
          fieldName: column.name,
          fieldType: column.dataType,
          sampleValues: samples.rows.map(r => maskSample(r[column.name])),
          recordCount: table.rowCount,
        });
      }
    }
    return fields;
  }

  async findSubjectRecords(identifier: SubjectIdentifier): Promise<SubjectRecordSet> {
    // Search all tables for columns matching the identifier type (email, phone, name)
    // Returns records grouped by table
  }

  async deleteSubjectRecords(identifier: SubjectIdentifier): Promise<DeletionResult> {
    // Delete records from all tables where the identifier matches
    // Returns count of affected rows per table
  }
}
```

**Testing:**
- [ ] Connect to a test PostgreSQL database — connection succeeds
- [ ] Test connection with invalid credentials — returns success: false with error message
- [ ] Discover schema returns all user tables with columns and data types
- [ ] System tables (pg_catalog, information_schema) are excluded
- [ ] Scan for PII samples up to 100 distinct values per column
- [ ] Sample values are masked (email: `j***@e***.com`, phone: `***-***-1234`)
- [ ] Find subject records by email returns matching rows across all tables
- [ ] Delete subject records removes matching rows and returns affected count
- [ ] MySQL connector passes the same test suite with MySQL-specific queries
- [ ] Connection pool is properly closed on disconnect

### Task 6.3: Salesforce & AWS S3 Connectors

**What:** Implement the Salesforce connector (via REST API) and AWS S3 connector (file scanning). Salesforce connector discovers objects and fields, queries by identifier. S3 connector scans JSON/CSV files for PII patterns.

**Design:**
```typescript
// packages/connectors/src/salesforce.ts
export class SalesforceConnector implements DataConnector {
  readonly type = 'salesforce';

  async discoverSchema(): Promise<SchemaDiscoveryResult> {
    // GET /services/data/v58.0/sobjects/ — list all objects
    // GET /services/data/v58.0/sobjects/{object}/describe — field metadata
  }

  async findSubjectRecords(identifier: SubjectIdentifier): Promise<SubjectRecordSet> {
    // SOQL: SELECT Id, ... FROM Contact WHERE Email = :email
    // Also search Account, Lead, Case, and custom objects
  }
}

// packages/connectors/src/aws-s3.ts
export class S3Connector implements DataConnector {
  readonly type = 'aws_s3';

  async scanForPII(options?: ScanOptions): Promise<DiscoveredField[]> {
    // List objects in bucket/prefix
    // For JSON/CSV files, sample first N rows and identify PII patterns
    // For other file types, report as unscanned
  }
}
```

**Testing:**
- [ ] Salesforce connector authenticates via OAuth 2.0 client credentials
- [ ] Salesforce schema discovery lists Contact, Account, Lead, and custom objects
- [ ] Salesforce find by email returns matching Contact and Lead records
- [ ] S3 connector lists objects in configured bucket and prefix
- [ ] S3 connector scans CSV files and identifies email/phone columns
- [ ] S3 connector scans JSON files and identifies nested PII fields
- [ ] S3 connector skips binary files (images, PDFs) without errors

### Task 6.4: Automated Scan Worker & Discovery Storage

**What:** Implement the BullMQ scan worker that periodically scans connected data systems for PII. The worker dispatches scans via the connector library, stores discovered fields in the `discovered_field` table, and updates system health status.

**Design:**
```typescript
// packages/queue/src/scan-worker.ts
import { Worker } from 'bullmq';

const scanWorker = new Worker('data-system-scan', async (job) => {
  const { dataSystemId, orgId } = job.data;
  const system = await db.query.dataSystem.findFirst({ where: eq(dataSystem.id, dataSystemId) });
  const connector = createConnector(system.systemType);

  try {
    await connector.connect(decryptConfig(system.connectionConfig));
    const fields = await connector.scanForPII();

    // Store discovered fields (upsert)
    for (const field of fields) {
      await db.insert(discoveredField).values({
        dataSystemId,
        tableOrObject: field.tableOrObject,
        fieldName: field.fieldName,
        fieldType: field.fieldType,
        recordCount: field.recordCount,
        lastScannedAt: new Date(),
      }).onConflictDoUpdate({
        target: [discoveredField.dataSystemId, discoveredField.tableOrObject, discoveredField.fieldName],
        set: { recordCount: field.recordCount, lastScannedAt: new Date() },
      });
    }

    await db.update(dataSystem).set({ healthStatus: 'healthy', lastScanAt: new Date() }).where(eq(dataSystem.id, dataSystemId));
    await connector.disconnect();
  } catch (error) {
    await db.update(dataSystem).set({ healthStatus: 'unreachable' }).where(eq(dataSystem.id, dataSystemId));
    throw error;
  }
}, { connection: redisConnection, concurrency: 5 });
```

**Testing:**
- [ ] Scan worker connects to a test PostgreSQL database and discovers all columns
- [ ] Discovered fields are stored in the database with correct system association
- [ ] Re-scanning updates record counts and last_scanned_at timestamps
- [ ] Failed scan sets health status to 'unreachable' and records error
- [ ] Successful scan sets health status to 'healthy' and updates last_scan_at
- [ ] Concurrent scans of different systems run in parallel (concurrency: 5)
- [ ] Scan progress is reported via BullMQ job progress events

### Definition of Done — Phase 6:
- [ ] Connector interface defined and documented
- [ ] PostgreSQL and MySQL connectors fully implemented with scan and DSR operations
- [ ] Salesforce connector authenticates and discovers objects
- [ ] S3 connector scans CSV/JSON files for PII patterns
- [ ] Scan worker runs periodically and updates the discovered_field inventory
- [ ] Health status tracking works for all connector types
- [ ] Integration tests using Docker containers for PostgreSQL and MySQL

---

## Phase 7: Data Flow Graph & Visualization

**Goal:** Implement the graph layer (from Data Model Suggestion 4) for data flow mapping, and build visual data flow diagrams showing how personal data moves between systems, vendors, and geographies.

**Duration:** 3-4 weeks

### Task 7.1: Graph Layer Schema & Sync

**What:** Add the `graph_node` and `graph_edge` tables. Implement trigger-based synchronization that automatically creates/updates graph nodes when relational entities (data systems, vendors, processing activities) are created or modified.

**Design:**
```sql
-- Graph node and edge tables as specified in Data Model Suggestion 4
-- Plus trigger functions for automatic sync from relational tables
-- See data-model-suggestion-4.md for full DDL
```

```typescript
// packages/core/src/graph/sync.ts
export async function syncEntityToGraph(orgId: string, entityType: string, entity: { id: string; name: string; status?: string }) {
  await db.insert(graphNode).values({
    orgId,
    nodeType: entityType,
    entityId: entity.id,
    label: entity.name,
    properties: { status: entity.status || 'active' },
  }).onConflictDoUpdate({
    target: [graphNode.orgId, graphNode.nodeType, graphNode.entityId],
    set: { label: entity.name, properties: { status: entity.status || 'active' }, updatedAt: new Date() },
  });
}
```

**Testing:**
- [ ] Creating a data system automatically creates a corresponding graph node
- [ ] Updating a data system name updates the graph node label
- [ ] Deleting a data system cascades to delete the graph node and associated edges
- [ ] Graph edges can be created between any two nodes with typed relationships
- [ ] Edge properties store data flow metadata (categories, volume, encryption)
- [ ] Temporal validity: edges with `valid_until` in the past are excluded from active queries

### Task 7.2: Data Flow Edge Management

**What:** Build the UI and API for compliance teams to define data flow relationships: which systems send data to which other systems, what categories of data flow, what transfer mechanisms are used for cross-border flows.

**Design:**
```typescript
// packages/core/src/graph/data-flow.ts
export async function createDataFlow(orgId: string, input: {
  sourceSystemId: string;
  targetSystemId: string;
  dataCategories: string[];
  transferMechanism?: string;
  volume: 'low' | 'medium' | 'high';
  frequency: 'batch' | 'real_time' | 'periodic';
  encryptionInTransit: boolean;
}) {
  const sourceNode = await findGraphNode(orgId, 'data_system', input.sourceSystemId);
  const targetNode = await findGraphNode(orgId, 'data_system', input.targetSystemId);

  return db.insert(graphEdge).values({
    orgId,
    sourceNodeId: sourceNode.id,
    targetNodeId: targetNode.id,
    edgeType: 'DATA_FLOWS_TO',
    properties: {
      dataCategories: input.dataCategories,
      transferMechanism: input.transferMechanism,
      volume: input.volume,
      frequency: input.frequency,
      encryptionInTransit: input.encryptionInTransit,
    },
  }).returning();
}
```

**Testing:**
- [ ] Create a data flow edge between two data systems
- [ ] Data categories, transfer mechanism, volume, and frequency are stored as edge properties
- [ ] Data flow edges are org-scoped (cannot create cross-org flows)
- [ ] Duplicate edge detection: warn when creating a second DATA_FLOWS_TO between the same pair
- [ ] Bi-directional flows require two separate edges (A->B and B->A)

### Task 7.3: Visual Data Flow Diagram

**What:** Build an interactive data flow visualization using React Flow (or similar). Nodes represent data systems, vendors, and jurisdictions. Edges represent data flows with annotations showing categories and transfer mechanisms.

**Design:**
```tsx
// apps/web/src/components/data-flow-diagram.tsx
import ReactFlow, { type Node, type Edge } from 'reactflow';

// Convert graph_node/graph_edge to React Flow format
// System nodes: database icon, grouped by jurisdiction
// Vendor nodes: building icon, color-coded by risk level
// Edges: animated dashed lines for real-time flows, solid for batch
// Click edge to see data categories and transfer mechanisms
```

**Testing:**
- [ ] Diagram renders all data systems as nodes with correct labels
- [ ] Data flow edges are displayed between connected nodes
- [ ] Edge labels show data categories
- [ ] Cross-border flows highlighted with transfer mechanism annotation
- [ ] Nodes are draggable and positions persist
- [ ] Zoom and pan controls work
- [ ] Click on a node shows system details panel
- [ ] Click on an edge shows flow details (categories, mechanism, volume)
- [ ] Export diagram as PNG/SVG for inclusion in compliance documents

### Task 7.4: Graph Traversal Queries

**What:** Implement the key graph queries: data flow tracing (multi-hop), vendor sub-processor chains, cross-border transfer path analysis, and impact analysis.

**Design:**
```typescript
// packages/core/src/graph/queries.ts
export async function traceDataFlow(orgId: string, sourceSystemId: string, maxDepth = 10) {
  // Recursive CTE as specified in Data Model Suggestion 4
  // Returns all reachable systems with depth and flow properties
}

export async function getVendorSubProcessorChain(orgId: string, vendorId: string) {
  // Recursive CTE following SUB_PROCESSES_FOR edges
}

export async function analyzeImpact(orgId: string, entityType: string, entityId: string) {
  // Find all edges connected to the entity's graph node
  // Returns affected processing activities, data systems, and vendors
}
```

**Testing:**
- [ ] Data flow trace from System A reaches System C via A->B->C (multi-hop)
- [ ] Cycle detection prevents infinite recursion (A->B->C->A stops at depth 3)
- [ ] Vendor sub-processor chain returns the full chain with DPA status at each level
- [ ] Impact analysis for removing a vendor lists all affected processing activities
- [ ] Cross-border transfer analysis identifies all transfers crossing jurisdiction boundaries
- [ ] Query performance: trace completes in <200ms for a graph with 100 nodes and 500 edges

### Definition of Done — Phase 7:
- [ ] Graph layer (graph_node, graph_edge) deployed and synchronized from relational entities
- [ ] Data flow edges managed via UI and API
- [ ] Interactive data flow diagram renders and is exportable
- [ ] Multi-hop graph traversal queries work correctly
- [ ] Impact analysis identifies all affected entities when removing a node
- [ ] Integration tests for graph sync and traversal

---

## Phase 8: AI Classification Service

**Goal:** Build the Python-based PII classification microservice that automatically classifies discovered fields by PII type and sensitivity level, using NLP and pattern matching.

**Duration:** 3-4 weeks

### Task 8.1: Classification Engine

**What:** Build the FastAPI service that accepts discovered fields (table name, column name, field type, sample values) and returns PII classifications with confidence scores.

**Design:**
```python
# apps/classifier/src/main.py
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI(title="PCM PII Classifier", version="1.0.0")

class FieldInput(BaseModel):
    table_or_object: str
    field_name: str
    field_type: str
    sample_values: list[str] | None = None

class ClassificationResult(BaseModel):
    pii_classification: str | None  # 'email', 'phone', 'ssn', 'name', 'address', 'health', etc.
    confidence: float               # 0.0 to 1.0
    is_special_category: bool       # GDPR Art. 9 special category
    gdpr_category: str | None
    ccpa_category: str | None
    alternative_classifications: list[dict]  # runner-up classifications

@app.post("/classify", response_model=list[ClassificationResult])
async def classify_fields(fields: list[FieldInput]) -> list[ClassificationResult]:
    results = []
    for field in fields:
        # Layer 1: Column name heuristics (email, phone, ssn, dob, etc.)
        # Layer 2: Data type analysis (INET -> IP address, DATE -> date_of_birth candidate)
        # Layer 3: Sample value pattern matching (regex for email, phone, SSN)
        # Layer 4: NLP classification for ambiguous fields
        classification = classify_field(field)
        results.append(classification)
    return results
```

**Testing:**
- [ ] Column named "email" with sample values containing "@" classified as email with >0.95 confidence
- [ ] Column named "phone" with "+1-555-..." samples classified as phone
- [ ] Column named "ssn" or "social_security_number" classified as ssn (special category)
- [ ] Column named "health_condition" classified as health (GDPR Art. 9 special category)
- [ ] Column named "notes" with mixed content classified with lower confidence
- [ ] Batch classification of 100 fields completes in <5 seconds
- [ ] API returns 422 for invalid input
- [ ] Health check endpoint returns 200

### Task 8.2: Integration with Scan Worker

**What:** Connect the scan worker (Phase 6) to the classification service. After discovering fields, the worker sends them to the classifier and stores the results in the `discovered_field` table.

**Design:**
```typescript
// packages/queue/src/scan-worker.ts (enhancement)
// After discovering raw fields, call the classifier
const classificationResults = await fetch(`${CLASSIFIER_URL}/classify`, {
  method: 'POST',
  body: JSON.stringify(rawFields),
}).then(r => r.json());

// Update discovered_field with classifications
for (const [index, field] of rawFields.entries()) {
  const classification = classificationResults[index];
  await db.update(discoveredField).set({
    piiClassification: classification.pii_classification,
    confidence: classification.confidence,
    isSpecialCategory: classification.is_special_category,
    classificationDetails: {
      classifierModel: 'pii-detect-v1',
      gdprCategory: classification.gdpr_category,
      ccpaCategory: classification.ccpa_category,
      alternativeClassifications: classification.alternative_classifications,
    },
  }).where(eq(discoveredField.id, field.id));
}
```

**Testing:**
- [ ] Scan + classify pipeline: scan a test database, classify all fields, verify results stored
- [ ] Classification details JSONB contains classifier model version
- [ ] Special category fields are flagged (is_special_category = true)
- [ ] Fields with confidence < 0.5 are marked as needing manual review
- [ ] Classifier service unavailable: scan still completes, fields stored without classification
- [ ] Dashboard shows classified fields with confidence indicators and category badges

### Definition of Done — Phase 8:
- [ ] PII classifier service deployed as a Docker container
- [ ] Classification accuracy > 90% on a test dataset of 500 labeled fields
- [ ] Integration with scan worker stores classifications in discovered_field
- [ ] Special category detection works for all GDPR Article 9 categories
- [ ] Dashboard displays classified fields with confidence scores
- [ ] Classifier health monitoring integrated with system health dashboard

---

## Phase 9: Assessments & Vendor Risk

**Goal:** Build the privacy assessment workflows (PIA, DPIA, LIA, TIA) and the vendor risk management module with DPA tracking.

**Duration:** 3-4 weeks

### Task 9.1: Assessment Templates & Workflow

**What:** Implement configurable assessment templates for PIA (ISO 29134), DPIA (GDPR Art. 35), LIA (Legitimate Interest Assessment), TIA (Transfer Impact Assessment), and AI Impact Assessment (EU AI Act). Build the assessment lifecycle: draft -> in_progress -> pending_review -> approved/rejected.

**Design:**
```typescript
// packages/core/src/assessment/templates.ts
export const DPIA_TEMPLATE = {
  type: 'DPIA',
  sections: [
    {
      title: 'Description of Processing',
      questions: [
        { id: 'q1', text: 'Describe the nature, scope, context, and purposes of the processing.', riskRelevant: false },
        { id: 'q2', text: 'What categories of personal data are processed?', riskRelevant: true },
        { id: 'q3', text: 'What is the volume of data subjects affected?', riskRelevant: true },
      ],
    },
    {
      title: 'Necessity and Proportionality',
      questions: [
        { id: 'q4', text: 'What is the legal basis for processing?', riskRelevant: true },
        { id: 'q5', text: 'How is data minimisation ensured?', riskRelevant: true },
      ],
    },
    {
      title: 'Risk Assessment',
      questions: [
        { id: 'q6', text: 'What are the risks to the rights and freedoms of data subjects?', riskRelevant: true },
        { id: 'q7', text: 'What measures are in place to mitigate identified risks?', riskRelevant: true },
      ],
    },
  ],
};
```

**Testing:**
- [ ] Create a DPIA assessment from template — all template questions pre-populated
- [ ] Answer questions and save — responses stored in questionnaire JSONB
- [ ] Risk ratings per question (none/low/medium/high) correctly stored
- [ ] Assessment status transitions: draft -> in_progress -> pending_review -> approved
- [ ] Reviewer can approve or reject with comments
- [ ] Rejected assessment returns to in_progress for revision
- [ ] Assessment linked to a processing activity via foreign key
- [ ] Assessment controls JSONB stores ISO 27701 and NIST PF mappings

### Task 9.2: Vendor Management & DPA Tracking

**What:** Build the vendor registry with risk scoring, DPA (Data Processing Agreement) tracking, and sub-processor management.

**Design:**
```typescript
// packages/core/src/vendor/management.ts
export const vendorSchema = z.object({
  name: z.string().min(1),
  website: z.string().url().optional(),
  vendorType: z.enum(['processor', 'sub_processor', 'controller', 'joint_controller']),
  jurisdictionCode: z.string().optional(),
  dpaDetails: z.object({
    dpaStatus: z.enum(['draft', 'pending_signature', 'active', 'expired', 'terminated']),
    dpaType: z.enum(['standard', 'SCC', 'BCR', 'custom']).optional(),
    effectiveDate: z.string().date().optional(),
    expiryDate: z.string().date().optional(),
    documentRef: z.string().optional(),
    subProcessors: z.array(z.string()).default([]),
    dataCategories: z.array(z.string()).default([]),
    transferMechanism: z.string().optional(),
    breachNotificationHours: z.number().optional(),
  }).default({}),
});

export function calculateRiskScore(vendor: Vendor): { score: number; level: string; factors: RiskFactor[] } {
  const factors: RiskFactor[] = [];
  let score = 0;

  // Jurisdiction risk: non-adequacy countries score higher
  if (!isAdequacyCountry(vendor.jurisdictionCode)) {
    factors.push({ factor: 'jurisdiction', score: 20, notes: `Located in ${vendor.jurisdictionCode}, no adequacy decision` });
    score += 20;
  }

  // DPA risk: missing or expired DPA
  if (vendor.dpaDetails.dpaStatus !== 'active') {
    factors.push({ factor: 'dpa_status', score: 30, notes: `DPA status: ${vendor.dpaDetails.dpaStatus}` });
    score += 30;
  }

  // Sub-processor risk: more sub-processors = more risk
  const subCount = vendor.dpaDetails.subProcessors?.length || 0;
  if (subCount > 5) {
    factors.push({ factor: 'sub_processors', score: 15, notes: `${subCount} sub-processors` });
    score += 15;
  }

  const level = score < 25 ? 'low' : score < 50 ? 'medium' : score < 75 ? 'high' : 'critical';
  return { score, level, factors };
}
```

**Testing:**
- [ ] Create a vendor with name, type, and jurisdiction
- [ ] DPA details stored in JSONB with all contract fields
- [ ] Risk score calculated correctly: vendor in non-adequacy country with no DPA = high risk
- [ ] Risk score: vendor with active DPA in adequacy country = low risk
- [ ] DPA expiry alert: vendors with DPA expiring within 90 days flagged
- [ ] Sub-processor list stored and retrievable
- [ ] Vendor status transitions: active -> under_review -> suspended -> terminated
- [ ] Dashboard shows vendor list with risk level color coding

### Task 9.3: Vendor & Assessment Dashboard

**What:** Build the dashboard sections for vendor management and assessment workflows.

**Testing:**
- [ ] Vendor list displays all vendors with name, type, risk level, DPA status
- [ ] Vendor risk distribution chart (pie chart: low/medium/high/critical)
- [ ] Assessment list shows all assessments with type, status, risk level
- [ ] Assessment detail view shows questionnaire with inline editing
- [ ] DPA expiry calendar view shows upcoming DPA renewals
- [ ] Vendor detail view shows associated processing activities and sub-processors

### Definition of Done — Phase 9:
- [ ] Assessment templates for DPIA, PIA, LIA, TIA, and AI Impact
- [ ] Assessment lifecycle with review and approval workflow
- [ ] Vendor management with DPA tracking and risk scoring
- [ ] Dashboard sections for vendors and assessments
- [ ] DPA expiry alerts
- [ ] Integration tests for assessment and vendor APIs

---

## Phase 10: AI Governance & Multi-Regulation Dashboard

**Goal:** Build the EU AI Act compliance module and the cross-regulation compliance posture dashboard.

**Duration:** 3-4 weeks

### Task 10.1: AI System Registry

**What:** Implement the AI system registry per EU AI Act requirements: system name, risk classification (unacceptable/high/limited/minimal), purpose, training data sources, transparency notices, and deployment status.

**Design:**
```typescript
// packages/core/src/ai-governance/registry.ts
export const aiSystemSchema = z.object({
  name: z.string().min(1),
  description: z.string().optional(),
  riskClass: z.enum(['unacceptable', 'high', 'limited', 'minimal']),
  purpose: z.string(),
  vendorId: z.string().uuid().optional(),
  usesPersonalData: z.boolean().default(false),
  automatedDecisionMaking: z.boolean().default(false),
  deploymentStatus: z.enum(['planned', 'development', 'deployed', 'decommissioned']),
  systemDetails: z.object({
    modelType: z.string().optional(),
    trainingDataSources: z.array(z.object({
      name: z.string(),
      containsPii: z.boolean(),
      legalBasis: z.string().optional(),
    })).default([]),
    euAiAct: z.object({
      conformityAssessmentRequired: z.boolean().optional(),
      conformityAssessmentDate: z.string().date().optional(),
      technicalDocRef: z.string().optional(),
    }).default({}),
  }).default({}),
});
```

**Testing:**
- [ ] Register a high-risk AI system with all required fields
- [ ] Training data sources recorded with PII flags and legal basis
- [ ] EU AI Act conformity assessment status tracked
- [ ] AI system linked to vendor (foreign key)
- [ ] GDPR Art. 22 flag (automated decision-making) correctly stored
- [ ] Transparency notice URL stored and validated
- [ ] Dashboard lists all AI systems with risk class color coding

### Task 10.2: Multi-Regulation Compliance Dashboard

**What:** Build the cross-regulation compliance posture dashboard showing the organization's compliance status across GDPR, CCPA/CPRA, LGPD, India DPDP, and active US state laws simultaneously.

**Design:**
```typescript
// packages/core/src/compliance/posture.ts
export async function calculateCompliancePosture(orgId: string): Promise<CompliancePosture[]> {
  const regulations = await db.query.regulation.findMany();
  const postures: CompliancePosture[] = [];

  for (const reg of regulations) {
    const consentScore = await calculateConsentCompliance(orgId, reg.code);
    const dsrScore = await calculateDSRCompliance(orgId, reg.code);
    const ropaScore = await calculateRoPACompliance(orgId, reg.code);
    const vendorScore = await calculateVendorCompliance(orgId, reg.code);

    postures.push({
      regulationCode: reg.code,
      overallScore: (consentScore + dsrScore + ropaScore + vendorScore) / 4,
      consentScore, dsrScore, ropaScore, vendorScore,
      openDsrs: await countOpenDSRs(orgId, reg.code),
      overdueDsrs: await countOverdueDSRs(orgId, reg.code),
    });
  }
  return postures;
}
```

**Testing:**
- [ ] Dashboard shows compliance scores per regulation as progress bars
- [ ] GDPR posture includes consent, DSR, RoPA, and vendor scores
- [ ] CCPA posture includes opt-out-of-sale and DSR metrics
- [ ] Overdue DSR count is highlighted in red
- [ ] Clicking a regulation drills down to detailed compliance gaps
- [ ] Overall score is weighted average of component scores
- [ ] Compliance posture recalculates on demand and caches for performance

### Definition of Done — Phase 10:
- [ ] AI system registry with EU AI Act fields
- [ ] AI impact assessment template linked to assessment workflow
- [ ] Cross-regulation compliance dashboard functional
- [ ] Compliance scores calculated for GDPR, CCPA, LGPD, DPDP
- [ ] Dashboard shows gaps and actionable recommendations

---

## Phase 11: OpenDSR Interoperability & API Hardening

**Goal:** Implement the OpenDSR v3 specification for interoperable DSR processing between controllers and processors, harden all public APIs, and add rate limiting, API versioning, and webhook delivery.

**Duration:** 3-4 weeks

### Task 11.1: OpenDSR v3 Endpoints

**What:** Implement the OpenDSR v3 API specification: controllers can send DSR requests to the platform acting as a processor, and the platform can send DSR requests to downstream processors.

**Design:**
```typescript
// apps/web/src/app/api/v1/opendsr/route.ts
// POST /api/v1/opendsr/requests — receive DSR from controller
// GET  /api/v1/opendsr/requests/:id — check DSR status
// POST /api/v1/opendsr/callbacks — send status updates to controller

export async function POST(request: NextRequest) {
  const body = await request.json();
  // Validate against OpenDSR JSON Schema
  const validation = openDSRSchema.safeParse(body);
  if (!validation.success) return Response.json({ error: validation.error }, { status: 400 });

  // Create DSR request from OpenDSR payload
  const dsr = await submitDSR(orgId, {
    requestType: mapOpenDSRType(body.regulation, body.subject_request_type),
    email: body.subject_identities.find(i => i.identity_type === 'email')?.identity_value,
    subjectRequestId: body.subject_request_id,
    statusCallbackUrl: body.status_callback_urls?.[0],
    source: 'opendsr',
  });

  return Response.json({
    controller_id: body.controller_id,
    subject_request_id: dsr.subjectRequestId,
    received_time: new Date().toISOString(),
    expected_completion_time: dsr.statutoryDeadline,
    status: 'pending',
  }, { status: 201 });
}
```

**Testing:**
- [ ] Valid OpenDSR request creates a DSR with source 'opendsr'
- [ ] OpenDSR subject_request_id is stored and returned
- [ ] Status callback URL is stored for later notifications
- [ ] OpenDSR erasure request maps to request_type 'deletion'
- [ ] OpenDSR access request maps to request_type 'access'
- [ ] Status query returns current DSR status in OpenDSR format
- [ ] Status callback is sent when DSR transitions to completed
- [ ] Invalid OpenDSR payload returns 400 with validation errors

### Task 11.2: API Hardening & Documentation

**What:** Add rate limiting, API key scoping (read-only vs read-write), request validation, error standardization, and OpenAPI documentation generation.

**Testing:**
- [ ] Rate limiting: 100 requests/minute per API key for standard endpoints
- [ ] Rate limiting: 10 requests/minute for DSR submission (abuse prevention)
- [ ] API key scopes: read-only key cannot create DSR requests
- [ ] All API errors return standardized format: `{ error: { code, message, details } }`
- [ ] OpenAPI spec generated and accessible at `/api/v1/openapi.json`
- [ ] Swagger UI accessible at `/api/v1/docs`

### Task 11.3: Webhook Delivery

**What:** Implement webhook delivery for key events: DSR status changes, consent events, assessment approvals, DPA expirations.

**Testing:**
- [ ] Webhook URL configured per organization
- [ ] DSR status change fires webhook with event payload
- [ ] Webhook delivery retries 3 times with exponential backoff on failure
- [ ] Webhook delivery log records success/failure and response code
- [ ] Webhook payload includes HMAC signature for verification

### Definition of Done — Phase 11:
- [ ] OpenDSR v3 endpoints functional for receiving and sending DSRs
- [ ] API rate limiting enforced
- [ ] API key scoping implemented
- [ ] OpenAPI documentation auto-generated
- [ ] Webhook delivery with retry and logging
- [ ] Integration tests for OpenDSR interoperability

---

## Phase 12: Self-Hosted Deployment & Production Readiness

**Goal:** Prepare the platform for production deployment: Docker/Kubernetes packaging, Helm chart, environment configuration, monitoring, backup strategy, security hardening, and documentation.

**Duration:** 4-5 weeks

### Task 12.1: Docker & Kubernetes Packaging

**What:** Create production Docker images for all services (web, classifier, workers), Docker Compose for single-server deployment, and Kubernetes manifests/Helm chart for orchestrated deployment.

**Design:**
```yaml
# docker-compose.prod.yml
services:
  web:
    build: { context: ., dockerfile: apps/web/Dockerfile, target: production }
    environment:
      - DATABASE_URL=postgresql://pcm:${DB_PASSWORD}@db:5432/pcm
      - REDIS_URL=redis://redis:6379
      - NEXTAUTH_URL=${PUBLIC_URL}
      - NEXTAUTH_SECRET=${AUTH_SECRET}
      - S3_ENDPOINT=http://minio:9000
    depends_on: [db, redis, minio]

  classifier:
    build: { context: ., dockerfile: apps/classifier/Dockerfile }
    environment:
      - MODEL_PATH=/models/pii-detect-v1

  worker:
    build: { context: ., dockerfile: apps/web/Dockerfile, target: worker }
    command: ["node", "dist/worker.js"]
    environment:
      - DATABASE_URL=postgresql://pcm:${DB_PASSWORD}@db:5432/pcm
      - REDIS_URL=redis://redis:6379
      - CLASSIFIER_URL=http://classifier:8000

  db:
    image: postgres:16-alpine
    volumes: [pgdata:/var/lib/postgresql/data]

  redis:
    image: redis:7-alpine

  minio:
    image: minio/minio:latest
    command: server /data --console-address ":9001"
```

**Testing:**
- [ ] `docker compose -f docker-compose.prod.yml up` starts all services
- [ ] Web application is accessible and functional
- [ ] Database migrations run on first startup
- [ ] Worker processes background jobs
- [ ] Classifier service responds to classification requests
- [ ] MinIO accepts file uploads for DSR response packages
- [ ] All services restart gracefully on failure (restart: unless-stopped)
- [ ] Helm chart deploys to a Kubernetes cluster with `helm install`

### Task 12.2: Security Hardening

**What:** Implement production security measures: TLS everywhere, CSRF protection, Content Security Policy, encryption at rest for sensitive fields, audit log tamper detection, and dependency vulnerability scanning.

**Testing:**
- [ ] All internal service communication uses TLS
- [ ] CSRF tokens required for all state-changing requests
- [ ] CSP headers prevent XSS and data exfiltration
- [ ] Database connection credentials encrypted in transit and at rest
- [ ] Data system connection configs encrypted with AES-256-GCM
- [ ] Audit log entries include hash chain for tamper detection
- [ ] Dependency scan (npm audit, pip audit) reports zero critical vulnerabilities
- [ ] Penetration test checklist completed for OWASP Top 10

### Task 12.3: Monitoring & Observability

**What:** Add health checks, structured logging, Prometheus metrics, and alerting for key operational metrics.

**Testing:**
- [ ] Health check endpoint returns 200 with service status
- [ ] Structured JSON logging with correlation IDs
- [ ] Prometheus metrics: DSR processing time, consent event rate, scan duration
- [ ] Alert: DSR approaching statutory deadline (3 days remaining)
- [ ] Alert: data system scan failure
- [ ] Alert: classifier service unavailable

### Task 12.4: Documentation & Deployment Guide

**What:** Write the deployment guide, configuration reference, and operations manual for self-hosted installations.

**Testing:**
- [ ] Deployment guide enables a new user to deploy the platform from scratch in under 1 hour
- [ ] Configuration reference documents all environment variables
- [ ] Backup and restore procedure tested end-to-end
- [ ] Upgrade procedure documented (database migration, zero-downtime deployment)

### Definition of Done — Phase 12:
- [ ] Docker Compose single-server deployment works end-to-end
- [ ] Helm chart deploys to Kubernetes
- [ ] Security hardening checklist completed
- [ ] Monitoring and alerting operational
- [ ] Deployment guide, configuration reference, and operations manual complete
- [ ] Load test: platform handles 100 concurrent users, 1000 DSR requests/day, 50 data system scans/hour
- [ ] All CI/CD pipelines green: build, test, lint, security scan, Docker build

---

## Summary

| Phase | Duration | Key Deliverables |
|-------|----------|-----------------|
| 1. Foundation & Auth | 3-4 weeks | Monorepo, database, auth, dashboard shell |
| 2. Consent Management | 3-4 weeks | Consent purposes, append-only records, state queries, dashboard |
| 3. DSR Workflow | 4-5 weeks | DSR portal, lifecycle engine, deadline tracking, response delivery |
| 4. Data Inventory & RoPA | 3-4 weeks | Data systems, processing activities, RoPA export |
| 5. Consent SDK & TCF | 4-5 weeks | JS SDK, cookie scanning, IAB TCF v2.3, W3C GPC |
| 6. Connectors & Discovery | 4-5 weeks | PostgreSQL/MySQL/Salesforce/S3 connectors, scan worker |
| 7. Data Flow Graph | 3-4 weeks | Graph layer, data flow visualization, traversal queries |
| 8. AI Classification | 3-4 weeks | PII classifier service, scan integration |
| 9. Assessments & Vendors | 3-4 weeks | PIA/DPIA templates, vendor risk, DPA tracking |
| 10. AI Governance & Dashboard | 3-4 weeks | AI system registry, multi-regulation compliance posture |
| 11. OpenDSR & API Hardening | 3-4 weeks | OpenDSR v3, rate limiting, webhooks, OpenAPI docs |
| 12. Deployment & Production | 4-5 weeks | Docker/K8s, security, monitoring, documentation |
| **Total estimated** | **~42-52 weeks** | **Full-featured, production-ready platform** |

### Critical Path

The critical path runs through: Phase 1 -> Phase 3 -> Phase 6 -> Phase 8 (Foundation -> DSR -> Connectors -> Classification). This is the longest dependency chain and represents the core AI-native differentiator: automated PII discovery feeding into automated DSR fulfillment.

### MVP Milestone (Phases 1-4)

After Phases 1-4 (~14-17 weeks), the platform delivers a usable MVP: consent management, DSR workflow with manual fulfillment, data inventory with RoPA export, and multi-tenant dashboard. This is sufficient for mid-market organizations to replace manual spreadsheet-based compliance processes.

### Differentiation Milestone (Phases 5-8)

After Phases 5-8 (~30-35 weeks), the platform delivers its key differentiators: the consent SDK with TCF/GPC compliance, automated data system scanning with AI classification, and visual data flow mapping. This is the functionality that separates it from manual compliance tools and positions it against enterprise platforms.

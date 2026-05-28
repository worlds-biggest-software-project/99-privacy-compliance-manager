# Data Model Suggestion 2: Event-Sourced / Audit-First (CQRS)

> Project: Privacy Compliance Manager · Created: 2026-05-12

## Philosophy

In this model, every state change in the privacy compliance system is recorded as an immutable event in a single append-only event store. The current state of any entity — a consent preference, a DSR request, a processing activity — is derived by replaying the sequence of events that affected it. Materialised read models (projections) are built for query performance, but the event store is the single source of truth.

This approach is architecturally natural for privacy compliance because the domain is fundamentally about provable history. GDPR Article 7(1) requires controllers to "demonstrate that the data subject has consented." Article 17(3) requires proving when erasure obligations arose and were fulfilled. DSR statutory deadlines require timestamped proof of receipt and completion. In an event-sourced system, these proofs are structural — they exist because the system literally cannot lose or overwrite history.

The CQRS (Command Query Responsibility Segregation) pattern separates the write path (commands that produce events) from the read path (projections that answer queries). This enables the write side to be optimized for append performance and audit integrity, while the read side can be denormalized, cached, and shaped for specific UI views or reporting needs. When a regulator asks "what was this organization's consent posture on March 15, 2025?", the system can replay events up to that timestamp and produce the exact answer — a capability that is extremely expensive to retrofit into a traditional CRUD system.

**Best for:** Organizations that need bulletproof audit trails, temporal queries ("what was true on date X?"), regulatory evidence packages, and AI-powered analytics over compliance event patterns. Also ideal for systems that must support multiple read models (compliance dashboard, regulatory report, DSR portal) from the same underlying data.

**Trade-offs:**
- (+) Complete, immutable audit trail by design — not bolted on as an afterthought
- (+) Temporal queries are trivial: replay events to any point in time
- (+) Multiple read models from a single source of truth — each UI/API gets an optimized view
- (+) Natural fit for AI analytics: event streams are ideal training data for pattern detection
- (+) GDPR "right to be forgotten" is handled by crypto-shredding, not deletion — provably secure
- (-) Higher implementation complexity than CRUD — team must understand event sourcing
- (-) Read model lag: projections are eventually consistent, not immediately consistent
- (-) Event schema evolution requires careful versioning strategy (upcasting)
- (-) Storage grows continuously — events are never deleted (though they can be archived)
- (-) Simple CRUD operations require more code than a direct UPDATE statement

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| GDPR Article 7(1) | Consent events form an immutable proof chain; consent can be "demonstrated" by replaying the event sequence |
| GDPR Article 17 | Right to erasure implemented via crypto-shredding: the subject's encryption key is destroyed, rendering their events unreadable while preserving the event sequence for audit |
| OpenDSR v3 | DSR lifecycle events map directly to OpenDSR status transitions (pending → in_progress → completed) |
| IAB TCF v2.3 | TCF consent string changes recorded as consent events with full TC String payload |
| ISO/IEC 27701:2025 | Event replay enables generation of PIMS audit evidence at any historical point |
| NIST Privacy Framework | Event classification tags map to NIST PF functions (Identify-P, Govern-P, Control-P, Communicate-P, Protect-P) |

---

## Event Store

```sql
-- =====================================================
-- CORE EVENT STORE
-- =====================================================
-- This is the single source of truth. All other tables
-- are materialised projections that can be rebuilt by
-- replaying events.

CREATE TABLE event_store (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    -- Stream identification
    stream_type     TEXT NOT NULL,           -- 'consent', 'dsr', 'processing_activity', 'vendor', 'assessment', 'ai_system'
    stream_id       UUID NOT NULL,           -- the aggregate root ID
    -- Event metadata
    event_type      TEXT NOT NULL,           -- e.g., 'ConsentGranted', 'DSRSubmitted', 'ProcessingActivityCreated'
    event_version   INTEGER NOT NULL,        -- monotonically increasing per stream
    -- Tenant
    org_id          UUID NOT NULL,
    -- Payload
    event_data      JSONB NOT NULL,          -- the event payload
    -- Actor
    actor_id        UUID,                    -- who/what caused this event
    actor_type      TEXT NOT NULL CHECK (actor_type IN ('user', 'system', 'api', 'ai_agent', 'data_subject')),
    -- Crypto-shredding support
    encryption_key_id TEXT,                  -- reference to the key used to encrypt PII in event_data
    -- Context
    correlation_id  UUID,                    -- links related events across streams
    causation_id    UUID,                    -- the event that caused this event
    ip_address      INET,
    -- Timestamp
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- Uniqueness constraint prevents duplicate events
    UNIQUE (stream_id, event_version)
);

-- Primary query patterns
CREATE INDEX idx_event_store_stream ON event_store(stream_id, event_version);
CREATE INDEX idx_event_store_type ON event_store(stream_type, event_type);
CREATE INDEX idx_event_store_org ON event_store(org_id, created_at DESC);
CREATE INDEX idx_event_store_correlation ON event_store(correlation_id);
CREATE INDEX idx_event_store_created ON event_store(created_at DESC);

-- Partition by month for storage management
-- In production: CREATE TABLE event_store (...) PARTITION BY RANGE (created_at);
```

### Event Type Catalogue

```sql
-- =====================================================
-- EVENT TYPE REGISTRY
-- =====================================================
-- Documents all known event types and their schema versions.
-- Used for event upcasting and schema evolution.

CREATE TABLE event_type_registry (
    event_type      TEXT NOT NULL,
    schema_version  INTEGER NOT NULL,
    json_schema     JSONB NOT NULL,          -- JSON Schema for validating event_data
    description     TEXT,
    deprecated      BOOLEAN DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (event_type, schema_version)
);
```

### Example Events

```json
// ConsentGranted event
{
    "stream_type": "consent",
    "stream_id": "a1b2c3d4-...",
    "event_type": "ConsentGranted",
    "event_version": 1,
    "event_data": {
        "data_subject_id": "e5f6a7b8-...",
        "purpose_code": "analytics",
        "legal_basis": "consent",
        "collected_via": "cookie_banner",
        "source_domain": "example.com",
        "tcf_consent_string": "CPz...",
        "tcf_vendor_list_version": 42,
        "gpc_signal_detected": false,
        "granted_at": "2026-05-12T10:30:00Z",
        "expires_at": "2027-05-12T10:30:00Z"
    }
}

// DSRSubmitted event
{
    "stream_type": "dsr",
    "stream_id": "b2c3d4e5-...",
    "event_type": "DSRSubmitted",
    "event_version": 1,
    "event_data": {
        "subject_request_id": "opendsr-req-123",
        "request_type": "access",
        "requester_email": "[ENCRYPTED]",
        "jurisdiction_code": "EU-DE",
        "regulation_code": "GDPR",
        "statutory_deadline": "2026-06-11",
        "source": "portal",
        "status_callback_url": "https://processor.example.com/callback"
    }
}

// ProcessingActivityApproved event
{
    "stream_type": "processing_activity",
    "stream_id": "c3d4e5f6-...",
    "event_type": "ProcessingActivityApproved",
    "event_version": 3,
    "event_data": {
        "approved_by": "d4e5f6a7-...",
        "previous_status": "under_review",
        "legal_basis": "legitimate_interest",
        "purposes": ["customer_support", "service_improvement"],
        "data_subject_categories": ["customers"],
        "retention_period": "3 years"
    }
}
```

## Materialised Read Models (Projections)

```sql
-- =====================================================
-- PROJECTION: CURRENT CONSENT STATE
-- =====================================================
-- Rebuilt by replaying all consent stream events.
-- Provides fast lookups for "what is the current consent
-- status for this data subject + purpose?"

CREATE TABLE projection_consent_current (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL,
    data_subject_id UUID NOT NULL,
    purpose_code    TEXT NOT NULL,
    status          TEXT NOT NULL,           -- 'active', 'withdrawn', 'expired'
    legal_basis     TEXT,
    granted_at      TIMESTAMPTZ,
    withdrawn_at    TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    tcf_consent_string TEXT,
    gpc_signal_detected BOOLEAN,
    last_event_id   UUID NOT NULL,           -- tracks which event this projection is current to
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, data_subject_id, purpose_code)
);

CREATE INDEX idx_proj_consent_subject ON projection_consent_current(data_subject_id);
CREATE INDEX idx_proj_consent_org_status ON projection_consent_current(org_id, status);

-- =====================================================
-- PROJECTION: DSR DASHBOARD
-- =====================================================
-- Denormalized view for DSR status monitoring.

CREATE TABLE projection_dsr_dashboard (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id              UUID NOT NULL,
    dsr_stream_id       UUID NOT NULL UNIQUE,
    subject_request_id  TEXT,
    request_type        TEXT NOT NULL,
    status              TEXT NOT NULL,
    requester_email     TEXT,                -- encrypted
    jurisdiction_code   TEXT,
    regulation_code     TEXT,
    statutory_deadline  DATE,
    assigned_to_name    TEXT,
    submitted_at        TIMESTAMPTZ,
    completed_at        TIMESTAMPTZ,
    days_remaining      INTEGER,             -- computed at projection time
    tasks_total         INTEGER DEFAULT 0,
    tasks_completed     INTEGER DEFAULT 0,
    last_event_id       UUID NOT NULL,
    projected_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_dsr_org ON projection_dsr_dashboard(org_id);
CREATE INDEX idx_proj_dsr_status ON projection_dsr_dashboard(org_id, status);
CREATE INDEX idx_proj_dsr_deadline ON projection_dsr_dashboard(statutory_deadline)
    WHERE status NOT IN ('completed', 'denied', 'cancelled');

-- =====================================================
-- PROJECTION: DATA INVENTORY (RoPA)
-- =====================================================
-- Materialised from processing_activity stream events.

CREATE TABLE projection_processing_activity (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id              UUID NOT NULL,
    pa_stream_id        UUID NOT NULL UNIQUE,
    name                TEXT NOT NULL,
    description         TEXT,
    purposes            TEXT[],
    legal_basis         TEXT,
    data_subject_categories TEXT[],
    data_categories     TEXT[],
    cross_border_transfers BOOLEAN,
    transfer_safeguards TEXT,
    retention_period    TEXT,
    security_measures   TEXT,
    status              TEXT,
    owner_name          TEXT,
    last_reviewed_at    TIMESTAMPTZ,
    -- Denormalized relationships
    data_systems        JSONB DEFAULT '[]',  -- [{id, name, type, role}]
    vendors             JSONB DEFAULT '[]',  -- [{id, name, role}]
    jurisdictions       JSONB DEFAULT '[]',  -- [{code, name, transfer_mechanism}]
    last_event_id       UUID NOT NULL,
    projected_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_pa_org ON projection_processing_activity(org_id);
CREATE INDEX idx_proj_pa_status ON projection_processing_activity(org_id, status);

-- =====================================================
-- PROJECTION: VENDOR RISK OVERVIEW
-- =====================================================

CREATE TABLE projection_vendor_overview (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL,
    vendor_stream_id UUID NOT NULL UNIQUE,
    name            TEXT NOT NULL,
    vendor_type     TEXT,
    jurisdiction_code TEXT,
    risk_score      INTEGER,
    risk_level      TEXT,
    status          TEXT,
    dpa_status      TEXT,
    dpa_expiry_date DATE,
    processing_activities JSONB DEFAULT '[]', -- [{id, name}]
    last_event_id   UUID NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_vendor_org ON projection_vendor_overview(org_id);
CREATE INDEX idx_proj_vendor_risk ON projection_vendor_overview(org_id, risk_level);

-- =====================================================
-- PROJECTION: COMPLIANCE POSTURE
-- =====================================================
-- Cross-regulation compliance dashboard view.

CREATE TABLE projection_compliance_posture (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL,
    regulation_code TEXT NOT NULL,
    overall_score   NUMERIC(5,2),            -- 0.00 to 100.00
    -- Breakdown by compliance area
    consent_score   NUMERIC(5,2),
    dsr_score       NUMERIC(5,2),
    ropa_score      NUMERIC(5,2),
    vendor_score    NUMERIC(5,2),
    assessment_score NUMERIC(5,2),
    -- Counts
    open_dsrs       INTEGER DEFAULT 0,
    overdue_dsrs    INTEGER DEFAULT 0,
    active_processing_activities INTEGER DEFAULT 0,
    vendors_without_dpa INTEGER DEFAULT 0,
    pending_assessments INTEGER DEFAULT 0,
    last_event_id   UUID NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, regulation_code)
);

CREATE INDEX idx_proj_compliance_org ON projection_compliance_posture(org_id);
```

## Reference Data (Non-Event-Sourced)

```sql
-- =====================================================
-- REFERENCE DATA
-- =====================================================
-- These tables hold slowly-changing reference data that
-- does not need event sourcing. They are maintained via
-- standard CRUD operations.

CREATE TABLE organization (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    domain          TEXT,
    lei             TEXT,
    dpo_email       TEXT,
    dpo_name        TEXT,
    settings        JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE org_user (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organization(id),
    email           TEXT NOT NULL,
    name            TEXT NOT NULL,
    role            TEXT NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, email)
);

CREATE TABLE jurisdiction (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code            TEXT NOT NULL UNIQUE,
    name            TEXT NOT NULL,
    parent_code     TEXT,
    region          TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE regulation (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code            TEXT NOT NULL UNIQUE,
    name            TEXT NOT NULL,
    full_name       TEXT,
    effective_date  DATE,
    dsr_deadline_days INTEGER,
    requires_dpo    BOOLEAN DEFAULT false,
    requires_dpia   BOOLEAN DEFAULT false,
    requires_ropa   BOOLEAN DEFAULT false,
    url             TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE data_category (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    regulation_id   UUID NOT NULL REFERENCES regulation(id),
    code            TEXT NOT NULL,
    name            TEXT NOT NULL,
    description     TEXT,
    is_special      BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (regulation_id, code)
);

CREATE TABLE consent_purpose (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organization(id),
    code            TEXT NOT NULL,
    name            TEXT NOT NULL,
    description     TEXT,
    legal_basis     TEXT NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, code)
);

-- =====================================================
-- CRYPTO-SHREDDING KEY STORE
-- =====================================================
-- Each data subject gets a unique encryption key.
-- When a subject exercises the right to erasure (GDPR Art. 17),
-- we destroy the key rather than deleting events.

CREATE TABLE subject_encryption_key (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL,
    data_subject_id UUID NOT NULL UNIQUE,
    encrypted_key   BYTEA NOT NULL,          -- the AES key, itself encrypted with a master key
    key_status      TEXT NOT NULL DEFAULT 'active' CHECK (key_status IN ('active', 'destroyed')),
    destroyed_at    TIMESTAMPTZ,
    destroyed_reason TEXT,                    -- 'erasure_request', 'retention_expired'
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_subject_key_org ON subject_encryption_key(org_id);
CREATE INDEX idx_subject_key_status ON subject_encryption_key(key_status);
```

## Snapshot Store

```sql
-- =====================================================
-- SNAPSHOT STORE
-- =====================================================
-- Periodic snapshots of aggregate state to avoid replaying
-- long event histories for every read.

CREATE TABLE event_snapshot (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_type     TEXT NOT NULL,
    stream_id       UUID NOT NULL,
    snapshot_version INTEGER NOT NULL,        -- the event_version this snapshot is current to
    snapshot_data   JSONB NOT NULL,           -- serialized aggregate state
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_id, snapshot_version)
);

CREATE INDEX idx_snapshot_stream ON event_snapshot(stream_id, snapshot_version DESC);
```

---

## Key Query Patterns

### Temporal Query: Consent State at a Point in Time

```sql
-- "What was this data subject's consent status for analytics
--  on March 15, 2025?"
SELECT event_data
FROM event_store
WHERE stream_type = 'consent'
  AND org_id = $1
  AND event_data->>'data_subject_id' = $2
  AND event_data->>'purpose_code' = 'analytics'
  AND created_at <= '2025-03-15T23:59:59Z'
ORDER BY created_at DESC
LIMIT 1;
```

### Rebuild a Projection

```sql
-- Rebuild current consent state for a single data subject
-- by replaying all their consent events in order
SELECT
    event_data->>'purpose_code' AS purpose_code,
    event_type,
    event_data->>'granted_at' AS granted_at,
    event_data->>'withdrawn_at' AS withdrawn_at,
    event_data->>'expires_at' AS expires_at,
    created_at
FROM event_store
WHERE stream_type = 'consent'
  AND event_data->>'data_subject_id' = $1
ORDER BY created_at ASC;
```

### DSR Audit Trail

```sql
-- Complete history of a DSR request for regulatory evidence
SELECT
    event_type,
    event_version,
    event_data,
    actor_type,
    created_at
FROM event_store
WHERE stream_type = 'dsr'
  AND stream_id = $1
ORDER BY event_version ASC;
```

### Crypto-Shredding: Exercise Right to Erasure

```sql
-- Step 1: Mark the key as destroyed
UPDATE subject_encryption_key
SET key_status = 'destroyed',
    destroyed_at = now(),
    destroyed_reason = 'erasure_request'
WHERE data_subject_id = $1
  AND org_id = $2;

-- Step 2: The events remain in the event store but their
-- encrypted PII fields are now unreadable. The event
-- sequence (consent granted, DSR submitted, etc.) remains
-- for audit purposes, but personal data is cryptographically
-- inaccessible.

-- Step 3: Rebuild projections — the subject's records
-- will disappear from read models since PII cannot be
-- decrypted.
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store | 2 | `event_store`, `event_type_registry` |
| Projections | 5 | consent, DSR dashboard, processing activity, vendor, compliance posture |
| Reference Data | 6 | organization, org_user, jurisdiction, regulation, data_category, consent_purpose |
| Crypto-Shredding | 1 | `subject_encryption_key` |
| Snapshots | 1 | `event_snapshot` |
| **Total** | **15** | Significantly fewer tables than normalized model; complexity shifts to event processing |

---

## Key Design Decisions

1. **Single event store table** — all domain events across all aggregate types live in one table, partitioned by `created_at`. This enables cross-domain correlation queries (e.g., "show all events related to this data subject across consent, DSR, and processing activity streams") that would require complex joins in a multi-table event store.

2. **Crypto-shredding for GDPR Article 17** — rather than deleting events (which would break audit integrity), each data subject's PII is encrypted with a unique key. Erasure destroys the key, making PII unreadable while preserving the event sequence. This satisfies both the right to erasure and the accountability principle simultaneously.

3. **Projections are disposable** — every projection table can be dropped and rebuilt from the event store. This means read model schema changes don't require migrations — just rebuild the projection with the new schema. This dramatically reduces deployment risk.

4. **Event versioning per stream** — `event_version` is unique per `stream_id`, providing optimistic concurrency control. Two concurrent commands on the same aggregate will conflict on the version number, preventing lost updates without distributed locking.

5. **Correlation and causation IDs** — `correlation_id` links events that were triggered by the same user action (e.g., a DSR submission that triggers task creation events). `causation_id` identifies which event directly caused another. These enable full causal chain reconstruction for regulatory evidence.

6. **JSONB event payloads with schema registry** — event data is stored as JSONB for flexibility, but `event_type_registry` maintains JSON Schema definitions for each event type and version. This enables automated validation during write and schema-aware event upcasting during read.

7. **Projection staleness tracking** — each projection row includes `last_event_id`, enabling the system to detect and report projection lag. If a projection is behind the event store, the UI can show a "data is being updated" indicator rather than silently serving stale data.

8. **Snapshots for performance** — long-running aggregates (a processing activity with hundreds of edits) don't require replaying all events for every read. Periodic snapshots capture aggregate state, and only events after the latest snapshot need replaying.

9. **AI-friendly event stream** — the event store is inherently a structured time series of compliance actions. This is ideal training data for AI models that detect compliance patterns, predict DSR volumes, identify consent fatigue, or flag anomalous processing activities.

10. **Reference data is not event-sourced** — jurisdictions, regulations, and data categories change slowly and don't need temporal queries. Keeping them as simple CRUD tables avoids over-engineering while still supporting the event-sourced domain entities.

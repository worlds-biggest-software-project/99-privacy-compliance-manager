# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Privacy Compliance Manager · Created: 2026-05-12

## Philosophy

This model follows a classical normalized relational approach where every distinct privacy concept — data subjects, consent records, DSR requests, processing activities, jurisdictions, vendors — receives its own dedicated table with explicit foreign key relationships. The schema enforces referential integrity at the database level, ensuring that no consent record can reference a non-existent data subject and no DSR can reference a non-existent jurisdiction. Junction tables handle many-to-many relationships (processing activities to data systems, regulations to jurisdictions, vendors to processing activities).

This is the approach used by traditional enterprise privacy platforms like OneTrust and TrustArc, where the data model evolved from compliance checklists into relational databases. It maps naturally to the way privacy regulations describe obligations: Article 30 requires a "record of processing activities" — this model gives that concept a first-class table with every required field as a column.

The trade-off is schema rigidity. When a new jurisdiction adds a novel data category or a new regulation introduces a concept that doesn't fit existing tables, schema migrations are required. However, for a domain as well-defined as privacy compliance — where the core concepts (consent, DSR, RoPA, assessment, vendor) are standardized across GDPR, CCPA, LGPD, and other major laws — this rigidity is a feature, not a bug.

**Best for:** Teams that value data integrity guarantees, need complex cross-entity reporting (e.g., "show all processing activities involving special category data for vendors in the EU"), and operate in a stable regulatory environment where the schema won't change weekly.

**Trade-offs:**
- (+) Strongest referential integrity — the database prevents orphaned records
- (+) Complex queries are straightforward SQL joins, not document traversals
- (+) Easiest to audit and explain to regulators — every concept has a table
- (+) Well-understood by most development teams
- (-) Schema migrations required for new jurisdictions or regulatory concepts
- (-) Highest table count — more complex to manage and deploy
- (-) Junction tables can make simple queries verbose
- (-) Multi-tenant isolation via row-level security adds complexity to every query

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| GDPR Article 30 | `processing_activity` table maps 1:1 to RoPA requirements; columns correspond to Art. 30(1) fields |
| ISO/IEC 27701:2025 | `assessment` and `assessment_control` tables support PIMS audit workflows |
| ISO/IEC 29134:2023 | `assessment` table with `type = 'PIA'` or `'DPIA'` supports PIA workflow per the standard |
| OpenDSR v3 | `dsr_request` table fields align with OpenDSR JSON schema (subject_request_id, subject_identities, submitted_time, status_callback_url) |
| IAB TCF v2.3 | `consent_record` includes `tcf_consent_string`, `tcf_vendor_list_version`, and `tcf_purpose_consents` fields |
| W3C Global Privacy Control | `consent_record` includes `gpc_signal_detected` boolean |
| ISO 3166 | `jurisdiction` table uses ISO 3166-1 alpha-2 codes as primary identifiers |
| NIST Privacy Framework 1.0 | `assessment_control` references NIST PF function/category/subcategory identifiers |

---

## Organization & Multi-Tenancy

```sql
-- =====================================================
-- ORGANIZATION & MULTI-TENANCY
-- =====================================================

CREATE TABLE organization (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    domain          TEXT,
    lei             TEXT,                    -- ISO 17442 Legal Entity Identifier
    dpo_email       TEXT,                    -- Data Protection Officer contact
    dpo_name        TEXT,
    settings        JSONB DEFAULT '{}',      -- org-level configuration
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_organization_slug ON organization(slug);

CREATE TABLE org_user (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organization(id),
    email           TEXT NOT NULL,
    name            TEXT NOT NULL,
    role            TEXT NOT NULL CHECK (role IN ('admin', 'privacy_officer', 'analyst', 'viewer')),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, email)
);

CREATE INDEX idx_org_user_org ON org_user(org_id);
CREATE INDEX idx_org_user_email ON org_user(email);
```

## Jurisdictions & Regulations

```sql
-- =====================================================
-- JURISDICTIONS & REGULATIONS
-- =====================================================

CREATE TABLE jurisdiction (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code            TEXT NOT NULL UNIQUE,    -- ISO 3166-1 alpha-2 or composite (e.g., 'US-CA')
    name            TEXT NOT NULL,
    parent_code     TEXT REFERENCES jurisdiction(code), -- hierarchy: US-CA -> US
    region          TEXT,                    -- 'EU', 'APAC', 'Americas', etc.
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_jurisdiction_code ON jurisdiction(code);
CREATE INDEX idx_jurisdiction_parent ON jurisdiction(parent_code);

CREATE TABLE regulation (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code            TEXT NOT NULL UNIQUE,    -- e.g., 'GDPR', 'CCPA', 'LGPD', 'DPDP'
    name            TEXT NOT NULL,
    full_name       TEXT,                    -- e.g., 'General Data Protection Regulation (EU) 2016/679'
    effective_date  DATE,
    version         TEXT,
    dsr_deadline_days INTEGER,               -- statutory DSR response deadline
    requires_dpo    BOOLEAN DEFAULT false,
    requires_dpia   BOOLEAN DEFAULT false,
    requires_ropa   BOOLEAN DEFAULT false,
    url             TEXT,                    -- link to official regulation text
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE regulation_jurisdiction (
    regulation_id   UUID NOT NULL REFERENCES regulation(id),
    jurisdiction_id UUID NOT NULL REFERENCES jurisdiction(id),
    PRIMARY KEY (regulation_id, jurisdiction_id)
);

-- Data categories as defined per regulation (GDPR Art. 9 special categories,
-- CCPA sensitive data, etc.)
CREATE TABLE data_category (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    regulation_id   UUID NOT NULL REFERENCES regulation(id),
    code            TEXT NOT NULL,           -- e.g., 'GDPR_ART9_HEALTH', 'CCPA_SENSITIVE_SSN'
    name            TEXT NOT NULL,
    description     TEXT,
    is_special      BOOLEAN NOT NULL DEFAULT false, -- special/sensitive category flag
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (regulation_id, code)
);

CREATE INDEX idx_data_category_regulation ON data_category(regulation_id);
```

## Data Subjects

```sql
-- =====================================================
-- DATA SUBJECTS
-- =====================================================

CREATE TABLE data_subject (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organization(id),
    external_id     TEXT,                    -- controller's own ID for the subject
    email           TEXT,
    email_hash      TEXT,                    -- SHA-256 for pseudonymised matching
    phone           TEXT,
    phone_hash      TEXT,
    name            TEXT,
    jurisdiction_id UUID REFERENCES jurisdiction(id), -- determined or declared jurisdiction
    identity_verified BOOLEAN DEFAULT false,
    verified_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_data_subject_org ON data_subject(org_id);
CREATE INDEX idx_data_subject_email_hash ON data_subject(email_hash);
CREATE INDEX idx_data_subject_external ON data_subject(org_id, external_id);
```

## Consent Management

```sql
-- =====================================================
-- CONSENT MANAGEMENT
-- =====================================================

-- Purposes for which consent is collected
CREATE TABLE consent_purpose (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organization(id),
    code            TEXT NOT NULL,           -- e.g., 'analytics', 'marketing', 'functional'
    name            TEXT NOT NULL,
    description     TEXT,
    legal_basis     TEXT NOT NULL CHECK (legal_basis IN (
        'consent', 'contract', 'legal_obligation',
        'vital_interest', 'public_task', 'legitimate_interest'
    )),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, code)
);

CREATE INDEX idx_consent_purpose_org ON consent_purpose(org_id);

-- Individual consent records (immutable audit trail)
CREATE TABLE consent_record (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organization(id),
    data_subject_id UUID NOT NULL REFERENCES data_subject(id),
    purpose_id      UUID NOT NULL REFERENCES consent_purpose(id),
    action          TEXT NOT NULL CHECK (action IN ('grant', 'withdraw', 'update')),
    status          TEXT NOT NULL CHECK (status IN ('active', 'withdrawn', 'expired')),
    collected_via   TEXT,                    -- 'cookie_banner', 'preference_centre', 'api', 'form'
    ip_address      INET,
    user_agent      TEXT,
    -- IAB TCF v2.3 fields
    tcf_consent_string      TEXT,            -- TC String per IAB TCF specification
    tcf_vendor_list_version INTEGER,
    tcf_purpose_consents    INTEGER[],       -- array of consented purpose IDs per TCF
    -- W3C GPC
    gpc_signal_detected     BOOLEAN DEFAULT false,
    -- Validity
    granted_at      TIMESTAMPTZ,
    withdrawn_at    TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    -- Metadata
    source_domain   TEXT,                    -- domain where consent was collected
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Consent records are append-only; never updated, only new records inserted
CREATE INDEX idx_consent_record_subject ON consent_record(data_subject_id);
CREATE INDEX idx_consent_record_org ON consent_record(org_id);
CREATE INDEX idx_consent_record_purpose ON consent_record(purpose_id);
CREATE INDEX idx_consent_record_created ON consent_record(created_at DESC);
CREATE INDEX idx_consent_record_status ON consent_record(org_id, status);

-- Cookie domains and scanning results
CREATE TABLE cookie_domain (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organization(id),
    domain          TEXT NOT NULL,
    last_scanned_at TIMESTAMPTZ,
    scan_status     TEXT CHECK (scan_status IN ('pending', 'scanning', 'complete', 'error')),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, domain)
);

CREATE TABLE cookie (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    domain_id       UUID NOT NULL REFERENCES cookie_domain(id),
    cookie_name     TEXT NOT NULL,
    cookie_domain   TEXT NOT NULL,
    category        TEXT CHECK (category IN ('strictly_necessary', 'functional', 'analytics', 'advertising', 'social_media', 'uncategorized')),
    purpose_id      UUID REFERENCES consent_purpose(id),
    provider        TEXT,
    duration_seconds INTEGER,
    description     TEXT,
    is_first_party  BOOLEAN,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_cookie_domain ON cookie(domain_id);
```

## Data Subject Requests (DSR)

```sql
-- =====================================================
-- DATA SUBJECT REQUESTS (DSR / DSAR)
-- =====================================================

CREATE TABLE dsr_request (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id                  UUID NOT NULL REFERENCES organization(id),
    data_subject_id         UUID REFERENCES data_subject(id),
    -- OpenDSR-aligned fields
    subject_request_id      TEXT UNIQUE,     -- OpenDSR subject_request_id
    request_type            TEXT NOT NULL CHECK (request_type IN (
        'access', 'deletion', 'rectification', 'portability',
        'restriction', 'objection', 'opt_out_sale'
    )),
    status                  TEXT NOT NULL DEFAULT 'pending' CHECK (status IN (
        'pending', 'identity_verification', 'in_progress',
        'awaiting_review', 'completed', 'denied', 'cancelled'
    )),
    -- Jurisdiction and regulation
    jurisdiction_id         UUID REFERENCES jurisdiction(id),
    regulation_id           UUID REFERENCES regulation(id),
    statutory_deadline      DATE,            -- calculated from regulation.dsr_deadline_days
    -- Requester info (before data_subject match)
    requester_email         TEXT,
    requester_name          TEXT,
    requester_identity_proof TEXT,           -- reference to uploaded document
    -- Processing
    assigned_to             UUID REFERENCES org_user(id),
    submitted_at            TIMESTAMPTZ NOT NULL DEFAULT now(),
    verified_at             TIMESTAMPTZ,
    completed_at            TIMESTAMPTZ,
    denial_reason           TEXT,
    -- OpenDSR callback
    status_callback_url     TEXT,
    -- Metadata
    source                  TEXT,            -- 'portal', 'email', 'api', 'opendsr'
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_dsr_request_org ON dsr_request(org_id);
CREATE INDEX idx_dsr_request_subject ON dsr_request(data_subject_id);
CREATE INDEX idx_dsr_request_status ON dsr_request(org_id, status);
CREATE INDEX idx_dsr_request_deadline ON dsr_request(statutory_deadline)
    WHERE status NOT IN ('completed', 'denied', 'cancelled');

-- Tasks spawned by a DSR to query individual data systems
CREATE TABLE dsr_task (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dsr_request_id  UUID NOT NULL REFERENCES dsr_request(id),
    data_system_id  UUID NOT NULL REFERENCES data_system(id), -- defined below
    task_type       TEXT NOT NULL CHECK (task_type IN ('discover', 'retrieve', 'delete', 'rectify', 'export')),
    status          TEXT NOT NULL DEFAULT 'pending' CHECK (status IN (
        'pending', 'running', 'completed', 'failed', 'skipped'
    )),
    result_summary  TEXT,
    records_found   INTEGER,
    records_affected INTEGER,
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    error_message   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_dsr_task_request ON dsr_task(dsr_request_id);
CREATE INDEX idx_dsr_task_status ON dsr_task(status);

-- Response package assembled for the data subject
CREATE TABLE dsr_response (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dsr_request_id  UUID NOT NULL REFERENCES dsr_request(id),
    response_type   TEXT NOT NULL CHECK (response_type IN ('data_package', 'confirmation', 'denial', 'extension_notice')),
    file_reference  TEXT,                    -- S3 key or file path to assembled package
    redaction_applied BOOLEAN DEFAULT false,
    delivered_at    TIMESTAMPTZ,
    delivery_method TEXT,                    -- 'email', 'portal_download', 'api'
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_dsr_response_request ON dsr_response(dsr_request_id);
```

## Data Systems & Connectors

```sql
-- =====================================================
-- DATA SYSTEMS & CONNECTORS
-- =====================================================

CREATE TABLE data_system (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organization(id),
    name            TEXT NOT NULL,
    system_type     TEXT NOT NULL,           -- 'postgresql', 'salesforce', 'aws_s3', 'snowflake', etc.
    description     TEXT,
    host            TEXT,
    connection_config JSONB,                 -- encrypted connection details
    health_status   TEXT DEFAULT 'unknown' CHECK (health_status IN ('healthy', 'degraded', 'unreachable', 'unknown')),
    last_health_check TIMESTAMPTZ,
    last_scan_at    TIMESTAMPTZ,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_data_system_org ON data_system(org_id);
CREATE INDEX idx_data_system_type ON data_system(system_type);

-- Discovered data fields within a connected system
CREATE TABLE discovered_field (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    data_system_id  UUID NOT NULL REFERENCES data_system(id),
    table_or_object TEXT NOT NULL,           -- table name, object name, file path
    field_name      TEXT NOT NULL,
    field_type      TEXT,                    -- 'string', 'email', 'phone', 'date', etc.
    pii_classification TEXT,                 -- 'name', 'email', 'ssn', 'health', 'biometric', etc.
    confidence      NUMERIC(3,2),            -- AI classification confidence 0.00-1.00
    data_category_id UUID REFERENCES data_category(id),
    is_special_category BOOLEAN DEFAULT false,
    record_count    BIGINT,
    last_scanned_at TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_discovered_field_system ON discovered_field(data_system_id);
CREATE INDEX idx_discovered_field_pii ON discovered_field(pii_classification);
CREATE INDEX idx_discovered_field_special ON discovered_field(is_special_category) WHERE is_special_category = true;
```

## Processing Activities (RoPA — GDPR Article 30)

```sql
-- =====================================================
-- PROCESSING ACTIVITIES (RoPA) — GDPR Article 30
-- =====================================================

CREATE TABLE processing_activity (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id              UUID NOT NULL REFERENCES organization(id),
    name                TEXT NOT NULL,
    description         TEXT,
    -- Art. 30(1)(a) — controller identity (the organization)
    -- Art. 30(1)(b) — purposes of processing
    purposes            TEXT[],
    legal_basis         TEXT NOT NULL CHECK (legal_basis IN (
        'consent', 'contract', 'legal_obligation',
        'vital_interest', 'public_task', 'legitimate_interest'
    )),
    -- Art. 30(1)(c) — categories of data subjects
    data_subject_categories TEXT[],          -- e.g., ['customers', 'employees', 'website_visitors']
    -- Art. 30(1)(c) — categories of personal data
    data_categories     TEXT[],              -- e.g., ['contact_info', 'financial', 'health']
    -- Art. 30(1)(d) — recipients
    -- (handled via processing_activity_vendor junction table)
    -- Art. 30(1)(e) — transfers to third countries
    cross_border_transfers BOOLEAN DEFAULT false,
    transfer_safeguards TEXT,                -- 'SCC', 'BCR', 'adequacy_decision', 'derogation'
    -- Art. 30(1)(f) — retention periods
    retention_period    TEXT,                -- e.g., '3 years', '6 months after contract end'
    retention_days      INTEGER,             -- numeric equivalent for deadline calculation
    -- Art. 30(1)(g) — security measures
    security_measures   TEXT,
    -- Status
    status              TEXT NOT NULL DEFAULT 'draft' CHECK (status IN ('draft', 'active', 'under_review', 'archived')),
    owner_id            UUID REFERENCES org_user(id),
    last_reviewed_at    TIMESTAMPTZ,
    next_review_date    DATE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_processing_activity_org ON processing_activity(org_id);
CREATE INDEX idx_processing_activity_status ON processing_activity(org_id, status);

-- Junction: processing activities <-> data systems
CREATE TABLE processing_activity_system (
    processing_activity_id UUID NOT NULL REFERENCES processing_activity(id),
    data_system_id         UUID NOT NULL REFERENCES data_system(id),
    role                   TEXT CHECK (role IN ('source', 'destination', 'processing')),
    PRIMARY KEY (processing_activity_id, data_system_id)
);

-- Junction: processing activities <-> jurisdictions where data is processed
CREATE TABLE processing_activity_jurisdiction (
    processing_activity_id UUID NOT NULL REFERENCES processing_activity(id),
    jurisdiction_id        UUID NOT NULL REFERENCES jurisdiction(id),
    transfer_mechanism     TEXT,             -- 'SCC', 'BCR', 'adequacy', 'consent', 'derogation'
    PRIMARY KEY (processing_activity_id, jurisdiction_id)
);
```

## Vendors & Data Processors

```sql
-- =====================================================
-- VENDORS & DATA PROCESSORS
-- =====================================================

CREATE TABLE vendor (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organization(id),
    name            TEXT NOT NULL,
    website         TEXT,
    vendor_type     TEXT CHECK (vendor_type IN ('processor', 'sub_processor', 'controller', 'joint_controller')),
    jurisdiction_id UUID REFERENCES jurisdiction(id),
    risk_score      INTEGER CHECK (risk_score BETWEEN 1 AND 100),
    risk_level      TEXT CHECK (risk_level IN ('low', 'medium', 'high', 'critical')),
    status          TEXT DEFAULT 'active' CHECK (status IN ('active', 'under_review', 'suspended', 'terminated')),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_vendor_org ON vendor(org_id);
CREATE INDEX idx_vendor_risk ON vendor(org_id, risk_level);

-- Data Processing Agreements
CREATE TABLE dpa (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    vendor_id       UUID NOT NULL REFERENCES vendor(id),
    org_id          UUID NOT NULL REFERENCES organization(id),
    dpa_type        TEXT CHECK (dpa_type IN ('standard', 'SCC', 'BCR', 'custom')),
    status          TEXT DEFAULT 'draft' CHECK (status IN ('draft', 'pending_signature', 'active', 'expired', 'terminated')),
    effective_date  DATE,
    expiry_date     DATE,
    document_ref    TEXT,                    -- reference to stored document
    signed_at       TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_dpa_vendor ON dpa(vendor_id);
CREATE INDEX idx_dpa_expiry ON dpa(expiry_date) WHERE status = 'active';

-- Junction: processing activities <-> vendors
CREATE TABLE processing_activity_vendor (
    processing_activity_id UUID NOT NULL REFERENCES processing_activity(id),
    vendor_id              UUID NOT NULL REFERENCES vendor(id),
    role                   TEXT CHECK (role IN ('processor', 'sub_processor', 'recipient')),
    PRIMARY KEY (processing_activity_id, vendor_id)
);
```

## Privacy Assessments (PIA / DPIA)

```sql
-- =====================================================
-- PRIVACY ASSESSMENTS (PIA / DPIA)
-- =====================================================

CREATE TABLE assessment (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id              UUID NOT NULL REFERENCES organization(id),
    assessment_type     TEXT NOT NULL CHECK (assessment_type IN ('PIA', 'DPIA', 'LIA', 'TIA', 'AI_IMPACT')),
    -- PIA = Privacy Impact Assessment (ISO 29134)
    -- DPIA = Data Protection Impact Assessment (GDPR Art. 35)
    -- LIA = Legitimate Interest Assessment
    -- TIA = Transfer Impact Assessment
    -- AI_IMPACT = AI Act Impact Assessment
    title               TEXT NOT NULL,
    description         TEXT,
    processing_activity_id UUID REFERENCES processing_activity(id),
    status              TEXT NOT NULL DEFAULT 'draft' CHECK (status IN (
        'draft', 'in_progress', 'pending_review', 'approved', 'rejected', 'archived'
    )),
    risk_level          TEXT CHECK (risk_level IN ('low', 'medium', 'high', 'very_high')),
    assessor_id         UUID REFERENCES org_user(id),
    reviewer_id         UUID REFERENCES org_user(id),
    submitted_at        TIMESTAMPTZ,
    reviewed_at         TIMESTAMPTZ,
    approved_at         TIMESTAMPTZ,
    next_review_date    DATE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_assessment_org ON assessment(org_id);
CREATE INDEX idx_assessment_type ON assessment(org_id, assessment_type);
CREATE INDEX idx_assessment_status ON assessment(org_id, status);

-- Assessment questions and responses
CREATE TABLE assessment_question (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    assessment_id   UUID NOT NULL REFERENCES assessment(id),
    question_text   TEXT NOT NULL,
    response_text   TEXT,
    risk_rating     TEXT CHECK (risk_rating IN ('none', 'low', 'medium', 'high')),
    mitigation      TEXT,
    sort_order      INTEGER,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_assessment_question_assessment ON assessment_question(assessment_id);

-- Assessment compliance control mapping (ISO 27701, NIST PF)
CREATE TABLE assessment_control (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    assessment_id   UUID NOT NULL REFERENCES assessment(id),
    framework       TEXT NOT NULL,           -- 'ISO_27701', 'NIST_PF', 'NIST_800_53'
    control_id      TEXT NOT NULL,           -- e.g., 'A.7.2.1', 'ID.IM-P1'
    control_name    TEXT,
    status          TEXT CHECK (status IN ('not_assessed', 'conforming', 'non_conforming', 'partially_conforming')),
    evidence        TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_assessment_control_assessment ON assessment_control(assessment_id);
CREATE INDEX idx_assessment_control_framework ON assessment_control(framework, control_id);
```

## AI Governance

```sql
-- =====================================================
-- AI GOVERNANCE (EU AI Act)
-- =====================================================

CREATE TABLE ai_system (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organization(id),
    name            TEXT NOT NULL,
    description     TEXT,
    risk_class      TEXT CHECK (risk_class IN ('unacceptable', 'high', 'limited', 'minimal')),
    purpose         TEXT,
    vendor_id       UUID REFERENCES vendor(id),
    uses_personal_data BOOLEAN DEFAULT false,
    automated_decision_making BOOLEAN DEFAULT false,  -- GDPR Art. 22
    deployment_status TEXT DEFAULT 'planned' CHECK (deployment_status IN ('planned', 'development', 'deployed', 'decommissioned')),
    transparency_notice_url TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ai_system_org ON ai_system(org_id);
CREATE INDEX idx_ai_system_risk ON ai_system(risk_class);

CREATE TABLE ai_training_data_source (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    ai_system_id    UUID NOT NULL REFERENCES ai_system(id),
    source_name     TEXT NOT NULL,
    source_type     TEXT,                    -- 'database', 'file', 'api', 'public_dataset'
    contains_pii    BOOLEAN DEFAULT false,
    data_categories TEXT[],
    legal_basis     TEXT,
    documentation_url TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ai_training_data_system ON ai_training_data_source(ai_system_id);
```

## Privacy Notices & Policies

```sql
-- =====================================================
-- PRIVACY NOTICES & POLICIES
-- =====================================================

CREATE TABLE privacy_notice (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organization(id),
    notice_type     TEXT NOT NULL CHECK (notice_type IN ('privacy_policy', 'cookie_policy', 'employee_notice', 'vendor_notice', 'custom')),
    title           TEXT NOT NULL,
    jurisdiction_id UUID REFERENCES jurisdiction(id),
    version         TEXT NOT NULL,
    content         TEXT NOT NULL,
    status          TEXT DEFAULT 'draft' CHECK (status IN ('draft', 'published', 'archived')),
    published_at    TIMESTAMPTZ,
    effective_date  DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_privacy_notice_org ON privacy_notice(org_id);
CREATE INDEX idx_privacy_notice_type ON privacy_notice(org_id, notice_type);
```

## Audit Log

```sql
-- =====================================================
-- AUDIT LOG
-- =====================================================

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organization(id),
    actor_id        UUID REFERENCES org_user(id),
    actor_type      TEXT NOT NULL CHECK (actor_type IN ('user', 'system', 'api', 'ai_agent')),
    action          TEXT NOT NULL,           -- 'consent.granted', 'dsr.created', 'ropa.updated', etc.
    entity_type     TEXT NOT NULL,           -- 'consent_record', 'dsr_request', 'processing_activity', etc.
    entity_id       UUID NOT NULL,
    old_values      JSONB,
    new_values      JSONB,
    ip_address      INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Partitioned by month for performance
CREATE INDEX idx_audit_log_org ON audit_log(org_id);
CREATE INDEX idx_audit_log_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_log_action ON audit_log(action);
CREATE INDEX idx_audit_log_created ON audit_log(created_at DESC);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organization & Multi-Tenancy | 2 | `organization`, `org_user` |
| Jurisdictions & Regulations | 3 | `jurisdiction`, `regulation`, `data_category` + 1 junction |
| Data Subjects | 1 | `data_subject` |
| Consent Management | 4 | `consent_purpose`, `consent_record`, `cookie_domain`, `cookie` |
| DSR Workflow | 3 | `dsr_request`, `dsr_task`, `dsr_response` |
| Data Systems | 2 | `data_system`, `discovered_field` |
| Processing Activities (RoPA) | 3 | `processing_activity` + 2 junction tables |
| Vendors & Processors | 3 | `vendor`, `dpa`, + 1 junction table |
| Privacy Assessments | 3 | `assessment`, `assessment_question`, `assessment_control` |
| AI Governance | 2 | `ai_system`, `ai_training_data_source` |
| Privacy Notices | 1 | `privacy_notice` |
| Audit Log | 1 | `audit_log` |
| **Total** | **~30** | Including junction tables |

---

## Key Design Decisions

1. **UUID primary keys everywhere** — supports distributed deployment, multi-tenant sharding, and avoids sequential ID enumeration attacks relevant in a privacy-sensitive application.

2. **Consent records are append-only** — `consent_record` is never UPDATEd; new rows represent state changes (grant, withdraw, update). This provides an immutable audit trail that satisfies GDPR Article 7(1) requirement to demonstrate consent.

3. **Jurisdiction hierarchy via self-referential foreign key** — `jurisdiction.parent_code` enables queries like "find all regulations applicable in US-CA" by traversing US-CA → US → international, matching regulations at each level.

4. **OpenDSR field alignment** — `dsr_request` includes `subject_request_id` and `status_callback_url` directly from the OpenDSR specification, enabling direct serialization to/from OpenDSR JSON without transformation.

5. **Separate DSR task table** — each DSR spawns multiple tasks (one per data system), enabling parallel execution and independent status tracking. This mirrors the DataGrail and Transcend architectural pattern.

6. **Data categories linked to regulations** — rather than a single global taxonomy, `data_category` is scoped per regulation, accurately reflecting that GDPR Article 9 special categories differ from CCPA sensitive data definitions.

7. **Assessment framework flexibility** — `assessment_control` references framework controls by string identifier rather than a separate framework table, allowing mapping to ISO 27701, NIST Privacy Framework, and NIST 800-53 without schema changes.

8. **Row-level security via org_id** — every tenant-scoped table includes `org_id` with an index, enabling PostgreSQL Row Level Security policies for multi-tenant isolation without schema-per-tenant complexity.

9. **JSONB used sparingly** — only for genuinely variable data (`connection_config` on data systems, `settings` on organization), not for core domain entities. This preserves queryability and integrity for compliance-critical fields.

10. **Audit log designed for partitioning** — `audit_log` is indexed by `created_at DESC` and designed to be range-partitioned by month, preventing the inevitable growth of compliance audit data from degrading query performance.

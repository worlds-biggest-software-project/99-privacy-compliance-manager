# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Privacy Compliance Manager · Created: 2026-05-12

## Philosophy

This model uses relational tables with fixed columns for universally-applicable privacy compliance fields (every organization needs a DSR status, a consent timestamp, a statutory deadline) but stores jurisdiction-specific, regulation-specific, and organization-specific variations in JSONB columns. The core schema is lean — approximately 20 tables — while remaining extensible without schema migrations when a new US state law introduces a novel data category or a new regulation requires additional DSR metadata.

The insight driving this design is that privacy compliance has a stable universal core and a highly variable regulatory periphery. GDPR, CCPA, LGPD, and India DPDP all require consent records, DSR workflows, and processing activity inventories — but they differ in what specific fields each requires, what data categories they define, what transfer mechanisms they recognize, and what additional metadata they mandate. A normalized model handles this by adding columns or tables for each new regulation. An event-sourced model handles it by evolving event payloads. The JSONB hybrid handles it by storing the universal fields relationally and the variable fields in structured JSONB, validated at the application layer.

This is the approach used by modern SaaS platforms that serve multiple markets: Stripe uses JSONB metadata on core objects, Salesforce uses flexible "custom fields" (analogous to JSONB), and GraphQL-first platforms store varying field sets as JSON documents. For a privacy compliance platform that must support 130+ jurisdictions with different requirements, this approach provides the fastest path from schema design to working product without sacrificing relational integrity for the fields that matter most.

**Best for:** Rapid MVP development, multi-jurisdiction flexibility, teams that want to ship quickly and iterate without schema migrations for every regulatory change. Ideal for a startup or open-source project that must support many jurisdictions without maintaining jurisdiction-specific table columns.

**Trade-offs:**
- (+) Fewest schema migrations — new jurisdiction fields are JSONB additions, not ALTER TABLE
- (+) Smaller table count than normalized model — faster to understand and maintain
- (+) JSONB columns are indexable (GIN indexes) for queries on variable fields
- (+) Easy to add org-specific custom fields without touching the schema
- (+) Faster initial development — fewer tables, fewer migrations, fewer ORMs to configure
- (-) JSONB fields lack database-level type checking and referential integrity
- (-) Complex JSONB queries (containment, path traversal) are less readable than simple SELECTs
- (-) Harder to enforce constraints on JSONB field values without application-layer validation
- (-) Reporting queries on JSONB fields can be slower without careful indexing
- (-) Schema documentation must cover both relational columns AND JSONB field contracts

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| GDPR Article 30 | `processing_activity` relational columns cover Art. 30(1) required fields; `regulation_metadata` JSONB holds jurisdiction-specific RoPA extensions |
| ISO/IEC 27701:2025 | Assessment framework controls stored in `controls` JSONB on assessment table; flexible for any framework version |
| OpenDSR v3 | `dsr_request` relational fields align with OpenDSR core schema; `opendsr_extensions` JSONB holds processor-specific fields |
| IAB TCF v2.3 | `tcf_data` JSONB on consent records stores the full TCF payload including vendor-specific consent details |
| W3C Global Privacy Control | `gpc_signal_detected` is a relational boolean (universally applicable) |
| ISO 3166 | `jurisdiction.code` uses ISO 3166-1 alpha-2 / 3166-2 composite codes |
| NIST Privacy Framework | Assessment control mappings stored in `controls` JSONB with framework identifiers |

---

## Organization & Users

```sql
-- =====================================================
-- ORGANIZATION & USERS
-- =====================================================

CREATE TABLE organization (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    domain          TEXT,
    lei             TEXT,                    -- ISO 17442 Legal Entity Identifier
    dpo_email       TEXT,
    dpo_name        TEXT,
    -- Org-level configuration stored as JSONB for flexibility
    settings        JSONB NOT NULL DEFAULT '{}',
    -- Example settings JSONB:
    -- {
    --   "default_jurisdiction": "EU-DE",
    --   "dsr_auto_assign": true,
    --   "consent_expiry_days": 365,
    --   "enabled_regulations": ["GDPR", "CCPA", "LGPD"],
    --   "branding": {"logo_url": "...", "primary_color": "#1a73e8"},
    --   "notification_emails": ["dpo@example.com"],
    --   "data_residency_region": "eu-west-1"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE org_user (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organization(id),
    email           TEXT NOT NULL,
    name            TEXT NOT NULL,
    role            TEXT NOT NULL CHECK (role IN ('admin', 'privacy_officer', 'analyst', 'viewer')),
    permissions     JSONB NOT NULL DEFAULT '[]',
    -- Example permissions JSONB:
    -- ["dsr:manage", "consent:view", "ropa:edit", "vendor:manage", "assessment:approve"]
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, email)
);

CREATE INDEX idx_org_user_org ON org_user(org_id);
```

## Jurisdictions & Regulations

```sql
-- =====================================================
-- JURISDICTIONS & REGULATIONS
-- =====================================================

CREATE TABLE jurisdiction (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code            TEXT NOT NULL UNIQUE,    -- ISO 3166 (e.g., 'US-CA', 'DE', 'BR')
    name            TEXT NOT NULL,
    parent_code     TEXT,
    region          TEXT,
    -- Jurisdiction-specific compliance requirements as JSONB
    requirements    JSONB NOT NULL DEFAULT '{}',
    -- Example requirements JSONB:
    -- {
    --   "dsr_deadline_days": 30,
    --   "requires_dpo": true,
    --   "age_of_consent": 16,
    --   "special_categories": ["health", "biometric", "genetic", "trade_union"],
    --   "transfer_mechanisms": ["SCC", "BCR", "adequacy_decision"],
    --   "enforcement_authority": "BfDI",
    --   "enforcement_url": "https://www.bfdi.bund.de/"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_jurisdiction_code ON jurisdiction(code);
CREATE INDEX idx_jurisdiction_parent ON jurisdiction(parent_code);

CREATE TABLE regulation (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code            TEXT NOT NULL UNIQUE,    -- 'GDPR', 'CCPA', 'LGPD', 'DPDP', 'US-VA-VCDPA'
    name            TEXT NOT NULL,
    full_name       TEXT,
    effective_date  DATE,
    -- Universal regulation properties (relational)
    dsr_deadline_days INTEGER,
    requires_dpo    BOOLEAN DEFAULT false,
    requires_dpia   BOOLEAN DEFAULT false,
    requires_ropa   BOOLEAN DEFAULT false,
    -- Regulation-specific details (JSONB)
    details         JSONB NOT NULL DEFAULT '{}',
    -- Example details JSONB:
    -- {
    --   "dsr_types": ["access", "deletion", "portability", "rectification", "restriction", "objection"],
    --   "opt_out_types": ["sale", "sharing", "targeted_advertising"],
    --   "sensitive_data_definitions": [
    --     {"code": "health", "name": "Health Data", "requires_explicit_consent": true},
    --     {"code": "biometric", "name": "Biometric Data", "requires_explicit_consent": true}
    --   ],
    --   "fines": {"max_percentage": 4, "max_amount_eur": 20000000},
    --   "cross_border_transfer_rules": {"adequacy_countries": ["JP", "KR", "GB", "NZ"]},
    --   "jurisdictions": ["EU-*"]
    -- }
    url             TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_regulation_details ON regulation USING GIN (details);
```

## Data Subjects

```sql
-- =====================================================
-- DATA SUBJECTS
-- =====================================================

CREATE TABLE data_subject (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organization(id),
    external_id     TEXT,
    email           TEXT,
    email_hash      TEXT,                    -- SHA-256 for pseudonymised matching
    phone           TEXT,
    name            TEXT,
    jurisdiction_code TEXT,
    identity_verified BOOLEAN DEFAULT false,
    verified_at     TIMESTAMPTZ,
    -- Additional identifiers vary by jurisdiction and system
    identifiers     JSONB NOT NULL DEFAULT '{}',
    -- Example identifiers JSONB:
    -- {
    --   "cookie_ids": ["ga_1234", "fb_5678"],
    --   "device_ids": ["device_abc"],
    --   "advertising_ids": ["gaid_xyz"],
    --   "internal_customer_id": "CUST-12345",
    --   "loyalty_id": "LOY-9876"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_data_subject_org ON data_subject(org_id);
CREATE INDEX idx_data_subject_email_hash ON data_subject(email_hash);
CREATE INDEX idx_data_subject_identifiers ON data_subject USING GIN (identifiers);
```

## Consent Management

```sql
-- =====================================================
-- CONSENT MANAGEMENT
-- =====================================================

CREATE TABLE consent_purpose (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organization(id),
    code            TEXT NOT NULL,
    name            TEXT NOT NULL,
    description     TEXT,
    legal_basis     TEXT NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    -- Purpose-specific configuration per jurisdiction
    jurisdiction_config JSONB NOT NULL DEFAULT '{}',
    -- Example jurisdiction_config JSONB:
    -- {
    --   "GDPR": {"requires_explicit_consent": true, "tcf_purpose_id": 1},
    --   "CCPA": {"is_sale_of_data": false, "opt_out_applicable": true},
    --   "LGPD": {"legal_basis_override": "legitimate_interest"}
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, code)
);

-- Consent records: immutable, append-only
CREATE TABLE consent_record (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organization(id),
    data_subject_id UUID NOT NULL REFERENCES data_subject(id),
    purpose_id      UUID NOT NULL REFERENCES consent_purpose(id),
    -- Universal fields (relational)
    action          TEXT NOT NULL CHECK (action IN ('grant', 'withdraw', 'update')),
    status          TEXT NOT NULL CHECK (status IN ('active', 'withdrawn', 'expired')),
    collected_via   TEXT,
    gpc_signal_detected BOOLEAN DEFAULT false,
    source_domain   TEXT,
    ip_address      INET,
    granted_at      TIMESTAMPTZ,
    withdrawn_at    TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    -- Regulation-specific consent data (JSONB)
    tcf_data        JSONB,
    -- Example tcf_data JSONB (IAB TCF v2.3):
    -- {
    --   "tc_string": "CPz...",
    --   "vendor_list_version": 42,
    --   "purpose_consents": [1, 3, 5],
    --   "purpose_legitimate_interests": [2, 7, 10],
    --   "vendor_consents": [32, 45, 128],
    --   "special_feature_optins": [1, 2],
    --   "publisher_restrictions": []
    -- }
    regulation_metadata JSONB NOT NULL DEFAULT '{}',
    -- Example regulation_metadata JSONB:
    -- {
    --   "ccpa_opt_out_sale": false,
    --   "ccpa_opt_out_sharing": false,
    --   "gpp_string": "DBACNYA~...",
    --   "collection_context": "checkout_flow",
    --   "minor_consent": false,
    --   "parent_guardian_verified": false
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_consent_record_subject ON consent_record(data_subject_id);
CREATE INDEX idx_consent_record_org ON consent_record(org_id);
CREATE INDEX idx_consent_record_purpose ON consent_record(purpose_id);
CREATE INDEX idx_consent_record_status ON consent_record(org_id, status);
CREATE INDEX idx_consent_record_created ON consent_record(created_at DESC);
CREATE INDEX idx_consent_record_tcf ON consent_record USING GIN (tcf_data)
    WHERE tcf_data IS NOT NULL;

-- Cookie domains and discovered cookies
CREATE TABLE cookie_domain (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organization(id),
    domain          TEXT NOT NULL,
    last_scanned_at TIMESTAMPTZ,
    scan_status     TEXT DEFAULT 'pending',
    -- Scan results as JSONB — varies per scan
    scan_results    JSONB NOT NULL DEFAULT '{}',
    -- Example scan_results JSONB:
    -- {
    --   "total_cookies": 47,
    --   "by_category": {"analytics": 12, "advertising": 23, "functional": 8, "necessary": 4},
    --   "third_party_domains": ["google-analytics.com", "facebook.com"],
    --   "trackers_detected": 15,
    --   "last_scan_duration_ms": 3400
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, domain)
);

CREATE TABLE cookie (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    domain_id       UUID NOT NULL REFERENCES cookie_domain(id),
    cookie_name     TEXT NOT NULL,
    cookie_domain   TEXT NOT NULL,
    category        TEXT,
    purpose_id      UUID REFERENCES consent_purpose(id),
    provider        TEXT,
    duration_seconds INTEGER,
    description     TEXT,
    is_first_party  BOOLEAN,
    -- Cookie-specific metadata that varies
    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_cookie_domain ON cookie(domain_id);
```

## DSR Workflow

```sql
-- =====================================================
-- DATA SUBJECT REQUESTS (DSR)
-- =====================================================

CREATE TABLE dsr_request (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id              UUID NOT NULL REFERENCES organization(id),
    data_subject_id     UUID REFERENCES data_subject(id),
    -- Universal DSR fields (relational)
    subject_request_id  TEXT UNIQUE,         -- OpenDSR subject_request_id
    request_type        TEXT NOT NULL,       -- 'access', 'deletion', 'rectification', 'portability', 'restriction', 'objection', 'opt_out_sale'
    status              TEXT NOT NULL DEFAULT 'pending',
    jurisdiction_code   TEXT,
    regulation_code     TEXT,
    statutory_deadline  DATE,
    requester_email     TEXT,
    requester_name      TEXT,
    assigned_to         UUID REFERENCES org_user(id),
    source              TEXT,                -- 'portal', 'email', 'api', 'opendsr'
    submitted_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    verified_at         TIMESTAMPTZ,
    completed_at        TIMESTAMPTZ,
    denial_reason       TEXT,
    status_callback_url TEXT,
    -- Regulation-specific DSR metadata (JSONB)
    regulation_metadata JSONB NOT NULL DEFAULT '{}',
    -- Example regulation_metadata JSONB:
    -- {
    --   "ccpa_request_category": "know_categories",
    --   "ccpa_verification_method": "password_protected_account",
    --   "gdpr_extension_applied": false,
    --   "gdpr_extension_reason": null,
    --   "gdpr_dpa_notified": false,
    --   "identity_documents": [{"type": "passport", "ref": "doc_abc123"}],
    --   "agent_request": false,
    --   "authorized_agent_details": null
    -- }
    -- OpenDSR extension fields
    opendsr_extensions  JSONB,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_dsr_org ON dsr_request(org_id);
CREATE INDEX idx_dsr_subject ON dsr_request(data_subject_id);
CREATE INDEX idx_dsr_status ON dsr_request(org_id, status);
CREATE INDEX idx_dsr_deadline ON dsr_request(statutory_deadline)
    WHERE status NOT IN ('completed', 'denied', 'cancelled');

-- DSR tasks per connected data system
CREATE TABLE dsr_task (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dsr_request_id  UUID NOT NULL REFERENCES dsr_request(id),
    data_system_id  UUID NOT NULL REFERENCES data_system(id),
    task_type       TEXT NOT NULL,
    status          TEXT NOT NULL DEFAULT 'pending',
    records_found   INTEGER,
    records_affected INTEGER,
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    error_message   TEXT,
    -- Task-specific results (JSONB)
    result_data     JSONB NOT NULL DEFAULT '{}',
    -- Example result_data JSONB:
    -- {
    --   "tables_scanned": ["users", "orders", "support_tickets"],
    --   "records_by_table": {"users": 1, "orders": 12, "support_tickets": 3},
    --   "redacted_fields": ["ssn", "credit_card"],
    --   "export_file_ref": "s3://bucket/dsr/task_123/export.json"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_dsr_task_request ON dsr_task(dsr_request_id);

-- DSR response packages
CREATE TABLE dsr_response (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    dsr_request_id  UUID NOT NULL REFERENCES dsr_request(id),
    response_type   TEXT NOT NULL,
    file_reference  TEXT,
    redaction_applied BOOLEAN DEFAULT false,
    delivered_at    TIMESTAMPTZ,
    delivery_method TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_dsr_response_request ON dsr_response(dsr_request_id);
```

## Data Systems & Discovery

```sql
-- =====================================================
-- DATA SYSTEMS & DISCOVERY
-- =====================================================

CREATE TABLE data_system (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organization(id),
    name            TEXT NOT NULL,
    system_type     TEXT NOT NULL,
    description     TEXT,
    health_status   TEXT DEFAULT 'unknown',
    last_health_check TIMESTAMPTZ,
    last_scan_at    TIMESTAMPTZ,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    -- Connection config and system-type-specific settings (JSONB)
    connection_config JSONB,                 -- encrypted at application layer
    -- Example for PostgreSQL:
    -- {"host": "db.example.com", "port": 5432, "database": "main", "schema": "public", "ssl": true}
    -- Example for Salesforce:
    -- {"instance_url": "https://myorg.salesforce.com", "api_version": "v58.0"}
    -- Example for AWS S3:
    -- {"bucket": "my-bucket", "region": "eu-west-1", "prefix": "data/"}
    system_metadata JSONB NOT NULL DEFAULT '{}',
    -- Example system_metadata JSONB:
    -- {
    --   "estimated_record_count": 1500000,
    --   "pii_field_count": 23,
    --   "special_category_fields": 2,
    --   "scan_schedule": "weekly",
    --   "connector_version": "2.1.0"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_data_system_org ON data_system(org_id);

-- Discovered PII fields within connected systems
CREATE TABLE discovered_field (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    data_system_id  UUID NOT NULL REFERENCES data_system(id),
    table_or_object TEXT NOT NULL,
    field_name      TEXT NOT NULL,
    field_type      TEXT,
    pii_classification TEXT,
    confidence      NUMERIC(3,2),
    is_special_category BOOLEAN DEFAULT false,
    record_count    BIGINT,
    last_scanned_at TIMESTAMPTZ,
    -- Classification details (JSONB)
    classification_details JSONB NOT NULL DEFAULT '{}',
    -- Example classification_details JSONB:
    -- {
    --   "classifier_model": "pii-detect-v3",
    --   "alternative_classifications": [
    --     {"type": "phone", "confidence": 0.82},
    --     {"type": "account_number", "confidence": 0.15}
    --   ],
    --   "sample_patterns": ["(###) ###-####", "+## ## ########"],
    --   "gdpr_category": "contact_info",
    --   "ccpa_category": "personal_identifiers",
    --   "data_category_codes": ["GDPR_CONTACT", "CCPA_PI"]
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_discovered_field_system ON discovered_field(data_system_id);
CREATE INDEX idx_discovered_field_pii ON discovered_field(pii_classification);
CREATE INDEX idx_discovered_field_classification ON discovered_field USING GIN (classification_details);
```

## Processing Activities (RoPA)

```sql
-- =====================================================
-- PROCESSING ACTIVITIES (RoPA)
-- =====================================================

CREATE TABLE processing_activity (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id              UUID NOT NULL REFERENCES organization(id),
    name                TEXT NOT NULL,
    description         TEXT,
    -- Art. 30 universal fields (relational)
    purposes            TEXT[],
    legal_basis         TEXT NOT NULL,
    data_subject_categories TEXT[],
    data_categories     TEXT[],
    cross_border_transfers BOOLEAN DEFAULT false,
    transfer_safeguards TEXT,
    retention_period    TEXT,
    retention_days      INTEGER,
    security_measures   TEXT,
    status              TEXT NOT NULL DEFAULT 'draft',
    owner_id            UUID REFERENCES org_user(id),
    last_reviewed_at    TIMESTAMPTZ,
    next_review_date    DATE,
    -- Regulation-specific RoPA metadata (JSONB)
    regulation_metadata JSONB NOT NULL DEFAULT '{}',
    -- Example regulation_metadata JSONB:
    -- {
    --   "gdpr": {
    --     "art30_1a_controller_details": "Example Corp, Hauptstr 1, Berlin",
    --     "art30_1d_recipients": ["AWS", "Salesforce", "SendGrid"],
    --     "art30_1e_third_countries": ["US"],
    --     "dpia_required": true,
    --     "dpia_id": "assessment_uuid_here"
    --   },
    --   "ccpa": {
    --     "business_purpose": "performing_services",
    --     "involves_sale": false,
    --     "involves_sharing": true,
    --     "sensitive_data_involved": false
    --   },
    --   "lgpd": {
    --     "anpd_registration_required": false,
    --     "international_transfer_mechanism": "SCC"
    --   }
    -- }
    -- Connected systems and vendors (denormalized for query convenience)
    connected_systems   JSONB NOT NULL DEFAULT '[]',
    -- Example: [{"id": "uuid", "name": "Production DB", "type": "postgresql", "role": "source"}]
    connected_vendors   JSONB NOT NULL DEFAULT '[]',
    -- Example: [{"id": "uuid", "name": "AWS", "role": "processor", "dpa_status": "active"}]
    applicable_jurisdictions JSONB NOT NULL DEFAULT '[]',
    -- Example: [{"code": "DE", "transfer_mechanism": null}, {"code": "US", "transfer_mechanism": "SCC"}]
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_pa_org ON processing_activity(org_id);
CREATE INDEX idx_pa_status ON processing_activity(org_id, status);
CREATE INDEX idx_pa_regulation ON processing_activity USING GIN (regulation_metadata);
```

## Vendors & Assessments

```sql
-- =====================================================
-- VENDORS & DATA PROCESSORS
-- =====================================================

CREATE TABLE vendor (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organization(id),
    name            TEXT NOT NULL,
    website         TEXT,
    vendor_type     TEXT,
    jurisdiction_code TEXT,
    risk_score      INTEGER,
    risk_level      TEXT,
    status          TEXT DEFAULT 'active',
    -- DPA and contract details (JSONB — varies per vendor)
    dpa_details     JSONB NOT NULL DEFAULT '{}',
    -- Example dpa_details JSONB:
    -- {
    --   "dpa_status": "active",
    --   "dpa_type": "SCC",
    --   "effective_date": "2025-01-15",
    --   "expiry_date": "2027-01-15",
    --   "document_ref": "s3://docs/dpa_vendor_123.pdf",
    --   "sub_processors": ["sub-vendor-a", "sub-vendor-b"],
    --   "data_categories_shared": ["contact_info", "transaction_data"],
    --   "transfer_mechanism": "SCC",
    --   "audit_rights": true,
    --   "breach_notification_hours": 48
    -- }
    -- Risk assessment details (JSONB)
    risk_details    JSONB NOT NULL DEFAULT '{}',
    -- Example risk_details JSONB:
    -- {
    --   "last_assessment_date": "2026-03-01",
    --   "assessment_score": 72,
    --   "risk_factors": [
    --     {"factor": "data_residency", "score": 3, "notes": "Data stored in US"},
    --     {"factor": "security_certification", "score": 1, "notes": "SOC 2 Type II certified"},
    --     {"factor": "sub_processor_count", "score": 2, "notes": "12 sub-processors"}
    --   ],
    --   "mitigations": ["SCC executed", "Annual audit scheduled"]
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_vendor_org ON vendor(org_id);
CREATE INDEX idx_vendor_risk ON vendor(org_id, risk_level);

-- =====================================================
-- PRIVACY ASSESSMENTS (PIA / DPIA / AI Impact)
-- =====================================================

CREATE TABLE assessment (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id              UUID NOT NULL REFERENCES organization(id),
    assessment_type     TEXT NOT NULL,        -- 'PIA', 'DPIA', 'LIA', 'TIA', 'AI_IMPACT'
    title               TEXT NOT NULL,
    description         TEXT,
    processing_activity_id UUID REFERENCES processing_activity(id),
    status              TEXT NOT NULL DEFAULT 'draft',
    risk_level          TEXT,
    assessor_id         UUID REFERENCES org_user(id),
    reviewer_id         UUID REFERENCES org_user(id),
    submitted_at        TIMESTAMPTZ,
    reviewed_at         TIMESTAMPTZ,
    approved_at         TIMESTAMPTZ,
    next_review_date    DATE,
    -- Questions, responses, and controls (JSONB)
    -- This replaces the need for assessment_question and assessment_control tables
    questionnaire       JSONB NOT NULL DEFAULT '[]',
    -- Example questionnaire JSONB:
    -- [
    --   {
    --     "id": "q1",
    --     "section": "Data Collection",
    --     "question": "What personal data is collected?",
    --     "response": "Name, email, IP address",
    --     "risk_rating": "low",
    --     "mitigation": null
    --   },
    --   {
    --     "id": "q2",
    --     "section": "Data Sharing",
    --     "question": "Is data shared with third parties?",
    --     "response": "Yes, with payment processor",
    --     "risk_rating": "medium",
    --     "mitigation": "DPA in place, SCC executed"
    --   }
    -- ]
    controls            JSONB NOT NULL DEFAULT '[]',
    -- Example controls JSONB:
    -- [
    --   {"framework": "ISO_27701", "control_id": "A.7.2.1", "name": "Identify purpose", "status": "conforming", "evidence": "..."},
    --   {"framework": "NIST_PF", "control_id": "ID.IM-P1", "name": "Inventory management", "status": "partially_conforming", "evidence": "..."}
    -- ]
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_assessment_org ON assessment(org_id);
CREATE INDEX idx_assessment_type ON assessment(org_id, assessment_type);
CREATE INDEX idx_assessment_status ON assessment(org_id, status);
```

## AI Governance & Privacy Notices

```sql
-- =====================================================
-- AI GOVERNANCE
-- =====================================================

CREATE TABLE ai_system (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organization(id),
    name            TEXT NOT NULL,
    description     TEXT,
    risk_class      TEXT,                    -- 'unacceptable', 'high', 'limited', 'minimal'
    purpose         TEXT,
    vendor_id       UUID REFERENCES vendor(id),
    uses_personal_data BOOLEAN DEFAULT false,
    automated_decision_making BOOLEAN DEFAULT false,
    deployment_status TEXT DEFAULT 'planned',
    transparency_notice_url TEXT,
    -- AI system details and training data (JSONB)
    system_details  JSONB NOT NULL DEFAULT '{}',
    -- Example system_details JSONB:
    -- {
    --   "model_type": "classification",
    --   "training_data_sources": [
    --     {"name": "Customer DB", "contains_pii": true, "legal_basis": "legitimate_interest"},
    --     {"name": "Public dataset", "contains_pii": false, "url": "https://..."}
    --   ],
    --   "eu_ai_act": {
    --     "conformity_assessment_required": true,
    --     "conformity_assessment_date": "2026-02-15",
    --     "notified_body": null,
    --     "technical_documentation_ref": "s3://docs/ai_system_123_tech.pdf"
    --   },
    --   "nist_ai_rmf": {
    --     "risk_profile": "high",
    --     "govern_controls": ["GOV-1", "GOV-2"],
    --     "map_controls": ["MAP-1.1", "MAP-1.2"]
    --   },
    --   "performance_metrics": {
    --     "accuracy": 0.94,
    --     "fairness_score": 0.91,
    --     "last_evaluated": "2026-04-01"
    --   }
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ai_system_org ON ai_system(org_id);

-- =====================================================
-- PRIVACY NOTICES
-- =====================================================

CREATE TABLE privacy_notice (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organization(id),
    notice_type     TEXT NOT NULL,
    title           TEXT NOT NULL,
    jurisdiction_code TEXT,
    version         TEXT NOT NULL,
    content         TEXT NOT NULL,
    status          TEXT DEFAULT 'draft',
    published_at    TIMESTAMPTZ,
    effective_date  DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_notice_org ON privacy_notice(org_id);
```

## Audit Log

```sql
-- =====================================================
-- AUDIT LOG
-- =====================================================

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL,
    actor_id        UUID,
    actor_type      TEXT NOT NULL,
    action          TEXT NOT NULL,
    entity_type     TEXT NOT NULL,
    entity_id       UUID NOT NULL,
    changes         JSONB,                   -- {field: {old: x, new: y}}
    context         JSONB NOT NULL DEFAULT '{}',
    -- Example context JSONB:
    -- {
    --   "ip_address": "203.0.113.42",
    --   "user_agent": "Mozilla/5.0...",
    --   "request_id": "req_abc123",
    --   "api_version": "v1",
    --   "regulation_context": "GDPR"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_org ON audit_log(org_id, created_at DESC);
CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_action ON audit_log(action);
```

---

## Example Queries

### Find All Processing Activities Involving CCPA Sale of Data

```sql
SELECT id, name, status, regulation_metadata
FROM processing_activity
WHERE org_id = $1
  AND regulation_metadata @> '{"ccpa": {"involves_sale": true}}';
```

### Get All Consent Records with TCF Purpose 1 (Store/Access Information)

```sql
SELECT cr.id, cr.data_subject_id, cr.status, cr.tcf_data
FROM consent_record cr
WHERE cr.org_id = $1
  AND cr.tcf_data @> '{"purpose_consents": [1]}';
```

### Find Vendors with Expiring DPAs

```sql
SELECT id, name, dpa_details->>'dpa_status' AS dpa_status,
       (dpa_details->>'expiry_date')::date AS expiry_date
FROM vendor
WHERE org_id = $1
  AND (dpa_details->>'expiry_date')::date <= CURRENT_DATE + INTERVAL '90 days'
  AND dpa_details->>'dpa_status' = 'active';
```

### Find Data Systems with High-Confidence Special Category PII

```sql
SELECT ds.name AS system_name, df.table_or_object, df.field_name,
       df.pii_classification, df.confidence,
       df.classification_details->>'gdpr_category' AS gdpr_category
FROM discovered_field df
JOIN data_system ds ON ds.id = df.data_system_id
WHERE ds.org_id = $1
  AND df.is_special_category = true
  AND df.confidence >= 0.90;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Organization & Users | 2 | `organization`, `org_user` |
| Jurisdictions & Regulations | 2 | `jurisdiction`, `regulation` (data categories in regulation JSONB) |
| Data Subjects | 1 | `data_subject` |
| Consent Management | 3 | `consent_purpose`, `consent_record`, `cookie_domain` + `cookie` |
| DSR Workflow | 3 | `dsr_request`, `dsr_task`, `dsr_response` |
| Data Systems | 2 | `data_system`, `discovered_field` |
| Processing Activities | 1 | `processing_activity` (no junction tables — relationships in JSONB) |
| Vendors | 1 | `vendor` (DPA details in JSONB — no separate DPA table) |
| Assessments | 1 | `assessment` (questions and controls in JSONB — no child tables) |
| AI Governance | 1 | `ai_system` (training data sources in JSONB) |
| Privacy Notices | 1 | `privacy_notice` |
| Audit Log | 1 | `audit_log` |
| **Total** | **~20** | 10 fewer tables than normalized model; flexibility via JSONB |

---

## Key Design Decisions

1. **JSONB for jurisdiction-specific fields** — rather than adding columns for every regulation's unique requirements (CCPA opt-out-of-sale, GDPR extension provisions, LGPD ANPD registration), these are stored in `regulation_metadata` JSONB on the entities that need them. Adding support for a new regulation means defining a new JSONB structure, not running ALTER TABLE.

2. **No junction tables for processing activity relationships** — `connected_systems`, `connected_vendors`, and `applicable_jurisdictions` are JSONB arrays on `processing_activity`. This trades referential integrity (no FK enforcement) for dramatically simpler queries and fewer joins. For a processing activity, all related information is available in a single row.

3. **Assessment questions and controls as JSONB arrays** — assessment questionnaires vary by type (PIA, DPIA, AI Impact, LIA) and can be customized per organization. Storing them as JSONB arrays in the assessment row eliminates two child tables and allows assessments to be read and written as single documents.

4. **Vendor DPA details as JSONB** — DPA terms, sub-processor lists, and audit rights vary significantly between vendors. Rather than a rigid DPA table with many nullable columns, the `dpa_details` JSONB stores whatever contract terms are relevant to each vendor relationship.

5. **GIN indexes on JSONB columns** — critical JSONB columns (`regulation_metadata`, `tcf_data`, `classification_details`) have GIN indexes enabling fast containment queries (`@>` operator). This ensures that queries like "find all processing activities involving CCPA sale" remain performant even at scale.

6. **Relational where it matters** — consent records, DSR requests, and data subjects use relational columns for their core fields (status, deadline, email hash) because these are queried in every operation. JSONB is reserved for fields that vary by regulation or context, not for universally-queried fields.

7. **Consent records remain append-only** — even in the hybrid model, consent records are never updated. The `status` column reflects the current state, but new records are inserted for state changes. This preserves the consent audit trail that GDPR Article 7(1) requires.

8. **Data categories absorbed into regulation JSONB** — the normalized model's `data_category` table is eliminated; data categories are defined within `regulation.details` JSONB. This simplifies the schema while still allowing per-regulation category definitions.

9. **Application-layer validation required** — the key trade-off: JSONB fields rely on application-layer JSON Schema validation (or database CHECK constraints with `jsonb_matches_schema()`) rather than database-level type and referential integrity. The application must validate JSONB structures on write.

10. **Fastest path to MVP** — with ~20 tables instead of ~30, fewer migrations, and JSONB flexibility for regulatory variation, this model is designed to reach a functional product fastest. Regulatory extensibility comes from JSONB structure evolution, not schema migrations.

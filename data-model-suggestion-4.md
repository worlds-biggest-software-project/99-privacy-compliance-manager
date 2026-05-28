# Data Model Suggestion 4: Graph-Relational Hybrid

> Project: Privacy Compliance Manager · Created: 2026-05-12

## Philosophy

This model combines a relational core for transactional CRUD operations (consent records, DSR requests, assessments) with a property graph layer for modeling the complex, interconnected relationships that are central to privacy compliance: data flows between systems, vendor-processor chains, cross-border transfer paths, consent signal propagation networks, and data subject identity linkage across systems.

Privacy compliance is fundamentally a relationship-dense domain. A processing activity connects data subjects, data systems, purposes, legal bases, jurisdictions, transfer mechanisms, and vendors — and these connections are themselves richly attributed (a vendor is connected to a processing activity with a role, a DPA, and a risk score). Data flow mapping — the foundation of GDPR Article 30 compliance — is literally a directed graph of how personal data moves between sources, processors, and destinations across geographies. Cookie/tracker networks form graphs of third-party data sharing relationships. Consent signal propagation follows a graph of downstream processors.

Traditional relational models handle these relationships with junction tables and recursive CTEs, which work but become unwieldy for multi-hop traversals. The graph-relational hybrid stores the relationship network in a dedicated graph layer (either PostgreSQL's `ltree`/adjacency tables or a separate graph database like Neo4j) while keeping the operational CRUD data in relational tables. This enables queries like "find all data systems that receive personal data from System X, directly or transitively" or "show the complete vendor chain for this processing activity including sub-processors" as natural graph traversals rather than complex recursive SQL.

**Best for:** Organizations with complex data supply chains, multi-hop vendor/sub-processor relationships, visual data flow mapping requirements, conflict-of-interest detection, or AI-powered compliance analysis that needs to traverse relationship networks (e.g., "if we terminate this vendor, which processing activities are affected?").

**Trade-offs:**
- (+) Multi-hop relationship queries (data flows, vendor chains) are natural and fast
- (+) Visual data flow diagrams derive directly from the graph — no complex query needed
- (+) Impact analysis ("what happens if we change/remove X?") is trivial via graph traversal
- (+) AI agents can traverse the graph to discover compliance gaps automatically
- (+) Consent signal propagation paths are modeled explicitly, not inferred
- (-) Dual data model (relational + graph) increases operational complexity
- (-) Keeping relational and graph layers synchronized requires careful design
- (-) Team needs graph database/query skills in addition to SQL
- (-) If deployed with a separate graph DB (Neo4j), adds infrastructure cost and complexity
- (-) Simple CRUD operations don't benefit from the graph layer — they use relational tables

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| GDPR Article 30 | Processing activities and their data flow relationships are modeled as graph nodes and edges, enabling automated RoPA generation from the graph |
| ISO/IEC 29101:2018 | Privacy architecture framework's data flow layers map directly to graph nodes (systems) and edges (data flows) |
| OpenDSR v3 | DSR requests traverse the data flow graph to identify all systems holding the subject's data |
| IAB TCF v2.3 | Consent signal propagation modeled as directed edges from CMP through vendor chain |
| W3C GPC | GPC signal propagation follows the same graph as TCF consent signals |
| ISO 3166 | Jurisdiction hierarchy modeled as a graph tree (country → region → global) |
| NIST Privacy Framework | Control mappings as graph edges between assessment nodes and control framework nodes |
| ISO 17442 (LEI) | Legal entity relationships (parent-subsidiary, controlling party) modeled as graph edges |

---

## Graph Layer: Nodes and Edges

```sql
-- =====================================================
-- GRAPH LAYER
-- =====================================================
-- Generic property graph implemented in PostgreSQL.
-- Each domain entity (data system, vendor, processing activity,
-- jurisdiction, data subject) is a node. Relationships between
-- them are edges with properties.
--
-- This can be implemented via:
-- (a) These PostgreSQL tables (shown here)
-- (b) Apache AGE extension for PostgreSQL (openCypher queries)
-- (c) A separate Neo4j instance synced from relational tables
-- (d) AWS Neptune or similar managed graph DB

CREATE TABLE graph_node (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL,
    node_type       TEXT NOT NULL,
    -- Node types:
    -- 'data_system'          — a connected data system
    -- 'vendor'               — a vendor or data processor
    -- 'processing_activity'  — a processing activity
    -- 'jurisdiction'         — a country/region
    -- 'data_subject_group'   — a category of data subjects
    -- 'purpose'              — a processing purpose
    -- 'data_category'        — a type of personal data
    -- 'regulation'           — a regulation
    -- 'consent_purpose'      — a consent purpose
    -- 'ai_system'            — an AI system
    -- 'cookie_domain'        — a tracked domain
    entity_id       UUID NOT NULL,           -- FK to the relational entity
    label           TEXT NOT NULL,            -- display name
    properties      JSONB NOT NULL DEFAULT '{}',
    -- Example properties for a 'data_system' node:
    -- {"system_type": "postgresql", "health": "healthy", "pii_fields": 23}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, node_type, entity_id)
);

CREATE INDEX idx_graph_node_org ON graph_node(org_id);
CREATE INDEX idx_graph_node_type ON graph_node(org_id, node_type);
CREATE INDEX idx_graph_node_entity ON graph_node(entity_id);
CREATE INDEX idx_graph_node_properties ON graph_node USING GIN (properties);

CREATE TABLE graph_edge (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL,
    source_node_id  UUID NOT NULL REFERENCES graph_node(id) ON DELETE CASCADE,
    target_node_id  UUID NOT NULL REFERENCES graph_node(id) ON DELETE CASCADE,
    edge_type       TEXT NOT NULL,
    -- Edge types:
    -- 'DATA_FLOWS_TO'          — personal data flows from source to target system
    -- 'PROCESSES_FOR'          — vendor processes data for controller
    -- 'SUB_PROCESSES_FOR'      — sub-processor processes for processor
    -- 'GOVERNED_BY'            — entity is governed by regulation
    -- 'LOCATED_IN'             — entity is located in jurisdiction
    -- 'TRANSFERS_TO'           — cross-border data transfer
    -- 'USES_SYSTEM'            — processing activity uses data system
    -- 'SHARES_WITH'            — data shared with vendor
    -- 'CONSENT_PROPAGATES_TO'  — consent signal flows downstream
    -- 'DERIVES_FROM'           — data category derived from another
    -- 'RISK_DEPENDS_ON'        — risk dependency
    -- 'PARENT_OF'              — hierarchical relationship (jurisdictions, orgs)
    properties      JSONB NOT NULL DEFAULT '{}',
    -- Example properties for 'DATA_FLOWS_TO':
    -- {
    --   "data_categories": ["contact_info", "transaction_data"],
    --   "transfer_mechanism": "SCC",
    --   "volume": "high",
    --   "frequency": "real_time",
    --   "encryption_in_transit": true,
    --   "retention_at_destination": "90 days"
    -- }
    --
    -- Example properties for 'PROCESSES_FOR':
    -- {
    --   "dpa_status": "active",
    --   "dpa_expiry": "2027-01-15",
    --   "role": "processor",
    --   "sub_processors_allowed": true
    -- }
    --
    -- Example properties for 'TRANSFERS_TO':
    -- {
    --   "source_jurisdiction": "DE",
    --   "target_jurisdiction": "US",
    --   "mechanism": "SCC",
    --   "tia_completed": true,
    --   "adequacy_decision": false
    -- }
    weight          NUMERIC,                 -- optional: for risk scoring, relevance ranking
    is_active       BOOLEAN NOT NULL DEFAULT true,
    valid_from      TIMESTAMPTZ DEFAULT now(),
    valid_until     TIMESTAMPTZ,             -- null = currently active
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_graph_edge_org ON graph_edge(org_id);
CREATE INDEX idx_graph_edge_source ON graph_edge(source_node_id);
CREATE INDEX idx_graph_edge_target ON graph_edge(target_node_id);
CREATE INDEX idx_graph_edge_type ON graph_edge(edge_type);
CREATE INDEX idx_graph_edge_active ON graph_edge(is_active) WHERE is_active = true;
CREATE INDEX idx_graph_edge_properties ON graph_edge USING GIN (properties);
```

## Relational Core: Organization & Users

```sql
-- =====================================================
-- RELATIONAL CORE: ORGANIZATION & USERS
-- =====================================================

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

CREATE INDEX idx_org_user_org ON org_user(org_id);
```

## Relational Core: Jurisdictions & Regulations

```sql
-- =====================================================
-- RELATIONAL CORE: JURISDICTIONS & REGULATIONS
-- =====================================================
-- These also have graph_node counterparts for relationship traversal.

CREATE TABLE jurisdiction (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code            TEXT NOT NULL UNIQUE,    -- ISO 3166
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
    details         JSONB NOT NULL DEFAULT '{}',
    url             TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Relational Core: Data Subjects & Consent

```sql
-- =====================================================
-- DATA SUBJECTS
-- =====================================================

CREATE TABLE data_subject (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organization(id),
    external_id     TEXT,
    email           TEXT,
    email_hash      TEXT,
    phone           TEXT,
    name            TEXT,
    jurisdiction_code TEXT,
    identity_verified BOOLEAN DEFAULT false,
    verified_at     TIMESTAMPTZ,
    identifiers     JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_data_subject_org ON data_subject(org_id);
CREATE INDEX idx_data_subject_email_hash ON data_subject(email_hash);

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
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (org_id, code)
);

CREATE TABLE consent_record (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organization(id),
    data_subject_id UUID NOT NULL REFERENCES data_subject(id),
    purpose_id      UUID NOT NULL REFERENCES consent_purpose(id),
    action          TEXT NOT NULL CHECK (action IN ('grant', 'withdraw', 'update')),
    status          TEXT NOT NULL CHECK (status IN ('active', 'withdrawn', 'expired')),
    collected_via   TEXT,
    gpc_signal_detected BOOLEAN DEFAULT false,
    source_domain   TEXT,
    ip_address      INET,
    tcf_data        JSONB,
    granted_at      TIMESTAMPTZ,
    withdrawn_at    TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_consent_subject ON consent_record(data_subject_id);
CREATE INDEX idx_consent_org ON consent_record(org_id);
CREATE INDEX idx_consent_purpose ON consent_record(purpose_id);
CREATE INDEX idx_consent_status ON consent_record(org_id, status);
CREATE INDEX idx_consent_created ON consent_record(created_at DESC);
```

## Relational Core: DSR Workflow

```sql
-- =====================================================
-- DSR WORKFLOW
-- =====================================================

CREATE TABLE dsr_request (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id              UUID NOT NULL REFERENCES organization(id),
    data_subject_id     UUID REFERENCES data_subject(id),
    subject_request_id  TEXT UNIQUE,
    request_type        TEXT NOT NULL,
    status              TEXT NOT NULL DEFAULT 'pending',
    jurisdiction_code   TEXT,
    regulation_code     TEXT,
    statutory_deadline  DATE,
    requester_email     TEXT,
    assigned_to         UUID REFERENCES org_user(id),
    source              TEXT,
    submitted_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    verified_at         TIMESTAMPTZ,
    completed_at        TIMESTAMPTZ,
    denial_reason       TEXT,
    status_callback_url TEXT,
    regulation_metadata JSONB DEFAULT '{}',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_dsr_org ON dsr_request(org_id);
CREATE INDEX idx_dsr_subject ON dsr_request(data_subject_id);
CREATE INDEX idx_dsr_status ON dsr_request(org_id, status);
CREATE INDEX idx_dsr_deadline ON dsr_request(statutory_deadline)
    WHERE status NOT IN ('completed', 'denied', 'cancelled');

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
    result_data     JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_dsr_task_request ON dsr_task(dsr_request_id);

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

## Relational Core: Data Systems, Processing Activities, Vendors

```sql
-- =====================================================
-- DATA SYSTEMS
-- =====================================================
-- Each data system also has a graph_node for relationship modeling.

CREATE TABLE data_system (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organization(id),
    name            TEXT NOT NULL,
    system_type     TEXT NOT NULL,
    description     TEXT,
    connection_config JSONB,
    health_status   TEXT DEFAULT 'unknown',
    last_scan_at    TIMESTAMPTZ,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_data_system_org ON data_system(org_id);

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
    classification_details JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_discovered_field_system ON discovered_field(data_system_id);
CREATE INDEX idx_discovered_field_pii ON discovered_field(pii_classification);

-- =====================================================
-- PROCESSING ACTIVITIES
-- =====================================================
-- Relationships to systems, vendors, and jurisdictions
-- are modeled in the graph layer, not in junction tables.

CREATE TABLE processing_activity (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organization(id),
    name            TEXT NOT NULL,
    description     TEXT,
    purposes        TEXT[],
    legal_basis     TEXT NOT NULL,
    data_subject_categories TEXT[],
    data_categories TEXT[],
    retention_period TEXT,
    retention_days  INTEGER,
    security_measures TEXT,
    status          TEXT NOT NULL DEFAULT 'draft',
    owner_id        UUID REFERENCES org_user(id),
    last_reviewed_at TIMESTAMPTZ,
    next_review_date DATE,
    regulation_metadata JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_pa_org ON processing_activity(org_id);
CREATE INDEX idx_pa_status ON processing_activity(org_id, status);

-- =====================================================
-- VENDORS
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
    dpa_details     JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_vendor_org ON vendor(org_id);

-- =====================================================
-- ASSESSMENTS
-- =====================================================

CREATE TABLE assessment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organization(id),
    assessment_type TEXT NOT NULL,
    title           TEXT NOT NULL,
    description     TEXT,
    processing_activity_id UUID REFERENCES processing_activity(id),
    status          TEXT NOT NULL DEFAULT 'draft',
    risk_level      TEXT,
    assessor_id     UUID REFERENCES org_user(id),
    reviewer_id     UUID REFERENCES org_user(id),
    submitted_at    TIMESTAMPTZ,
    approved_at     TIMESTAMPTZ,
    next_review_date DATE,
    questionnaire   JSONB DEFAULT '[]',
    controls        JSONB DEFAULT '[]',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_assessment_org ON assessment(org_id);

-- =====================================================
-- AI SYSTEMS
-- =====================================================

CREATE TABLE ai_system (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    org_id          UUID NOT NULL REFERENCES organization(id),
    name            TEXT NOT NULL,
    description     TEXT,
    risk_class      TEXT,
    purpose         TEXT,
    vendor_id       UUID REFERENCES vendor(id),
    uses_personal_data BOOLEAN DEFAULT false,
    automated_decision_making BOOLEAN DEFAULT false,
    deployment_status TEXT DEFAULT 'planned',
    system_details  JSONB DEFAULT '{}',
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
    changes         JSONB,
    context         JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_org ON audit_log(org_id, created_at DESC);
CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);
```

---

## Key Graph Query Patterns

### 1. Data Flow Tracing: Where Does Personal Data from System X End Up?

```sql
-- Find all systems reachable from a source system via DATA_FLOWS_TO edges
-- (multi-hop traversal using recursive CTE)
WITH RECURSIVE data_flow AS (
    -- Start from the source system's graph node
    SELECT
        e.target_node_id,
        n.label AS system_name,
        n.properties->>'system_type' AS system_type,
        e.properties AS flow_properties,
        1 AS depth,
        ARRAY[e.source_node_id] AS path
    FROM graph_edge e
    JOIN graph_node n ON n.id = e.target_node_id
    WHERE e.source_node_id = (
        SELECT id FROM graph_node
        WHERE entity_id = $1  -- data_system.id
          AND node_type = 'data_system'
    )
    AND e.edge_type = 'DATA_FLOWS_TO'
    AND e.is_active = true

    UNION ALL

    -- Recursively follow DATA_FLOWS_TO edges
    SELECT
        e.target_node_id,
        n.label,
        n.properties->>'system_type',
        e.properties,
        df.depth + 1,
        df.path || e.source_node_id
    FROM data_flow df
    JOIN graph_edge e ON e.source_node_id = df.target_node_id
    JOIN graph_node n ON n.id = e.target_node_id
    WHERE e.edge_type = 'DATA_FLOWS_TO'
      AND e.is_active = true
      AND e.target_node_id != ALL(df.path)  -- prevent cycles
      AND df.depth < 10                      -- max traversal depth
)
SELECT * FROM data_flow ORDER BY depth;
```

### 2. Vendor Sub-Processor Chain

```sql
-- For a given vendor, find all sub-processors in the chain
WITH RECURSIVE processor_chain AS (
    SELECT
        e.target_node_id,
        n.label AS vendor_name,
        e.properties->>'role' AS role,
        e.properties->>'dpa_status' AS dpa_status,
        1 AS depth
    FROM graph_edge e
    JOIN graph_node n ON n.id = e.target_node_id
    WHERE e.source_node_id = (
        SELECT id FROM graph_node
        WHERE entity_id = $1  -- vendor.id
          AND node_type = 'vendor'
    )
    AND e.edge_type = 'SUB_PROCESSES_FOR'
    AND e.is_active = true

    UNION ALL

    SELECT
        e.target_node_id,
        n.label,
        e.properties->>'role',
        e.properties->>'dpa_status',
        pc.depth + 1
    FROM processor_chain pc
    JOIN graph_edge e ON e.source_node_id = pc.target_node_id
    JOIN graph_node n ON n.id = e.target_node_id
    WHERE e.edge_type = 'SUB_PROCESSES_FOR'
      AND e.is_active = true
      AND pc.depth < 5
)
SELECT * FROM processor_chain ORDER BY depth;
```

### 3. Cross-Border Transfer Path Analysis

```sql
-- Find all cross-border data transfers and their mechanisms
SELECT
    src_node.label AS source_entity,
    src_node.node_type AS source_type,
    tgt_node.label AS target_entity,
    tgt_node.node_type AS target_type,
    e.properties->>'source_jurisdiction' AS from_jurisdiction,
    e.properties->>'target_jurisdiction' AS to_jurisdiction,
    e.properties->>'mechanism' AS transfer_mechanism,
    e.properties->>'tia_completed' AS tia_completed,
    e.properties->>'adequacy_decision' AS adequacy_decision
FROM graph_edge e
JOIN graph_node src_node ON src_node.id = e.source_node_id
JOIN graph_node tgt_node ON tgt_node.id = e.target_node_id
WHERE e.org_id = $1
  AND e.edge_type = 'TRANSFERS_TO'
  AND e.is_active = true
ORDER BY e.properties->>'source_jurisdiction';
```

### 4. Consent Signal Propagation: Who Receives Consent Changes?

```sql
-- Trace the consent signal propagation path from CMP to all downstream receivers
WITH RECURSIVE consent_path AS (
    SELECT
        e.target_node_id,
        n.label AS receiver_name,
        n.node_type AS receiver_type,
        e.properties AS propagation_config,
        1 AS depth,
        ARRAY[n.label] AS path_labels
    FROM graph_edge e
    JOIN graph_node n ON n.id = e.target_node_id
    WHERE e.source_node_id = (
        SELECT id FROM graph_node
        WHERE entity_id = $1  -- consent_purpose.id or cookie_domain.id
          AND node_type = 'consent_purpose'
    )
    AND e.edge_type = 'CONSENT_PROPAGATES_TO'
    AND e.is_active = true

    UNION ALL

    SELECT
        e.target_node_id,
        n.label,
        n.node_type,
        e.properties,
        cp.depth + 1,
        cp.path_labels || n.label
    FROM consent_path cp
    JOIN graph_edge e ON e.source_node_id = cp.target_node_id
    JOIN graph_node n ON n.id = e.target_node_id
    WHERE e.edge_type = 'CONSENT_PROPAGATES_TO'
      AND e.is_active = true
      AND cp.depth < 10
)
SELECT * FROM consent_path ORDER BY depth;
```

### 5. Impact Analysis: What Is Affected If We Remove a Vendor?

```sql
-- Find all entities connected to a vendor (processing activities,
-- data systems, other vendors via sub-processing)
SELECT
    n.node_type AS affected_entity_type,
    n.label AS affected_entity_name,
    e.edge_type AS relationship,
    e.properties AS relationship_details
FROM graph_edge e
JOIN graph_node n ON n.id = CASE
    WHEN e.source_node_id = $1 THEN e.target_node_id
    ELSE e.source_node_id
END
WHERE (e.source_node_id = $1 OR e.target_node_id = $1)
  AND e.is_active = true
  AND $1 = (SELECT id FROM graph_node WHERE entity_id = $2 AND node_type = 'vendor')
ORDER BY n.node_type, n.label;
```

### 6. DSR Fulfillment: Which Systems Hold This Subject's Data?

```sql
-- Use the data flow graph to find ALL systems that might hold
-- data for a subject, not just directly connected ones.
-- Start from known systems and traverse DATA_FLOWS_TO edges.
WITH RECURSIVE reachable_systems AS (
    -- Start from systems where we've discovered the subject's data
    SELECT DISTINCT gn.id AS node_id, gn.entity_id AS system_id, gn.label
    FROM discovered_field df
    JOIN data_system ds ON ds.id = df.data_system_id
    JOIN graph_node gn ON gn.entity_id = ds.id AND gn.node_type = 'data_system'
    WHERE ds.org_id = $1
      AND df.pii_classification IS NOT NULL

    UNION

    -- Follow DATA_FLOWS_TO edges to find downstream systems
    SELECT gn.id, gn.entity_id, gn.label
    FROM reachable_systems rs
    JOIN graph_edge e ON e.source_node_id = rs.node_id
    JOIN graph_node gn ON gn.id = e.target_node_id
    WHERE e.edge_type = 'DATA_FLOWS_TO'
      AND e.is_active = true
)
SELECT DISTINCT system_id, label AS system_name
FROM reachable_systems;
```

---

## Graph Synchronization

```sql
-- =====================================================
-- TRIGGER-BASED GRAPH SYNC
-- =====================================================
-- When a relational entity is created/updated/deleted,
-- the corresponding graph node is automatically maintained.

CREATE OR REPLACE FUNCTION sync_graph_node()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        INSERT INTO graph_node (org_id, node_type, entity_id, label, properties)
        VALUES (
            NEW.org_id,
            TG_ARGV[0],     -- node_type passed as trigger argument
            NEW.id,
            NEW.name,
            jsonb_build_object('status', COALESCE(NEW.status, 'active'))
        )
        ON CONFLICT (org_id, node_type, entity_id) DO UPDATE
        SET label = EXCLUDED.label,
            properties = EXCLUDED.properties,
            updated_at = now();
        RETURN NEW;
    ELSIF TG_OP = 'UPDATE' THEN
        UPDATE graph_node
        SET label = NEW.name,
            properties = jsonb_build_object('status', COALESCE(NEW.status, 'active')),
            updated_at = now()
        WHERE entity_id = NEW.id AND node_type = TG_ARGV[0];
        RETURN NEW;
    ELSIF TG_OP = 'DELETE' THEN
        DELETE FROM graph_node
        WHERE entity_id = OLD.id AND node_type = TG_ARGV[0];
        RETURN OLD;
    END IF;
END;
$$ LANGUAGE plpgsql;

-- Apply to relational tables
CREATE TRIGGER trg_data_system_graph
    AFTER INSERT OR UPDATE OR DELETE ON data_system
    FOR EACH ROW EXECUTE FUNCTION sync_graph_node('data_system');

CREATE TRIGGER trg_vendor_graph
    AFTER INSERT OR UPDATE OR DELETE ON vendor
    FOR EACH ROW EXECUTE FUNCTION sync_graph_node('vendor');

CREATE TRIGGER trg_processing_activity_graph
    AFTER INSERT OR UPDATE OR DELETE ON processing_activity
    FOR EACH ROW EXECUTE FUNCTION sync_graph_node('processing_activity');

CREATE TRIGGER trg_ai_system_graph
    AFTER INSERT OR UPDATE OR DELETE ON ai_system
    FOR EACH ROW EXECUTE FUNCTION sync_graph_node('ai_system');
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Graph Layer | 2 | `graph_node`, `graph_edge` — the relationship network |
| Organization & Users | 2 | `organization`, `org_user` |
| Jurisdictions & Regulations | 2 | `jurisdiction`, `regulation` |
| Data Subjects & Consent | 3 | `data_subject`, `consent_purpose`, `consent_record` |
| DSR Workflow | 3 | `dsr_request`, `dsr_task`, `dsr_response` |
| Data Systems | 2 | `data_system`, `discovered_field` |
| Processing Activities | 1 | `processing_activity` (relationships via graph) |
| Vendors | 1 | `vendor` (relationships via graph) |
| Assessments | 1 | `assessment` |
| AI Governance | 1 | `ai_system` |
| Privacy Notices | 1 | `privacy_notice` |
| Audit Log | 1 | `audit_log` |
| **Total** | **~20** | Relationships live in graph layer, not junction tables |

---

## Key Design Decisions

1. **PostgreSQL-native graph layer** — rather than requiring a separate Neo4j instance, the graph is implemented as two PostgreSQL tables (`graph_node`, `graph_edge`) with recursive CTEs for traversal. This keeps the stack simple while enabling graph queries. For organizations needing higher graph query performance, the same schema can be mirrored to Apache AGE (PostgreSQL extension for openCypher) or Neo4j.

2. **No junction tables** — all many-to-many relationships (processing activity to systems, vendors to processing activities, consent to downstream processors) are modeled as graph edges. This eliminates the proliferation of junction tables in the normalized model while preserving the relationship semantics with rich edge properties.

3. **Edges have temporal validity** — `valid_from` and `valid_until` on graph edges enable historical relationship queries. "Which vendors were processing our data in Q3 2025?" is answerable by filtering edges with `valid_from <= end_of_Q3 AND (valid_until IS NULL OR valid_until >= start_of_Q3)`.

4. **Edge properties replace junction table columns** — instead of `processing_activity_vendor.role` as a column, the role is stored in `graph_edge.properties->>'role'`. This is more flexible (any edge can carry any properties) at the cost of type safety.

5. **Trigger-based graph synchronization** — when a relational entity (data system, vendor, processing activity) is created or updated, a trigger automatically creates/updates the corresponding graph node. This prevents the graph from drifting out of sync with the relational layer.

6. **Graph enables visual data flow diagrams** — the `DATA_FLOWS_TO` edge type directly supports rendering data flow visualizations required for Article 30 compliance. Each edge carries data categories, transfer mechanisms, and flow characteristics as properties, providing all the information needed for visual rendering.

7. **Consent propagation as explicit graph** — rather than inferring consent signal flow from vendor relationships, the `CONSENT_PROPAGATES_TO` edge type explicitly models how consent signals travel through the MarTech stack. This enables auditing of consent propagation gaps — "this vendor receives data but is not in the consent propagation graph."

8. **Impact analysis via graph traversal** — the question "what happens if we remove Vendor X?" is answered by a single graph query that finds all edges to/from the vendor's node. This is significantly simpler than querying junction tables across multiple domain areas.

9. **Weight on edges for risk scoring** — the optional `weight` column enables risk-weighted graph algorithms. A graph traversal that sums edge weights can compute aggregate risk scores for data flow paths or vendor chains.

10. **Graph layer is additive** — the relational core works independently of the graph layer. An organization can start with relational-only operations and add graph nodes/edges incrementally as their data flow mapping matures. The graph enhances the model but is not required for basic CRUD operations.

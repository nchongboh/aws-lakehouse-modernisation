# AWS Lakehouse Modernisation — Reliable, Cost-Efficient Analytics Platform

> Business analysis case study documenting a proposed target-state AWS Lakehouse architecture (Parquet + Apache Iceberg) for a legacy analytics platform.

**At a glance**

- **Business problem:** A legacy extraction pattern (SQL Server on RDS → AWS Glue → S3 CSV) causes duplication, overwrite risk, schema fragility, and high Athena query costs with no partition pruning or columnar optimisation.
- **Proposed solution:** A target-state AWS Lakehouse using Parquet and Apache Iceberg on S3, providing ACID transactions, incremental processing, time travel, rollback and broad BI interoperability.
- **BA focus:** Current-state/target-state analysis, scope and requirements definition, epics and user stories with acceptance criteria, retention and operational decisions, and delivery planning.
- **Key skills:** Business analysis, data architecture analysis, requirements and acceptance criteria, stakeholder management, delivery planning, risk management.

**My BA approach**

- Understood the current (as-is) platform and its known issues: duplication, overwrite risk, schema fragility, and cost/performance problems.
- Identified stakeholders and roles (Data Engineer, Platform Owner, Analytics User/Analyst, Data Consumer, Data Owner, Business User).
- Defined scope (in-scope modernisation of extraction/storage, out-of-scope items) and structured requirements into five epics with user stories and acceptance criteria.
- Surfaced key decisions and constraints (retention window, managed vs self-managed Iceberg, partitioning, catalog compatibility) for stakeholder validation.
- Defined success measures as acceptance/measurement targets and planned delivery in phases (discovery, design, pilot, operationalise, scale out).
- Documented risks, dependencies and open decisions without claiming implementation or measured results.

**Key deliverables**

*Available now:*

- `README.md` — this case-study overview, requirements, epics, user stories and acceptance criteria.
- Folder index READMEs: `requirements/`, `architecture-and-data/`, `governance-and-operations/`, `testing-and-acceptance/`, `delivery-plan/` — each describes its purpose and the artefacts it will hold.

*Planned artefacts (described but not present as files in this repository):*

- Detailed current-state and target-state architecture diagrams.
- Governance and operational procedures, SLAs and runbooks.
- Test cases and acceptance evidence.
- Delivery plan detail.

**Detailed case study**

## Purpose

This case study documents the business analysis for modernising an analytics data platform from a legacy extraction pattern (SQL Server on Amazon RDS → AWS Glue → S3 CSV) to a target-state AWS Lakehouse architecture using Parquet and Apache Iceberg. The objective is to deliver a reliable, governed and cost-efficient analytics platform that supports incremental processing, data rollback, time travel and broad BI tool interoperability.

## Current state (as-is)

- **Source system:** SQL Server hosted on Amazon RDS.
- **Extraction:** AWS Glue jobs extract data to Amazon S3.
- **Storage format:** CSV files in S3 buckets.
- **Metadata:** AWS Glue Data Catalog.
- **Known issues:**
  - Duplication — repeated full extracts and overlapping file loads create redundant data.
  - Overwrite risk — full-table overwrites can destroy historical data with no built-in recovery.
  - Schema fragility — CSV lacks schema enforcement; upstream changes silently corrupt downstream consumers.
  - Performance and cost — large CSV files increase Athena query costs and scan times; no partition pruning or columnar optimisation.

## Target state (to-be)

- **Storage format:** Apache Parquet (columnar, compressed, schema-enforced).
- **Table format:** Apache Iceberg on S3, providing:
  - ACID transactions — atomic loads eliminate partial-write inconsistencies.
  - Incremental changes — only new or modified rows are processed, reducing compute and storage costs.
  - Time travel — query historical snapshots of any table at any point in time.
  - Rollback — revert a table to a previous snapshot if a bad load is detected.
  - Retention and vacuum — configurable snapshot retention with automated vacuum to manage storage costs.
- **Metadata catalog:** AWS Glue Data Catalog (Iceberg-compatible).
- **Query engine:** Amazon Athena for interactive SQL analytics.
- **BI interoperability:** Power BI, Looker Studio and Tableau connect via Athena (ODBC/JDBC) or Iceberg-native connectors.

## Business value (expected outcomes — not achieved results)

The following outcomes are expected if the proposed solution is implemented; they are not measured or achieved results:

- Reduced storage and compute costs through columnar Parquet compression and incremental processing.
- Improved data reliability through ACID transactions and schema enforcement.
- Operational resilience through time travel and rollback capabilities.
- Broader analytics accessibility through standard BI tool connectivity.
- Data governance improvements through centralised Glue Catalog metadata management.

## Scope

**In scope:**

- Modernisation of the extraction and storage layer from CSV to Parquet + Iceberg.
- Implementation of incremental loading patterns.
- Configuration of retention, vacuum and rollback policies.
- Validation of BI tool connectivity (Power BI, Looker Studio, Tableau).
- Documentation of governance and operational procedures.

**Out of scope:**

- Replacement of the source SQL Server / RDS system.
- Migration of BI dashboards or reports (connectivity only).
- Implementation of machine learning or advanced analytics workloads.

## Key decisions and constraints

- **Retention window:** a business-approved retention period (e.g., 7 days) governs snapshot retention and vacuum frequency. The exact period requires stakeholder validation.
- **Managed vs self-managed:** a decision is required between fully managed Iceberg services (where available) and self-managed Iceberg on S3 with custom Glue/vacuum orchestration. Trade-offs include operational overhead, feature coverage and cost.
- **Partitioning strategy:** partition design (by date, entity or other keys) requires validation against query patterns and data volumes.
- **Catalog compatibility:** confirmation that the target Glue Data Catalog version supports Iceberg metadata operations is required.

## Success measures (acceptance / measurement targets — not actual results)

The following are acceptance criteria and measurement targets, not achieved results:

- Incremental loads complete within the agreed SLA window.
- Zero data loss or corruption incidents during ACID loads.
- Time travel queries return correct historical snapshots.
- Rollback restores table state within the agreed recovery time objective.
- Storage costs reduce by a target percentage after Parquet + Iceberg migration (target).
- Query performance improves for common analytical patterns (target).
- BI tools (Power BI, Looker Studio, Tableau) successfully connect and query Iceberg-backed tables.

## Epics and requirements

### Epic A — Data Extraction Modernisation

- **A1:** Replace full-table CSV extracts with incremental Parquet extracts from SQL Server on RDS.
- **A2:** Ensure AWS Glue extraction jobs produce schema-enforced Parquet output.
- **A3:** Validate that no existing data is lost or overwritten during migration to incremental loads.

### Epic B — Iceberg Table Management

- **B1:** Implement Apache Iceberg table format on S3 for all target analytics tables.
- **B2:** Configure ACID transaction support to guarantee atomic loads.
- **B3:** Enable incremental change processing (insert, update, delete) via Iceberg MERGE operations.
- **B4:** Enable time travel queries on all Iceberg-managed tables.
- **B5:** Implement rollback capability to restore any table to a previous snapshot.

### Epic C — Retention and Cost Management

- **C1:** Configure snapshot retention policy aligned with business-approved retention window (e.g., 7 days).
- **C2:** Implement automated vacuum process to remove expired snapshots and unreferenced files.

### Epic D — Catalog and Query Layer

- **D1:** Register all Iceberg tables in AWS Glue Data Catalog with correct metadata.
- **D2:** Enable Amazon Athena queries against Iceberg tables via Glue Catalog.

### Epic E — BI Tool Integration

- **E1:** Validate connectivity and query performance from Power BI, Looker Studio and Tableau to Iceberg-backed tables via Athena or native connectors.

## User stories and acceptance criteria

### Epic A — Data Extraction Modernisation

**A1 — Incremental Parquet extracts**

- As a data engineer, I want incremental Parquet extracts so that only changed rows are processed, reducing compute time and storage costs.
- Acceptance criteria:
  - Glue job produces Parquet output with Iceberg-compatible schema.
  - Only rows changed since last extract are included in the output.
  - Extract job completes within the agreed SLA window.
  - No data loss occurs during incremental extract execution.

**A2 — Schema-enforced Parquet output**

- As a data engineer, I want schema-enforced Parquet output so that upstream schema changes are detected and handled explicitly rather than silently corrupting downstream data.
- Acceptance criteria:
  - Schema evolution is detected and logged when upstream columns change.
  - Incompatible schema changes block the load and trigger an alert.
  - Compatible schema changes (additive) are applied automatically.

**A3 — Safe migration to incremental loads**

- As a platform owner, I want confidence that migration to incremental loads does not lose or overwrite existing data so that historical data integrity is preserved.
- Acceptance criteria:
  - A validation step confirms row counts match between source and target after migration.
  - Existing historical data remains accessible via time travel after migration.
  - Rollback is available if migration produces unexpected results.

### Epic B — Iceberg Table Management

**B2 — ACID transactions**

- As a data engineer, I want ACID transactions on all analytics tables so that partial or failed loads do not leave tables in an inconsistent state.
- Acceptance criteria:
  - A failed load leaves the table in its previous consistent state.
  - Concurrent reads are not blocked by in-progress writes.
  - Load success or failure is logged with transaction metadata.

**B4 — Time travel**

- As an analytics user, I want to query historical data at any point in time so that I can analyse trends and investigate discrepancies.
- Acceptance criteria:
  - Time travel query returns data as it existed at a specified timestamp or snapshot ID.
  - Time travel is available for all Iceberg-managed tables.
  - Query performance for time travel queries meets agreed thresholds.

**B5 — Rollback**

- As a platform owner, I want the ability to roll back any table to a previous snapshot so that bad loads can be reversed without manual data restoration.
- Acceptance criteria:
  - Rollback restores the table to a named previous snapshot.
  - Rollback completes within the agreed recovery time objective.
  - Rollback operation is logged and auditable.

### Epic C — Retention and Cost Management

**C1 — Configurable snapshot retention**

- As a platform owner, I want configurable snapshot retention so that storage costs are controlled while maintaining sufficient history for business needs.
- Acceptance criteria:
  - Retention period is configurable per table (default aligned to business-approved window, e.g., 7 days).
  - Snapshots older than the retention period are automatically removed by vacuum.
  - Vacuum process does not interfere with active queries.

**C2 — Automated vacuum**

- As a platform owner, I want automated vacuum so that unreferenced files are cleaned up without manual intervention.
- Acceptance criteria:
  - Vacuum runs on a defined schedule.
  - Vacuum removes only unreferenced files older than the retention threshold.
  - Vacuum completion is logged and monitored.

### Epic D — Catalog and Query Layer

**D1 — Register Iceberg tables in Glue Catalog**

- As a data engineer, I want all Iceberg tables registered in the Glue Data Catalog so that downstream tools can discover and query them.
- Acceptance criteria:
  - Each Iceberg table appears in Glue Data Catalog with correct schema and location.
  - Table metadata (partitioning, properties) is accurately reflected in the catalog.
  - Catalog entries are updated automatically when table schema evolves.

**D2 — Query Iceberg tables via Athena**

- As an analytics user, I want to query Iceberg tables via Athena so that I can use standard SQL without managing infrastructure.
- Acceptance criteria:
  - Athena queries return correct results from Iceberg tables.
  - Query performance meets agreed benchmarks for common analytical patterns.
  - Athena supports partition pruning and column pruning on Iceberg tables.

### Epic E — BI Tool Integration

**E1 — BI tool connectivity**

- As a data consumer, I want to connect my BI tool (Power BI, Looker Studio, Tableau) to Iceberg-backed data so that I can build and refresh dashboards without data engineering involvement.
- Acceptance criteria:
  - Power BI connects to Iceberg tables via Athena ODBC/JDBC or native connector.
  - Looker Studio connects and queries Iceberg-backed datasets.
  - Tableau connects and queries Iceberg-backed tables.
  - Dashboard refresh completes within the agreed SLA.

## Delivery phases

1. Discovery / Gap Analysis
2. Design
3. Pilot
4. Operationalise
5. Scale Out

## Stakeholders and roles

- Data Engineer
- Platform Owner
- Analytics User / Analyst
- Data Consumer
- Data Owner
- Business User

## Risks and dependencies

- Schema drift in source SQL Server may cause load failures if not detected and handled gracefully.
- Retention window too short may prevent investigation of historical discrepancies.
- Vacuum misconfiguration may delete snapshots still required by active queries or compliance.
- AWS Glue Data Catalog Iceberg support must be confirmed for the target region and version.
- BI tool connectors must support Iceberg or Athena query federation for target tools.
- Stakeholder approval required for retention window, SLAs and operational procedures.

## Open decisions

- Exact retention period (e.g., 7 days is a placeholder; requires business validation).
- Managed vs self-managed Iceberg operational model.
- Partitioning strategy (by date, entity or composite key).
- SLA definitions for load windows, query performance and rollback recovery time.
- Baseline performance and cost figures for measuring improvement targets.

## Repository structure

- `README.md` — this file (case study overview, requirements, epics, user stories and acceptance criteria).
- `requirements/` — index of requirements material.
- `architecture-and-data/` — index of architecture and data artefacts.
- `governance-and-operations/` — index of governance and operational artefacts.
- `testing-and-acceptance/` — index of testing and acceptance artefacts.
- `delivery-plan/` — index of delivery planning artefacts.

Each folder contains an index README describing what will be housed there. Implementation choices, retention period, SLAs, keys and baseline performance/cost figures require stakeholder validation.

**Skills demonstrated**

Business Analysis · Data Architecture Analysis · Requirements & Acceptance Criteria · User Story Mapping · Stakeholder Management · Delivery Planning · Risk & Dependency Management · Apache Iceberg · AWS Glue · Amazon Athena · Parquet · Data Governance

**Project status and integrity**

This repository presents a documented business analysis case study / proposed target-state solution. It does not imply the platform has been implemented or that benefits have been measured. All outcomes, metrics and timelines are expected outcomes and planning figures only, not achieved results. No implementation or measured savings/performance is claimed.

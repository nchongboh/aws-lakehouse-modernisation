# AWS Lakehouse Modernisation: Reliable, Cost-Efficient Analytics Platform

> ⚠️ **Please note:** this repository presents a **documented business analysis case study / proposed target-state solution**. It does not imply the platform has been implemented or that benefits have been measured. All outcomes, metrics, and timelines are **expected outcomes and planning figures only**, not achieved results.

## Purpose

This case study documents the business analysis for modernising an analytics data platform from a legacy extraction pattern (SQL Server on Amazon RDS → AWS Glue → S3 CSV) to a target-state AWS Lakehouse architecture using Parquet and Apache Iceberg. The objective is to deliver a reliable, governed, and cost-efficient analytics platform that supports incremental processing, data rollback, time travel, and broad BI tool interoperability.

## Current State (As-Is)

The current data platform operates as follows:

- **Source system:** SQL Server hosted on Amazon RDS
- **Extraction mechanism:** AWS Glue jobs extract data to Amazon S3
- **Storage format:** CSV files in S3 buckets
- **Metadata management:** AWS Glue Data Catalog
- **Known issues:**
  - **Duplication** — repeated full extracts and overlapping file loads create redundant data
  - **Overwrite risk** — full-table overwrites can destroy historical data with no built-in recovery
  - **Schema fragility** — CSV format lacks schema enforcement; upstream changes silently corrupt downstream consumers
  - **Performance and cost issues** — large CSV files increase Athena query costs and scan times; no partition pruning or columnar optimisation

## Target State (To-Be)

The proposed target-state architecture introduces the following components:

- **Storage format:** Apache Parquet (columnar, compressed, schema-enforced)
- **Table format:** Apache Iceberg on S3, providing:
  - **ACID transactions** — atomic loads eliminate partial-write inconsistencies
  - **Incremental changes** — only new or modified rows are processed, reducing compute and storage costs
  - **Time travel** — query historical snapshots of any table at any point in time
  - **Rollback** — revert a table to a previous snapshot if a bad load is detected
  - **Retention and vacuum** — configurable snapshot retention with automated vacuum to manage storage costs
- **Metadata catalog:** AWS Glue Data Catalog (Iceberg-compatible)
- **Query engine:** Amazon Athena for interactive SQL analytics
- **BI tool interoperability:** Power BI, Looker Studio, and Tableau connect via Athena (ODBC/JDBC) or Iceberg-native connectors

## Business Value (Expected Outcomes — Not Achieved Results)

The following outcomes are **expected** if the proposed solution is implemented. They are not measured or achieved results:

- Reduced storage and compute costs through columnar Parquet compression and incremental processing
- Improved data reliability through ACID transactions and schema enforcement
- Operational resilience through time travel and rollback capabilities
- Broader analytics accessibility through standard BI tool connectivity
- Data governance improvements through centralised Glue Catalog metadata management

## Scope

**In scope:**
- Modernisation of the extraction and storage layer from CSV to Parquet + Iceberg
- Implementation of incremental loading patterns
- Configuration of retention, vacuum, and rollback policies
- Validation of BI tool connectivity (Power BI, Looker Studio, Tableau)
- Documentation of governance and operational procedures

**Out of scope:**
- Replacement of the source SQL Server / RDS system
- Migration of BI dashboards or reports (connectivity only)
- Implementation of machine learning or advanced analytics workloads

## Key Decisions and Constraints

- **Retention window:** Business-approved retention period (e.g., 7 days) governs snapshot retention and vacuum frequency. The exact period requires stakeholder validation.
- **Managed vs. self-managed:** A decision is required between fully managed Iceberg services (where available) and self-managed Iceberg on S3 with custom Glue/vacuum orchestration. Trade-offs include operational overhead, feature coverage, and cost.
- **Partitioning strategy:** Partition design (by date, entity, or other keys) requires validation against query patterns and data volumes.
- **Catalog compatibility:** Confirmation that the target Glue Data Catalog version supports Iceberg metadata operations required.

## Success Measures (Acceptance / Measurement Targets — Not Actual Results)

The following are **acceptance criteria and measurement targets**, not achieved results:

- Incremental loads complete within the agreed SLA window
- Zero data loss or corruption incidents during ACID loads
- Time travel queries return correct historical snapshots
- Rollback restores table state within the agreed recovery time objective
- Storage costs reduce by a target percentage after Parquet + Iceberg migration *(target)*
- Query performance improves for common analytical patterns *(target)*
- BI tools (Power BI, Looker Studio, Tableau) successfully connect and query Iceberg-backed tables

## Epics and Requirements

### Epic A: Data Extraction Modernisation

| ID | Requirement |
|----|-------------|
| A1 | Replace full-table CSV extracts with incremental Parquet extracts from SQL Server on RDS |
| A2 | Ensure AWS Glue extraction jobs produce schema-enforced Parquet output |
| A3 | Validate that no existing data is lost or overwritten during migration to incremental loads |

### Epic B: Iceberg Table Management

| ID | Requirement |
|----|-------------|
| B1 | Implement Apache Iceberg table format on S3 for all target analytics tables |
| B2 | Configure ACID transaction support to guarantee atomic loads |
| B3 | Enable incremental change processing (insert, update, delete) via Iceberg MERGE operations |
| B4 | Enable time travel queries on all Iceberg-managed tables |
| B5 | Implement rollback capability to restore any table to a previous snapshot |

### Epic C: Retention and Cost Management

| ID | Requirement |
|----|-------------|
| C1 | Configure snapshot retention policy aligned with business-approved retention window (e.g., 7 days) |
| C2 | Implement automated vacuum process to remove expired snapshots and unreferenced files |

### Epic D: Catalog and Query Layer

| ID | Requirement |
|----|-------------|
| D1 | Register all Iceberg tables in AWS Glue Data Catalog with correct metadata |
| D2 | Enable Amazon Athena queries against Iceberg tables via Glue Catalog |

### Epic E: BI Tool Integration

| ID | Requirement |
|----|-------------|
| E1 | Validate connectivity and query performance from Power BI, Looker Studio, and Tableau to Iceberg-backed tables via Athena or native connectors |

## User Stories and Acceptance Criteria

### Epic A — Data Extraction Modernisation

**As a data engineer, I want incremental Parquet extracts so that** only changed rows are processed, reducing compute time and storage costs.

*Acceptance criteria:*
- Glue job produces Parquet output with Iceberg-compatible schema
- Only rows changed since last extract are included in the output
- Extract job completes within the agreed SLA window
- No data loss occurs during incremental extract execution

**As a data engineer, I want schema-enforced Parquet output so that** upstream schema changes are detected and handled explicitly rather than silently corrupting downstream data.

*Acceptance criteria:*
- Schema evolution is detected and logged when upstream columns change
- Incompatible schema changes block the load and trigger an alert
- Compatible schema changes (additive) are applied automatically

**As a platform owner, I want confidence that migration to incremental loads does not lose or overwrite existing data so that** historical data integrity is preserved.

*Acceptance criteria:*
- A validation step confirms row counts match between source and target after migration
- Existing historical data remains accessible via time travel after migration
- Rollback is available if migration produces unexpected results

### Epic B — Iceberg Table Management

**As a data engineer, I want ACID transactions on all analytics tables so that** partial or failed loads do not leave tables in an inconsistent state.

*Acceptance criteria:*
- A failed load leaves the table in its previous consistent state
- Concurrent reads are not blocked by in-progress writes
- Load success or failure is logged with transaction metadata

**As an analytics user, I want to query historical data at any point in time so that** I can analyse trends and investigate discrepancies.

*Acceptance criteria:*
- Time travel query returns data as it existed at a specified timestamp or snapshot ID
- Time travel is available for all Iceberg-managed tables
- Query performance for time travel queries meets agreed thresholds

**As a platform owner, I want the ability to roll back any table to a previous snapshot so that** bad loads can be reversed without manual data restoration.

*Acceptance criteria:*
- Rollback restores the table to a named previous snapshot
- Rollback completes within the agreed recovery time objective
- Rollback operation is logged and auditable

### Epic C — Retention and Cost Management

**As a platform owner, I want configurable snapshot retention so that** storage costs are controlled while maintaining sufficient history for business needs.

*Acceptance criteria:*
- Retention period is configurable per table (default aligned to business-approved window, e.g., 7 days)
- Snapshots older than the retention period are automatically removed by vacuum
- Vacuum process does not interfere with active queries

**As a platform owner, I want automated vacuum so that** unreferenced files are cleaned up without manual intervention.

*Acceptance criteria:*
- Vacuum runs on a defined schedule
- Vacuum removes only unreferenced files older than the retention threshold
- Vacuum completion is logged and monitored

### Epic D — Catalog and Query Layer

**As a data engineer, I want all Iceberg tables registered in the Glue Data Catalog so that** downstream tools can discover and query them.

*Acceptance criteria:*
- Each Iceberg table appears in Glue Data Catalog with correct schema and location
- Table metadata (partitioning, properties) is accurately reflected in the catalog
- Catalog entries are updated automatically when table schema evolves

**As an analytics user, I want to query Iceberg tables via Athena so that** I can use standard SQL without managing infrastructure.

*Acceptance criteria:*
- Athena queries return correct results from Iceberg tables
- Query performance meets agreed benchmarks for common analytical patterns
- Athena supports partition pruning and column pruning on Iceberg tables

### Epic E — BI Tool Integration

**As a data consumer, I want to connect my BI tool (Power BI, Looker Studio, Tableau) to Iceberg-backed data so that** I can build and refresh dashboards without data engineering involvement.

*Acceptance criteria:*
- Power BI connects to Iceberg tables via Athena ODBC/JDBC or native connector
- Looker Studio connects and queries Iceberg-backed datasets
- Tableau connects and queries Iceberg-backed tables
- Dashboard refresh completes within the agreed SLA

## Delivery Phases

| Phase | Description |
|-------|-------------|
| 1. Discovery / Gap Analysis | Assess current state, document data flows, identify gaps between current and target state, validate assumptions with stakeholders |
| 2. Design | Design target-state architecture, define table schemas, partitioning strategy, retention policies, and operational procedures |
| 3. Pilot | Implement and validate the solution for 1–3 high-value tables, measure performance and cost impact, gather stakeholder feedback |
| 4. Operationalise | Deploy to production, establish monitoring and alerting, document runbooks, train operational teams |
| 5. Scale Out | Extend the solution to remaining tables, optimise based on production learnings, achieve full platform coverage |

## Stakeholders and Roles

| Role | Responsibility |
|------|---------------|
| Data Engineer | Designs and implements extraction pipelines, Iceberg table management, and incremental load logic |
| Platform Owner | Owns platform reliability, cost management, retention policies, and operational SLAs |
| Analytics User / Analyst | Queries data via Athena and BI tools, validates data quality, reports issues |
| Data Consumer | Uses dashboards and reports built on the analytics platform; provides feedback on data freshness and reliability |
| Data Owner | Approves data access, validates business rules, confirms retention and governance requirements |
| Business User | Relies on analytics outputs for decision-making; defines business requirements and acceptance criteria |

## Risks and Dependencies

- **Risk:** Schema drift in source SQL Server may cause load failures if not detected and handled gracefully
- **Risk:** Retention window too short may prevent investigation of historical discrepancies
- **Risk:** Vacuum misconfiguration may delete snapshots still required by active queries or compliance
- **Dependency:** AWS Glue Data Catalog Iceberg support must be confirmed for the target region and version
- **Dependency:** BI tool connectors must support Iceberg or Athena query federation for target tools
- **Dependency:** Stakeholder approval required for retention window, SLAs, and operational procedures

## Open Decisions

- Exact retention period (e.g., 7 days is a placeholder; requires business validation)
- Managed vs. self-managed Iceberg operational model
- Partitioning strategy (by date, entity, or composite key)
- SLA definitions for load windows, query performance, and rollback recovery time
- Baseline performance and cost figures for measuring improvement targets

## Repository Structure

| Folder | Purpose |
|--------|---------|
| `requirements/` | Requirements artefacts (planned) |
| `architecture-and-data/` | Architecture diagrams and data model documentation (planned) |
| `governance-and-operations/` | Governance policies, operational runbooks, and SLA definitions (planned) |
| `testing-and-acceptance/` | Test plans, acceptance criteria validation, and UAT documentation (planned) |
| `delivery-plan/` | Delivery phases, milestones, and project management artefacts (planned) |

## Note

Implementation choices, retention period, SLAs, keys, and baseline performance/cost figures require stakeholder validation. All figures in this document are targets or planning figures only.

---

> ⚠️ **Disclaimer:** This repository presents a documented business analysis case study / proposed target-state solution. It does not claim system implementation or measured business outcomes.

---
name: "Salesforce Migration & Reporting Mastery"
description: "Deep research on migrating off Salesforce (data extraction, schema mapping, Apex/Flow replatforming) and Salesforce reporting layers — for the Meta data platform migration role"
---

# Salesforce Migration & Reporting Layers

The Meta role centers on transitioning business-critical operations off a third-party SaaS CRM (Salesforce) onto an internal entity-modeled data platform. This chapter is the migration playbook — extracting data and metadata, mapping Salesforce's object model to a target entity platform, replatforming Apex / Flow / Process Builder logic, running parallel during cutover — plus everything reporting-layer: Reports & Dashboards, custom report types, CRM Analytics (Tableau CRM / Einstein), the Analytics REST API. Chapter 4 covers Salesforce as a platform; this chapter covers leaving it (cleanly).

---

## 📚 Official Docs & Free PDFs

### Migration & Architecture (downloaded)
- ⭐⭐⭐⭐⭐ [Best Practices for Deployments with Large Data Volumes (Spring '26)](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/salesforce_large_data_volumes_bp.pdf) — `references/salesforce_large_data_volumes_bp.pdf`
- ⭐⭐⭐⭐⭐ [Integration Patterns and Practices](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/integration_patterns_and_practices.pdf) — `references/integration_patterns_and_practices.pdf`
- ⭐⭐⭐⭐⭐ [Metadata API Developer Guide](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/api_meta.pdf) — `references/api_meta.pdf`
- ⭐⭐⭐⭐ [Ant Migration Tool Guide](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/salesforce_migration_guide.pdf) — `references/salesforce_migration_guide.pdf`
- ⭐⭐⭐⭐ [Salesforce Security Implementation Guide](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/salesforce_security_impl_guide.pdf) — `references/salesforce_security_impl_guide.pdf`

### Reporting & Analytics (downloaded)
- ⭐⭐⭐⭐⭐ [Reports and Dashboards REST API Developer Guide](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/salesforce_analytics_rest_api.pdf) — `references/salesforce_analytics_rest_api.pdf`
- ⭐⭐⭐⭐ [Getting Started with Reports & Dashboards (Cheatsheet)](https://blog.bessereau.eu/assets/pdfs/salesforce_analytics_overview_cheatsheet.pdf) — `references/salesforce_analytics_overview_cheatsheet.pdf`
- ⭐⭐⭐⭐ [Using the Reports Tab Tipsheet](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/salesforce_reports_enhanced_reports_tab_tipsheet.pdf) — `references/salesforce_reports_enhanced_reports_tab_tipsheet.pdf`
- ⭐⭐⭐⭐ [Filtering Dashboards Cheatsheet](https://resources.docs.salesforce.com/202/latest/en-us/sfdc/pdf/salesforce_dashboard_filters_cheatsheet.pdf) — `references/salesforce_dashboard_filters_cheatsheet.pdf`
- ⭐⭐⭐⭐ [CRM Analytics REST API Developer Guide](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/bi_dev_guide_rest.pdf) — `references/bi_dev_guide_rest.pdf`

### APIs & Tooling (downloaded)
- ⭐⭐⭐⭐⭐ [Bulk API 2.0 and Bulk API Developer Guide](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/api_asynch.pdf) — `references/api_asynch.pdf`
- ⭐⭐⭐⭐⭐ [Salesforce CLI Setup Guide](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/sfdx_setup.pdf) — `references/sfdx_setup.pdf`
- ⭐⭐⭐⭐⭐ [Salesforce CLI Command Reference](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/sfdx_cli_reference.pdf) — `references/sfdx_cli_reference.pdf`
- ⭐⭐⭐⭐ [Salesforce DX Developer Guide](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/sfdx_dev.pdf) — `references/sfdx_dev.pdf`
- ⭐⭐⭐⭐ [REST API Developer Guide](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/api_rest.pdf) — `references/api_rest.pdf`
- ⭐⭐⭐⭐ [SOAP API Developer Guide](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/apex_api.pdf) — `references/apex_api.pdf`
- ⭐⭐⭐⭐ [Tooling API Reference and Developer Guide](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/api_tooling.pdf) — `references/api_tooling.pdf`
- ⭐⭐⭐⭐ [SOQL and SOSL Reference](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/salesforce_soql_sosl.pdf) — `references/salesforce_soql_sosl.pdf`
- ⭐⭐⭐ [Data Loader Guide](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/salesforce_data_loader.pdf) — `references/salesforce_data_loader.pdf`
- ⭐⭐⭐ [User Interface API Developer Guide](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/api_ui.pdf) — `references/api_ui.pdf`

### Streaming, CDC & Pub/Sub (downloaded)
- ⭐⭐⭐⭐⭐ [Change Data Capture Developer Guide](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/salesforce_change_data_capture.pdf) — `references/salesforce_change_data_capture.pdf`
- ⭐⭐⭐⭐⭐ [Platform Events Developer Guide](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/platform_events.pdf) — `references/platform_events.pdf`
- ⭐⭐⭐⭐ [Streaming API Developer Guide](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/api_streaming.pdf) — `references/api_streaming.pdf`

### Heroku Connect — bridge data store pattern (downloaded)
- ⭐⭐⭐⭐ [Heroku Connect Datasheet](https://www.salesforce.com/content/dam/web/en_us/www/documents/datasheets/heroku-connect-datasheet.pdf) — `references/heroku-connect-datasheet.pdf`
- ⭐⭐⭐ [Heroku and AWS Datasheet](https://www.salesforce.com/content/dam/web/en_us/www/documents/datasheets/heroku-data-sheet.pdf) — `references/heroku-data-sheet.pdf`

---

## 📊 Reports, Dashboards & Analytics

### Report Types
- **Tabular** — flat list (rows + columns), no grouping. Like an Excel sheet. Cannot drive dashboards (except as a list with a row limit).
- **Summary** — single grouping; subtotals per group. Can power dashboard components.
- **Matrix** — row + column grouping (pivot). Heavier; cannot include "details" on dashboard cards.
- **Joined** — multiple report blocks, each a different report type, joined on a common field. Cannot be the source of a CDC stream and has limited dashboard support.

### Custom Report Types (CRT)
- Defined in Setup → Report Types. Joins a primary object to up to 3 related objects (A, A-with-B, A-with-B-and-C plus optionally without B).
- **Layout designer** controls which fields are available in the report builder.
- Mapping note for migration: a CRT is effectively a **denormalized view definition** — when migrating reports off Salesforce, port each CRT to a SQL view or dbt model on the target platform. The "A with B, A without B" semantics become `LEFT JOIN` vs `INNER JOIN`.

### Cross Filters
- "Show me Accounts with no Opportunities in the last 90 days." Translates to `WHERE NOT EXISTS (...)` semi-anti-join in SOQL — and to the same SQL pattern on the target system.

### Dashboards
- **Components**: Chart (bar/line/donut/funnel/gauge/scatter), Metric (single big number), Table, Visualforce/LWC component, Lightning Component.
- **Running User**: dashboards run with the data visibility of one user (the "running user") — unless you enable **Dynamic Dashboards** (running user = viewer) or set up dashboard subscriptions.
- **Filters**: up to 3 dashboard filters; each is OR'd within a filter and AND'd across filters. Cannot filter on bucket fields, formulas referencing parent fields, or joined reports.
- **Subscriptions**: scheduled email of dashboard PDF/PNG to a recipient list.

### Analytics Snapshots (Reporting Snapshots)
- Run a Source Report on a schedule and persist results into a Custom Object. Effectively a **scheduled SQL `INSERT ... SELECT` job** captured inside Salesforce. Common pattern for trend reporting where the underlying data is overwritten daily.
- Migration mapping: every Analytics Snapshot becomes a scheduled job (Airflow / dbt-cloud / Kafka Streams aggregation) writing into an entity-modeled fact table in the target system.

### Einstein Analytics / Tableau CRM / CRM Analytics
- Same product, three names across the years. Now officially **CRM Analytics**.
- Components: **Datasets** (columnar), **Lenses** (single-query explorations), **Dashboards** (SAQL/JSON-defined widgets), **Stories** (Einstein Discovery ML).
- **SAQL** (Salesforce Analytics Query Language) and the newer **Analytics SQL** are how lenses/widgets query datasets.
- Datasets are ingested via the **External Data API** (CSV upload + JSON metadata) or via **Data Sync** connectors.

### Reports & Dashboards REST API (the migration's best friend)
- `GET /services/data/v60.0/analytics/reports/{reportId}` — describe the report metadata (fields, filters, groupings).
- `POST /services/data/v60.0/analytics/reports/{reportId}` — run the report synchronously; returns `{ reportMetadata, factMap, groupingsAcross, groupingsDown }`.
- `POST /services/data/v60.0/analytics/reports/{reportId}/instances` — run **asynchronously**; poll the instance ID for a JSON result.
- `GET /services/data/v60.0/analytics/dashboards/{dashboardId}` — describe dashboard layout.
- **Migration use**: programmatically catalogue every active report → introspect its metadata → emit a target-system equivalent (SQL view + dbt exposure + Looker/Tableau dashboard).

### Analytics Download API
- For CRM Analytics dashboards + Lightning dashboards, version 55.0+. Returns rendered PDF/PNG. Useful for the cutover-period "screenshot every dashboard for regression diff" task.

---

## 🛠️ Data Extraction Tools

### Salesforce CLI (`sf` / `sfdx`)
- Modern unified `sf` CLI supersedes `sfdx`. Install via npm, Homebrew, or the macOS .pkg installer.
- Auth: `sf org login web` (browser flow) or `sf org login jwt` (JWT bearer flow for CI/CD).
- Extract data: `sf data export tree --query "SELECT Id, Name FROM Account" --output-dir ./data`.
- Extract metadata: `sf project retrieve start --manifest manifest/package.xml` or `sf project retrieve start --metadata "CustomObject:Account"`.
- Bulk operations: `sf data import bulk --sobject Account --file accounts.csv` and `sf data export bulk --query "SELECT ..." --output-file accounts.csv`.

### Data Loader
- Desktop application (Java) with GUI + headless CLI mode. Operations: insert, update, upsert (on External ID), delete, hard delete, export, export-all (includes soft-deleted).
- Uses Bulk API under the hood for large jobs; falls back to SOAP for small ones.
- Best for: one-off mass imports + admin-driven exports. Limited for repeatable, code-reviewed migration tooling.

### Workbench (workbench.developerforce.com)
- Free, community-maintained web UI for ad-hoc REST/SOAP/Bulk API exploration. Excellent for exploring metadata, building one-off SOQL, testing what an API call returns before coding it.

### Bulk API 2.0
- REST-based, asynchronous. `POST /services/data/v60.0/jobs/ingest` to create a job; upload CSV to the returned `contentUrl`; `PATCH state=UploadComplete` to enqueue.
- Salesforce handles batching and parallelism internally (no need to chunk client-side like Bulk 1.0).
- **Query** mode: `POST /services/data/v60.0/jobs/query` with a SOQL query; poll until `JobComplete`; download CSV from `/results`.
- Daily limits: 150,000,000 records processed/day per org; 50,000 query jobs/day.

### REST API (synchronous)
- `GET /services/data/v60.0/query?q=SELECT+Id,Name+FROM+Account`. Auto-paginates with `nextRecordsUrl`. Limit: 2,000 records per response.
- Composite API (`POST /services/data/v60.0/composite`) bundles up to 25 sub-requests in a single call — great for backfilling related records efficiently.

### Tooling API
- For inspecting and modifying metadata at runtime. Lists every `ApexClass`, `ApexTrigger`, `Flow`, `FlowDefinition`, `ValidationRule`, `WorkflowRule`. Used by VS Code, the Developer Console, and migration tooling.
- Migration trick: use `SELECT Id, Name, Body FROM ApexClass` to extract every Apex class source as text for static analysis or LLM-assisted translation.

### Metadata API
- The retrieve/deploy workhorse. Returns metadata as XML packaged in a ZIP. Always paired with a `package.xml` manifest.
- Async by default — `retrieve()` returns a job ID; poll `checkRetrieveStatus()`.
- For migration, prefer **Source Format** (the directory layout `sf project retrieve start` produces) over the older zipped Metadata Format.

### LDV Strategies (Large Data Volumes)
- **PK Chunking**: `Sforce-Enable-PKChunking: chunkSize=250000` header on a Bulk API query — Salesforce splits the query into Id-range chunks server-side. Required for objects with > 10M rows.
- **Selective queries**: ensure the leading WHERE filter is on an indexed field (Id, Name, External Id, foreign key, audit fields). Otherwise the query optimizer falls back to a full table scan and times out.
- **Skinny tables**: Salesforce-internal feature requiring a support ticket. Creates a denormalized read-only copy of frequently-queried fields. Helps reports more than extraction, but knowing they exist explains why some queries are mysteriously fast.
- **Divisions** and **Big Objects**: alternative storage tiers; rarely encountered, but the LDV PDF covers when to use them.

---

## 🗺️ Schema Mapping & Metadata Extraction

### Metadata API & `package.xml`
A manifest listing metadata types and members to retrieve:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Package xmlns="http://soap.sforce.com/2006/04/metadata">
  <types>
    <members>*</members>
    <name>CustomObject</name>
  </types>
  <types>
    <members>*</members>
    <name>ApexClass</name>
  </types>
  <types>
    <members>*</members>
    <name>Flow</name>
  </types>
  <types>
    <members>*</members>
    <name>ValidationRule</name>
  </types>
  <version>60.0</version>
</Package>
```

Wildcards `*` are allowed for most types. **ManagedTopic**, **CustomLabel**, and a few others require explicit members. A common gotcha: `CustomField` is not its own retrievable type — fields come down inside their parent `CustomObject`.

### Salesforce DX Source Format
After `sf project retrieve start`, the project folder looks like:

```
force-app/main/default/
├── objects/Account/
│   ├── Account.object-meta.xml
│   └── fields/Custom_Field__c.field-meta.xml
├── classes/MyClass.cls + MyClass.cls-meta.xml
├── flows/My_Flow.flow-meta.xml
├── triggers/AccountTrigger.trigger + .trigger-meta.xml
└── flexipages/, layouts/, permissionsets/, ...
```

This format is **diff-friendly** and is what you check into Git. The XML inside each file is the canonical schema definition you map to your target system.

### Mapping Patterns

| Salesforce concept | Target entity-platform concept |
|---|---|
| Custom Object (`Foo__c`) | Entity / table |
| Custom Field (text/number/date) | Column with native type |
| Picklist field | Enum (Postgres ENUM, GraphQL enum, TS union) |
| Multi-select picklist | Array column or junction table |
| Master-Detail relationship | Foreign key with `ON DELETE CASCADE` |
| Lookup relationship | Foreign key, nullable, no cascade |
| Roll-up Summary | Materialized view or computed column |
| Formula field | View column / GraphQL resolver |
| External ID + Unique | Unique index |
| Record Type | Discriminator column or polymorphic subtype |
| Sharing Rule | Row-level security policy (RLS) |
| Field-Level Security | Column-level GRANT / GraphQL field auth |
| Profile / Permission Set | Role + role-based access control |

### Reverse-Engineering Tooling
- **Schema Explorer** (older but still useful) — visual SOQL + schema browser.
- **Schema Builder** (in-org) — exports an ERD.
- **Salesforce Inspector** (Chrome extension) — fast metadata browsing + bulk data ops.
- **force-dev-tool** (npm package) — diff and patch metadata between orgs; good for delta migrations.
- **VS Code Salesforce Extensions** — first-class `sf` integration, Org Browser, Apex debugger.

### Per-Field Audit
When migrating a custom object, dump a CSV with: API name, label, type, required, unique, externalId, formula (if any), referenceTo (for lookup/master-detail), picklistValues, helpText. This becomes the input to schema generation on the target side.

---

## 🔄 Migrating Apex, Flow & Process Builder

### Apex Triggers → Target-System Code
1. **Pull every trigger** via Tooling API: `SELECT Name, TableEnumOrId, Body FROM ApexTrigger`.
2. **Classify each trigger by intent**:
   - **Pure validation** → port to target-system check constraints or pre-write validators.
   - **Cross-record aggregation / roll-up** → materialized view or stream-processing job.
   - **External callout** → outbound webhook / Kafka producer in the new platform.
   - **Side-effects on related records** → transactional service layer in target system.
3. **Apex test classes are gold** — they encode the business rules in executable form. Port them as integration tests against the new platform before deleting the Apex.

### Flow / Process Builder → Event-Driven Workflows
- Each Flow is essentially a small **workflow definition** (steps + decisions + actions). Export Flow XML, then re-author as:
  - **Kafka consumer** for record-event-triggered Flows (one consumer per Flow, deserialize SF CDC event, run logic).
  - **BPMN engine** (Camunda, Temporal) for long-running, multi-step Flows with pauses / approvals.
  - **Scheduled job** (Airflow DAG, cron Lambda) for scheduled Flows.
- Process Builder is in maintenance; treat it identically to record-triggered Flow.

### Validation Rules → Constraints
- Each validation rule is a formula evaluating to true/false on save. Port to:
  - DB CHECK constraints (simple field-only rules).
  - Pre-write validators in the service layer (cross-field, lookup-resolving rules).
  - **Keep the error messages verbatim** — users have memorized them; changing copy looks like a regression.

### Custom Buttons / Quick Actions
- Often invoke Apex or Flow. Port the underlying logic; reimplement the UI affordance in the target front-end.
- "Log a Call" / "New Task" quick actions usually map to a thin form + service-layer mutation.

### Apex → Modern Language (TypeScript / Python / Java)
Apex is essentially a flavor of Java with built-in SOQL/DML. Migration tactic:
- Use **Tooling API** to extract source.
- Use an AST-based transpiler or LLM-assisted port (with the original test class as the verification harness).
- Replace `SOQL` with target-system query DSL (Prisma, SQLAlchemy, JPA).
- Replace `Database.insert(allOrNone=false)` semantics with explicit transaction handling.
- Replace `@future` / `Queueable` / `Batch` with the target platform's async job system.

---

## 🏗️ Migration Architecture Patterns

### Strangler Fig (Martin Fowler)
- The defining pattern for incremental legacy replacement. Route traffic through a **facade** that progressively forwards more requests to the new system while the old system shrinks.
- **For Salesforce migration**: the "facade" is your domain API. Initially, every read/write hits Salesforce (often via Heroku Connect or a thin proxy). One entity at a time, flip the facade to read from / write to the new entity-modeled store. Salesforce becomes a downstream subscriber, then a read-only mirror, then is decommissioned.
- ⭐⭐⭐⭐⭐ [Martin Fowler's original "StranglerFigApplication"](https://martinfowler.com/bliki/StranglerFigApplication.html)
- ⭐⭐⭐⭐⭐ [Azure Architecture Center — Strangler Fig Pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/strangler-fig)
- ⭐⭐⭐⭐ [AWS Prescriptive Guidance — Strangler Fig Pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/strangler-fig.html)
- ⭐⭐⭐⭐ [Thoughtworks — Embracing the Strangler Fig Pattern (Part 1)](https://www.thoughtworks.com/en-us/insights/articles/embracing-strangler-fig-pattern-legacy-modernization-part-one)

### Parallel Run / Dual-Write
- During cutover, every write goes to **both** Salesforce and the new system; reads still come from Salesforce. A reconciliation job compares the two stores and surfaces drift.
- Key risks: idempotency (the write must be safe to replay), ordering (CDC may reorder events), and the "two writes, one fails" problem (use the outbox pattern or two-phase publishes).
- ⭐⭐⭐⭐⭐ [Martin Fowler — Parallel Change](https://martinfowler.com/bliki/ParallelChange.html)

### CDC → Event-Driven Sync
- **Salesforce Change Data Capture** publishes change events to a `/data/<Object>ChangeEvent` channel. Subscribe via **Pub/Sub API** (gRPC + Avro) for the modern stack, or CometD for legacy clients.
- Common pipeline: SF CDC → Pub/Sub API consumer → Kafka topic → target-system writer.
- Third-party connectors that do the same thing: **Heroku Connect** (to Postgres), **Mulesoft**, **Fivetran**, **Stitch**, **Airbyte**.
- Pub/Sub API key facts: protobuf transport + Apache Avro payload; ReplayId-based resumption; 1MB max payload; 11 official client languages.

### Outbox Pattern
- Within a Salesforce transaction, also write a row to a "migration outbox" custom object. A background process reads outbox rows and publishes to your event bus. Ensures the publish only happens on commit.

### Back-Fill Strategy
- Bulk API 2.0 query → CSV → target loader. Done once at the start, with PK chunking for large objects.
- Sequence matters: load parent entities first, then children. Maintain an Id mapping table (`sf_id → new_id`) for FK rewrites.

### Cutover Playbook (single-entity example)
1. Stand up the new entity in the target system (schema + write path).
2. Backfill historical data; verify row counts and checksums match.
3. Enable CDC → new system; new system is read-only.
4. Reconcile drift daily for two weeks.
5. Switch writes to the new system; SF gets the dual-write.
6. Reconcile again until drift is zero.
7. Switch reads to the new system. SF is now a passive mirror.
8. Disable Apex/Flow on the SF object. Lock it down.
9. After a watch-window (30/60/90 days), archive and delete the SF object.

### Reconciliation
- Per-entity, per-day job: `SELECT COUNT(*), SUM(amount), MAX(LastModifiedDate)` on both sides. Drift dashboard catches divergence early.
- For high-value records (e.g., Opportunities over $X), do row-level diff.

### Idempotent Reprocessing
- Every CDC consumer should be **idempotent on event Id + ReplayId**. Treat events as "at-least-once" — duplicates will happen, and you'll need to replay the whole stream during incidents.

---

## 🌐 Salesforce CDC & Pub/Sub API

### Change Data Capture
- Channels: `/data/AccountChangeEvent`, `/data/ContactChangeEvent`, `/data/Custom_Object__ChangeEvent`.
- **Standard channel** = all enabled CDC objects mixed. **Custom channels** allow filtering (e.g., only events where `Region__c = 'NA'`).
- Payload shape:

  ```json
  {
    "ChangeEventHeader": {
      "entityName": "Account",
      "recordIds": ["001..."],
      "changeType": "UPDATE",
      "changeOrigin": "user/<userId>",
      "transactionKey": "...",
      "sequenceNumber": 1,
      "isTransactionEnd": true,
      "commitTimestamp": 1700000000000,
      "commitUser": "005..."
    },
    "Name": "Acme Corp",
    "Industry": "Manufacturing"
  }
  ```

- **Only changed fields** appear in the payload (except for required fields and key audit fields). Don't assume the payload contains the full record.
- 24-hour retention. Plan for catch-up replay or a periodic full reconciliation.

### Pub/Sub API
- gRPC service: `api.pubsub.salesforce.com:7443`. Auth via session token.
- Methods: `Subscribe` (bidirectional streaming), `Publish`, `PublishStream`, `GetSchema`, `GetTopic`.
- Avro schema retrieved per-topic; cache it for the lifetime of your consumer.
- Replay options: `LATEST`, `EARLIEST`, `CUSTOM(replayId)`. The 24-hour retention applies here too.
- Reference: ⭐⭐⭐⭐⭐ [Pub/Sub API official docs](https://developer.salesforce.com/docs/platform/pub-sub-api/guide/intro.html) and [sample client in 11 languages](https://github.com/forcedotcom/pub-sub-api).

### Third-Party Connectors
- ⭐⭐⭐⭐ [Heroku Connect](https://devcenter.heroku.com/articles/heroku-connect) — official Salesforce-to-Postgres bidirectional sync.
- ⭐⭐⭐⭐ [Fivetran Salesforce connector](https://www.fivetran.com/connectors/salesforce) — managed ELT.
- ⭐⭐⭐ [Airbyte Salesforce connector](https://docs.airbyte.com/integrations/sources/salesforce) — open source ELT.
- ⭐⭐⭐ [Stitch Salesforce integration](https://www.stitchdata.com/integrations/salesforce/) — replication to warehouses.
- ⭐⭐⭐⭐ [Mulesoft Salesforce integration patterns](https://www.mulesoft.com/lp/whitepaper/saas/salesforce-integration-patterns) — top-5 integration patterns whitepaper.

---

## 🏭 Real-World Case Studies

- ⭐⭐⭐⭐ [Marq's migration from Salesforce, Marketo & others to HubSpot](https://www.hubspot.com/case-studies/marq) — cost-driven full CRM replacement; 50% tooling cost cut and 8-person admin team eliminated. Good "why orgs migrate" data point.
- ⭐⭐⭐⭐ [Trellispoint — Salesforce to Dynamics 365 migration for a cybersecurity firm](https://trellispoint.com/blog/case-study/a-salesforce-to-dynamics-365-sales-migration-journey-for-a-cybersecurity-firm) — $4M annual license savings across four orgs.
- ⭐⭐⭐ [Salesforce official "Best Practices When You Migrate Data"](https://help.salesforce.com/s/articleView?id=000385417&language=en_US&type=1) — Salesforce's own pre-migration checklist (useful when migrating *into* Salesforce, also instructive in reverse).
- ⭐⭐⭐ [Skyvia — Salesforce Data Migration Best Practices](https://skyvia.com/blog/salesforce-data-migration-best-practices/) — practitioner-level walkthrough.
- ⭐⭐⭐ [iceDQ — Salesforce Migration Testing Case Study](https://icedq.com/resources/case-studies/salesforce-migration-testing-case-study) — validation/reconciliation focus.
- ⭐⭐⭐ [Estuary — Salesforce Change Data Capture: Tools, Examples, Tutorial](https://estuary.dev/blog/salesforce-change-data-capture/) — practitioner deep-dive on CDC patterns.
- ⭐⭐⭐ [Airbyte — Salesforce CDC Ultimate Guide](https://airbyte.com/data-engineering-resources/salesforce-change-data-capture) — open-source connector perspective.
- ⭐⭐⭐⭐ [Salesforce Architects — Architecture Center](https://architect.salesforce.com/) — official reference architectures, including integration and data-architecture patterns.

---

## 🎤 Interview Questions

### Migration Scenario
1. You're given a custom Salesforce object with 80M rows. Sketch a back-fill plan onto a Postgres-backed entity store. (Expected: PK chunking on Bulk API 2.0, parallel workers per chunk, Id-mapping table, parent-first ordering, reconciliation count check at the end.)
2. A record-triggered Flow currently sends a Slack webhook on Opportunity update. Migrate the trigger so Slack is notified by the new system instead. (Expected: enable CDC on Opportunity → Pub/Sub consumer → enqueue Slack publish; preserve filter logic from the Flow in the consumer; idempotency on changeEventHeader.transactionKey.)
3. Compare and contrast Salesforce CDC vs the older Streaming API/PushTopic for outbound event capture in a migration. (Expected: PushTopic is SOQL-defined, polling-friendly, lower throughput; CDC is built for streaming, has standard payload shape including before/after, has replay, and is the recommended option.)
4. How do you ensure no events are lost during the multi-week cutover for a single entity? (Expected: ReplayId checkpointing, durable consumer state in target, 24h retention awareness, periodic full-table reconciliation, outbox-on-source for the dual-write window.)
5. What is PK Chunking and when do you need it? (Expected: server-side Id-range partitioning of large queries; required for selective queries on objects > 10M rows; activated via the `Sforce-Enable-PKChunking` header on Bulk API.)

### Reporting & Analytics
6. A business stakeholder has 200 active reports and 40 dashboards in Salesforce. How do you migrate the **reporting layer** without losing fidelity? (Expected: Reports REST API to catalogue every report's metadata; classify by report type; port CRT to SQL views; port summary/matrix to Looker/Tableau dashboards; analytics snapshots become scheduled jobs; running-user semantics become row-level security; cut over per-folder, not per-report.)
7. Explain the difference between a Standard Report, a Custom Report Type, and a CRM Analytics dataset. (Expected: standard reports use a fixed primary-object schema; CRT lets you define new joins between objects; CRM Analytics datasets are columnar and live outside the transactional Salesforce DB.)
8. How would you replicate "dynamic dashboards" in a non-Salesforce BI tool? (Expected: row-level security on the data source; viewer's identity propagated to the BI tool; per-viewer filter context.)

### Architecture
9. Walk through the Strangler Fig pattern as applied to a Salesforce migration over 18 months. (Expected: facade introduction, per-entity flip, dual-write window, read-flip, then SF decommission. Be specific about the order: opportunities last, accounts/contacts first.)
10. You have to keep Salesforce reports working during a 6-month migration while the source of truth moves to a new platform. How? (Expected: reverse-sync via Heroku Connect or a custom CDC consumer back into Salesforce; or external objects via Salesforce Connect / OData; trade-offs around freshness, governor limits, and read latency.)
11. Compare Heroku Connect, Mulesoft, and Fivetran for the data-extraction leg of a migration. (Expected: HC is bidirectional + low-latency + Postgres-only; Mulesoft is ETL/iPaaS with arbitrary connectors; Fivetran is one-way ELT to warehouses.)
12. Design a reconciliation system that runs nightly across 30 Salesforce objects. (Expected: per-object count + checksum job, drift dashboard, alert thresholds, replay capability, row-level diff for high-value entities.)

### Apex / Flow Replatforming
13. Given an Apex trigger with 800 lines of cross-object rollup logic, what's your porting strategy? (Expected: extract via Tooling API, lift the test class as a regression harness, decompose into pure functions, port to target language, prove parity with the original test fixtures.)
14. How do you handle a Validation Rule that references a parent record's field via a cross-object formula? (Expected: in the new platform, this is a service-layer validator that loads the parent in the same transaction; preserve the error string verbatim.)
15. How would you migrate a Process Builder process that calls Apex, sends an email, and updates 3 related records? (Expected: enumerate the actions; the Apex call becomes a service-layer invocation; the email becomes a notification service publish; the related-record updates become a transactional write batch.)

---

## 🐙 GitHub Examples

- ⭐⭐⭐⭐⭐ [forcedotcom/pub-sub-api](https://github.com/forcedotcom/pub-sub-api) — official Pub/Sub API sample clients (Python, Java, Node, Go, etc.) with .proto file and Avro examples.
- ⭐⭐⭐⭐ [forcedotcom/cli](https://github.com/forcedotcom/cli) — the `sf` CLI source.
- ⭐⭐⭐⭐ [ElizabethRoots/Package.xml-Manifest](https://github.com/ElizabethRoots/Package.xml-Manifest) — curated sample `package.xml` manifests for every metadata type.
- ⭐⭐⭐⭐ [iandrosov/sf-metadata-pkg](https://github.com/iandrosov/sf-metadata-pkg) — reference of deployment tags for `package.xml` on every supported metadata type.
- ⭐⭐⭐ [takahitomiyamoto/salesforce-manifest-generator](https://github.com/takahitomiyamoto/salesforce-manifest-generator) — generate `package.xml` listing every metadata item in an org.
- ⭐⭐⭐⭐ [forcedotcom/sfdx-project-template](https://github.com/forcedotcom/sfdx-project-template) — canonical SFDX project layout.
- ⭐⭐⭐ [trailheadapps/lwc-recipes](https://github.com/trailheadapps/lwc-recipes) — LWC patterns including ones for dashboard/embed use cases.
- ⭐⭐⭐ [abrarsheikhsony/SFDC-change-data-capture](https://github.com/abrarsheikhsony/SFDC-change-data-capture) — minimal CDC subscriber example.
- ⭐⭐⭐ [singer-io/tap-salesforce](https://github.com/singer-io/tap-salesforce) — Stitch's open-source Singer tap; a working reference implementation of a Salesforce extraction tool you can read end-to-end.
- ⭐⭐⭐ [airbytehq/airbyte](https://github.com/airbytehq/airbyte) — Airbyte's Salesforce connector (Python, in `airbyte-integrations/connectors/source-salesforce`).

---

## 📂 References

See [`references/`](./references/) for downloaded materials (30 PDFs, ~100 MB). The [`references/MANIFEST.md`](./references/MANIFEST.md) describes each file with source URL and a one-line summary.

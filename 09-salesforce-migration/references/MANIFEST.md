# References Manifest

Downloaded artifacts for Chapter 9 — Salesforce Migration & Reporting Layers. All files are PDF unless otherwise noted. Sizes are approximate.

## Reports, Dashboards & Analytics

| File | Source URL | Description |
|---|---|---|
| `salesforce_analytics_rest_api.pdf` | https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/salesforce_analytics_rest_api.pdf | **Reports and Dashboards REST API Developer Guide** (Spring '26) — run/clone/describe reports & dashboards programmatically; Analytics Notification API; Analytics Download API |
| `salesforce_analytics_overview_cheatsheet.pdf` | https://blog.bessereau.eu/assets/pdfs/salesforce_analytics_overview_cheatsheet.pdf | **Getting Started with Reports & Dashboards** cheatsheet — quick mental model for tabular/summary/matrix/joined reports |
| `salesforce_reports_enhanced_reports_tab_tipsheet.pdf` | https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/salesforce_reports_enhanced_reports_tab_tipsheet.pdf | **Using the Reports Tab** tipsheet — folders, sharing, recent reports |
| `salesforce_dashboard_filters_cheatsheet.pdf` | https://resources.docs.salesforce.com/202/latest/en-us/sfdc/pdf/salesforce_dashboard_filters_cheatsheet.pdf | **Filtering Dashboards** cheatsheet — one dashboard for many viewers, bucket-field caveats |
| `bi_dev_guide_rest.pdf` | https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/bi_dev_guide_rest.pdf | **CRM Analytics REST API Developer Guide** — programmatic access to datasets, dashboards, lenses (formerly Einstein Analytics / Tableau CRM) |
| `bi_dev_guide_json.pdf` | https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/bi_dev_guide_json.pdf | **Analytics Dashboard JSON Developer Guide** — declarative dashboard schema |
| `bi_dev_guide_ext_data.pdf` | https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/bi_dev_guide_ext_data.pdf | **Analytics External Data API Developer Guide** — uploading external datasets to CRM Analytics |
| `bi_dev_guide_sdk.pdf` | https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/bi_dev_guide_sdk.pdf | **Analytics SDK Developer Guide** — embedded analytics in custom apps |
| `bi_dev_guide_lwc_in_db.pdf` | https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/bi_dev_guide_lwc_in_db.pdf | **Lightning Web Components in CRM Analytics Dashboards** — embedding LWC widgets in dashboards |

## Data Extraction Tooling

| File | Source URL | Description |
|---|---|---|
| `api_asynch.pdf` | https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/api_asynch.pdf | **Bulk API 2.0 and Bulk API Developer Guide** (Spring '26) — asynchronous insert/upsert/query/delete for large data volumes; the workhorse for migration extraction |
| `api_rest.pdf` | https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/api_rest.pdf | **REST API Developer Guide** — synchronous record operations, Composite API, SObject describe |
| `apex_api.pdf` | https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/apex_api.pdf | **SOAP API Developer Guide** — legacy but still common for Enterprise/Partner WSDL extraction |
| `api_tooling.pdf` | https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/api_tooling.pdf | **Tooling API Reference and Developer Guide** — read Apex classes, triggers, Flows programmatically (essential for migration tooling) |
| `api_ui.pdf` | https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/api_ui.pdf | **User Interface API Developer Guide** — record + metadata in one call, useful for parity testing |
| `api_console.pdf` | https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/api_console.pdf | **Salesforce Console Developer Guide** — relevant if migrating Service Console layouts |
| `salesforce_data_loader.pdf` | https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/salesforce_data_loader.pdf | **Data Loader Guide** — desktop GUI + CLI for bulk export/import with mapping files |
| `sfdx_setup.pdf` | https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/sfdx_setup.pdf | **Salesforce CLI Setup Guide** — install `sf` / `sfdx`, authenticate orgs |
| `sfdx_cli_reference.pdf` | https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/sfdx_cli_reference.pdf | **Salesforce CLI Command Reference** — every `sf` command, including `sf data export`, `sf project retrieve` |
| `sfdx_dev.pdf` | https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/sfdx_dev.pdf | **Salesforce DX Developer Guide** — source-driven dev, scratch orgs, source vs. metadata format |
| `salesforce_soql_sosl.pdf` | https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/salesforce_soql_sosl.pdf | **SOQL and SOSL Reference** — query language for extraction; PK chunking patterns |

## Schema Mapping & Metadata Extraction

| File | Source URL | Description |
|---|---|---|
| `api_meta.pdf` | https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/api_meta.pdf | **Metadata API Developer Guide** — the master reference for `package.xml`, retrieving custom objects/fields/Apex/Flows |
| `salesforce_migration_guide.pdf` | https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/salesforce_migration_guide.pdf | **Ant Migration Tool Guide** — older but still useful for understanding metadata bundles |

## Architecture & Large Data Volumes

| File | Source URL | Description |
|---|---|---|
| `salesforce_large_data_volumes_bp.pdf` | https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/salesforce_large_data_volumes_bp.pdf | **Best Practices for Deployments with Large Data Volumes** — selectivity, indexes, skinny tables, PK chunking; the LDV bible |
| `integration_patterns_and_practices.pdf` | https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/integration_patterns_and_practices.pdf | **Integration Patterns and Practices** — remote process invocation, fire-and-forget, data sync; canonical Salesforce patterns |
| `salesforce_security_impl_guide.pdf` | https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/salesforce_security_impl_guide.pdf | **Salesforce Security Implementation Guide** — sharing, OAuth, connected apps, named credentials for migration callouts |

## Change Data Capture, Streaming & Pub/Sub

| File | Source URL | Description |
|---|---|---|
| `salesforce_change_data_capture.pdf` | https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/salesforce_change_data_capture.pdf | **Change Data Capture Developer Guide** — receive create/update/delete/undelete notifications for downstream sync |
| `api_streaming.pdf` | https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/api_streaming.pdf | **Streaming API Developer Guide** — CometD subscribers, PushTopic; precursor to Pub/Sub API |
| `platform_events.pdf` | https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/platform_events.pdf | **Platform Events Developer Guide** — publish events from Apex/Flow, subscribe with Pub/Sub API; foundation for outbound event-driven migration |

## Heroku Connect (Salesforce ↔ Postgres bridge — relevant for parallel-run / dual-write patterns)

| File | Source URL | Description |
|---|---|---|
| `heroku-connect-datasheet.pdf` | https://www.salesforce.com/content/dam/web/en_us/www/documents/datasheets/heroku-connect-datasheet.pdf | **Heroku Connect Datasheet** — bidirectional sync to Postgres; pattern blueprint for shadow data store during migration |
| `heroku-data-sheet.pdf` | https://www.salesforce.com/content/dam/web/en_us/www/documents/datasheets/heroku-data-sheet.pdf | **Salesforce Heroku and AWS Datasheet** — architecture overview for extending Salesforce with custom services |

## Notes

- All PDFs verified as valid PDF format with non-zero page counts.
- Some categories (case studies, third-party migration whitepapers) are linked in the README but not downloaded because they sit behind email gates or are blog posts better consumed online.
- Older Salesforce versions of a few cheatsheets were used where the latest URL 404'd (notably the dashboard filters cheatsheet, which Salesforce stopped versioning after release 202).

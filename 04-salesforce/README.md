---
name: "Salesforce Platform Mastery"
description: "Deep research on Salesforce Apex, LWC, Flow, SOQL, and platform concepts for interview prep"
---

# Salesforce Platform Mastery

A comprehensive collection of resources for Salesforce developer interview preparation, covering Apex, LWC, Flow Builder, SOQL, integration, and more.

---

## 📚 Official Documentation & PDFs

### Core Developer Guides (PDF)
- [Apex Developer Guide v66.0 (Spring '26)](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/salesforce_apex_developer_guide.pdf) — The definitive Apex programming guide
- [Integration Patterns and Practices v66.0](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/integration_patterns_and_practices.pdf) — REST/SOAP/Platform Events integration patterns
- [Experience Cloud Developer Guide v66.0](https://resources.docs.salesforce.com/latest/en-us/sfdc/pdf/communities_dev.pdf) — Community/portal development
- [Salesforce Object Reference](https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/object_reference.pdf) — Standard object and field definitions

### Lightning Web Components
- [LWC Developer Guide](https://developer.salesforce.com/docs/platform/lwc/overview) — Official LWC documentation
- [LWC Component Library](https://developer.salesforce.com/docs/component-library/overview) — Base component references with examples
- [Migrate Aura to LWC Guide](https://developer.salesforce.com/docs/platform/lwc/guide/migrate-map-aura-lwc-components.html) — Migration path from Aura

### Apex & SOQL
- [SOQL Cheat Sheet – Apex Hours](https://www.apexhours.com/soql-cheat-sheet/) — Quick reference for SOQL syntax
- [Apex Code Best Practices – Salesforce Wiki](https://developer.salesforce.com/ja/wiki/apex_code_best_practices) — Official best practices
- [Apex Hours – Apex Code Best Practices](https://www.apexhours.com/apex-code-best-practices/) — 20 best practices with examples

---

## 🧱 Objects & Fields

### Standard vs Custom Objects
- **Standard Objects**: Account, Contact, Opportunity, Lead, Case, User — built-in objects provided by Salesforce
- **Custom Objects**: Built to store data specific to business needs; end with `__c` suffix
- **External Objects**: Allow access to data stored outside Salesforce via OData
- **Big Objects**: Handle massive datasets (billions of records) — requires custom index and async processing

### Field Types Reference
- **Primitive**: Text, Number, Currency, Date, DateTime, Boolean, Phone, Email, URL
- **Complex**: Picklist (single/multi-select), Lookup, Master-Detail, Auto-number
- **System**: Record ID, Created Date, Last Modified Date, Owner ID
- **Formula Fields**: Computed at query time, not stored
- **Roll-up Summary**: Aggregate child records (Count, Sum, Min, Max, Avg)
- **External ID**: Index field for external system integration

### Key Interview Points
- Lookup vs Master-Detail: Master-Detail enforces cascade delete, sharing rules inherited from parent
- Schema builder for visual object design
- Field-level security vs object-level permissions

---

## 🔍 SOQL (Salesforce Object Query Language)

### Core SOQL Concepts
- `SELECT` fields `FROM` object `WHERE` conditions `ORDER BY` field `LIMIT n`
- Relationship queries via `__r` notation: `SELECT Name, Account.Name FROM Contact`
- Aggregate functions: `COUNT()`, `SUM()`, `AVG()`, `MIN()`, `MAX()`, `GROUP BY`, `HAVING`
- `LIMIT` forgovernor limit management
- Date literals: `TODAY`, `THIS_WEEK`, `THIS_MONTH`, `LAST_N_DAYS:n`, `NEXT_N_DAYS:n`

### Relationship Queries
```sql
-- Child-to-parent (lookup)
SELECT Id, Name, Account.Name, Account.Industry FROM Contact

-- Parent-to-child (subquery)
SELECT Id, Name, (SELECT Id, Name FROM Contacts) FROM Account

-- Cross-object filtering
SELECT Id FROM Opportunity WHERE Account.Owner.Title = 'VP'
```

### Aggregate Query Tips
- Use `GROUP BY ROLLUP` or `GROUP BY CUBE` for multi-level aggregation
- Aggregate results don't return `Id` — use `GROUP BY` field or alias
- `COUNT()` with `GROUP BY` returns count per group; `COUNT()` without returns total

### Governor Limits (Critical for Interviews)
- **100 SOQL queries per transaction** (sync), **200** (async)
- **10,000 rows** returned per query
- Use **semi-joins** (`IN`) and **anti-joins** (`NOT IN`) to filter on aggregate data
- **Avoid query inside loops** — move SOQL outside loops and use sets/maps

---

## ⚡ Apex

### Apex Classes & Architecture
- **Class types**: `with sharing` (enforces CRUD/FLS), `without sharing` (bypass), `inheritance` via `extends`
- **Abstract classes** and **interfaces** for polymorphic design
- **Static vs instance methods**: Static methods belong to class, instance methods require object instantiation
- **Collections**: `List` (ordered, indexed), `Set` (unique, unordered), `Map` (key-value pairs)
- **Enums**: Strongly typed constants for finite values

### Apex Triggers
```apex
trigger AccountTrigger on Account (before insert, before update, after insert, after update) {
    if (Trigger.isBefore) {
        if (Trigger.isInsert) AccountTriggerHandler.beforeInsert(Trigger.new);
    }
}
```
- **Before triggers**: Modify records before insert/update to database
- **After triggers**: Use for related record creation/updates, not for modifying current record
- **Trigger context variables**: `Trigger.new`, `Trigger.old`, `Trigger.newMap`, `Trigger.oldMap`, `Trigger.isExecuting`
- **Trigger order**: Multiple triggers on same object fire in alphabetical order by name
- **Bulkification**: Always process collections, never single records in a loop

### DML Operations
- **Insert, Update, Upsert, Delete, Undelete**
- `Database.` methods (e.g., `Database.insert(records, allOrNone)`) for partial success
- `Database.SaveResult` for success/failure handling
- **Governor limits**: 150 DML statements per transaction
- **Best practice**: Use `Map<Id, SObject>` for efficient related record updates

### Async Apex
- **@future methods**: Fire-and-forget, void return, cannot be chained
- **Queueable Apex**: Chainable, supports complex types, job monitoring
- **Batch Apex**: For large datasets, `Database.Stateful` for aggregate state across batches
- **Scheduled Apex**: Cron-based, use `System.schedule()` or cron builder
- **Batch size**: 200 records max per batch; Governor: 50M rows per day

### Key Best Practices
- Use **trigger handlers** to separate logic from trigger definition
- Always check **CRUD/FLS** before DML operations
- Use **`Database.insert` with allOrNone=false`** for partial success in integrations
- Implement **bulkification** patterns — never have queries inside loops
- **Limits class**: `Limits.getQueries()`, `Limits.getDMLStatements()`, `Limits.getLimitHeapSize()`

---

## 🌊 Flow Builder

### Flow Types
- **Screen Flows**: Interactive wizard with user input screens; runs in Lightning runtime
- **Record-Triggered Flows**: Fire on create/update/delete of records; can run before/after save
- **Scheduled Flows**: Run on a cron schedule (daily/weekly/monthly)
- **Platform Event-Triggered Flows**: React to published platform events
- **Autolaunched Flows**: No screens; triggered by another flow, Apex, or process

### Record-Triggered Flow Key Concepts
- **Before Save**: Fast, no duplicate rules; use for simple field updates (fires before DB commit)
- **After Save**: Triggers after DB commit; can reference `$Record` and `$PriorRecord`; respects duplicate rules
- **Triggering element**: The specific event (create, update, delete) and conditions that start the flow
- **Fault path**: Handles errors at each element
- **Pause element**: Suspends flow and waits for platform event or scheduled resume

### Flow Best Practices
- Use **formulas** instead of formulas in decisions (better performance)
- **Assignment** elements for variable updates
- **Decision** elements for branching logic (no code required)
- **Loop** elements to iterate over collections — use `$GlobalConstant.EmptyCollection` to initialize
- **Subflow** to call another flow (reusability)
- **Debug log** in Flow Builder to test before activation

### Flow Governor Limits
- **2,000 flow elements** per flow
- **100 screens** per flow
- **10,000 `$Setup` variable lookups** per flow transaction
- **Flow interviews**: 500 per hour per org (standard), 1,000 (enterprise+)

---

## 🔧 Process Builder (Legacy)

### What You Need to Know
- **Process Builder is in maintenance mode** — Salesforce recommends migrating to Flow
- Processes can: Create records, Update records, Invoke Apex, Post to Chatter, Send emails, Fire platform events
- **Criteria**: Evaluate immediately or scheduled — determines when actions fire
- **Limitations vs Flow**: No loops, limited decision complexity, harder to debug

### Migrating to Flow
- **Decision elements** replace criteria nodes
- **Assignment elements** replace record updates
- **Subflow** replaces processinvocations
- Consider **Auto-Launched Flow** (triggered by Platform Event) for event-driven use cases

---

## ✅ Validation Rules

### Field-Level Validation
- Formula-based rules evaluated on record save
- Can be **active/inactive**, applied to **create/edit/both**
- **Error condition formula**: Returns `true` = error thrown
- **Error message**: Displayed on field or page top
- **Applies to**: All profiles or specific profiles/roles

### Common Patterns
```text
// Prevent close date in the past
CloseDate < TODAY()

// Require high-value opportunities to have next step
Amount > 10000 && ISBLANK(NextStep)

// Prevent stage regression
ISPICKVAL(PRIORVALUE(StageName), "Closed Won") && 
StageName != "Closed Won"
```

### VS Apex Validation
- **Validation Rules**: Config-only, no code, simple formulas, better for admins
- **Apex Trigger validation**: Complex logic, cross-object, bulk operations
- Validation rules fire **before** Apex triggers for before-context

---

## 🌐 REST/SOAP API (Integrations)

### REST API
- Lightweight, JSON-based, `GET/POST/PUT/DELETE` methods
- **Endpoints**: `/services/data/v60.0/sobjects/Account/{id}`
- **OAuth 2.0**: Connected App → Access Token → Authorization header
- **Composite API**: Bundle multiple requests in one call (reduce round trips)
- **Query & search**: `/query?q=SELECT+Id+FROM+Account`

### SOAP API
- XML-based, heavier, full-featured
- **Enterprise/WSDL**: Per-org, includes all custom fields
- **Partner WSDL**: Generic, works across orgs
- **Login**: `login.salesforce.com/services/Soap/u/60.0` → returns sessionId + serverUrl

### Key Integration Patterns
- **Fire-and-forget**: Send data to external system, don't wait for response (Queueable + Future)
- **Request-reply**: Sync call to external API, handle response
- **Publish-subscribe**: Platform Events for event-driven architecture
- **Batch integration**: Bulk API 2.0 for large data volumes

### Security Best Practices
- **Named Credentials**: Store auth info securely, no hardcoded passwords
- **OAuth 2.0** with **JWT Bearer** token flow for server-to-server
- **IP allowlisting** for connected apps
- Respect **API governor limits** (varies by license)

---

## ⚡ Platform Events

### Event-Driven Architecture
- **Publish**: Apex, Flow, or external system via REST/CometD
- **Subscribe**: Triggered Flows, Apex `Event__e` objects, Lightning LWC via `subscribe()`
- **Immediate event delivery** (not guaranteed exactly-once in some subscribers)
- **Event schema**: Custom fields defined at creation, cannot be modified after publishing

### Key Concepts
- **High-volume events**: For massive throughput (millions per day)
- **Event relay**: For external CometD subscribers (Salesforce to external)
- **Channel**: `/event/EventName__e`
- **Replay ID**: For resuming from a point in the event stream

### Platform Events vs REST API
| Platform Events | REST API |
|---|---|
| Async, fire-and-forget | Sync, request-reply |
| Decoupled (producer doesn't wait) | Tightly coupled |
| Great for real-time reactions | Good for immediate data retrieval |
| Subscribers react independently | Caller waits for result |

---

## ⚙️ Custom Settings

### List Custom Settings
- **Organization-wide static data**: Same for all users/profiles
- **Cached** in Salesforce memory — no SOQL needed
- **Access**: `ListSetting__c.getInstance().Field__c`
- Use for: Dropdown values, country codes, static configurations

### Hierarchy Custom Settings
- **User/Profile-specific values**: Personalized by hierarchy
- **Resolution order**: Specific user → Profile → Organization default
- **Access**: `HierarchySetting__c.getInstance().Field__c`
- Use for: Feature flags, user preferences, profile-specific thresholds

### Key Interview Points
- Custom settings **don't count against SOQL limits** (in-memory cache)
- **List size limit**: 5000 rows (standard) / 10M (performance)
- **Hierarchy custom settings** use `SetupOwnerId` (User or Profile ID)
- Can be used in **Formula fields**, **Validation Rules**, **Flow**, and **Apex**

---

## 🧩 Lightning Web Components (LWC)

### Core Concepts
- **Standard Web Components**: Native JS, Shadow DOM, Custom Elements
- **No server-side rendering**: All client-side, connects to Salesforce via data services
- **Two-way data binding** in templates: `@track` for reactive properties
- **Decorators**: `@api` (public property), `@wire` (reactive data), `@track` (private reactive)

### LWC File Structure
```
force-app/main/default/lwc/myComponent/
├── myComponent.html      (template)
├── myComponent.js        (logic)
├── myComponent.css       (styles)
└── myComponent.js-meta.xml (configuration)
```

### Key LWC Features
- **Lightning Data Service (LDS)**: `wire-getrecord`, `ui-record-api` — no Apex needed for basic CRUD
- **Navigation**: `NavigationMixin.Navigate` for page navigation
- **Pub/sub**: `publish-subscribe` pattern for component communication
- **Base components**: `lightning-button`, `lightning-input`, `lightning-datatable`, etc.

### LWC in Flows
```xml
<targets>
    <target>lightning__FlowScreen</target>
</targets>
```
- Add LWC as screen component in Flow Builder
- Use `@api` properties for input/output variables
- Implement `flowStatus` change to handle flow context

---

## 🎭 Aura Components (Legacy)

### Aura vs LWC — Key Differences

| Feature | Aura | LWC |
|---|---|---|
| Framework | Proprietary (client-side) | Standard web (native JS) |
| Data binding | One-way (mostly) | Two-way reactive |
| Performance | Slower initialization | Faster (native browser) |
| Access | `aura:method` | `@api` public methods |
| Lifecycle | `init`, `render`, `afterRender`, `unrender` | `constructor`, `connectedCallback`, `disconnectedCallback` |
| Client-side | Server-side JS | Client-side only |
| **Recommendation** | Legacy/migration | Use LWC for new development |

### Key Aura Concepts
- **Component bundle**: `.cmp` + `.controller.js` + `.helper.js` + `.style`
- **Events**: Application events (all components), Component events (container-child only)
- **Lightning Data Service**: Works in Aura too, but with `force:recordData`
- **Aura:method**: Expose methods to parent components (async, promise-based)

### Why Migrate?
- LWC uses **Shadow DOM** (encapsulated styles)
- LWC is **standards-based** (easier for web developers)
- LWC has **better performance** and smaller bundle sizes
- Salesforce **no longer adds features** to Aura framework

---

## 🌐 Experience Cloud (Community Cloud)

### Overview
- **Experience Cloud** (formerly Community Cloud) — branded portals for customers/partners/employees
- **Templates**: Customer Service, Partner Central, Customer Account Portal, etc.
- **Themes**: Built-in responsive themes or custom LWC

### Key Features
- **Self-service portal**: Customers view cases, knowledge articles, track orders
- **Partner collaboration**: Share leads, opportunities, pipelines
- **Lightning Locker**: Security isolation for custom components
- **Digital Experiences**: New name for "Sites" — public-facing pages

### Development
- **Experience Builder**: Drag-and-drop page builder with components
- **Custom LWC**: Deploy to Experience Cloud with `lightningCommunity__Page` target
- **Guest user access**: Configure guest user profile for public pages
- **Cache management**: `ExperienceBundle` for performance tuning

### Key Interview Points
- Experience Cloud licenses (Customer, Partner, Employee)
- **Sharing sets**: Grant access to records based on account/contact relationship
- **Topic assignment**: Articles, questions, ideas organized by topics
- **Reputation points**: Gamification for community engagement

---

## 📖 Trailhead Modules (Free Learning)

### Apex & SOQL
- [Apex Basics & Database](https://trailhead.salesforce.com/content/learn/modules/apex_database) — SOQL, DML, triggers
- [Apex Triggers](https://trailhead.salesforce.com/content/learn/modules/apex_triggers) — Trigger patterns and bulkification
- [Apex Testing](https://trailhead.salesforce.com/content/learn/modules/apex_testing) — Unit tests, assert, @isTest
- [Asynchronous Apex](https://trailhead.salesforce.com/content/learn/modules/async_apex) — Queueable, Batch, Scheduled

### LWC
- [LWC Basics](https://trailhead.salesforce.com/content/learn/modules/lwc-basics) — First component, properties, events
- [LWC Intermediate](https://trailhead.salesforce.com/content/learn/modules/lwc-intermediate) — Apex integration, adapters
- [Build Flexible Components](https://trailhead.salesforce.com/content/learn/modules/build-flexible-components) — Advanced patterns

### Flow
- [Flow Builder Fundamentals](https://trailhead.salesforce.com/content/learn/modules/flow-builder-fundamentals) — Screen flows
- [Record-Triggered Flow Fundamentals](https://trailhead.salesforce.com/content/learn/modules/record-triggered-autolaunch) — Automation triggers
- [Advanced Flow Tricks](https://trailhead.salesforce.com/content/learn/modules/advanced-flow) — Loops, decision matrix

### Integration & Platform Events
- [Integrations Basics](https://trailhead.salesforce.com/content/learn/modules/api-basics) — REST, authentication
- [Platform Events Basics](https://trailhead.salesforce.com/content/learn/modules/platform-events-basics) — Publish/subscribe patterns

### Experience Cloud
- [Build Your First Community](https://trailhead.salesforce.com/content/learn/modules/community-cloud-basics) — Setup and configuration
- [Collaborate with Partners](https://trailhead.salesforce.com/content/learn/projects/communities_share_crm_data) — Partner portal

---

## 🎯 Interview Questions & Practice

### Apex & SOQL
- [Salesforce Developer Interview Questions – Apex Hours](https://www.apexhours.com/salesforce-developer-interview-questions/) — Top 2025 questions with answers
- [50 Salesforce Developer Interview Questions – Trailhead Titans](https://trailheadtitans.com/%F0%9F%9A%80-top-50-salesforce-developer-interview-questions-2025-updated/) — Covers Admin, Apex, LWC, SOQL, Triggers, Flows, Integration
- [Salesforce Interview Questions (Medium)](https://krel-svyatoslav.medium.com/salesforce-developer-interview-questions-in-2023-2024-aff6c396b0ca) — Scenario-based questions

### LWC
- [LWC Interview Questions – Salesforce Geek](https://salesforcegeek.in/lwc-interview-questions-and-answers/) — Detailed answers
- [61 LWC Interview Questions – CRS Info Solutions](https://crsinfosolutions.com/61-lwc-lightning-web-component-interview-questions/) — Scenario-based
- [Top 30 LWC Interview Questions 2025 – S2 Labs](https://s2-labs.com/blog/lwc-interview-questions/) — With code examples
- [LWC Senior Mock Interview – Learn Frenzy](https://learnfrenzy.com/blogs/mock-interview-lwc--apex-senior-level--real-questions-answers--coding-scenarios-for-salesforce-developers) — Real coding scenarios

### Flow
- [Salesforce Flow Interview Questions – The Salesforce Monk](https://thesalesforcemonk.com/top-salesforce-flow-interview-questions-answers/) — Comprehensive Q&A

### Aura vs LWC
- [Aura and LWC Interview Questions – Medium](https://medium.com/@aleksej.gudkov/aura-and-lwc-interview-questions-df6e60eb965d) — Key differences and scenarios

---

## 📝 Key Concepts Cheat Sheet

### Governor Limits (Per Transaction)
| Resource | Synchronous | Async |
|---|---|---|
| SOQL Queries | 100 | 200 |
| DML Statements | 150 | 150 |
| CPU Time | 10 sec | 60 sec |
| Heap Size | 6 MB | 12 MB |
| Callouts | 100 | 100 |
| Batch Size | 200 | 200 |

### Trigger Context Variables
- `Trigger.isBefore` / `Trigger.isAfter`
- `Trigger.isInsert` / `Trigger.isUpdate` / `Trigger.isDelete` / `Trigger.isUndelete`
- `Trigger.new` / `Trigger.old` — Maps for `isUpdate/delete`
- `Trigger.newMap` / `Trigger.oldMap` — Only available in `after` triggers

### LWC Lifecycle Hooks
1. `constructor()` — Initialize, set defaults
2. `connectedCallback()` — When added to DOM
3. `render()` — (Aura only)
4. `renderedCallback()` — After render (use sparingly in LWC)
5. `disconnectedCallback()` — When removed from DOM

### SOQL Date Literals
- `TODAY`, `TOMORROW`, `YESTERDAY`
- `THIS_WEEK`, `THIS_MONTH`, `THIS_QUARTER`, `THIS_YEAR`
- `LAST_WEEK`, `LAST_90_DAYS`, `NEXT_N_DAYS:30`
- `LAST_N_WEEKS:2`, `NEXT_N_MONTHS:3`
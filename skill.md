# Dynatrace Log Source Audit Skill

Audit a Dynatrace tenant's log collection. Produces two distinct outputs:

**a) `se-logs-summary-internal.md`** — an offline inventory document for internal/analyst use: all technologies sending logs, all dashboards, which dashboards use log data, and coverage gaps/opportunities.

**b) `logs-inventory-notebook.json`** — customer-facing Dynatrace Notebook. Shows what the customer can already see in Dynatrace using a mix of narrative markdown and live DQL sections. No gaps, no missing coverage — a positive showcase of what is working.

## Trigger

Use when the user invokes `/dt-log-source-audit` or asks to audit log sources, find what logs are being collected, or produce a log coverage summary or notebook.

## Arguments

- `--tenant URL` — Dynatrace tenant base URL (e.g. `https://abc12345.apps.dynatrace.com`)
- `--token TOKEN` — Dynatrace API token
- `--days N` — lookback window for log source query (default: 7)

---

## Required Token Permissions

All operations in this skill run through either the Dynatrace MCP server or `dtctl`. Both tools read credentials from `DT_ENVIRONMENT` and `DT_PLATFORM_TOKEN` — the same environment variables resolved in Step 0. There is no separate token for each tool.

The following scopes were used in the last confirmed successful run (some marked as exploratory may not be exercised by every tenant):

| Scope | Why it's needed | Step |
|---|---|---|
| `storage:logs:read` | DQL log queries (`fetch logs`) | Steps 1 & 2 |
| `storage:events:read` | DQL problem/event queries (`fetch dt.davis.problems`, `fetch dt.davis.events`) | Step 5.2 |
| `storage:entities:read` | DQL entity queries (`fetch dt.entity.service`) for service name resolution | Step 1 Path D |
| `storage:smartscape:read` | Smartscape entity reads (used by some MCP entity tools) | Step 1 Path D |
| `storage:bucket-definitions:read` | Grail bucket list with retention periods | Step 6.2 |
| `storage:buckets:read` | Bucket read access (required alongside `bucket-definitions:read` in some tenants) | Step 6.2 |
| `storage:system:read` | System-level storage reads (required by some DQL execution paths) | Steps 1–6 |
| `storage:files:read` | File reads from Grail storage | Steps 1–6 |
| `document:documents:read` | List dashboards and read their tile content | Steps 3 & 4 |
| `settings:objects:read` | Anomaly detectors and OpenPipeline pipeline configs | Steps 5.1 & 6.1 |
| `openpipeline:configurations:read` | Full pipeline config including routing rules and parsing stages | Step 6.1 |
| `extensions:definitions:read` | Read extension definitions (used for extension classification and metadata) | Step 2 |
| `extensions:configurations:read` | Read extension configurations (used for active extension inventory) | Step 2 |
| `mcp-gateway:servers:invoke` | Invoke Dynatrace MCP server tools (required if using MCP execution path) | All MCP steps |
| `mcp-gateway:servers:read` | List available MCP servers | All MCP steps |

All scopes are IAM scopes set via policy statements in **Access Management → Policies**, then assigned to the token. `dtctl` handles classic-domain vs. platform-domain routing automatically — you do not need to derive or manage `{CLASSIC_ENV}` URLs manually.

---

## Data sourcing — critical rule

**All audit data must come from live API calls and DQL queries in Steps 1–7. Never use existing files as data sources.**

- `se-logs-summary-internal.md` and `logs-inventory-notebook.json` are **outputs** — if they exist in the working directory from a prior run, they will be overwritten. Do not read them.
- Do not read `.md` or `.json` files from adjacent directories (sibling tenant directories, archive directories, example directories). Every tenant has different data — output from a prior run on any other tenant will contaminate the results.
- Do not use memory of prior audit runs as a substitute for calling the API. Always query the target tenant fresh.

The only files this skill reads are its own `skill.md` and `references/` files.

---

## Instructions

### Step 0 — Resolve credentials

Resolve the tenant URL in this priority order:

1. `--tenant` / `--token` command-line arguments
2. Environment variables `DT_ENVIRONMENT` and `DT_PLATFORM_TOKEN`
3. Active dtctl context — run `dtctl ctx current` to get the context name, then `dtctl ctx describe <name>` to read the environment URL from it
4. Ask the user to provide the tenant URL

Strip any trailing slash from the tenant URL before use.

If the tenant URL was resolved from the active dtctl context (option 3), the context check below is automatically satisfied — no further verification needed. If resolved from another source, verify the dtctl context matches.

**Verify that `dtctl ctx` shows the correct tenant before running any commands.** `dtctl` maintains its own context store independently of `DT_ENVIRONMENT` — the stored context takes precedence over env vars. If the wrong context is active, every `dtctl` command silently queries the wrong tenant while MCP/DQL tools use the correct credentials, producing mixed output with no error or warning.

**Recommended setup:** Place a `.dtctl.yaml` in each tenant's working directory specifying the context for that tenant. `dtctl` searches for this file upward from the current directory on every invocation, so the correct context is selected automatically with no global state changes.

Run this check after resolving credentials:

```bash
dtctl ctx
```

If the `CURRENT` row URL matches the target tenant, proceed. If not, the working directory config is missing or incorrect — ask the user to fix it before continuing. Do not attempt to switch the global context or proceed with mismatched credentials.

---

### Step 1 — Query log sources

#### Step 1.0 — Enumerate ingest sources

`dt.openpipeline.source` identifies the specific API endpoint or agent that ingested each record into OpenPipeline. It is reliably populated in practice and is the primary discriminator between ingestion mechanisms. Start here — the distinct values observed in this tenant tell you exactly which paths exist and drive the per-path detail queries below.

```dql
fetch logs, from:now() - Nd
| summarize count(), by: {dt.openpipeline.source, dt.da.source}
| sort `count()` desc
```

Each unique `dt.openpipeline.source` value represents one ingestion mechanism. Map the observed values to the path categories below, then run the corresponding detail query for each. Skip any path whose value is absent from this result.

> **Note on supplemental fields:** `dt.openpipeline.source_type` and `dt.ingest.format` exist in the semantic dictionary and may appear in some records — include them in summarize output when querying a specific path, but do not use them as primary filters since they are sparsely populated in practice.

---

**Path A — OneAgent file-tailed logs**

OneAgent reads log files directly from the host filesystem and forwards them. These records have a file-path `log.source` and no `dt.da.source`. The `dt.openpipeline.source` value for this path will reflect a OneAgent identifier.

```dql
fetch logs, from:now() - Nd
| filter dt.openpipeline.source == "<value from Step 1.0>"
| summarize count(), by: {log.source, dt.process_group.detected_name, dt.ingest.format, dt.smartscape_source.type, dt.source_entity, dt.source_entity_type}
| sort `count()` desc
| limit 200
```

---

**Path B — Cloud-to-cloud forwarded logs**

Dynatrace data acquisition integrations pull or receive log streams directly from cloud APIs (AWS CloudWatch/Firehose/S3, Azure Event Hub) without OneAgent involvement. The `dt.openpipeline.source` values for these integrations are not well-documented; use `dt.da.source` as the reliable primary filter. Include `dt.openpipeline.source` in the summarize to record what values appear in this tenant.

```dql
fetch logs, from:now() - Nd
| filter isNotNull(dt.da.source)
| summarize
    count(),
    by: {
        dt.da.source,
        dt.openpipeline.source,
        log.source,
        `dt.da.aws.log_group`,
        `dt.da.aws.log_stream`,
        `dt.da.azure.event_hub_namespace.id`,
        `dt.da.azure.event_hub.location`,
        dt.smartscape_source.type,
        dt.source_entity,
        dt.source_entity_type
    }
| sort `count()` desc
| limit 200
```

The `dt.da.*` fields give the actual cloud resource (CloudWatch log group, Event Hub namespace, S3 bucket). Use these as the primary technology identifier; `log.source` provides supplemental context.

---

**Path C — Extension-generated logs**

Written directly into Grail by a Dynatrace extension. The `dt.openpipeline.source` values for extensions are not well-documented; use `dt.extension.name` as the reliable primary filter. Include `dt.openpipeline.source` in the summarize to record what values appear in this tenant.

```dql
fetch logs, from:now() - Nd
| filter isNotNull(dt.extension.name)
| summarize count(), by: {dt.extension.name, dt.openpipeline.source}
| sort `count()` desc
```

Extension-generated logs already have a managed ingestion and visualization path — the extension provides dashboards and metrics as a unit. Not coverage gaps.

---

**Path D — APM-correlated check** (cross-cutting enrichment of Path A)

Run this against Path A's `dt.openpipeline.source` value to identify which OneAgent file-tailed sources are linked to a distributed trace or monitored service. Results inform classification, not a separate output section.

```dql
fetch logs, from:now() - Nd
| filter dt.openpipeline.source == "<Path A value>"
| summarize
    total = count(),
    has_service = countIf(isNotNull(dt.entity.service)),
    has_trace   = countIf(isNotNull(trace_id)),
    service_id  = takeFirst(dt.entity.service),
    by: {log.source, dt.process_group.detected_name}
| filter (has_service + has_trace) > 0
| sort total desc
| limit 200
```

A log source is **APM-correlated** if `has_service > 0` OR `has_trace > 0`. `dt.process_group.id` alone is NOT sufficient — it is populated for nearly every file-tailed source and only indicates OneAgent discovered the process on the host. Service and trace linkage require active APM instrumentation. Exclude APM-correlated sources from Coverage Gaps.

The `service_id` column (from `takeFirst(dt.entity.service)`) gives the Dynatrace service entity ID (format: `SERVICE-XXXXXXXXXXXX`) for sources where `has_service > 0`.

**Resolve and verify service names — three-step protocol.** The `service_id` from `takeFirst(dt.entity.service)` is the entity ID at log ingestion time. If the entity was re-created since then, the ID in the log record is stale and the entity store will return nothing for it. Always resolve through the entity store, not from the log record ID alone.

**Step 1 — ID lookup (always use `from:now()-30d`):**

```dql
fetch dt.entity.service, from:now()-30d
| filter in(id, {"SERVICE-XXXX", "SERVICE-YYYY", ...})
| fields id, entity.name
```

Use `from:now()-30d` — not the default 7d or 24h. Inactive entities fall out of the short window but are still valid link targets. If all IDs resolve, you're done — use these names and IDs.

**Step 2 — Name-based fallback (when any ID returns no result):** Search by process group name fragment with the same 30d window:

```dql
fetch dt.entity.service, from:now()-30d
| filter matchesPhrase(entity.name, "{process group name fragment}")
| fields id, entity.name
```

Use the ID returned here — this is the current entity ID. The log record's ID is stale; discard it.

**Step 3 — Last resort (name search also returns nothing):** The service may have been deleted or renamed beyond recognition. Still include the row — use the stale `service_id` from the log record for the link URL (the Dynatrace UI may still resolve old entity IDs via redirect), and derive a best-effort service name from the process group name. Mark it with a note: `(entity unverified)`.

**Never silently omit a row** because entity verification failed. An unverified link is visible to the customer and can be investigated; a missing row is an invisible gap that understates the APM correlation story.

Store the complete set of Path D rows as: `log.source`, `dt.process_group.detected_name`, `total` (correlated volume), `service_id` (verified), `service_name` (resolved). Section 3 of the notebook and the APM section of `se-logs-summary-internal.md` both draw from this set.

For sources where `has_service = 0` but `has_trace > 0`, no service entity ID is available. Link to the Logs app filtered by the specific `log.source` value instead:

```
{TENANT}/ui/apps/dynatrace.logs/#{URL-encoded JSON: {"version":2,"analysisMode":"logs","showDqlEditor":false,"filterFieldQuery":"log.source = \"{LOG_SOURCE}\""}}
```

---

**Path E — OTLP-ingested logs**

OTel-instrumented applications push logs to Dynatrace's OTLP endpoint. These have their own `dt.openpipeline.source` value and carry OTel semantic attributes (`service.name`, `otel.scope.name`). If the Step 1.0 result contains no OTLP-related source value, this tenant has no OTLP log ingestion — skip this path.

```dql
fetch logs, from:now() - Nd
| filter dt.openpipeline.source == "<value from Step 1.0>"
| summarize
    total = count(),
    has_trace = countIf(isNotNull(trace_id)),
    by: {`service.name`, `otel.scope.name`, `telemetry.sdk.name`, dt.ingest.format}
| sort total desc
```

OTLP logs carry `service.name` and frequently `trace_id`/`span_id` — treat them as APM-correlated. Excluded from Coverage Gaps.

---

**Path F — Generic Log Ingest API**

Logs pushed to `/api/v2/logs/ingest` by shippers like Fluent Bit, Logstash, or Vector. These have their own `dt.openpipeline.source` value (reflecting the ingest API endpoint). If not present in Step 1.0, this tenant has no direct-API log ingestion — skip this path. Note that well-configured shippers often DO set `log.source`, so their records may appear in Path A instead.

```dql
fetch logs, from:now() - Nd
| filter dt.openpipeline.source == "<value from Step 1.0>"
| summarize
    count(),
    by: {log.source, dt.ingest.origin, dt.ingest.format, dt.process_group.detected_name}
| sort `count()` desc
| limit 100
```

---

**Supplemental — Ingest warnings**

If any path returns records with `dt.ingest.warnings` populated, surface them in the output. These indicate truncation, processing rule failures, or attribute limit violations during ingestion.

```dql
fetch logs, from:now() - Nd
| filter isNotNull(dt.ingest.warnings)
| summarize count(), by: {dt.ingest.warnings, dt.openpipeline.source}
| sort `count()` desc
| limit 20
```

If this returns nothing, skip it.

---

If any query is truncated by a scan limit warning, note it in the output.

---

### Step 2 — Classify technologies

#### Universal supplemental fields

Three fields carry entity-type information independently of ingestion path. **Always include them in every summarize query** and **check them at every classification step** before falling back to "Unclassified":

| Field | What it contains | When it helps |
|---|---|---|
| `dt.smartscape_source.type` | Dynatrace entity type of the source resource (e.g. `AZURE_MICROSOFT_INSIGHTS_COMPONENTS`, `AZURE_MICROSOFT_WEB_SITES`) | When `log.source` is null or generic |
| `dt.source_entity` | Entity ID of the monitored source entity (e.g. `SERVICE-XXXX`, `HOST-XXXX`) | Cross-reference against the entity model to resolve technology |
| `dt.source_entity_type` | Entity type string of the source entity | Use as a classification signal directly |

**Run this discovery query early:**

```dql
fetch logs, from:now() - Nd
| summarize count(), by: {dt.smartscape_source.type, dt.source_entity_type, dt.openpipeline.source}
| sort `count()` desc
| limit 50
```

---

#### Path-specific classification

Apply in order:

**1. OTLP sources (Path E)** — use `service.name` directly as the technology name.

**2. Extension sources (Path C)** — use `dt.extension.name` to identify the technology. `dt.extension.name` is not guaranteed to be populated on all extension-generated records — `dt.openpipeline.source` (format: `extension:<extension-id>`) is the reliable field. Derive a helper field:
```dql
| fieldsAdd _ext = if(isNotNull(dt.extension.name), dt.extension.name, else: if(contains(dt.openpipeline.source, "extension:"), replaceString(dt.openpipeline.source, "extension:", ""), else: null))
```
Use `_ext` in all extension classification conditions. For filterExpr, use `dt.openpipeline.source == \"extension:<id>\"`.

**3. Cloud-to-cloud sources (Path B)** — use the `dt.da.*` fields as primary identifiers, in this priority:
- `dt.da.aws.log_group` → CloudWatch log group name
- `dt.da.azure.event_hub_namespace.id` + `log.source` → Event Hub namespace + log type label
- `dt.da.aws.s3.bucket.name` → S3 bucket name conventions
- `dt.smartscape_source.type` (universal field) → when `log.source` is null. Known Azure mappings: `AZURE_MICROSOFT_INSIGHTS_COMPONENTS` → Azure Application Insights; `AZURE_MICROSOFT_WEB_SITES` → Azure Web Sites.
- `dt.da.source` alone → cloud platform and integration type

  The residual (where type is null or unrecognized) becomes the true catch-all and its filterExpr must use `isNull(log.source)` explicitly.

**4. Generic API ingest sources (Path F)** — use `log.source` if set, then `dt.ingest.origin`, then `dt.process_group.detected_name`, then `dt.source_entity_type`. If none yield a confident match, mark as `(Unclassified — API ingest)`.

**5. File-tailed sources (Path A)** — classify in order:
  - **Universal entity fields first**: `dt.smartscape_source.type`, `dt.source_entity_type`, `dt.source_entity`
  - **Named non-path sources**: descriptive `log.source` labels (e.g. `Journald`, `Windows Security Log`)
  - **Process group context**: `dt.process_group.detected_name` confirms the technology
  - **File path parsing**: extract signals from directory names and filenames:
    - Well-known OS paths: `/var/log/audit/`, `/var/log/secure`, `/var/log/messages`, `C:\Windows\`, `C:\inetpub\`
    - Application directories: `oracle`, `weblogic`, `mssql`, `iis`, `apache`, `tomcat`, `mysql`, `postgres`
    - Product-specific filenames: look up unfamiliar filenames against the process group name to identify the product (e.g. `ERRORLOG` under an `MSSQL*` directory identifies the database engine by its known log file convention)

**6. Normalization** — strip rotating-file suffixes before grouping: trailing digits, `#` placeholders, and date stamps (`YYYY-MM-DD`, `_N_N`).

**7. Unclassified** — list unresolved sources with their raw attribute values so a human can review them. Do not guess.

---

### Step 3 — List all dashboards

```bash
dtctl get documents --type dashboard -A -o json
```

The `-A` flag returns a structured JSON envelope. Collect each dashboard's `id` and `name` from the results.

- **Standard**: ID starts with `dynatrace.` or `com-dynatrace-`
- **Custom**: ID is a full UUID (format: `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`, 36 characters including dashes)

Dashboard link format: `{TENANT}/ui/apps/dynatrace.dashboards/dashboard/{ID}`

**Always store and use the complete `id` value verbatim.** Never truncate — a partial UUID produces a broken link.

`dtctl` handles pagination automatically via `--chunk-size` (default 500).

---

### Step 4 — Fetch custom dashboard content

For each UUID-based dashboard:

```bash
dtctl get dashboard {ID} -A -o json
```

This returns the full dashboard including `result.content.tiles`. A dashboard **uses logs** if any tile's `query` field contains `fetch logs`.

**Note:** `dtctl describe document` returns only metadata. Use `dtctl get dashboard` for tile content.

If `dtctl get dashboard` returns 403 for a specific dashboard, skip it silently.

---

### Step 5 — Query anomaly detectors and active problems

#### Step 5.1 — List all Davis anomaly detectors

**Prerequisite:** Complete Step 6 (OpenPipeline data) before running the tier-2 classification. The metric extraction lookup table from Step 6.3 is required. Steps are numbered by topic, not strict execution order — collect OpenPipeline data first, then return here.

```bash
dtctl get anomaly-detectors -A -o json
```

Required scope: `settings:objects:read`. Record the `objectId` for each detector — it is the join key used in Step 5.2 to link a detector to its currently active events via `dt.settings.object_id`.

For each detector, record: `objectId`, name, analyzer type (Static / Adaptive / Seasonal / Record), monitored entity, and the metric key (found in `value.analyzer.input[key="query.expression"].value` or equivalent).

Classify each detector into one of four tiers (first match wins):

1. **Log-direct** — detector DQL contains `fetch logs`
2. **Log-derived metric** — metric key matches an extension namespace OR appears in the Step 6.3 extraction table
3. **Log-adjacent** — fires on an entity that has active log collection from Step 1
4. **No log connection** — omit from notebook, include in `se-logs-summary-internal.md` only

→ See `references/anomaly-detectors.md` for the full tier definitions, cross-reference method, and detector deep-link format.

#### Step 5.2 — Query recent problems

Load the `dt-obs-problems` plugin skill before this step.

**Primary (MCP):** Use the `query-problems` MCP tool with `status: "ALL"` and a history window matching the audit lookback period (`Nd`). Use `get-problem-by-id` for additional detail on affected entities.

**Fallback (DQL):**

```dql
fetch dt.davis.problems, from:now()-Nd
| fields display_id, event.name, event.status, event.start, event.end, affected_entity_ids
| sort event.start desc
| limit 50
```

`display_id` is the human-readable problem ID (format: `P-XXXXX`). The direct link uses `event.id` (the Grail internal ID), not `display_id`: `{TENANT}/ui/apps/dynatrace.davis.problems/problem/{event.id}?from=now%28%29-7d&to=now%28%29` — note `/problem/` singular and `event.id` in the path, with `display_id` as the link text.

To find which specific detectors fired, query `dt.davis.events` — it carries `dt.settings.object_id` while `dt.davis.problems` does not:

```dql
fetch dt.davis.events, from:now()-Nd
| filter dt.settings.schema_id == "builtin:davis.anomaly-detectors"
| fields event.name, event.start, event.status, dt.settings.object_id
| sort event.start desc
```

For `se-logs-summary-internal.md`: record the problem title, status, start/end, and affected entity IDs. Note which log sources exist on those entities. Include a deep-link: `{TENANT}/ui/apps/dynatrace.davis.problems/problem/{event.id}?from=now%28%29-7d&to=now%28%29` (use `display_id` as the link text).

---

### Step 6 — OpenPipeline data

Collect all pipeline configuration and volume data now, before writing either output document.

→ See `references/openpipeline.md` for full sub-steps (6.1–6.6), schema overview, and phase/processor type reference.

**Summary of sub-steps:**
- **6.1** — `dtctl get settings --schema builtin:openpipeline.logs.pipelines -A -o json` → pipeline configs, processor summaries, bucket assignments
- **6.2** — `dtctl get buckets -A -o json` → bucket retention and billing model
- **6.3** — Extract metric extraction keys → build metric key → pipeline ID lookup table (used in Step 5.1)
- **6.4** — DQL: volume per pipeline (last 7d)
- **6.5** — DQL: ingest sources per pipeline (last 7d)
- **6.6** — Build explore links per pipeline (version 2 deeplink format)

---

### Step 7 — Cross-reference

Produce:
1. Technologies → matching dashboards (name, standard/custom, primary data source, uses logs Y/N)
2. OTLP-ingested services (Path E) — list by `service.name`; note trace correlation where present; not a gap
3. APM-correlated file-tailed sources (Path D) — already visible in trace/service context; not a gap
4. Generic API-ingest residual (Path F) — list by host/process group; flag for human review if non-empty
5. Technologies with logs but no dashboard AND not in categories 2–4 above (true coverage gaps)
6. Dashboards with no matching log source (metric-only or not-yet-onboarded)

---

## Output A — `se-logs-summary-internal.md` (offline inventory)

Write a markdown file named `se-logs-summary-internal.md` in the current directory.

Structure:

```
> **INTERNAL USE ONLY** — This document is intended for Dynatrace SE and pre-sales use. It contains gap analysis, coverage opportunities, and internal notes that are not appropriate for direct customer distribution.

# {Tenant} — Dynatrace Log Source Audit
*Generated: YYYY-MM-DD HH:MM UTC · N-day lookback*

(scan limit note if applicable)

Opening note: explain all five ingestion/visibility contexts:
- File-tailed / cloud-forwarded (log.source populated)
- Extension-generated (dt.extension.name, no log.source)
- OTLP-ingested (service.name / otel.scope.name, no log.source)
- Generic Log Ingest API residual (no origin marker — process of elimination)
- APM-correlated (cross-cutting: file-tailed or OTLP sources with trace_id or dt.entity.service)
All are in Grail and queryable with DQL.

## Extension-Generated Logs
Table: Extension name | Technology | Log volume (Nd) | Linked dashboards
Note: for these, ingestion AND visualization are managed by the extension.

## OTLP-Ingested Logs
Table: service.name | otel.scope.name | telemetry.sdk.name | Log volume (Nd) | Trace-correlated records
Note: these logs are inherently service-connected. If the tenant has no OTLP log ingestion,
omit this section.

## OneAgent File-Tailed Log Sources
One section per technology. Table of log.source values and N-day counts.

## Cloud-to-Cloud Forwarded Log Sources
One section per technology. Table columns: dt.da.source | Cloud resource (log group / Event Hub) | log.source label | N-day count.
Organized by cloud platform (AWS / Azure / GCP). Use dt.da.* fields as primary identifiers.

## Generic Log Ingest API Sources
Table: log.source (if set) | dt.ingest.origin | dt.openpipeline.source | Process group | Record count.
These are logs with no log.source, no dt.extension.name, no dt.da.source, and no OTel attributes — the residual after all other paths are excluded. If empty, omit this section.

## Summary
Bullet list of all technology categories found across all ingestion paths.

---

## OpenPipeline Configuration

Built from Step 6 data. One row per pipeline — pipeline-centric, not source-centric.

Table columns: Pipeline ID | Display Name | Type (Built-in / Ready-made / Custom) | Ingest Sources | Volume (7d) | Bucket(s)

Include the `logs:default` pipeline manually (it never appears in the Settings API). For pipelines with zero volume, note them as configured but receiving no traffic in the audit window.

After the table:
- Bucket retention and billing model for each distinct Grail log bucket (from Step 6.2)
- If any pipeline has metric extraction processors (Step 6.3): list the metric keys extracted and note that anomaly detectors monitoring those metrics are effectively alerting on log-derived data

---

## Anomaly Detector Classification

Built from Step 5.1 data, cross-referenced against Step 6.3 (metric extraction keys) and the log source inventory from Steps 1–2. One table per tier — omit a tier if empty.

Columns: Detector name | Metric / Query | Source of log connection | `objectId` (for reference)

---

## Dashboard Coverage Cross-Reference

Brief intro paragraph: explain that "Uses Logs" means the dashboard contains
a `fetch logs` DQL query. Dynatrace Grail stores logs, metrics, entities, spans,
and security events as separate stores — a dashboard can cover a technology
via metrics without ever touching its logs.

### Extension-Managed Technologies
For technologies where dt.extension.name is set: note that the extension provides
both log ingestion and dashboards as a unit. List extension → dashboard mapping.

### OTLP-Ingested Services
List services found in Path D. These are already visible in the APM/trace context
via service.name and trace correlation. No dedicated log dashboard required.
Table columns: Service name | SDK | Trace-correlated records | Dashboard (if any)

### Technologies WITH Dashboards (file-tailed sources)
One sub-section per technology.
Table columns: Dashboard (linked), Standard or Custom, Primary data source, Uses Logs

### APM-Correlated Log Sources (file-tailed)
File-tailed sources where has_service > 0 or has_trace > 0. Already accessible in the
APM/trace context. Do not require a dedicated log dashboard.
Table columns: Technology | Log source | Records linked to trace | Records linked to service
Note: sources listed here should NOT also appear in Coverage Gaps.

### Technologies with NO Dashboard (Coverage Gaps)
Only file-tailed technologies with no dashboard, not APM-correlated, not OTLP-based,
and not extension-managed. Frame each row as a capability opportunity.

### Dashboards for Technologies NOT in Log Sources
Grouped by category. Note these may be metric-only or not yet onboarded to log shipping.
```

---

## Output B — `logs-inventory-notebook.json` (customer-facing)

**Before writing this file, load the `dt-app-notebooks` plugin skill.** It contains the authoritative notebook JSON schema, DQL validation steps, and the `dtctl apply` deployment workflow. Follow its create/update workflow (mandatory 7-step order) alongside the section content instructions below.

The audience is a **prospective customer who has just run a POC with Dynatrace**. This is a showcase of what is working. **Do not mention gaps, missing dashboards, or coverage opportunities.** Those belong in the offline document.

**Construct this file entirely from the JSON templates and audit data collected in the steps above.** Do not read from any existing files in the working directory or adjacent directories — this includes `archive/`, `examples/`, prior-run `logs-inventory-notebook.json` files, and prior-run `se-logs-summary-internal.md` files from other tenants. All entity IDs, detector names, volume figures, and pipeline configs must come from live API calls on the target tenant.

### Deployment

There are two deployment paths. Use whichever the situation allows:

**Path 1 — `dtctl apply` (preferred, requires `document:documents:write` token scope)**

`dtctl apply` expects the notebook wrapped in an outer envelope:

```json
{
  "name": "Log Collection Inventory — <Tenant Name>",
  "type": "notebook",
  "content": {
    "version": "7",
    "defaultTimeframe": {"from": "now()-7d", "to": "now()"},
    "defaultSegments": [],
    "sections": [ ...sections... ]
  }
}
```

```bash
dtctl apply -f logs-inventory-notebook.json -o yaml
```

`dtctl apply` validates every DQL query against the tenant before deploying and outputs the notebook URL on success. Use `--dry-run` to validate without persisting.

**Path 2 — UI import (fallback, when `document:documents:write` scope is unavailable)**

The Dynatrace UI import expects the **bare content object** — no outer `name`/`type`/`content` wrapper:

```json
{
  "version": "7",
  "defaultTimeframe": {"from": "now()-7d", "to": "now()"},
  "defaultSegments": [],
  "sections": [ ...sections... ]
}
```

Import via **Notebooks → Import** in the Dynatrace UI. The notebook name is set interactively during import.

**If the token has `document:documents:write`, use Path 1. If not, write the bare format and tell the user to import via the UI.**

### JSON structure

Section IDs can be sequential strings (`"1"`, `"2"`, …) or UUIDs — both are accepted.

There are two section types:

**Markdown section:**
```json
{
  "id": "1",
  "type": "markdown",
  "markdown": "<markdown string>"
}
```

**DQL section:**
```json
{
  "id": "2",
  "type": "dql",
  "title": "Section title",
  "showTitle": true,
  "showInput": false,
  "visualization": "table",
  "state": {
    "input": {
      "value": "<dql query>"
    },
    "visualizationSettings": {
      "autoSelectVisualization": true,
      "chartSettings": {}
    },
    "querySettings": {
      "maxResultRecords": 1000,
      "defaultScanLimitGbytes": 500,
      "maxResultMegaBytes": 1,
      "defaultSamplingRatio": 10,
      "enableSampling": false
    }
  }
}
```

### Section templates

The notebook has 7 sections:

| # | Type | Content |
|---|---|---|
| 1 | markdown | Log Intelligence intro + Log Usage Dashboard link |
| 2 | dql | Technology table (live) — technology, ingestPath, total, viewLink |
| 3 | markdown | APM Correlation — service-correlated log sources |
| 4 | markdown | Log-Powered Dashboards |
| 5 | markdown | Anomaly Detection — tiers 1/2/3 + Active Problems callout |
| 6 | dql | Recent Davis Problems from Log Detectors (live) |
| 7 | markdown | OpenPipeline Configuration — table + pipeline details |

→ See `references/notebook-sections.md` for full templates for each section.

→ See `references/dql-patterns.md` for the complete Section 2 technology table DQL (query structure, filterExpr patterns, null semantics, deeplink format, `visualizationSettings`) and the Section 6 problems DQL (expand+lookup join, problem URL format, `visualizationSettings`).

---

## Notes

### Tooling summary

All Dynatrace interaction in this skill uses two tools from the [dynatrace-for-ai](https://github.com/Dynatrace/dynatrace-for-ai/) ecosystem, both reading credentials from `DT_ENVIRONMENT` and `DT_PLATFORM_TOKEN`:

| Operation type | Primary | Fallback |
|---|---|---|
| DQL queries (logs, entities, events) | MCP `execute-dql` | `dtctl exec query "..." -A -o json` |
| Active problems | MCP `query-problems` / `get-problem-by-id` | `dtctl exec query "fetch dt.davis.problems..."` |
| Entity name/ID lookup | MCP `get-entity-name` / `get-entity-id` | DQL via `execute-dql` |
| Dashboard listing | `dtctl get documents --type dashboard -A -o json` | — |
| Dashboard content | `dtctl get dashboard {ID} -A -o json` | — |
| Anomaly detectors | `dtctl get anomaly-detectors -A -o json` | — |
| Pipeline configs | `dtctl get settings --schema builtin:openpipeline.logs.pipelines -A -o json` | — |
| Bucket definitions | `dtctl get buckets -A -o json` | — |

Always pass `-A` to dtctl commands — it wraps output in a structured JSON envelope designed for agent consumption. `dtctl` handles pagination automatically and routes classic-domain vs. platform-domain calls without any URL manipulation.

- Normalize rotating log suffixes (`#`, date stamps) when grouping.
- `dtctl` paginates automatically (default chunk size 500). No manual `nextPageKey` handling needed.
- If `dtctl get dashboard` returns 403 for a specific dashboard, skip it silently. (`dtctl describe document` is the generic metadata command — use `dtctl get dashboard` for tile content.)
- Key Dynatrace semantic dictionary fields used by this skill (see https://docs.dynatrace.com/docs/semantic-dictionary/fields):
  - `dt.openpipeline.source_type` — categorical ingest mechanism label (sparsely populated in practice; prefer `dt.openpipeline.source`)
  - `dt.openpipeline.source` — specific API endpoint or agent that sent data to OpenPipeline
  - `dt.openpipeline.pipelines` — pipeline IDs the record traversed (useful for debugging)
  - `dt.ingest.format` — wire format ("OTLP logs ingest", "Generic log ingest") — sparsely populated in practice; include in summarize output but do not use as a query filter
  - `dt.ingest.origin` — origin of data before entering Dynatrace
  - `dt.ingest.warnings` — array of ingest-time warnings (truncation, rule failures, attribute limits)
  - `dt.da.source` — Dynatrace data acquisition source (cloud integration identifier)
  - `dt.da.aws.log_group` / `dt.da.aws.log_stream` — CloudWatch source identifiers
  - `dt.da.aws.data_firehose.arn` / `dt.da.aws.s3.bucket.name` — Firehose/S3 source identifiers
  - `dt.da.azure.event_hub_namespace.id` / `dt.da.azure.event_hub.location` — Azure Event Hub source identifiers

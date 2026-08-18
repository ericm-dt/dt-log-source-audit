# Dynatrace Log Source Audit Skill

Audit a Dynatrace tenant's log collection. Produces two distinct outputs:

**a) `log-sources.md`** — an offline inventory document for internal/analyst use: all technologies sending logs, all dashboards, which dashboards use log data, and coverage gaps/opportunities.

**b) `logs-inventory-notebook.json`** — customer-facing Dynatrace Notebook. Shows what the customer can already see in Dynatrace using a mix of narrative markdown and live DQL sections. No gaps, no missing coverage — a positive showcase of what is working.

## Trigger

Use when the user invokes `/dt-log-source-audit` or asks to audit log sources, find what logs are being collected, or produce a log coverage summary or notebook.

## Arguments

- `--tenant URL` — Dynatrace tenant base URL (e.g. `https://abc12345.apps.dynatrace.com`)
- `--token TOKEN` — Dynatrace API token
- `--days N` — lookback window for log source query (default: 7)

---

## Required Token Permissions

The token used by this skill (whether supplied via `--token`, `DT_PLATFORM_TOKEN`, or configured in the MCP plugin) must carry these scopes. MCP tools and direct API calls use the same tenant credential — there is no separate MCP token.

| Scope | Why it's needed | Step |
|---|---|---|
| `storage:logs:read` | DQL log queries (`fetch logs`) | Steps 1 & 2 |
| `storage:events:read` | DQL problem queries (`fetch events`) | Step 5.2 |
| `document:documents:read` | List all dashboards and read their tile content | Steps 3 & 4 |
| `settings:objects:read` | Read Davis anomaly detector configurations (`builtin:davis.anomaly-detectors`) | Step 5.1 |

**Optional — improves the OpenPipeline section:**

| Scope | What it unlocks |
|---|---|
| `openpipeline:configurations:read` | Full pipeline config: routing rules, parsing stages, output bucket per pipeline |
| `storage:bucket-definitions:read` | Grail bucket list with retention periods — adds retention info to the bucket column |

All scopes are IAM scopes set via policy statements in **Access Management → Policies**, then assigned to the token. The Settings API (`/api/v2/settings/objects`) runs on the classic `{ENV_ID}.live.dynatrace.com` domain — see Step 5.1 for how to derive this URL from the tenant URL.

**Note on the MCP tool path:** When the `execute-dql` MCP tool is available, DQL queries run through the MCP plugin's own pre-configured token rather than the token supplied here. The `storage:logs:read` scope is still required — it just lives on the MCP plugin's credential. The token supplied to this skill is used for the Documents API, Settings API, and Problems API calls and must have `document:documents:read`, `settings:objects:read`, and `problems.read` regardless of whether MCP is in use.

---

## Instructions

### Step 0 — Resolve credentials

Resolve the tenant URL and API token in this priority order:

1. `--tenant` / `--token` command-line arguments
2. Environment variables `DT_ENVIRONMENT` and `DT_PLATFORM_TOKEN` (standard Dynatrace convention)
3. Ask the user to provide them

Strip any trailing slash from the tenant URL before use.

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

The `service_id` column (from `takeFirst(dt.entity.service)`) gives the Dynatrace service entity ID (format: `SERVICE-XXXXXXXXXXXX`) for sources where `has_service > 0`. Use it to construct a direct link to the Logs tab within the service context:

```
{TENANT}/ui/apps/dynatrace.services/explorer/services?perspective=performance&sort=healthIndicators%3Adescending&sidebarOpen=false&detailsId={SERVICE_ID}&detailsTab=logs
```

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

If any path returns records with `dt.ingest.warnings` populated, surface them in the output. These indicate truncation, processing rule failures, or attribute limit violations during ingestion — useful for diagnosing gaps in the inventory.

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

Three fields carry entity-type information independently of ingestion path. **Always include them in every summarize query** (add them to the `by:` key alongside `log.source`, `dt.extension.name`, etc.) and **check them at every classification step** before falling back to "Unclassified":

| Field | What it contains | When it helps |
|---|---|---|
| `dt.smartscape_source.type` | Dynatrace entity type of the source resource (e.g. `AZURE_MICROSOFT_INSIGHTS_COMPONENTS`, `AZURE_MICROSOFT_WEB_SITES`) | When `log.source` is null or generic — Dynatrace may have identified the resource type independently |
| `dt.source_entity` | Entity ID of the monitored source entity (e.g. `SERVICE-XXXX`, `HOST-XXXX`) | Cross-reference against the entity model to resolve technology when other fields are absent |
| `dt.source_entity_type` | Entity type string of the source entity | Use as a classification signal directly — a known entity type often implies the technology |

When all three are null for a record group, fall back to path-specific fields (`log.source`, `dt.da.*`, etc.).

**Run this discovery query early** (before or alongside path-specific queries) to see which values appear in the tenant:

```dql
fetch logs, from:now() - Nd
| summarize count(), by: {dt.smartscape_source.type, dt.source_entity_type, dt.openpipeline.source}
| sort `count()` desc
| limit 50
```

Any non-null value in these columns is a classification signal — look it up or match it against known patterns.

---

#### Path-specific classification

Apply in order:

**1. OTLP sources (Path E)** — use `service.name` directly as the technology name. If `otel.scope.name` adds useful detail (e.g. a library or component name), include it as a sub-label. No further parsing needed.

**2. Extension sources (Path C)** — use `dt.extension.name` to identify the technology (e.g. `com.dynatrace.extension.sql-oracle` → Oracle Database, `com.dynatrace.extension.active-directory-python` → Active Directory). `dt.extension.name` is not guaranteed to be populated on all extension-generated records — `dt.openpipeline.source` (format: `extension:<extension-id>`) is the reliable field. Derive a helper field that reads both without overwriting either:
```dql
| fieldsAdd _ext = if(isNotNull(dt.extension.name), dt.extension.name, else: if(contains(dt.openpipeline.source, "extension:"), replaceString(dt.openpipeline.source, "extension:", ""), else: null))
```
Use `_ext` in all extension classification conditions. For filterExpr, use `dt.openpipeline.source == \"extension:<id>\"` — it reliably matches all records for that extension regardless of whether `dt.extension.name` is populated.

**3. Cloud-to-cloud sources (Path B)** — use the `dt.da.*` fields as primary identifiers, in this priority:
- `dt.da.aws.log_group` → the CloudWatch log group name; look it up against known AWS log group naming patterns (`/aws/lambda/`, `/aws/rds/`, VPC flow logs, etc.)
- `dt.da.azure.event_hub_namespace.id` + `log.source` → combine the Event Hub namespace with the descriptive `log.source` label (e.g. `AppServiceHTTPLogs`, `ApplicationGatewayFirewallLog`)
- `dt.da.aws.s3.bucket.name` → S3-sourced logs; use bucket name conventions to infer technology
- **`dt.smartscape_source.type`** (universal field) → when `log.source` is null, check this first before marking as unclassified. Known Azure mappings: `AZURE_MICROSOFT_INSIGHTS_COMPONENTS` → Azure Application Insights; `AZURE_MICROSOFT_WEB_SITES` → Azure Web Sites.
- `dt.da.source` alone → use the source label to identify the cloud platform and integration type

  Each distinct `dt.smartscape_source.type` value under a catch-all condition becomes its own named technology row, with its own filterExpr. The residual (where the type is also null or unrecognized) becomes the true catch-all (e.g. "Azure (Unclassified)") and its filterExpr must use `isNull(log.source)` explicitly — see the null semantics note in the filterExpr section.

**4. Generic API ingest sources (Path F)** — use `log.source` if set, then `dt.ingest.origin`, then `dt.process_group.detected_name`, then `dt.source_entity_type` (universal field). If none yield a confident match, mark as `(Unclassified — API ingest)` for human review.

**5. File-tailed sources (Path A)** — classify using the following sub-steps in order:
  - **Universal entity fields first**: check `dt.smartscape_source.type`, `dt.source_entity_type`, `dt.source_entity` — if any identify the technology conclusively, use them. They may resolve ambiguous log paths without further parsing.
  - **Named non-path sources**: if `log.source` is a descriptive label rather than a file path (e.g. `Journald`, `Windows Security Log`), look it up against known OS and platform event source names.
  - **Process group context**: if `dt.process_group.detected_name` is populated, use it to confirm the technology (e.g. "Oracle WebLogic" alongside a log path confirms WebLogic).
  - **File path parsing**: extract signals from directory names and filenames:
    - Well-known OS paths: `/var/log/audit/`, `/var/log/secure`, `/var/log/messages`, `C:\Windows\`, `C:\inetpub\` → OS-level logging
    - Application directories: `oracle`, `weblogic`, `mssql`, `iis`, `apache`, `tomcat`, `mysql`, `postgres` → the named technology
    - Product-specific filenames: `ERRORLOG` in `MSSQL*` → SQL Server; `CVD.log` → Commvault; `snowagent.log` → Snow Software
    - Vendor install paths: `Program Files\<VendorName>\` → that vendor's product

**6. Normalization** — strip rotating-file suffixes before grouping: trailing digits, `#` placeholders, and date stamps (`YYYY-MM-DD`, `_N_N`) so that `wls_osb1.log`, `wls_osb2.log`, and `wls_osb#.log` are counted as a single source.

**7. Unclassified** — if none of the above yields a confident match, list the source under `(Unclassified)` with its raw path or attribute values so a human can review it. Do not guess.

---

### Step 3 — List all dashboards

```bash
curl -s "{TENANT}/platform/document/v1/documents?type=dashboard&page-size=500" \
  -H "Authorization: Api-Token {TOKEN}"
```

Parse the `documents` array (not `results`). Collect each dashboard's `id` and `name`.

- **Standard**: ID starts with `dynatrace.` or `com-dynatrace-`
- **Custom**: ID is a full UUID (format: `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`, 36 characters including dashes)

Dashboard link format: `{TENANT}/ui/apps/dynatrace.dashboards/dashboard/{ID}`

**Always store and use the complete `id` value verbatim.** UUID-based IDs are 36 characters. Never truncate or abbreviate them — a partial UUID (e.g. only the first 8 chars) produces a broken link.

---

### Step 4 — Fetch custom dashboard content

For each UUID-based dashboard:

```bash
curl -s "{TENANT}/platform/document/v1/documents/{ID}/content" \
  -H "Authorization: Api-Token {TOKEN}"
```

Extract all DQL strings from tile `query` or `dql` fields. A dashboard **uses logs** if any tile contains `fetch logs`. Note the primary data source for all others (metrics, entities, spans, security events, system events).

---

### Step 5 — Query anomaly detectors and active problems

#### Step 5.1 — List all Davis anomaly detectors

The Settings API runs on the classic environment domain, not the platform domain. Derive it by replacing `.apps.dynatrace.com` with `.live.dynatrace.com` in the tenant URL (e.g. `https://abc12345.apps.dynatrace.com` → `https://abc12345.live.dynatrace.com`). Store this as `{CLASSIC_ENV}`.

```bash
curl -s "{CLASSIC_ENV}/api/v2/settings/objects?schemaIds=builtin:davis.anomaly-detectors&fields=objectId,value,schemaId&pageSize=100" \
  -H "Authorization: Api-Token {TOKEN}"
```

Required scope: `settings:objects:read` (IAM). Record the `objectId` for each detector — it is the join key used in Step 5.2 to link a detector to its currently active events via `dt.settings.object_id`.

For each detector, record: `objectId`, name, analyzer type (Static / Adaptive / Seasonal / Record), and the entity selector or monitored entity it applies to.

Then classify each detector by its relationship to log data using the following checks **in order** — the first match wins:

1. **Log-direct**: the detector's DQL query expression contains `fetch logs`, or the metric key is explicitly documented as extracted from log patterns via a log metric rule. The alert itself is log-driven — the strongest signal.

2. **Extension-metric (log-derived)**: the detector's metric key matches the pattern `ext:<extension_id>.*` (e.g. `ext:sql_server.*`, `ext:oracle.*`), AND that same extension appears in the OpenPipeline source inventory from Step 1 as `extension:com.dynatrace.extension.<extension_id>` or similar. This means the metric being monitored is generated by the same extension that also feeds a ready-made log pipeline — the detector is operating on data from the same collection agent that produces the log records. Cross-reference the OpenPipeline section findings to confirm the extension is active and shipping logs. Treat these as log-adjacent at minimum; if the extension's pipeline is known to extract metrics from log content (e.g. error counts parsed from ERRORLOG), note it as effectively log-derived.

3. **Log-adjacent**: the detector fires on a host, process group, or service that appears in the log source inventory from Step 1 by entity match (not by metric prefix). When the problem fires, the logs are already there on the same entity.

4. **No log connection**: no match on any of the above. Include in the raw inventory (`log-sources.md`) but exclude from the notebook output.

The OpenPipeline summary (from the Step 1 discovery query results) is the key artifact for check 2 — the distinct `extension:*` values in `dt.openpipeline.source` are the set of extensions actively shipping logs, and any detector whose metric key matches one of those extension IDs is implicitly connected to log data through the extension pipeline.

#### Step 5.2 — Query active problems

**Primary (MCP):** Use the `query-problems` tool with `status: "ACTIVE"` and a history window matching the audit lookback period. Use `get-problem-by-id` for any problem where you need additional detail on affected entities.

**Fallback (no MCP):** DQL using the dedicated Davis problems table (`storage:events:read` required):

```dql
fetch dt.davis.problems, from:now() - Nd
| filter event.status == "ACTIVE"
| fields event.id, event.name, event.start, dt.davis.status, affected_entity_ids
| sort event.start desc
| limit 20
```

To see which specific anomaly detectors are actively firing (and link them back to the Step 5.1 detector configs), query the Davis events table using the Settings object ID:

```dql
fetch dt.davis.events, from:now() - Nd
| filter event.status == "ACTIVE"
| filter dt.settings.schema_id == "builtin:davis.anomaly-detectors"
| fields event.name, event.category, event.start, dt.settings.object_id, dt.smartscape_source.id
| sort event.start desc
```

The `dt.settings.object_id` value matches the `objectId` returned by the Settings API in Step 5.1, enabling a direct join between a configured detector and its currently active alerts.

For each open problem, record: problem ID, title, status, start time, and the affected entity IDs. Cross-reference the affected entities against the log source inventory from Step 1 — note which log sources exist on those entities and include a deep-link to the Logs explorer or service logs screen for each.

Problem detail URL format: `{TENANT}/ui/apps/dynatrace.davis.problems/problems/{PROBLEM_ID}`

---

### Step 6 — Cross-reference

Produce:
1. Technologies → matching dashboards (name, standard/custom, primary data source, uses logs Y/N)
2. OTLP-ingested services (Path E) — list by `service.name`; note trace correlation where present; not a gap
3. APM-correlated file-tailed sources (Path D) — already visible in trace/service context; not a gap
4. Generic API-ingest residual (Path F) — list by host/process group; flag for human review if non-empty
5. Technologies with logs but no dashboard AND not in categories 2–4 above (true coverage gaps)
6. Dashboards with no matching log source (metric-only or not-yet-onboarded)

---

## Output A — `log-sources.md` (offline inventory)

Write a markdown file named `log-sources.md` in the current directory.

Structure:

```
# {Tenant} — Dynatrace Log Source Audit
(query date, N-day lookback, scan limit note if applicable)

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

Write a JSON file named `logs-inventory-notebook.json` in the current directory. Upload it to the Dynatrace Notebooks app via **New notebook → Import**. Use the Documents API (`POST /platform/document/v1/documents`) to push it programmatically if preferred.

The audience is a **prospective customer who has just run a POC with Dynatrace**. This is a showcase of what is working. **Do not mention gaps, missing dashboards, or coverage opportunities.** Those belong in the offline document.

### JSON structure

Notebooks use schema version `"7"`. Every section requires a unique UUID.

```json
{
  "version": "7",
  "defaultTimeframe": {"from": "now()-7d", "to": "now()"},
  "defaultSegments": [],
  "sections": [ ...sections... ]
}
```

There are two section types:

**Markdown section:**
```json
{
  "id": "<uuid>",
  "type": "markdown",
  "markdown": "<markdown string>"
}
```

**DQL section:**
```json
{
  "id": "<uuid>",
  "type": "dql",
  "title": "Section title",
  "showTitle": true,
  "showInput": false,
  "drilldownPath": [],
  "filterSegments": [],
  "previousFilterSegments": [],
  "state": {
    "input": {
      "timeframe": {"from": "now()-7d", "to": "now()"},
      "value": "<dql query>"
    },
    "visualizationSettings": {
      "autoSelectVisualization": false,
      "chartSettings": {}
    },
    "querySettings": {
      "maxResultRecords": 1000,
      "defaultScanLimitGbytes": 500,
      "maxResultMegaBytes": 1,
      "defaultSamplingRatio": 10,
      "enableSampling": false
    },
    "visualization": "<viz type>",
    "davis": {"includeLogs": true, "davisVisualization": {"isAvailable": true}}
  }
}
```

- `"showInput": false` — hides the query pane for a clean presentation view
- `"visualization"` — `"table"` for live data grids, `"pieChart"` for proportional breakdown
- `"autoSelectVisualization": false` — locks the chosen visualization; `true` lets Dynatrace choose


---

### Section 1 — `markdown`: Log Intelligence intro

The `##` heading and 2–3 sentence intro paragraph only. **No static table** — the table is produced dynamically by the DQL section that follows.

---

### Section 2 — `dql`: Technology table with volume, %, and Logs Explorer links

Set `"showInput": false`, `"visualization": "table"`. This single DQL section replaces the old static markdown table.

**Performance pattern — aggregate first, classify second.** Raw log records can exceed scan limits; grouping by key fields first reduces the working set from millions of records to hundreds of rows before the classification `if` chain runs:

```dql
fetch logs, from:now()-7d
| summarize count = count(), by: {dt.extension.name, dt.da.source, log.source, dt.process_group.detected_name, dt.smartscape_source.type, dt.source_entity, dt.source_entity_type, dt.openpipeline.source}
| fieldsAdd technology = if(<conditions — same priority order as Step 2>, ...)
| fieldsAdd ingestPath = dt.openpipeline.source
| summarize total = sum(count), by: {technology, ingestPath}
| sort total desc
| limit 40
| fieldsAdd filterExpr = if(technology == "SQL Server", "dt.extension.name == \\\"com.dynatrace.extension.sql-server\\\"", else: ...)
| fieldsAdd encodedJson = encodeUrl(concat("{\"version\":0,\"data\":{\"queryConfig\":{\"query\":\"fetch logs | filter ", filterExpr, "\"},\"showDqlEditor\":true}}"))
| fieldsAdd encodedJson = replaceString(encodedJson, "+", "%20")
| fieldsAdd viewLink = if(filterExpr != "", concat("[View in Logs]({TENANT}/ui/apps/dynatrace.logs/#", encodedJson, ")"), else: "")
| fields technology, ingestPath, total, viewLink
```

**`ingestPath` is the exact `dt.openpipeline.source` value** — no mapping or label substitution. This shows the actual ingestion pipeline (e.g. `oneagent`, `extension:com.dynatrace.extension.sql-server`, a cloud integration identifier) without any interpretation. Compute it before the second `summarize` and include it in the `by:` key so it survives the aggregation. Since `dt.openpipeline.source` is already in the first `summarize by:`, it is available as a field at this point — `fieldsAdd ingestPath = dt.openpipeline.source` simply aliases it for the output column name.

**Deeplink format — version 0 DQL query (not `filterFieldQuery`):**

Use the version 0 hash-fragment format with a full DQL query. This supports all DQL operators (`matchesPhrase`, `isNotNull`, `isNull`, `OR`, `NOT in`, etc.) and avoids the filter bar's `=`-only limitation.

```dql
| fieldsAdd encodedJson = encodeUrl(concat("{\"version\":0,\"data\":{\"queryConfig\":{\"query\":\"fetch logs | filter ", filterExpr, "\"},\"showDqlEditor\":true}}"))
| fieldsAdd encodedJson = replaceString(encodedJson, "+", "%20")
| fieldsAdd viewLink = if(filterExpr != "", concat("[View in Logs](https://TENANT/ui/apps/dynatrace.logs/#", encodedJson, ")"), else: "")
```

**`\\\"` produces `\"` in DQL output.** DQL supports `\\` as a literal backslash escape. Use `\\\"` in a DQL string wherever you need a JSON-escaped quote inside the filterExpr value:
```dql
"matchesPhrase(log.source, \\\"wls_\\\")"
// DQL string value: matchesPhrase(log.source, \"wls_\")
// Embeds cleanly in JSON: {"query":"... | filter matchesPhrase(log.source, \"wls_\")"}
```

**filterExpr conditions must match the technology classification conditions exactly.** The `fieldsAdd technology` if-chain and the `fieldsAdd filterExpr` if-chain must use identical filter logic for each technology. If they differ, the row count in the table will not match the count returned by the Logs Explorer link, which breaks the customer experience. Even if the condition is slightly imprecise, it should be *consistently* imprecise in both places.

**Catch-all branches must be made explicit.** The `else: if(isNotNull(dt.da.source), "Azure (Unclassified)", ...)` pattern is an implicit catch-all — its actual condition is "none of the previous Azure branches matched," which relies on ordering. The filterExpr cannot express that ordering dependency, so the catch-all must be rewritten as an explicit condition:
- `isNotNull(dt.da.source)` → `isNotNull(dt.da.source) AND isNull(log.source)` (Azure records with no named `log.source` tag)
- Apply the same explicit rewrite to ANY catch-all branch before writing the filterExpr for it.

**DQL null semantics — do not use `NOT (field == value OR ...)`** for records that may have a null field. `NOT (null == "X")` evaluates to null (not true) in DQL, so records with a null field are silently excluded. Use `isNull(field)` or `NOT in(field, {...})` instead, and test the link count against the table count to verify they match.

| Technology pattern | filterExpr |
|---|---|
| Extension-based | `dt.openpipeline.source == \\\"extension:com.dynatrace.extension.{name}\\\"` |
| Azure named log type | `isNotNull(dt.da.source) AND (log.source == \\\"LogTypeName\\\" OR ...)` |
| Azure unclassified (catch-all) | `isNotNull(dt.da.source) AND isNull(log.source)` |
| OneAgent log.source (any value, with or without spaces) | `log.source == \\\"exact value\\\"` or `matchesPhrase(log.source, \\\"fragment\\\")` |
| OneAgent by process group | `matchesPhrase(dt.process_group.detected_name, \\\"fragment\\\")` |
| Multiple conditions | `condition1 OR condition2 OR ...` |

**Do not add a `% of total` column.** DQL rejects `sum(total)` in `fieldsAdd` (`PARAMETER_MUST_NOT_BE_AN_AGGREGATION`), and the `lookup` workaround (broadcast join on a constant key) introduces a second independent `fetch logs` scan that may hit the scan limit at a different point than the main query, making the percentages inaccurate. The table sorted descending by `total` already conveys relative scale.

**`visualizationSettings` for the technology table** — use this exact structure. The `table.columnTypeOverrides` block marks `viewLink` as a markdown column (renders clickable links). The `unitsOverrides` block enables thousands-separator formatting on `total`.

```json
"visualizationSettings": {
  "autoSelectVisualization": false,
  "chartSettings": {},
  "table": {
    "columnTypeOverrides": [
      {"disableRemoval": false, "fields": ["viewLink"], "id": 8290397.6, "value": "markdown"}
    ],
    "rowDensity": "default"
  },
  "unitsOverrides": [
    {
      "identifier": "total",
      "unitCategory": "unspecified",
      "baseUnit": "none",
      "displayUnit": null,
      "decimals": null,
      "suffix": "",
      "delimiter": true,
      "cascade": null,
      "added": 1787075188414
    }
  ]
}
```

**Column display names cannot be set via JSON** — there is no valid `visualizationSettings` property for column header renaming in Dynatrace Notebooks. After importing, rename columns manually: right-click each column header → Rename. Suggested names: `technology` → Technology, `ingestPath` → Collection Method, `total` → Log Records (7d), `viewLink` → Explore.

**DQL string quoting:** DQL does not allow single quotes. Use double quotes for all strings; embed literal `"` as `\"`, and embed `\"` (JSON-escaped quote, needed inside filterExpr) as `\\\"`. The JSON payload in `concat()` uses `\"` for every JSON key and string delimiter:
```dql
concat("{\"version\":0,\"data\":{\"queryConfig\":{\"query\":\"fetch logs | filter ", filterExpr, "\"},\"showDqlEditor\":true}}")
```

**`if()` always requires `else:` as a named parameter** — even for the simple two-branch form:
```dql
// Wrong:  if(condition, trueValue, "")
// Right:  if(condition, trueValue, else: "")
```

**Parenthesis count must match exactly:** the closing `)` tail must equal the number of `if(` calls. The error `')' isn't allowed here` means too many closing parens. Count `if(` occurrences and verify.

**`no case` in DQL:** use nested `if(condition, value, else: if(...))` instead.

---

### Section 3 — `markdown`: Log-Powered Dashboards

Combined heading (`## Log-Powered Dashboards`) and dashboard table in a single markdown section. One row per log-enabled dashboard:

```
| Dashboard | What it shows |
|---|---|
| [Name]({TENANT}/ui/apps/dynatrace.dashboards/dashboard/{UUID}) | One-sentence description. |
```

---

### Section 4 — `markdown`: Anomaly Detection

Same content as described in the legacy launchpad Block 3 guidance — detector table with Settings deep-links, active problems subsection.

Detector Settings link format — use the intent URL with a JSON hash fragment (the `/ui/apps/dynatrace.settings/settings/` path is broken in current Dynatrace):
```
{TENANT}/ui/intent/dynatrace.settings/open_settings#{URL_ENCODED_JSON}
```
Where the JSON is:
```json
{
  "settings.itemId": "all-alerts",
  "settings.initParams": {
    "dt.settings.object_id": "{ENCODED_OBJECT_ID}",
    "dt.settings.schema_id": "builtin:davis.anomaly-detectors"
  }
}
```
The `ENCODED_OBJECT_ID` is the opaque key returned by the Settings API in the `objectId` field (a base64-encoded entity key, not the plain UUID). Store it verbatim from the API response and embed it in the JSON above.

Active problems subsection — always include even when empty:
```
### Active Problems
**No active problems** from these detectors as of {AUDIT_DATE}. When a problem opens, it will appear in the [Problems app]({TENANT}/ui/apps/dynatrace.davis.problems) with a direct link to the affected entity and its logs in Grail.
```

---

### Section 5 — `dql`: Active Davis Problems (live)

Scope this query to only the detectors listed in the section above — not all problems in the tenant. Use `dt.davis.events` (which carries `dt.settings.object_id`) rather than `dt.davis.problems`, and filter with an explicit `in()` set of the encoded object IDs collected in Step 5.1:

```dql
fetch dt.davis.events, from:now()-7d
| filter event.status == "ACTIVE"
| filter dt.settings.schema_id == "builtin:davis.anomaly-detectors"
| filter in(dt.settings.object_id, {
    "ENCODED_ID_1",
    "ENCODED_ID_2",
    ...
  })
| fields event.name, event.start, dt.settings.object_id, dt.smartscape_source.id
| sort event.start desc
```

The encoded IDs in the `in()` set are the `objectId` values from the Settings API — the same strings used in the detector deep-links above. Populate this set from those links so the query and the table stay in sync.

Set `"visualization": "table"`, `"showInput": false`.

---

### Section 6 — `markdown`: OpenPipeline

Same content as the launchpad Block 5 guidance — pipeline inventory table (with "View in Logs" links), bucket routing, ready-made pipelines explanation.

---

### Section 7 — `dql`: Pipeline volume (live)

```dql
fetch logs, from:now()-7d
| summarize count = count(), by: {dt.openpipeline.source, dt.extension.name, dt.da.source}
| sort count desc
| limit 20
```

---

### Section 8 — `markdown`: APM Correlation

Service-correlated sources table with both Service Explorer links and Logs Explorer links. Process-monitored-only table. Opportunity paragraph.

Service logs URL format (confirmed working):
```
{TENANT}/ui/apps/dynatrace.services/explorer/services?perspective=performance&sidebarOpen=false&detailsId={SERVICE_ID}&detailsTab=logs&sort=healthIndicators%3Adescending
```

**Important:** Verify service entity IDs are current before writing. Stale IDs return "Not found" in the Services Explorer. Query current IDs by name:
```dql
fetch dt.entity.service
| filter matchesPhrase(entity.name, "{process group name fragment}")
| fields entity.id, entity.name
```

---

### Section 9 — `dql`: APM correlation check (live)

```dql
fetch logs, from:now()-7d
| filter dt.openpipeline.source == "oneagent"
| summarize
    total = count(),
    has_service = countIf(isNotNull(dt.entity.service)),
    has_trace = countIf(isNotNull(trace_id)),
    by: {log.source, dt.process_group.detected_name}
| filter (has_service + has_trace) > 0
| sort total desc
```

---

## Notes

- If `execute-dql` MCP tool is unavailable, fall back to: `POST {TENANT}/platform/storage/query/v1/query:execute` with `{"query": "...", "requestTimeoutMilliseconds": 60000}`. This endpoint is covered by `storage:logs:read` for log queries and `storage:events:read` for event queries — no separate query scope exists.
- Normalize rotating log suffixes (`#`, date stamps) when grouping.
- The Documents API may paginate — follow `nextPageKey` if present.
- If a dashboard content fetch returns 403, omit it from the cards block silently.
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

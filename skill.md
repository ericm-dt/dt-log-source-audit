# Dynatrace Log Source Audit Skill

Audit a Dynatrace tenant's log collection. Produces two distinct outputs:

**a) `log-sources.md`** — an offline inventory document for internal/analyst use: all technologies sending logs, all dashboards, which dashboards use log data, and coverage gaps/opportunities.

**b) Logs Showcase Launchpad** — customer-facing uploadable Dynatrace Launchpad (json). Shows what the customer can already see in Dynatrace. No gaps, no missing coverage — a positive showcase of what is working.

## Trigger

Use when the user invokes `/dt-log-source-audit` or asks to audit log sources, find what logs are being collected, or produce a log coverage summary or launchpad section.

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
| summarize count(), by: {log.source, dt.process_group.detected_name, dt.ingest.format}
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
        `dt.da.azure.event_hub.location`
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
{TENANT}/ui/apps/dynatrace.logs/explorer?query=log.source%3D%22{ENCODED_LOG_SOURCE}%22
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

Classification works differently per ingestion path. Apply in order:

**1. OTLP sources (Path E)** — use `service.name` directly as the technology name. If `otel.scope.name` adds useful detail (e.g. a library or component name), include it as a sub-label. No further parsing needed.

**2. Extension sources (Path C)** — use `dt.extension.name` to identify the technology (e.g. `com.dynatrace.extension.sql-oracle` → Oracle Database, `com.dynatrace.extension.active-directory-python` → Active Directory). No further parsing needed.

**3. Cloud-to-cloud sources (Path B)** — use the `dt.da.*` fields as primary identifiers, in this priority:
- `dt.da.aws.log_group` → the CloudWatch log group name; look it up against known AWS log group naming patterns (`/aws/lambda/`, `/aws/rds/`, VPC flow logs, etc.)
- `dt.da.azure.event_hub_namespace.id` + `log.source` → combine the Event Hub namespace with the descriptive `log.source` label (e.g. `AppServiceHTTPLogs`, `ApplicationGatewayFirewallLog`)
- `dt.da.aws.s3.bucket.name` → S3-sourced logs; use bucket name conventions to infer technology
- `dt.da.source` alone → use the source label to identify the cloud platform and integration type

**4. Generic API ingest sources (Path F)** — use `log.source` if set, then `dt.ingest.origin`, then `dt.process_group.detected_name`. If none yield a confident match, mark as `(Unclassified — API ingest)` for human review.

**5. File-tailed sources (Path A)** — classify using the following sub-steps:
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
- **Custom**: ID is a UUID

Dashboard link format: `{TENANT}/ui/apps/dynatrace.dashboards/dashboard/{ID}`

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

4. **No log connection**: no match on any of the above. Include in the raw inventory (`log-sources.md`) but exclude from the launchpad output.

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

## Output B — `launchpad-showcase.json` (customer-facing)

Write a JSON file named `launchpad-showcase.json` in the current directory. This file can be uploaded directly to a Dynatrace Launchpad using the **Upload** option in the Launchpad UI.

The audience is a **prospective customer who has just run a POC with Dynatrace**. This is a showcase of what is working. **Do not mention gaps, missing dashboards, or coverage opportunities.** Those belong in the offline document.

### JSON structure

The file must conform to this top-level shape:

```json
{
  "schemaVersion": 2,
  "background": "default",
  "icon": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mNk+M9QDwADhgGAWjR9awAAAABJRU5ErkJggg==",
  "containerList": {
    "containers": [
      {
        "blocks": [ ...blocks... ],
        "horizontalLayoutWeight": 1
      }
    ]
  }
}
```

The `icon` field is required and must be a `data:image/*;base64,...` URI — an empty string or missing field will fail validation. The value above is a 1×1 transparent PNG placeholder that satisfies the validator. If the tenant already has a launchpad, you can fetch its icon value from the Documents API and reuse it instead.

Every block and every item inside `links` content arrays requires a unique `id` field — generate a random UUID (v4) for each. Use `python3 -c "import uuid; print(uuid.uuid4())"` or equivalent.

---

### Block 1 — `markdown`: Log Intelligence intro

```json
{
  "id": "<uuid>",
  "type": "markdown",
  "properties": { "expanded": true },
  "content": "<markdown string>"
}
```

The `content` value is a single markdown string (use `\n` for newlines within the JSON string). It should contain:

- A `##` heading: **Log Intelligence: What Dynatrace Sees in Your Environment**
- 2–3 sentences: Dynatrace is actively collecting logs from N distinct technologies in this tenant. All logs land in Grail — the same store as metrics, traces, and events — making cross-signal correlation available out of the box.
- A markdown table: **Technology** | **Log Volume ({N}d)** | **Ingestion path**
  - One row per technology (not per log source file); aggregate counts across all paths for that technology
  - Sort by volume descending; round large numbers ("51M", "4.6M", "118K")
  - Ingestion path values: "Extension", "OneAgent", "Cloud (AWS)", "Cloud (Azure)", "OTLP", or "Log Ingest API"
  - Omit "Log Ingest API" rows unless the source can be attributed to a named technology
- One closing sentence about Grail cross-signal correlation.

Tone: matter-of-fact, technically credible. Avoid marketing superlatives.

---

### Block 1b — `markdown`: Section heading

```json
{
  "id": "<uuid>",
  "type": "markdown",
  "properties": { "expanded": true },
  "content": "## Log-Powered Dashboards"
}
```

---

### Block 2 — `markdown`: Log-powered dashboards (table with hyperlinks)

**Do NOT use a `"links"` block type here.** The `"links"` block type exists in the Launchpad UI editor and in saved launchpad JSON, but it consistently fails validation when uploading JSON via the Launchpad import interface — `blocks[N].type` reports as invalid across every item schema variant tried (cards, links, external-link, app, document, openApp, openDocument, openIntent). The `"markdown"` block type is the only type confirmed to validate successfully.

Use a markdown table with hyperlinks to each dashboard:

```json
{
  "id": "<uuid>",
  "type": "markdown",
  "properties": { "expanded": true },
  "content": "| Dashboard | What it shows |\n|---|---|\n| [Name](https://{TENANT}/ui/apps/dynatrace.dashboards/dashboard/{ID}) | One-sentence description. |\n..."
}
```

One row per log-powered dashboard. Dashboard link format:
```
https://{TENANT}/ui/apps/dynatrace.dashboards/dashboard/{UUID}
```

The description column should say what the dashboard shows and why it's valuable in the customer's context (e.g. volume, the anomaly detector that feeds it, trace correlation rate). Keep each description to one sentence.

If fewer than 2 dashboards use logs, include up to 2 additional custom (UUID) dashboards closely related to high-volume log technologies. Note in the description that they combine log data with metrics or traces for a unified view.

---

### Block 3 — `markdown`: Anomaly Detection on Log-Monitored Infrastructure

```json
{
  "id": "<uuid>",
  "type": "markdown",
  "properties": { "expanded": true },
  "content": "<markdown string>"
}
```

This block connects the anomaly detection story to log availability. The key message: when Davis fires a problem on infrastructure that is also streaming logs to Grail, the logs needed for root-cause analysis are already there — no separate search, no ticket to another team.

The `content` string should include:

**Heading:** `## Anomaly Detection on Log-Monitored Infrastructure`

One orienting sentence: total number of Davis anomaly detectors configured, and the key point that several operate on entities that are actively streaming logs.

A table of log-adjacent (and log-direct, if any) detectors — omit detectors with no connection to any log source. **Each detector name must be a hyperlink** using its Settings v2 objectId:

```
[Detector Name]({TENANT}/ui/apps/dynatrace.settings/settings/builtin:davis.anomaly-detectors/{objectId})
```

Get the `objectId` from the Settings API response (Step 5.1). The objectId is a long URL-safe base64 string; it works directly as a URL path segment.

| Anomaly Detector | Entities Monitored | Log Sources Present |
|---|---|---|
| [Detector Name](detector-settings-url) | host group / entity name | technology + 7d volume |

- If a detector is log-direct (alert driven by a log metric from the same extension), note it explicitly in the description.
- Merge duplicate rows where two detectors cover the same infrastructure.

**Active problems subsection** — always include this, even when empty:

```
### Active Problems

**No active problems** from these detectors as of {AUDIT_DATE}. When a problem opens, it will appear in the [Problems app]({TENANT}/ui/apps/dynatrace.davis.problems) with a direct link to the affected entity and its logs in Grail.
```

If there ARE active problems (query via Step 5.2), replace the "No active problems" line with one bullet per problem:
- `[P-XXXXXXX — Problem title]({TENANT}/ui/apps/dynatrace.davis.problems/problems/{PROBLEM_ID})` — affected entity + which log sources exist there (with 7d volumes)

If no anomaly detectors are associated with log-monitored infrastructure, omit this block entirely.

---

### Block 4 — `markdown`: Logs in Context

```json
{
  "id": "<uuid>",
  "type": "markdown",
  "properties": { "expanded": true },
  "content": "<markdown string>"
}
```

This block makes the case for logs as part of unified observability — what having logs alongside traces, metrics, and Davis problems enables that a standalone log tool cannot. Write it from the data gathered during the audit, making every example specific to this tenant. Do not use generic marketing language.

The `content` string should include:

**Heading:** `## Logs in Context: What Unified Observability Enables`

One short orienting sentence (1 line max): total log volume across all paths, number of technologies, and that all of it is in Grail alongside metrics, traces, and Davis events.

Then the following sections, rendered as scannable markdown. Include only sections where the audit data actually applies — do not fabricate examples.

---

**Section: Logs Connected to Distributed Traces** (include if Path D found any `has_trace > 0`)

A brief label line (e.g. *"Log entries from the following sources carry `trace_id` — they appear inline in the trace waterfall when debugging a failing request:"*), followed by a table:

| Technology | Log source (normalized) | Trace-correlated records (7d) | View in Dynatrace |
|---|---|---|---|
| ... | ... | ... | [Logs in service context](service logs URL) or [Logs explorer](logs app URL) |

Link rules:
- If `service_id` is available (`has_service > 0`): link text is `"{Service display name} — Logs"`, URL is the service logs deep-link:
  ```
  {TENANT}/ui/apps/dynatrace.services/explorer/services?perspective=performance&sidebarOpen=false&detailsId={SERVICE_ID}&detailsTab=logs
  ```
  Use the service's display name (from the Entities API or `getNodeName()` in DQL) as link text — not the raw entity ID. If `getNodeName()` returns null (entity may be stale or renamed), use the process group name from the audit as a fallback label.
- If no `service_id` but `has_trace > 0`: link text is "Logs explorer", URL uses the Logs app filtered to the specific `log.source` value (URL-encode the value)

One sentence below the table: what this means operationally — e.g. "No separate log search required; relevant entries surface automatically within the trace context."

---

**Section: Extension-Managed Log Intelligence** (include if Path C returned extensions)

A brief label line, then a table:

| Extension | Technology | Log volume (7d) | What it surfaces | Dashboard |
|---|---|---|---|---|
| ... | ... | ... | one-phrase description of what the log data reveals | [Dashboard name](full URL) |

---

**Section: Cloud Logs Alongside Cloud Metrics** (include if Path B found cloud-to-cloud sources)

A brief label line, then a bullet list — one bullet per cloud log stream or group:

- **[log.source label]** — [cloud resource name / Event Hub / log group] — [N] records/7d — queryable alongside [metric family] from the same resource

---

**Section: Everything in One Query**

A small table summarizing ingestion paths active in this tenant:

| Ingestion path | Technologies | 7d volume (approx.) |
|---|---|---|
| OneAgent file-tailed | N | ~XM |
| Cloud (Azure / AWS) | N | ~XK |
| Extension-managed | N | ~XM |
| OTLP | N (if present) | ~XK |

Followed by one sentence: what a single DQL query across all of these enables (cross-signal correlation with traces, metrics, Davis problems) without ETL or a separate log platform.

---

Tone: scannable, specific, technical. Every number and name comes from the audit data. No marketing language.

---

### Block 5 — `markdown`: OpenPipeline

```json
{
  "id": "<uuid>",
  "type": "markdown",
  "properties": { "expanded": true },
  "content": "<markdown string>"
}
```

This block explains the OpenPipeline layer — what it is, which pipelines are active, what they do, and how the extension-owned ready-made pipelines connect back to the anomaly detection story in Block 3. It gives technically-oriented viewers a clear mental model of log ingest architecture without requiring them to open the OpenPipeline UI.

**Heading:** `## OpenPipeline: What Happens Between Ingest and Storage`

**Introductory sentence:** Every log record in this tenant passes through Dynatrace OpenPipeline before being written to Grail. OpenPipeline handles field extraction, value masking, enrichment, and bucket routing at ingest time. Which pipeline a log lands in is determined by its ingest source — visible in every record as `dt.openpipeline.source`.

**Pipeline table:** query the distinct values from the Step 1 discovery query. Each unique `dt.openpipeline.source` value represents an active pipeline. Classify each as:

- **Platform (built-in)** — sources like `oneagent`, `da-azure-eventhub`, `api`, `otlp` are Dynatrace platform pipelines
- **Ready-made (extension)** — sources beginning with `extension:` are installed by an extension and maintained by Dynatrace

```
| Pipeline | Type | `dt.openpipeline.source` | 7-day volume |
|---|---|---|---|
| ... | Platform (built-in) / Ready-made (extension) | `<value>` | ~XM |
```

DQL query to populate this table (reuses Step 1 results):

```dql
fetch logs, from:now() - Nd
| summarize count(), by: {dt.openpipeline.source}
| sort `count()` desc
```

**Bucket routing:** The OpenPipeline configuration API (`/platform/openpipeline/v1/configurations/logs`) has been deprecated/migrated and is no longer queryable. Instead, retrieve the full Grail bucket list and filter to `table == "logs"` to show which log storage buckets exist and their retention periods:

```bash
curl -s "{TENANT}/platform/storage/management/v1/bucket-definitions" \
  -H "Authorization: Api-Token {TOKEN}" | jq '[.buckets[] | select(.table == "logs") | {bucketName, displayName, retentionDays, status}]'
```

Requires `storage:bucket-definitions:read`. Add a **Storage buckets** section below the pipeline table listing each log bucket by name, display name, and retention period. If no custom log buckets exist, note that all log data lands in the default Grail log bucket at standard retention — which still means all pipelines write to the same queryable store.

**Sub-heading:** `### Ready-Made Pipelines and the Extension Ecosystem`

Explain: the extension-sourced pipelines are ready-made — installed and maintained by Dynatrace when the extension is activated. No custom pipeline configuration is required for their log data to arrive in Grail structured and queryable. For each extension-owned pipeline, note what the pipeline is specifically parsing/structuring (draw from the technology knowledge gathered in earlier steps).

Then make the connection to Block 3 explicit: these same extensions collect both log records AND performance metrics through parallel pipeline paths. When a Davis anomaly detector fires on an extension-monitored entity:
- The metrics that triggered the detector arrived via the extension's metrics pipeline
- The log records that explain the root cause arrived via the same extension's log pipeline
- Both are in Grail, queryable together without pivoting tools

Name any specific extension→detector connections confirmed during the audit (e.g. SQL Server extension → lock wait metrics → EMO-MES-QA anomaly detector).

Close with one sentence about extensibility: any new technology onboarded via a Dynatrace extension arrives with its own ready-made pipeline — ingest, parsing, and bucket assignment are handled before a custom rule is written.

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

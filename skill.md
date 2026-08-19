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

The token must carry these scopes:

| Scope | Why it's needed | Step |
|---|---|---|
| `storage:logs:read` | DQL log queries (`fetch logs`) | Steps 1 & 2 |
| `storage:events:read` | DQL problem queries (`fetch events`) | Step 5.2 |
| `document:documents:read` | List dashboards and read their tile content | Steps 3 & 4 |
| `settings:objects:read` | Anomaly detectors and OpenPipeline pipeline configs | Steps 5.1 & 6.1 |
| `storage:bucket-definitions:read` | Grail bucket list with retention periods | Step 6.2 |

**Optional:**

| Scope | What it unlocks |
|---|---|
| `openpipeline:configurations:read` | Full pipeline config including routing rules and parsing stages |

All scopes are IAM scopes set via policy statements in **Access Management → Policies**, then assigned to the token. `dtctl` handles classic-domain vs. platform-domain routing automatically — you do not need to derive or manage `{CLASSIC_ENV}` URLs manually.

---

## Instructions

### Step 0 — Resolve credentials

Resolve the tenant URL and API token in this priority order:

1. `--tenant` / `--token` command-line arguments
2. Environment variables `DT_ENVIRONMENT` and `DT_PLATFORM_TOKEN` (standard Dynatrace convention)
3. Ask the user to provide them

Strip any trailing slash from the tenant URL before use.

Both the MCP server and `dtctl` read `DT_ENVIRONMENT` and `DT_PLATFORM_TOKEN` directly — no additional configuration is needed once these are set. If the user has multiple dtctl contexts configured, they can pass `--context <name>` to target a specific tenant; otherwise dtctl uses the active context or the env vars.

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
dtctl get documents --type dashboard -A -o json
```

The `-A` flag returns a structured JSON envelope optimised for agent consumption. Collect each dashboard's `id` and `name` from the results.

- **Standard**: ID starts with `dynatrace.` or `com-dynatrace-`
- **Custom**: ID is a full UUID (format: `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`, 36 characters including dashes)

Dashboard link format: `{TENANT}/ui/apps/dynatrace.dashboards/dashboard/{ID}`

**Always store and use the complete `id` value verbatim.** UUID-based IDs are 36 characters. Never truncate or abbreviate them — a partial UUID (e.g. only the first 8 chars) produces a broken link.

`dtctl` handles pagination automatically via `--chunk-size` (default 500). If the tenant has more than 500 dashboards, all pages are returned without additional calls.

---

### Step 4 — Fetch custom dashboard content

For each UUID-based dashboard:

```bash
dtctl get dashboard {ID} -A -o json
```

This returns the full dashboard including `result.content.tiles` — a dict keyed by tile ID, where each tile has a `type` field (`"data"`, `"markdown"`, etc.) and, for data tiles, a `query` field containing the DQL expression.

A dashboard **uses logs** if any tile's `query` field contains `fetch logs`. Note the primary data source for all others (metrics, entities, spans, security events, system events).

**Note:** `dtctl describe document` (the generic describe command) returns only metadata — no tile content. Use `dtctl get dashboard` (the dashboard-specific resource command) for this step.

If `dtctl get dashboard` returns 403 for a specific dashboard (insufficient share permissions), skip that dashboard silently.

---

### Step 5 — Query anomaly detectors and active problems

#### Step 5.1 — List all Davis anomaly detectors

**Prerequisite:** Complete Step 6.1–6.3 (OpenPipeline data collection) before running the tier-2 classification below. The metric extraction lookup table from Step 6.3 is required to detect log-derived metrics. Steps are numbered by topic, not strict execution order — collect OpenPipeline data first, then return here.

```bash
dtctl get anomaly-detectors -A -o json
```

Required scope: `settings:objects:read`. Record the `objectId` for each detector — it is the join key used in Step 5.2 to link a detector to its currently active events via `dt.settings.object_id`. `dtctl` targets the correct domain automatically.

For each detector, record: `objectId`, name, analyzer type (Static / Adaptive / Seasonal / Record), and the entity selector or monitored entity it applies to. Also record the monitored metric key (found in `value.analyzer.input[key="query.expression"].value` or the equivalent field for the analyzer type).

Then classify each detector by its relationship to log data using the following checks **in order** — the first match wins:

1. **Log-direct**: the detector's DQL query expression (`value.analyzer.input[key="query.expression"].value`) contains `fetch logs`. The alert is fired directly from log content — the strongest possible connection. Note: this requires a Record-type analyzer with a custom DQL query. If none exist in the tenant, omit this tier from the notebook.

2. **Log-derived metric**: the detector monitors a metric that originates from log data. Two detection paths — check both:

   a. **Extension metric**: the metric key matches an extension's metric namespace. Extension metrics follow the pattern `ext:<extension_short_id>.*` (e.g. `ext:sql_server.locks.waitTime.count`) OR use the extension's registered metric prefix (e.g. `com.dynatrace.extension.*`). Cross-reference against the OpenPipeline source inventory from Step 1: if the extension producing this metric also appears in `dt.openpipeline.source` as `extension:com.dynatrace.extension.<id>`, the metric and the log records come from the same collection agent.

   b. **OpenPipeline metric extraction**: the metric key appears in the metric extraction lookup table built in Step 6.3. If it does, the detector is monitoring a metric that Dynatrace computed directly from log content in a named pipeline. This is equally strong to an extension metric.

   For either sub-path: record the metric key, the source (extension name or pipeline name + processor from Step 6.3), and the log volume from Step 6.4. This trio is the substance of the notebook callout.

3. **Log-adjacent**: the detector fires on a host, process group, or service that appears in the log source inventory from Step 1 by entity match (not by metric prefix). When the problem fires, the logs are already there on the same entity.

4. **No log connection**: no match on any of the above. Include in the raw inventory (`se-logs-summary-internal.md`) but exclude from the notebook output.

**How to cross-reference** for tier 2: the set of extension IDs actively shipping logs comes from the distinct `extension:*` values in `dt.openpipeline.source` (Step 1.0). The set of OpenPipeline-extracted metric keys comes from the Step 6.3 lookup table. Both sets are available before classification runs because Step 6 precedes Step 5 in execution — run Step 6 first if the order matters.

#### Step 5.2 — Query recent problems

Load the `dt-obs-problems` plugin skill before this step. It covers the full `dt.davis.problems` data model and DQL patterns.

**Primary (MCP):** Use the `query-problems` MCP tool with `status: "ALL"` and a history window matching the audit lookback period (`Nd`). Use `get-problem-by-id` for any problem where you need additional detail on affected entities.

**Fallback (DQL):**

```dql
fetch dt.davis.problems, from:now()-Nd
| fields display_id, event.name, event.status, event.start, event.end, affected_entity_ids
| sort event.start desc
| limit 50
```

`display_id` is the human-readable problem ID (format: `P-XXXXX`). The direct link uses `event.id` (the Grail internal ID), not `display_id`: `{TENANT}/ui/apps/dynatrace.davis.problems/problem/{event.id}?from=now%28%29-7d&to=now%28%29` — note `/problem/` singular and `event.id` in the path, with `display_id` as the link text.

To find which specific detectors fired (and correlate back to Step 5.1 configs), query `dt.davis.events` — it carries `dt.settings.object_id` while `dt.davis.problems` does not:

```dql
fetch dt.davis.events, from:now()-Nd
| filter dt.settings.schema_id == "builtin:davis.anomaly-detectors"
| fields event.name, event.start, event.status, dt.settings.object_id
| sort event.start desc
```

For `se-logs-summary-internal.md`: record the problem title, status, start/end, and affected entity IDs. Note which log sources exist on those entities (cross-reference Step 1 inventory). Include a deep-link to the problem: `{TENANT}/ui/apps/dynatrace.davis.problems/problem/{event.id}?from=now%28%29-7d&to=now%28%29` (use `display_id` as the link text, `event.id` as the path ID).

---

### Step 6 — OpenPipeline data

Collect all pipeline configuration and volume data now, before writing either output document. Both `se-logs-summary-internal.md` and the notebook's anomaly and OpenPipeline sections depend on this data.

**OpenPipeline Settings schema overview for logs:**
- `builtin:openpipeline.logs.pipelines` — per-pipeline processor configuration (what this skill queries)
- `builtin:openpipeline.logs.routing` — ingest routing rules (which pipeline a record is sent to)
- `builtin:openpipeline.logs.ingest-sources` — ingest source definitions
- `builtin:openpipeline.logs.pipeline-groups` — pipeline groups: a **base pipeline** provides shared processors that run before/after all member pipelines; **member pipelines** add purpose-specific logic within the group boundaries. If a pipeline is a member pipeline, its effective processor list includes both its own processors and those from the base pipeline(s) — the Settings API only returns the member pipeline's own processors, not the base pipeline's. Query the pipeline-groups schema separately to find base pipelines and their processors.
- `builtin:openpipeline.logs.data-forwarding` — data forwarding rules

**Platform-managed processors:** The OpenPipeline UI may show processors that none of the above schemas return. These are Dynatrace-managed product features injected at runtime (e.g. the "Stores queries, configuration, and metadata for the Databases app" bucket assignment in database extension pipelines). Only document what the Settings API returns.

#### Step 6.1 — Fetch all pipeline IDs and display names

```bash
dtctl get settings --schema builtin:openpipeline.logs.pipelines -A -o json
```

Required scope: `settings:objects:read`. `dtctl` handles classic-domain routing automatically.

The `-A` flag returns a structured JSON envelope; `result` is a direct array (not wrapped in an `items` key). Each item has:
- `value.customId` — the pipeline's ID suffix (prefix with `logs:` to get the full pipeline ID used in `dt.openpipeline.pipelines`)
- `value.displayName` — the user-friendly name shown in the OpenPipeline UI
- `value.storage.processors[]` — storage stage processors; look for type `bucketAssignment` to find which Grail bucket(s) the pipeline routes to. If absent, the pipeline uses `default_logs`.
- `value.processing.processors[]` — processing stage processors. For each processor, record its `type` field. The API returns short type names directly: `dql`, `fieldsAdd`, `fieldsRename`, `fieldsRemove`, `metricExtraction`, `davisEvent`, `noSampling`. The full list may vary; record whatever `type` values are present.
- `value.smartscapeEdgeExtraction.processors[]` — topology edge extraction stage; creates relationship edges between Smartscape entities (e.g. network topology, service-to-pipeline belongs_to). Present in network and integration pipelines (SNMP, Cisco, definity).

For each pipeline, build a **processor summary**: comma-separate the type names in stage order (processing stage first, then storage stage). For `metricExtraction` entries, also record the emitted metric key — it appears in the processor's configuration fields. Example summaries: `"dql, fieldsAdd, metricExtraction (sql-server.locks.waitTime.count), bucketAssignment"`, `"fieldsAdd, bucketAssignment"`.

**Important:** This call returns all configured non-default pipelines (ready-made and custom). The built-in `logs:default` pipeline is always present but does NOT appear in this API — add it manually as Built-in type with bucket `default_logs`.

Custom pipelines created by a specific user (shown as "Custom" type in the UI) may not always appear in this endpoint. If a pipeline is visible in the OpenPipeline UI but missing here, note it as a manually-created custom pipeline whose ID cannot be retrieved programmatically.

#### Step 6.2 — Fetch bucket definitions

```bash
dtctl get buckets -A -o json
```

Required scope: `storage:bucket-definitions:read`. Filter results to log buckets (`"table": "logs"`). For each bucket record:
- `bucketName` — join key for the pipeline table
- `retentionDays` — how long records are stored
- `includedQueryLimitDays`:
  - `0` → **Usage-based**: every DQL query against this bucket is billed on-demand
  - `> 0` → **Retain with Included Queries**: queries within that many days are included in the retention cost; quota = (GiB retained) × 15 per 24h; valid range 10–35 days

#### Step 6.3 — Extract metric extraction keys from pipeline processors

For each pipeline fetched in Step 6.1, scan `value.processing.processors[]` for processors that emit metrics. Processor types to look for: `metricExtraction`, `davis_event` (and any type whose schema indicates it writes a metric key or event). For each such processor, record:
- The pipeline `value.customId` (prefixed with `logs:`)
- The processor's emitted metric key or event name

Build a lookup table: **metric key → pipeline ID**. This is used in Step 5.1 to classify anomaly detectors as log-derived when their monitored metric key appears in this table.

#### Step 6.4 — Get volume per pipeline

```dql
fetch logs, from:now()-7d, scanLimitGBytes: -1
| fieldsAdd pipeline = arrayFirst(dt.openpipeline.pipelines)
| summarize total = count(), by: {pipeline}
| sort total desc
```

Pipelines with zero records in the last 7 days are configured and have their extension API endpoint active, but are not yet receiving data. Mark their volume as `—`.

#### Step 6.5 — Get ingest sources per pipeline

```dql
fetch logs, from:now()-7d, scanLimitGBytes: -1
| fieldsAdd pipeline = arrayFirst(dt.openpipeline.pipelines)
| summarize total = count(), by: {pipeline, dt.openpipeline.source}
| sort total desc
```

Group results by pipeline to get the list of sources flowing through each.

#### Step 6.6 — Build the explore link for each pipeline

Use the `filterFieldQuery` format with the `in()` operator on the `dt.openpipeline.pipelines` array field:

```
filterFieldQuery: dt.openpipeline.pipelines in ("logs:extension.sql-server-logs")
```

Full link format (version 2 deeplink, URL-encoded JSON hash):
```
{TENANT}/ui/apps/dynatrace.logs/#{URL_ENCODED_JSON}
```
where the JSON is:
```json
{"version":2,"analysisMode":"logs","showDqlEditor":false,"filterFieldQuery":"dt.openpipeline.pipelines in (\"<pipeline-id>\")"}
```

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

**Construct this file entirely from the JSON templates and audit data collected in the steps above.** Do not read from any `archive/`, `examples/`, or previously generated notebook files in the working directory — those belong to prior runs on different tenants and will produce incorrect links, stale OIDs, and wrong data.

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

Optional DQL section fields (`drilldownPath`, `filterSegments`, `previousFilterSegments`, `showTitle`) and optional `state` fields (`davis`, `state.input.timeframe`) are all valid — the UI accepts them. Do NOT invent fields not shown in the reference or example notebook.

- `"showInput": false` — hides the query pane for a clean presentation view
- `"autoSelectVisualization": true` — lets Dynatrace choose the best visualization; set to `false` and add `"visualization": "<type>"` only when a specific chart type is required (e.g. `"table"`, `"pieChart"`)
- The notebook's `defaultTimeframe` (set at `content.defaultTimeframe`) applies to all DQL sections; do not override it per-section


---

### Section 1 — `markdown`: Log Intelligence intro

The `##` heading and 2–3 sentence intro paragraph only. **No static table** — the table is produced dynamically by the DQL section that follows.

Include a link to the tenant's Log Usage Dashboard for live cost and consumption data (ingest volume, query spend, retention GiB-Days, per-bucket breakdowns). This dashboard is available on every Dynatrace tenant at a fixed path:

```
{TENANT}/ui/apps/dynatrace.dashboards/dashboard/dynatrace.logs.usage-logs
```

Place this as a single sentence at the end of the intro paragraph, e.g.: *"For live usage data, see the [Log Usage Dashboard]({link})."*

---

### Section 2 — `dql`: Technology table with volume, %, and Logs Explorer links

Set `"showInput": false`, `"visualization": "table"`. This single DQL section replaces the old static markdown table.

**Performance pattern — aggregate first, classify second.** Raw log records can exceed scan limits; grouping by key fields first reduces the working set from millions of records to hundreds of rows before the classification `if` chain runs.

**Nesting depth limit: ≤ 12 `if()` calls per `fieldsAdd` block.** DQL parse errors compound with depth and one wrong paren breaks the whole query. Split into sequential `fieldsAdd` blocks when a tenant has more than ~12 distinct technologies.

**Always build the full explicit query using Step 1 data.** Do not use a generic Stage 1 fallback — that produces raw field values (`dt.openpipeline.source` IDs, process group names) as technology labels, which is not useful to the customer. By the time Output B is written, all tenant log sources are known from Step 1. Map every source to a friendly name, with a matching `filterExpr` for the `viewLink` column.

**Query structure:**

```dql
fetch logs, from:now()-7d
| summarize count = count(), by: {dt.extension.name, dt.da.source, log.source, dt.process_group.detected_name, dt.smartscape_source.type, dt.source_entity, dt.source_entity_type, dt.openpipeline.source}
| fieldsAdd _ext = if(isNotNull(dt.extension.name), dt.extension.name,
    else: if(contains(dt.openpipeline.source, "extension:"), replaceString(dt.openpipeline.source, "extension:", ""),
    else: null))
| fieldsAdd technology = if(
    _ext == "com.dynatrace.extension.sql-server", "SQL Server",
  else: if(_ext == "com.dynatrace.extension.sql-oracle", "Oracle Database",
  // ... one branch per technology discovered in Step 1 ...
  else: if(isNotNull(dt.da.source) AND isNull(log.source), "Azure (Unclassified)",
  else: if(isNotNull(dt.process_group.detected_name), dt.process_group.detected_name,
  else: if(isNotNull(log.source), log.source,
  else: "Other")))))
| summarize total = sum(count), by: {technology, ingestPath = dt.openpipeline.source}
| sort total desc
| limit 40
| fieldsAdd filterExpr = if(technology == "SQL Server", "dt.openpipeline.source == \\\"extension:com.dynatrace.extension.sql-server\\\"",
  // ... one branch per technology ...
  else: "")
| fieldsAdd encodedJson = encodeUrl(concat("{\"version\":0,\"data\":{\"queryConfig\":{\"query\":\"fetch logs | filter ", filterExpr, "\"},\"showDqlEditor\":true}}"))
| fieldsAdd encodedJson = replaceString(encodedJson, "+", "%20")
| fieldsAdd viewLink = if(filterExpr != "", concat("[View in Logs]({TENANT}/ui/apps/dynatrace.logs/#", encodedJson, ")"), else: "")
| fields technology, ingestPath, total, viewLink
```

**`ingestPath` is `dt.openpipeline.source` — use it directly without remapping.** Do not rename or relabel it. The raw source value (`extension:com.dynatrace.extension.sql-server`, `OneAgent`, `azure-event-hub`, etc.) is the precise, verifiable collection path and is more useful than an abstracted label.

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

**Column display names cannot be set via JSON** — there is no valid `visualizationSettings` property for column header renaming in Dynatrace Notebooks. After importing, rename columns manually: right-click each column header → Rename. Suggested names: `technology` → Technology, `ingestPath` → Collection Path, `total` → Log Records (7d), `viewLink` → Explore.

**DQL string quoting:** DQL does not allow single quotes. Use double quotes for all strings; embed literal `"` as `\"`, and embed `\"` (JSON-escaped quote, needed inside filterExpr) as `\\\"`. The JSON payload in `concat()` uses `\"` for every JSON key and string delimiter:
```dql
concat("{\"version\":0,\"data\":{\"queryConfig\":{\"query\":\"fetch logs | filter ", filterExpr, "\"},\"showDqlEditor\":true}}")
```

**`if()` always requires `else:` as a named parameter** — even for the simple two-branch form:
```dql
// Wrong:  if(condition, trueValue, "")
// Right:  if(condition, trueValue, else: "")
```

**Parenthesis count must match exactly:** before writing the JSON, count the `if(` occurrences in each `fieldsAdd` block and verify the closing `)` tail is exactly that length. The error `')' isn't allowed here` at the last line of an if-chain always means one too many closing parens. The 12-condition-per-block limit makes this count tractable.

**`no case` in DQL:** use nested `if(condition, value, else: if(...))` instead.

---

### Section 3 — `markdown`: APM Correlation

**Section heading (use exactly):** `## Logs in Context: APM Correlation`

Followed by a one-sentence intro naming how many service-correlated sources were found, then a `### Service-Correlated Log Sources` sub-heading.

**Table:** one row per service entity (not per log file). If the same `log.source` appears across multiple process groups that each map to different service entities, that produces one row per service — that is correct and expected.

Columns: `Log Source | Service | Log Volume (7d, correlated) | Service Logs`

Assemble entirely from the Path D data collected in Step 1. No additional queries here.

**Log Source cell:** `log.source` value + process group name in parentheses, e.g. `emoms.log (SOAGNRL_DOMAIN AdminServer)`. Escape underscores with `\_` in markdown.

**Service cell:** The `service_name` resolved in Step 1 Path D — the full display name, e.g. `RMI requests on WebLogic SOAGNRL_DOMAIN AdminServer`.

**Service Logs cell:** A Markdown hyperlink — `[Open in Services](URL)` — using the **actual `service_id`** from Step 1 Path D. Do not write placeholder text like "Open the service in Services Explorer". The URL format:
```
{TENANT}/ui/apps/dynatrace.services/explorer/services?perspective=performance&sidebarOpen=false&detailsId={SERVICE_ID}&detailsTab=logs&sort=healthIndicators%3Adescending
```

**Example output (exact format to follow):**
```markdown
## Logs in Context: APM Correlation

For N services, Dynatrace has created full service entities and linked log records to them.

### Service-Correlated Log Sources

| Log Source | Service | Log Volume (7d, correlated) | Service Logs |
|---|---|---|---|
| emoms.log (SOAGNRL\_DOMAIN AdminServer) | RMI requests on WebLogic SOAGNRL\_DOMAIN AdminServer | 158 records | [Open in Services](https://puc26036.apps.dynatrace.com/ui/apps/dynatrace.services/explorer/services?perspective=performance&sidebarOpen=false&detailsId=SERVICE-D59B1079ABDF92C7&detailsTab=logs&sort=healthIndicators%3Adescending) |
```

The `Service Logs` cell must be a working Markdown hyperlink with the real `SERVICE-XXXXXXXXXXXXXXXX` ID. A cell containing only text (e.g. "Open the service in Services Explorer → Logs tab") is incorrect.

---

### Section 4 — `markdown`: Log-Powered Dashboards

Assemble from the log-using dashboards identified in Step 4. One row per dashboard that contained a `fetch logs` tile.

```
| Dashboard | What it shows |
|---|---|
| [Name]({TENANT}/ui/apps/dynatrace.dashboards/dashboard/{UUID}) | One-sentence description. |
```

**Writing the description:** This column is what makes the section useful — avoid generic labels like "Shows SQL Server logs." Instead, draw from the DQL tile content fetched in Step 4 and cross-reference against the rest of the audit data to make each description specific and connective:

- Name the **actual log sources or technologies** visible in the dashboard's queries (e.g. "ERRORLOG file content", "AppServiceHTTPLogs + AppServiceAppLogs", "XDP/FND/MSC application logs")
- Include a **volume signal** where it adds context — the record count from Step 1 for that technology (e.g. "4.9M log records/week")
- Call out **trace correlation** if the dashboard's DQL uses `trace_id` or links to spans — this is a meaningful capability worth highlighting (e.g. "84% of records carry a trace_id — click any slow request to pivot to its full distributed trace")
- Note **connections to other audit findings** where they exist: if the same extension or technology drives an anomaly detector from Step 5, say so (e.g. "same SQL Server agent drives the EMO-MES-QA Query Lock anomaly detector")

**Ordering:** Most informative first — lead with dashboards that cover high-volume sources or have cross-signal connections (trace, anomaly detectors). Generic explorers last.

---

### Section 5 — `markdown`: Anomaly Detection

**Section heading (use exactly):** `## Anomaly Detection Powered by Log Data`

Open with one sentence giving the total count of configured detectors and how many are log-connected (tiers 1 + 2 + 3 from Step 5.1). Example: *"13 Davis anomaly detectors are configured in this tenant. Of these, 10 monitor entities where logs are actively being collected…"*

Structure the body using the three-tier classification from Step 5.1. Omit tier-4 (no log connection) detectors entirely from this section — they belong only in `se-logs-summary-internal.md`.

**Detector link format — required for every detector name in every tier.** Every detector name that appears in this section must be a Markdown hyperlink to its Settings page. Use the intent URL format (the `/ui/apps/dynatrace.settings/settings/` path is broken):

```
{TENANT}/ui/intent/dynatrace.settings/open_settings#{URL_ENCODED_JSON}
```

Where the JSON payload is:
```json
{"settings.itemId":"all-alerts","settings.initParams":{"dt.settings.object_id":"{ENCODED_OBJECT_ID}","dt.settings.schema_id":"builtin:davis.anomaly-detectors"}}
```

The `ENCODED_OBJECT_ID` is the `objectId` value from Step 5.1 — a base64-encoded string like `vu9U3hXa3q0AAAABAB9...`. URL-encode the entire JSON string for the hash fragment. A plain text detector name with no hyperlink is incorrect.

**Tier 1 — Log-direct:** If any detectors matched this tier, write a `### Log-Direct Detection` subsection. These detectors issue DQL queries directly against `fetch logs` — the alert condition is evaluated against log content itself, not a derived metric. Give each a linked name, the DQL expression it uses, and what it detects. If none exist in this tenant, omit this subsection entirely.

**Tier 2 — Log-derived metrics:** If any detectors matched this tier, write a `### Detection from Log-Derived Metrics` subsection. Give each detector its own named callout paragraph using a **bold linked name** (hyperlink format above). The paragraph must explain, concretely:
- The specific metric key being monitored, formatted as inline code (e.g. `` `sql-server.locks.waitTime.count` ``). **Do not use in-page anchor links (`#heading`) to link to Section 7 — Dynatrace notebooks render these as full page URLs pointing outside the notebook instead of navigating within it.**
- Where that metric comes from — either:
  - An **extension**: name the extension, note it also ships log records to Grail, include the log volume from Step 6.4
  - An **OpenPipeline metric extraction rule**: name the pipeline and processor, explain that Dynatrace extracted this metric directly from the log stream
- The payoff: when this detector fires, the log evidence that produced the metric is already in Grail alongside the spike — no extra configuration required

This subsection tells the strongest log-alerting story in the tenant. Make it concrete with actual metric keys, extension or pipeline names, and volume figures — generic language defeats the purpose.

**Tier 3 — Log-adjacent:** Collect all log-adjacent detectors under `### Log-Adjacent Detection`. One introductory sentence, then a table:

```markdown
| Detector | Entities Monitored | Log Sources Present |
|---|---|---|
| [Detector name]({TENANT}/ui/intent/dynatrace.settings/open_settings#{URL_ENCODED_JSON}) | entity description | specific log sources from Step 1 inventory |
```

Every detector name in this table must be a working hyperlink using the intent URL format above. "Log Sources Present" should name real sources from the audit — not a generic label like "OneAgent logs". Use technology names and file-path fragments specific to the entity being monitored.

**Active Problems subsection** — always include, even when there are no active problems. Use `### Active Problems` as the heading. Reference the live DQL section below rather than stating a static snapshot date:

```markdown
### Active Problems

See the live section below for currently firing alerts from these detectors.
The [Problems app]({TENANT}/ui/apps/dynatrace.davis.problems) shows the full list.
```

---

### Section 6 — `dql`: Recent Davis Problems from Log Detectors (live)

**Section title (use exactly):** `Recent Problems from Log-Driven Detectors`

Show all problems over the notebook's default timeframe (7d) that were triggered by one of the Section 5 detectors. Use the `expand + lookup` join to link `dt.davis.problems` back to `dt.davis.events` — this is the only way to scope problems to specific detector objectIds while still having a `display_id` for a direct problem link.

```dql
fetch dt.davis.problems, from:now()-7d
| expand eventId = dt.davis.event_ids
| lookup [
    fetch dt.davis.events, from:now()-7d
    | filter dt.settings.schema_id == "builtin:davis.anomaly-detectors"
    | filter in(dt.settings.object_id, {
        "ENCODED_ID_1",
        "ENCODED_ID_2"
      })
    | fields event.id, dt.settings.object_id
    | dedup event.id
  ], sourceField: eventId, lookupField: event.id, fields: {dt.settings.object_id}
| filter isNotNull(dt.settings.object_id)
| dedup event.id
| fieldsAdd problemLink = concat("[", display_id, "](https://{TENANT_DOMAIN}/ui/apps/dynatrace.davis.problems/problem/", event.id, "?from=now%28%29-7d&to=now%28%29)")
| fields problemLink, event.name, event.status, event.start, event.end
| sort event.start desc
| limit 50
```

Key points:
- `dt.davis.problems` has `display_id` (format: `P-26087073`) but no `dt.settings.object_id`
- `dt.davis.events` has `dt.settings.object_id` but no `display_id`
- The join works via `dt.davis.problems.dt.davis.event_ids` (array of event IDs) ↔ `dt.davis.events.event.id`
- `dedup event.id` collapses rows when a problem had multiple events (one problem → one row)
- `problemLink` is a markdown link: `display_id` as the link text, `event.id` (the Grail internal ID like `9185406769873607582_1787155200000V2`) in the URL path — NOT `display_id`
- URL path is `/problem/` (singular), not `/problems/` (plural)
- Replace `{TENANT_DOMAIN}` with the literal tenant hostname (e.g. `puc26036.apps.dynatrace.com`) — this is a DQL string literal embedded in the notebook, not a variable
- The `objectId` values in the `in()` set are the same strings used in the Section 5 detector deep-links — populate them from Step 5.1 results for only the log-connected detectors (tiers 1, 2, 3)

Set `"visualization": "table"`, `"showInput": false`.

**Required `visualizationSettings`** — the `problemLink` column must be rendered as markdown, not plain text:

```json
{
  "autoSelectVisualization": false,
  "chartSettings": {},
  "table": {
    "columnTypeOverrides": [
      {
        "disableRemoval": false,
        "fields": ["problemLink"],
        "id": 2342322.800000012,
        "value": "markdown"
      }
    ]
  }
}
```

---

### Section 7 — `markdown`: OpenPipeline

**Section heading (use exactly):** `## OpenPipeline Configuration`

Assemble this section entirely from the data collected in Step 6. No additional API calls or DQL queries here.

**Table** — one row per pipeline, pipeline-centric (not source-centric). Use the display names from Step 6.1, volumes from Step 6.4, ingest sources from Step 6.5, explore links from Step 6.6, and processor summaries from Step 6.1:

```markdown
## OpenPipeline Configuration

| Pipeline | Type | Ingest Sources | Volume (7d) | Buckets |
|---|---|---|---|---|---|
| [default]({link}) | Built-in | 945M | `default_logs` | built-in | OneAgent (file-tailed), Azure Event Hub, ... |
| [SQL Server]({link}) | Ready-made | 4.97M | `default_database_monitoring` | dql, fieldsAdd, metricExtraction (sql-server.locks.*), bucketAssignment | SQL Server extension |
...
```

The **Buckets** column lists all buckets a pipeline routes to (from `bucketAssignment` processors in `value.storage.processors[]`; if absent, the pipeline uses `default_logs`). Comma-separate multiple buckets.

The **Processors** column uses the processor summary built in Step 6.1 — abbreviated type names, comma-separated, processing stage first then storage stage. For `metricExtraction` entries include the metric key or key prefix in parentheses. For the built-in `logs:default` pipeline (not in the API), write `built-in`. For custom pipelines not accessible via the API, write `unknown`.

**After the table**, include:
1. A note on pipelines showing `—` volume (configured but receiving no traffic in the audit window).
2. Bucket retention and billing model, from Step 6.2. If all log buckets share the same model (common), state it once as a callout rather than adding a column. The billing model values are: `includedQueryLimitDays = 0` → usage-based (pay per query); `> 0` → retained with included queries (quota = GiB retained × 15 per 24h).
3. **Named sub-sections for each pipeline** — use `### {Display Name}` (e.g. `### SQL Server`, `### Oracle Database`) for every pipeline that has metric extraction processors OR that ships both metrics and logs (i.e. extension pipelines). Each sub-section briefly describes what the pipeline does, the buckets it routes to, and the metric keys it extracts (if any). **Do not attempt to link to these sub-sections from Section 5 using `#anchor` fragments — Dynatrace notebooks render those as external URLs rather than in-page navigation.**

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

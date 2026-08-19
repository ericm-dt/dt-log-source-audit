# OpenPipeline Data Collection (Step 6 Detail)

Collect all pipeline configuration and volume data before writing either output document. Both `se-logs-summary-internal.md` and the notebook's anomaly and OpenPipeline sections depend on this data.

---

## Schema overview

| Schema ID | What it contains |
|---|---|
| `builtin:openpipeline.logs.pipelines` | Per-pipeline processor configuration — the primary schema for this skill |
| `builtin:openpipeline.logs.routing` | Ingest routing rules (which pipeline a record is sent to) |
| `builtin:openpipeline.logs.ingest-sources` | Ingest source definitions |
| `builtin:openpipeline.logs.pipeline-groups` | Pipeline groups: a **base pipeline** provides shared processors that run before/after all member pipelines; **member pipelines** add purpose-specific logic. If a pipeline is a member, its effective processor list includes both its own processors and the base pipeline's — the Settings API only returns the member pipeline's own processors. Query this schema separately to find base pipelines and their processors. |
| `builtin:openpipeline.logs.data-forwarding` | Data forwarding rules |

**Platform-managed processors:** The OpenPipeline UI may show processors that none of the above schemas return. These are Dynatrace-managed product features injected at runtime (e.g. the "Stores queries, configuration, and metadata for the Databases app" bucket assignment in database extension pipelines). Only document what the Settings API returns.

---

## Phase types

| Phase field | UI label | Description |
|---|---|---|
| `processing.processors[]` | Processing | DQL transforms, field adds/renames/removes, sampling, Davis event generation |
| `smartscapeNodeExtraction.processors[]` | Entity Extraction | Creates Smartscape entity nodes from log attributes |
| `smartscapeEdgeExtraction.processors[]` | Topology Edge Extraction | Creates relationship edges between Smartscape entities (network topology, belongs_to). Present in SNMP, Cisco, and definity pipelines |
| `storage.processors[]` | Storage | Bucket assignment — routes records to a named Grail bucket |
| `metricExtraction.processors[]` | Metric Extraction | Emits a metric key computed from log content |
| `dataExtraction.processors[]` | Data Extraction | Extracts structured data fields |
| `securityContextEnrichment.processors[]` | Security Context | Enriches logs with security context |

---

## Step 6.1 — Fetch all pipeline IDs and display names

```bash
dtctl get settings --schema builtin:openpipeline.logs.pipelines -A -o json
```

Required scope: `settings:objects:read`. The `-A` flag returns a structured JSON envelope; `result` is a direct array. Each item has:
- `value.customId` — the pipeline's ID suffix (prefix with `logs:` to get the full pipeline ID used in `dt.openpipeline.pipelines`)
- `value.displayName` — the user-friendly name shown in the OpenPipeline UI
- `value.storage.processors[]` — storage stage processors; look for type `bucketAssignment` to find which Grail bucket(s) the pipeline routes to. If absent, the pipeline uses `default_logs`.
- `value.processing.processors[]` — processing stage processors. Record the `type` field for each: `dql`, `fieldsAdd`, `fieldsRename`, `fieldsRemove`, `metricExtraction`, `davisEvent`, `noSampling`.
- `value.smartscapeEdgeExtraction.processors[]` — topology edge extraction; present in network/integration pipelines (SNMP, Cisco, definity).

For each pipeline, build a **processor summary**: comma-separate the type names in stage order (processing stage first, then storage stage). For `metricExtraction` entries, also record the emitted metric key. Example: `"dql, fieldsAdd, metricExtraction (sql-server.locks.waitTime.count), bucketAssignment"`.

**The built-in `logs:default` pipeline never appears in this API — add it manually as Built-in type with bucket `default_logs`.** Custom pipelines visible in the UI but missing here are manually-created; note their ID cannot be retrieved programmatically.

## Step 6.2 — Fetch bucket definitions

```bash
dtctl get buckets -A -o json
```

Required scope: `storage:bucket-definitions:read`. Filter to log buckets (`"table": "logs"`). For each bucket:
- `bucketName` — join key for the pipeline table
- `retentionDays` — how long records are stored
- `includedQueryLimitDays`: `0` → usage-based (pay per query); `> 0` → retained with included queries (quota = GiB retained × 15 per 24h)

## Step 6.3 — Extract metric extraction keys

For each pipeline from Step 6.1, scan `value.processing.processors[]` for processors that emit metrics. Look for type `metricExtraction` (and any type whose schema indicates it writes a metric key or event). For each such processor, record:
- The pipeline `value.customId` (prefixed with `logs:`)
- The processor's emitted metric key or event name

Build a lookup table: **metric key → pipeline ID**. Used in Step 5.1 to classify anomaly detectors as log-derived.

## Step 6.4 — Get volume per pipeline

```dql
fetch logs, from:now()-7d, scanLimitGBytes: -1
| fieldsAdd pipeline = arrayFirst(dt.openpipeline.pipelines)
| summarize total = count(), by: {pipeline}
| sort total desc
```

Pipelines with zero records are configured but receiving no traffic. Mark their volume as `—`.

## Step 6.5 — Get ingest sources per pipeline

```dql
fetch logs, from:now()-7d, scanLimitGBytes: -1
| fieldsAdd pipeline = arrayFirst(dt.openpipeline.pipelines)
| summarize total = count(), by: {pipeline, dt.openpipeline.source}
| sort total desc
```

Group results by pipeline to get the list of sources flowing through each.

## Step 6.6 — Build the explore link for each pipeline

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

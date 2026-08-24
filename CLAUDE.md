# dt-log-source-audit skill

This repository contains a single Claude Code skill (`skill.md`) that audits log collection in a Dynatrace tenant and produces two output documents.

## What the skill produces

- **`se-logs-summary-internal.md`** — offline inventory for internal/analyst use: all technologies, dashboards, anomaly detectors, pipeline configs, and coverage gaps
- **`logs-inventory-notebook.json`** — customer-facing Dynatrace Notebook, positive showcase only, deployed via `dtctl apply`

## Skill dependency

**Load the `dt-app-notebooks` plugin skill before writing Output B.** It contains the authoritative notebook JSON schema, DQL validation steps, and the `dtctl apply` deployment workflow. The notebook format is: `{"name": "...", "type": "notebook", "content": {"version": "7", "sections": [...]}}`.

## Tooling conventions

All Dynatrace interaction uses the [dynatrace-for-ai](https://github.com/Dynatrace/dynatrace-for-ai/) ecosystem. No `curl` calls.

| Operation | Tool |
|---|---|
| DQL queries | MCP `execute-dql` (primary), `dtctl exec query -A -o json` (fallback) |
| Active problems | MCP `query-problems` / `get-problem-by-id` |
| Dashboard listing | `dtctl get documents --type dashboard -A -o json` |
| Dashboard content | `dtctl get dashboard {ID} -A -o json` |
| Anomaly detectors | `dtctl get anomaly-detectors -A -o json` |
| Pipeline configs | `dtctl get settings --schema builtin:openpipeline.logs.pipelines -A -o json` |
| Bucket definitions | `dtctl get buckets -A -o json` |

Always pass `-A` to dtctl commands. Both MCP and dtctl read `DT_ENVIRONMENT` and `DT_PLATFORM_TOKEN`.

## Execution order

Steps are numbered by topic, not always strict execution order. The key dependency:

**Run Step 6 (OpenPipeline data) before Step 5.1 (anomaly detector classification).** Step 5.1's tier-2 classification requires the metric extraction lookup table built in Step 6.3.

## Structural rules

**Data collection is separate from output generation.** Every query and API call belongs in Steps 1–7. Output sections (Output A and Output B) only assemble and format data already collected — they contain no queries or API calls of their own, except for DQL queries that are embedded *as content* in notebook tiles (not executed by the agent).

If you find a query inside an output section that the agent needs to execute to build the output, move it to the appropriate data collection step.

**Never use existing files as data sources.** All audit data (anomaly detectors, log volumes, entity IDs, pipeline configs, dashboard content) must come from live API calls and DQL queries on the target tenant. Do not read:
- `se-logs-summary-internal.md` or `logs-inventory-notebook.json` from any directory — these are outputs, not inputs
- Files from `archive/`, `examples/`, or sibling tenant directories
- Any tenant-specific data from adjacent or parent directories

Every tenant has different data. Reading output from a prior run on any other tenant produces contaminated results — entity IDs, detector names, and volume figures that belong to a different customer.

## Anomaly detector classification (Step 5.1)

Three tiers, checked in order — first match wins:

1. **Log-direct** — detector DQL contains `fetch logs`. Omit this subsection from the notebook if none found.
2. **Log-derived metric** — metric key matches an active extension namespace OR appears in the Step 6.3 metric extraction lookup table. This is the most valuable story to tell — be specific: name the metric, the source, and the log volume.
3. **Log-adjacent** — detector fires on an entity that has active log collection. Table with specific log sources, not generic labels.
4. **No log connection** — omit from notebook, include in `se-logs-summary-internal.md` only.

## Notebook section structure

| # | Type | Content | Data source |
|---|---|---|---|
| 1 | markdown | Intro + usage dashboard link | — |
| 2 | dql | Technology table (live) | Runs live in Dynatrace |
| 3 | markdown | APM Correlation | Step 1 Path D (verified service IDs + resolved names) |
| 4 | markdown | Log-Powered Dashboards | Step 4 (specific descriptions, cross-linked) |
| 5 | markdown | Anomaly Detection | Step 5.1 + Step 6.3 |
| 6 | dql | Active Problems (live) | Runs live in Dynatrace |
| 7 | markdown | OpenPipeline | Step 6.1–6.5 |

Section 2 and Section 6 contain DQL that the *customer* runs inside Dynatrace — the agent writes these queries into the JSON, not executes them.

## Known gotchas

- **`"visualization"` must be inside `state`, not at the section top level.** The Notebooks app reads `visualization` from `state.visualization`. If placed at the section top level instead, `columnTypeOverrides`, `rowDensity`, and other table settings are silently ignored — the section renders with default styling. Also required for correct rendering: `drilldownPath: []`, `filterSegments: []`, `previousFilterSegments: []` at section level; `state.input.timeframe`; `state.davis` block. Use UUIDs for section `id` values, not simple integers.

- **`columnTypeOverrides` `id` values must be unique across the entire notebook.** The `id` is an opaque float generated by the Dynatrace UI frontend (JavaScript `Math.random()`-style). If two sections share the same `id`, the second override is silently ignored on import. Use a distinct arbitrary float for each override across all sections — e.g. `1000001.0`, `1000002.0`. The technology table uses `8290397.6000000015` for `viewLink`; any different value works for other sections.

- **In-page anchor links (`#heading`) don't work in Dynatrace notebooks.** They render as full page URLs (appending the fragment to the tenant base URL) instead of navigating within the notebook. Use plain inline code for metric keys; do not attempt to link Section 5 tier-2 metrics to Section 7 sub-headings via anchors.

- **UI import expects bare content format; `dtctl apply` expects the outer wrapper.** `dtctl apply` needs `{"name": "...", "type": "notebook", "content": {...}}`. UI import needs the content object directly at the top level: `{"version": "7", "defaultTimeframe": {...}, "sections": [...]}`. Using the wrapped format for UI import causes "The uploaded document is not a valid notebook." `dtctl apply --dry-run` passes either way — it only validates JSON structure, not the UI import format.

- **`dt.davis.problems` has `display_id`; `dt.davis.events` has `dt.settings.object_id`. Neither table has both.** To scope Section 6 to specific detectors AND produce a problem deep-link, use the `expand + lookup` join: expand `dt.davis.problems.dt.davis.event_ids`, lookup against `dt.davis.events` filtered by `dt.settings.object_id`, then `dedup event.id` to collapse back to one row per problem. Problem URL format: `{TENANT}/ui/apps/dynatrace.davis.problems/problem/{event.id}?from=now%28%29-7d&to=now%28%29` — note `/problem/` singular, `event.id` (the Grail internal ID like `9185406769873607582_1787155200000V2`) in the path, and `display_id` as the link text. The `problemLink` column requires `columnTypeOverrides` with `"value": "markdown"` in `visualizationSettings.table` to render as a clickable link.

- **The OpenPipeline UI may show processors that no public API returns.** Dynatrace injects some processors automatically (e.g. the "Stores queries, configuration, and metadata for the Databases app" bucket assignment visible in database extension pipelines) as platform-managed product features. These are not returned by `builtin:openpipeline.logs.pipelines`, the Technology API (`/platform/openpipeline/v1/technologies`), or the now-EOL'd Configurations API. Only document what the Settings API actually returns — do not hardcode platform-managed processors observed in the UI. Note: `builtin:openpipeline.logs.pipeline-groups` defines pipeline groups — a base pipeline holds shared processors that run for all member pipelines; member pipelines add purpose-specific logic. If a pipeline is a member pipeline, its full effective processor list spans both layers; the Settings API for `builtin:openpipeline.logs.pipelines` only returns the member pipeline's own processors.

- **Service entity IDs in log records are stale.** `takeFirst(dt.entity.service)` returns the ID at ingestion time. The entity may have been re-created with a new ID since then. Always resolve through `fetch dt.entity.service, from:now()-30d` — first by ID, then by name if the ID lookup returns empty. Never use the log-record ID directly in a link without entity-store verification.
- **`fetch dt.entity.service` without `from:now()-30d` misses inactive entities.** The default 7d window drops entities that haven't been seen recently. Always specify the 30d window for service ID resolution.

## Key design decisions (for context when editing)

- **No "View in Logs" column in the APM table** — the Service Logs link is sufficient navigation
- **Pipeline table is pipeline-centric, not source-centric** — one row per pipeline
- **`-A` flag on all dtctl calls** — structured JSON envelope for agent consumption
- **Log Usage Dashboard link in intro** — fixed path available on every tenant: `{TENANT}/ui/apps/dynatrace.dashboards/dashboard/dynatrace.logs.usage-logs`
- **Settings deep-links use intent URL** — `/ui/apps/dynatrace.settings/settings/` path is broken; use `/ui/intent/dynatrace.settings/open_settings#` with URL-encoded JSON

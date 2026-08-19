# Output B — Notebook Section Templates

Full templates for each section of `logs-inventory-notebook.json`. Assemble from the data collected in Steps 1–7. Do not read from archive/ or examples/.

---

## DQL section JSON structure

Both DQL sections use this JSON skeleton:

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
      "autoSelectVisualization": false,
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

Optional section fields (`drilldownPath`, `filterSegments`, `previousFilterSegments`, `showTitle`) and optional `state` fields (`davis`, `state.input.timeframe`) are all valid — the UI accepts them. Do NOT invent fields not shown in the reference.

- `"showInput": false` — hides the query pane for a clean presentation view
- `"autoSelectVisualization": true` — lets Dynatrace choose the best visualization; set to `false` and add `"visualization": "<type>"` when a specific chart type is required
- The notebook's `defaultTimeframe` applies to all DQL sections; do not override it per-section

---

## Section 1 — `markdown`: Log Intelligence intro

The `##` heading and 2–3 sentence intro paragraph only. **No static table** — the table is produced dynamically by the DQL section that follows.

Include a link to the tenant's Log Usage Dashboard:

```
{TENANT}/ui/apps/dynatrace.dashboards/dashboard/dynatrace.logs.usage-logs
```

Place this as a single sentence at the end of the intro paragraph, e.g.: *"For live usage data, see the [Log Usage Dashboard]({link})."*

---

## Section 2 — `dql`: Technology table with volume, %, and Logs Explorer links

Set `"showInput": false`, `"visualization": "table"`.

→ See `references/dql-patterns.md` for the full query, filterExpr patterns, deeplink format, null semantics, and `visualizationSettings`.

**Column display names cannot be set via JSON** — rename manually after importing: right-click each column header → Rename. Suggested names: `technology` → Technology, `ingestPath` → Collection Path, `total` → Log Records (7d), `viewLink` → Explore.

---

## Section 3 — `markdown`: APM Correlation

**Section heading (use exactly):** `## Logs in Context: APM Correlation`

Followed by a one-sentence intro naming how many service-correlated sources were found, then a `### Service-Correlated Log Sources` sub-heading.

**Table:** one row per service entity (not per log file). If the same `log.source` appears across multiple process groups that each map to different service entities, that produces one row per service — correct and expected.

Columns: `Log Source | Service | Log Volume (7d, correlated) | Service Logs`

Assemble entirely from the Path D data collected in Step 1. No additional queries here.

**Log Source cell:** `log.source` value + process group name in parentheses, e.g. `emoms.log (SOAGNRL_DOMAIN AdminServer)`. Escape underscores with `\_` in markdown.

**Service cell:** The `service_name` resolved in Step 1 Path D — the full display name.

**Service Logs cell:** A Markdown hyperlink — `[Open in Services](URL)` — using the **actual `service_id`** from Step 1 Path D. Do not write placeholder text. The URL format:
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

The `Service Logs` cell must be a working Markdown hyperlink with the real `SERVICE-XXXXXXXXXXXXXXXX` ID. A cell containing only text is incorrect.

---

## Section 4 — `markdown`: Log-Powered Dashboards

Assemble from the log-using dashboards identified in Step 4. One row per dashboard that contained a `fetch logs` tile.

```
| Dashboard | What it shows |
|---|---|
| [Name]({TENANT}/ui/apps/dynatrace.dashboards/dashboard/{UUID}) | One-sentence description. |
```

**Writing the description:** Avoid generic labels. Draw from the DQL tile content fetched in Step 4 and cross-reference against the rest of the audit data:

- Name the **actual log sources or technologies** visible in the dashboard's queries
- Include a **volume signal** where it adds context (e.g. "4.9M log records/week")
- Call out **trace correlation** if the dashboard's DQL uses `trace_id` or links to spans
- Note **connections to other audit findings** where they exist (e.g. "same SQL Server agent drives the EMO-MES-QA Query Lock anomaly detector")

**Ordering:** Most informative first — lead with dashboards covering high-volume sources or with cross-signal connections. Generic explorers last.

---

## Section 5 — `markdown`: Anomaly Detection

**Section heading (use exactly):** `## Anomaly Detection Powered by Log Data`

Open with one sentence giving the total count of configured detectors and how many are log-connected (tiers 1 + 2 + 3 from Step 5.1). Example: *"13 Davis anomaly detectors are configured in this tenant. Of these, 10 monitor entities where logs are actively being collected…"*

Structure the body using the three-tier classification from Step 5.1 (→ see `references/anomaly-detectors.md` for tier definitions). Omit tier-4 detectors entirely from this section.

**Detector link format — required for every detector name.** Every detector name must be a Markdown hyperlink (→ see `references/anomaly-detectors.md` for the intent URL format). A plain text detector name with no hyperlink is incorrect.

**Tier 1 — Log-direct:** `### Log-Direct Detection` subsection. These detectors issue DQL queries directly against `fetch logs`. Give each a linked name, the DQL expression it uses, and what it detects. Omit if none exist.

**Tier 2 — Log-derived metrics:** `### Detection from Log-Derived Metrics` subsection. Give each detector its own named callout paragraph using a **bold linked name**. The paragraph must explain:
- The specific metric key being monitored, as inline code (e.g. `` `sql-server.locks.waitTime.count` ``)
- Where that metric comes from (extension or OpenPipeline metric extraction rule)
- The payoff: the log evidence is already in Grail alongside the spike

**Note:** Do not use in-page anchor links (`#heading`) to link to Section 7 — Dynatrace notebooks render these as full page URLs instead of navigating within the notebook.

**Tier 3 — Log-adjacent:** `### Log-Adjacent Detection` subsection. One intro sentence, then a table:

```markdown
| Detector | Entities Monitored | Log Sources Present |
|---|---|---|
| [Detector name]({intent URL}) | entity description | specific log sources from Step 1 inventory |
```

**Active Problems subsection** — always include, even when there are no active problems:

```markdown
### Active Problems

See the live section below for currently firing alerts from these detectors.
The [Problems app]({TENANT}/ui/apps/dynatrace.davis.problems) shows the full list.
```

---

## Section 6 — `dql`: Recent Davis Problems from Log Detectors (live)

**Section title (use exactly):** `Recent Problems from Log-Driven Detectors`

Set `"visualization": "table"`, `"showInput": false`.

→ See `references/dql-patterns.md` for the full DQL query and `visualizationSettings`.

The `objectId` values in the `in()` set come from Step 5.1 — include only log-connected detectors (tiers 1, 2, 3).

---

## Section 7 — `markdown`: OpenPipeline

**Section heading (use exactly):** `## OpenPipeline Configuration`

Assemble from the data collected in Step 6. No additional API calls or DQL queries here.

**Table** — one row per pipeline:

```markdown
## OpenPipeline Configuration

| Pipeline | Type | Ingest Sources | Volume (7d) | Buckets |
|---|---|---|---|---|
| [default]({link}) | Built-in | OneAgent (file-tailed), Azure Event Hub, ... | 945M | `default_logs` |
| [SQL Server]({link}) | Ready-made | SQL Server extension | 4.97M | `default_database_monitoring` |
...
```

Column details:
- **Pipeline**: display name from Step 6.1, linked to the pipeline explore URL from Step 6.6
- **Type**: Built-in / Ready-made / Custom
- **Ingest Sources**: from Step 6.5 (sources flowing through each pipeline)
- **Volume (7d)**: from Step 6.4; use `—` for pipelines with zero traffic
- **Buckets**: from `bucketAssignment` processors in `value.storage.processors[]`; if absent, use `default_logs`

**After the table**, include:
1. A note on pipelines showing `—` volume (configured but receiving no traffic in the audit window).
2. Bucket retention and billing model from Step 6.2. State once as a callout if all buckets share the same model.
3. **Pipeline Details sub-section** — one `#### {Pipeline Name}` heading per pipeline (with `---` separator between pipelines). Under each, list each phase with its processors:

   - **Bold** phase label (e.g. **Processing**, **Storage**, **Metric Extraction**)
   - One bullet per processor: `` `type`: description ``
   - For bucket assignments: `` `bucketAssignment`: `bucket_name` — description ``

**Do not attempt to link to these sub-sections from Section 5 using `#anchor` fragments** — Dynatrace notebooks render those as external URLs rather than in-page navigation.

# Output B — Notebook Section Templates

Full templates for each section of `logs-inventory-notebook.json`. Assemble from the data collected in Steps 1–7. Do not read from archive/ or examples/.

---

## DQL section JSON structure

Both DQL sections use this JSON skeleton. **Use this structure exactly** — field placement matters. `visualization` must be inside `state`, not at the section top level, or column overrides and row density will be silently ignored.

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
      "timeframe": {
        "from": "now()-7d",
        "to": "now()"
      },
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
    "visualization": "table",
    "davis": {
      "includeLogs": true,
      "davisVisualization": {
        "isAvailable": true
      }
    }
  }
}
```

Key placement rules:
- `"visualization": "table"` belongs inside `state`, **not** at the section top level
- `drilldownPath`, `filterSegments`, `previousFilterSegments` belong at the section top level
- `state.input.timeframe` sets the query window explicitly (matches the notebook default)
- `state.davis` is required for the app to recognize the section correctly
- Section `id` should be a UUID, not a simple integer string

---

## Section 1 — `markdown`: Log Intelligence intro

The `##` heading and 2–3 sentence intro paragraph only. **No static table** — the table is produced dynamically by the DQL section that follows.

Include a link to the tenant's Log Usage Dashboard:

```
{TENANT}/ui/apps/dynatrace.dashboards/dashboard/dynatrace.logs.usage-logs
```

Place this as a single sentence at the end of the intro paragraph, e.g.: *"For live usage data, see the [Log Usage Dashboard]({link})."*

Include a generated timestamp on its own line below the intro paragraph:

```
*Generated: YYYY-MM-DD HH:MM UTC · N-day lookback*
```

Use the actual current date and time (UTC) and the lookback window used for the audit.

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

**Log Source cell:** `log.source` value + process group name in parentheses, e.g. `appserver.log (PROD\_DOMAIN AppServer)`. Escape underscores with `\_` in markdown.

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
| appserver.log (PROD\_DOMAIN AppServer) | HTTP requests on PROD\_DOMAIN AppServer | 158 records | [Open in Services](https://{TENANT}/ui/apps/dynatrace.services/explorer/services?perspective=performance&sidebarOpen=false&detailsId=SERVICE-XXXXXXXXXXXXXXXX&detailsTab=logs&sort=healthIndicators%3Adescending) |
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
- Note **connections to other audit findings** where they exist (e.g. "the same extension that ships these logs also drives the [detector name] anomaly detector")

**Ordering:** Most informative first — lead with dashboards covering high-volume sources or with cross-signal connections. Generic explorers last.

---

## Section 5 — `markdown`: Anomaly Detection

**Section heading (use exactly):** `## Anomaly Detection Powered by Log Data`

Open with one sentence giving the total count of configured detectors and how many are log-connected (tiers 1 + 2 + 3 from Step 5.1). Example: *"13 Davis anomaly detectors are configured in this tenant. Of these, 10 monitor entities where logs are actively being collected…"*

Structure the body using the three-tier classification from Step 5.1 (→ see `references/anomaly-detectors.md` for tier definitions). Omit tier-4 detectors entirely from this section.

**Detector link format — required for every detector name.** Every detector name must be a Markdown hyperlink (→ see `references/anomaly-detectors.md` for the intent URL format). A plain text detector name with no hyperlink is incorrect.

**Tier 1 — Log-direct:** `### Log-Direct Detection` subsection. These detectors issue DQL queries directly against `fetch logs`. Give each a linked name, the DQL expression it uses, and what it detects. Omit if none exist.

**Tier 2 — Log-derived metrics:** `### Detection from Log-Derived Metrics` subsection. Give each detector its own named callout paragraph using a **bold linked name**. The paragraph must explain:
- The specific metric key being monitored, as inline code (e.g. `` `{extension.metric.key}` ``)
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
| [{Pipeline Name}]({link}) | Ready-made | {extension name} | {volume} | `{bucket}` |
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
3. **Pipeline Details sub-section** — one `#### {Pipeline Name}` heading **per pipeline** (same order as the table), separated by `---`. Every pipeline gets its own section — including extension-managed ones. Do not group pipelines together.

   Under each heading, list each phase that has at least one processor returned by the Step 6.1 Settings API. Phase labels in bold; one bullet per processor in `` `type`: description `` format.

   **Exact format:**

   ```markdown
   #### {Pipeline Display Name}

   **Processing**
   - `dql`: Parses {field} to extract {what it extracts}
   - `fieldsAdd`: Enriches records with {what field/value}
   - `davisEvent`: Generates Davis problems for {condition}

   **Entity Extraction**
   - `smartscapeNodeExtraction`: Creates {entity type} nodes from {attribute}

   **Topology Edge Extraction**
   - `smartscapeEdgeExtraction`: Links {source} to {target} based on {attribute}

   **Metric Extraction**
   - `metricExtraction`: Emits `` `{metric.key}` `` from {log field}

   **Storage**
   - `bucketAssignment`: `{bucket_name}` — {retention} days, {billing model}

   ---
   ```

   Rules:
   - Omit phases that have zero processors in the API response (e.g. if a pipeline has no `metricExtraction` processors, skip the Metric Extraction heading)
   - If the Settings API returns no processors at all for a pipeline (common for extension-managed pipelines that use only platform-managed processors), write a single note instead: *Processors are platform-managed and not returned by the Settings API.*
   - Descriptions are written from the API data — the `type` field is verbatim; the description is a one-line plain-English summary of what that processor does for this specific pipeline (e.g. which log field it reads, which metric it emits, which bucket it routes to)
   - For bucket assignments, append the retention period and billing model from Step 6.2: `{bucket_name}` — {N}-day retention, {usage-based / quota-based}
   - The built-in `default` pipeline has no Settings API entry — use: *Built-in pipeline. Receives all records not matched by a routing rule. Uses `default_logs` bucket.*

**Do not attempt to link to these sub-sections from Section 5 using `#anchor` fragments** — Dynatrace notebooks render those as external URLs rather than in-page navigation.

# DQL Patterns Reference

Full DQL queries and patterns for notebook Sections 2 and 6.

---

## Section 2 — Technology table DQL

Set `"showInput": false`, `"visualization": "table"`.

**Performance pattern — aggregate first, classify second.** Raw log records can exceed scan limits; grouping by key fields first reduces the working set before the classification `if` chain runs.

**Nesting depth limit: ≤ 12 `if()` calls per `fieldsAdd` block.** Split into sequential `fieldsAdd` blocks when a tenant has more than ~12 distinct technologies.

**Always build the full explicit query using Step 1 data.** Do not use a generic fallback — that produces raw field values as technology labels. By the time Output B is written, all tenant log sources are known from Step 1.

**Query structure:**

```dql
fetch logs, from:now()-7d
| summarize count = count(), by: {dt.extension.name, dt.da.source, log.source, dt.process_group.detected_name, dt.smartscape_source.type, dt.source_entity, dt.source_entity_type, dt.openpipeline.source}
| fieldsAdd _ext = if(isNotNull(dt.extension.name), dt.extension.name,
    else: if(contains(dt.openpipeline.source, "extension:"), replaceString(dt.openpipeline.source, "extension:", ""),
    else: null))
| fieldsAdd technology = if(
    _ext == "com.dynatrace.extension.{ext-id-a}", "Technology A",
  else: if(_ext == "com.dynatrace.extension.{ext-id-b}", "Technology B",
  // ... one branch per technology discovered in Step 1 ...
  else: if(isNotNull(dt.da.source) AND isNull(log.source), "Azure (Unclassified)",
  else: if(isNotNull(dt.process_group.detected_name), dt.process_group.detected_name,
  else: if(isNotNull(log.source), log.source,
  else: "Other")))))
| summarize total = sum(count), by: {technology, ingestPath = dt.openpipeline.source}
| sort total desc
| limit 40
| fieldsAdd filterExpr = if(technology == "Technology A", "dt.openpipeline.source == \\\"extension:com.dynatrace.extension.{ext-id-a}\\\"",
  // ... one branch per technology ...
  else: "")
| fieldsAdd encodedJson = encodeUrl(concat("{\"version\":0,\"data\":{\"queryConfig\":{\"query\":\"fetch logs | filter ", filterExpr, "\"},\"showDqlEditor\":true}}"))
| fieldsAdd encodedJson = replaceString(encodedJson, "+", "%20")
| fieldsAdd viewLink = if(filterExpr != "", concat("[View in Logs]({TENANT}/ui/apps/dynatrace.logs/#", encodedJson, ")"), else: "")
| fields technology, ingestPath, total, viewLink
```

**`ingestPath` is `dt.openpipeline.source` — use it directly without remapping.** The raw source value (e.g. `extension:com.dynatrace.extension.{ext-id}`, `OneAgent`, `azure-event-hub`) is the precise, verifiable collection path.

---

### Deeplink format — version 0 DQL query

Use the version 0 hash-fragment format with a full DQL query. This supports all DQL operators and avoids the filter bar's `=`-only limitation.

```dql
| fieldsAdd encodedJson = encodeUrl(concat("{\"version\":0,\"data\":{\"queryConfig\":{\"query\":\"fetch logs | filter ", filterExpr, "\"},\"showDqlEditor\":true}}"))
| fieldsAdd encodedJson = replaceString(encodedJson, "+", "%20")
| fieldsAdd viewLink = if(filterExpr != "", concat("[View in Logs](https://TENANT/ui/apps/dynatrace.logs/#", encodedJson, ")"), else: "")
```

**`\\\"` produces `\"` in DQL output.** Use `\\\"` wherever you need a JSON-escaped quote inside the filterExpr value:
```dql
"matchesPhrase(log.source, \\\"app_service\\\")"
// DQL string value: matchesPhrase(log.source, \"app_service\")
// Embeds cleanly in JSON: {"query":"... | filter matchesPhrase(log.source, \"app_service\")"}
```

---

### filterExpr patterns

**filterExpr conditions must match the technology classification conditions exactly.** If they differ, the row count in the table will not match the count returned by the Logs Explorer link.

**Every explicit technology branch must have a corresponding filterExpr branch.** A technology that is named in the `technology` `if()` chain but omitted from `filterExpr` will silently produce a row with no link. Before writing the query, verify that every named technology (e.g. "Sensitive Data Center", "Payment Service") appears in both chains.

**Catch-all branches must be made explicit.** The catch-all Azure branch relies on ordering; rewrite it as an explicit condition for filterExpr: `isNotNull(dt.da.source) AND isNull(log.source)`.

**Process group catch-all — use a dynamic filterExpr.** When the technology name was derived from `dt.process_group.detected_name`, the field value at that point in the query *is* the process group name, so a dynamic filter can be built from it. Add this as the final catch-all branch in the filterExpr chain (before the empty-string else):

```dql
else: if(technology != "Other", concat("matchesPhrase(dt.process_group.detected_name, \\\"", technology, "\\\")"), else: "")
```

This gives every process-group-classified row a working Logs Explorer link without requiring an explicit branch per process group.

**DQL null semantics — do not use `NOT (field == value OR ...)`** for records that may have a null field. `NOT (null == "X")` evaluates to null in DQL, silently excluding those records. Use `isNull(field)` or `NOT in(field, {...})` instead.

| Technology pattern | filterExpr |
|---|---|
| Extension-based | `dt.openpipeline.source == \\\"extension:com.dynatrace.extension.{name}\\\"` |
| Azure named log type | `isNotNull(dt.da.source) AND (log.source == \\\"LogTypeName\\\" OR ...)` |
| Azure unclassified (catch-all) | `isNotNull(dt.da.source) AND isNull(log.source)` |
| OneAgent log.source (any value) | `log.source == \\\"exact value\\\"` or `matchesPhrase(log.source, \\\"fragment\\\")` |
| OneAgent by process group | `matchesPhrase(dt.process_group.detected_name, \\\"fragment\\\")` |
| Multiple conditions | `condition1 OR condition2 OR ...` |

**Do not add a `% of total` column.** DQL rejects `sum(total)` in `fieldsAdd` (`PARAMETER_MUST_NOT_BE_AN_AGGREGATION`), and the `lookup` workaround introduces a second independent scan that may hit scan limits at a different point.

---

### `visualizationSettings` for the technology table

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

**Column display names cannot be set via JSON** — rename manually after importing: right-click each column header → Rename. Suggested names: `technology` → Technology, `ingestPath` → Collection Path, `total` → Log Records (7d), `viewLink` → Explore.

---

### DQL string quoting rules

DQL does not allow single quotes. Use double quotes for all strings; embed literal `"` as `\"`, and embed `\"` as `\\\"`. The JSON payload in `concat()` uses `\"` for every JSON key and string delimiter:
```dql
concat("{\"version\":0,\"data\":{\"queryConfig\":{\"query\":\"fetch logs | filter ", filterExpr, "\"},\"showDqlEditor\":true}}")
```

**`if()` always requires `else:` as a named parameter** — even for the simple two-branch form:
```dql
// Wrong:  if(condition, trueValue, "")
// Right:  if(condition, trueValue, else: "")
```

**Parenthesis count must match exactly:** count the `if(` occurrences in each `fieldsAdd` block and verify the closing `)` tail is exactly that length. The error `')' isn't allowed here` at the last line of an if-chain always means one too many closing parens.

**`no case` in DQL:** use nested `if(condition, value, else: if(...))` instead.

---

## Section 6 — Recent Davis Problems DQL

Set `"visualization": "table"`, `"showInput": false`.

Use the `expand + lookup` join to link `dt.davis.problems` back to `dt.davis.events` — this is the only way to scope problems to specific detector objectIds while still having a `display_id` for a direct problem link.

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
- Join works via `dt.davis.problems.dt.davis.event_ids` (array) ↔ `dt.davis.events.event.id`
- `dedup event.id` collapses rows when a problem had multiple events (one problem → one row)
- `problemLink` uses `display_id` as link text, `event.id` (Grail internal ID like `9185406769873607582_1787155200000V2`) in the URL path — NOT `display_id`
- URL path is `/problem/` (singular), not `/problems/` (plural)
- Replace `{TENANT_DOMAIN}` with the literal tenant hostname from the configured tenant URL
- The `objectId` values in the `in()` set are the same strings used in the Section 5 detector deep-links — populate from Step 5.1 results for tiers 1, 2, 3 only

### `visualizationSettings` for the problems table

The `problemLink` column must be rendered as markdown, not plain text. The `id` field must be different from any other `columnTypeOverrides` id in the notebook (IDs are unique across the entire notebook — see CLAUDE.md):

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

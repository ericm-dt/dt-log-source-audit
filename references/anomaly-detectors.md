# Anomaly Detector Classification (Step 5.1 Detail)

Classify each detector into one of four tiers using the checks below **in order** — the first match wins.

---

## Tier 1 — Log-direct

The detector's DQL query expression (`value.analyzer.input[key="query.expression"].value`) contains `fetch logs`. The alert is fired directly from log content — the strongest possible connection. This requires a Record-type analyzer with a custom DQL query. If none exist in the tenant, omit this tier from the notebook.

## Tier 2 — Log-derived metric

The detector monitors a metric that originates from log data. Check both sub-paths:

**a. Extension metric** — the metric key matches an extension's metric namespace. Extension metrics follow the pattern `ext:<extension_short_id>.*` (e.g. `ext:sql_server.locks.waitTime.count`) OR use the extension's registered metric prefix (e.g. `com.dynatrace.extension.*`). Cross-reference against the OpenPipeline source inventory from Step 1: if the extension producing this metric also appears in `dt.openpipeline.source` as `extension:com.dynatrace.extension.<id>`, the metric and the log records come from the same collection agent.

**b. OpenPipeline metric extraction** — the metric key appears in the metric extraction lookup table built in Step 6.3. If it does, the detector is monitoring a metric that Dynatrace computed directly from log content in a named pipeline. This is equally strong to an extension metric.

For either sub-path: record the metric key, the source (extension name or pipeline name + processor from Step 6.3), and the log volume from Step 6.4. This trio is the substance of the notebook callout.

## Tier 3 — Log-adjacent

The detector fires on a host, process group, or service that appears in the log source inventory from Step 1 by entity match (not by metric prefix). When the problem fires, the logs are already there on the same entity.

## Tier 4 — No log connection

No match on any of the above. Include in the raw inventory (`se-logs-summary-internal.md`) but exclude from the notebook output.

---

## How to cross-reference for tier 2

The set of extension IDs actively shipping logs comes from the distinct `extension:*` values in `dt.openpipeline.source` (Step 1.0). The set of OpenPipeline-extracted metric keys comes from the Step 6.3 lookup table. Both sets are available before classification runs because Step 6 precedes Step 5 in execution — run Step 6 first.

---

## Detector deep-link format

Every detector name that appears in the notebook must be a Markdown hyperlink to its Settings page. Use the intent URL format (the `/ui/apps/dynatrace.settings/settings/` path is broken):

```
{TENANT}/ui/intent/dynatrace.settings/open_settings#{URL_ENCODED_JSON}
```

Where the JSON payload is:
```json
{"settings.itemId":"all-alerts","settings.initParams":{"dt.settings.object_id":"{ENCODED_OBJECT_ID}","dt.settings.schema_id":"builtin:davis.anomaly-detectors"}}
```

The `ENCODED_OBJECT_ID` is the `objectId` value from the `dtctl get anomaly-detectors` output — a base64-encoded string like `vu9U3hXa3q0AAAABAB9...`. URL-encode the entire JSON string for the hash fragment.

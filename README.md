# dt-log-source-audit

A Claude Code skill that audits log collection in a Dynatrace tenant and produces two output documents: an internal inventory and a customer-facing notebook.

## What it does

Run `/dt-log-source-audit` in Claude Code against any Dynatrace tenant. The skill:

1. Queries all active log ingestion paths (OneAgent file tailing, cloud-to-cloud forwarding, OTLP, extensions, generic API ingest)
2. Classifies technologies, dashboards, OpenPipeline configurations, and anomaly detectors
3. Produces two output files in the current directory

**Output A — `se-logs-summary-internal.md`**
An offline inventory for internal/analyst use. Includes all technologies sending logs, dashboard coverage, pipeline configs, anomaly detector classification, and gap analysis. Intended for Dynatrace SE and pre-sales use. Contains lots of internal Dynatrace jargon, code/queries, and assumptions. 

**Output B — `logs-inventory-notebook.json`**
A customer-facing Dynatrace Notebook that showcases the how the customer is currently using logs.  Useful for PoC summaries and Value discussions. Imported through the Dynatrace UI (recommended) or deployed via `dtctl apply`.

## Installation

Claude Code loads skills from your home direcory in `~/.claude/skills/`. Clone this repository there:

```bash
cd ~/.claude/skills/

git clone https://github.com/your-org/dt-log-source-audit
```

The directory name (`dt-log-source-audit`) becomes the slash command name. After cloning, `/dt-log-source-audit` is immediately available in any Claude Code session — no restart required.

To update the skill later:
```bash
cd ~/.claude/skills/dt-log-source-audit && git pull
```

## Repository structure

```
skill.md                    # Skill instructions loaded by Claude Code
CLAUDE.md                   # Project conventions and gotchas
references/
  anomaly-detectors.md      # Tier classification rules and detector deep-link format
  dql-patterns.md           # DQL templates for technology table and problems sections
  notebook-sections.md      # JSON templates for each notebook section
  openpipeline.md           # OpenPipeline sub-steps (6.1–6.6) and schema reference
```

The `references/` files are read by the skill during execution. They are not standalone documentation — they are loaded as part of the audit workflow.

## Prerequisites

### 1. Install dynatrace-for-ai tooling

The skill uses two tools from the [dynatrace-for-ai](https://github.com/Dynatrace/dynatrace-for-ai/) ecosystem:

- **`dtctl`** — Dynatrace CLI for settings reads, dashboard fetches, and notebook deployment
- **Dynatrace MCP server** — for DQL query execution and problem queries (configured in Claude Code's MCP settings)

### 2. Create a working directory per tenant

The skill writes output files to the current directory, so the recommended setup is one directory per tenant:

```
audits/
  tenant-a/
    .claude/
      settings.local.json
    .dtctl.yaml
    se-logs-summary-internal.md   # generated
    logs-inventory-notebook.json  # generated
  tenant-b/
    ...
```

Never copy outputs from one tenant directory into another — entity IDs, volume figures, and detector names are tenant-specific and will contaminate results.

### 3. Provision a token

Create a Dynatrace platform token in the tenant you are working with (**Access Management → Access Tokens**) with these IAM scopes:

| Scope | Purpose |
|---|---|
| `storage:logs:read` | DQL log queries |
| `storage:events:read` | Problem and event queries |
| `storage:entities:read` | Service entity resolution |
| `storage:smartscape:read` | Smartscape entity reads |
| `storage:bucket-definitions:read` | Grail bucket list |
| `storage:buckets:read` | Bucket read access |
| `storage:system:read` | System-level storage reads |
| `storage:files:read` | File reads from Grail storage |
| `document:documents:read` | Dashboard listing and content |
| `settings:objects:read` | Anomaly detectors and pipeline configs |
| `openpipeline:configurations:read` | Full OpenPipeline config |
| `extensions:definitions:read` | Extension definitions |
| `extensions:configurations:read` | Extension configurations |
| `mcp-gateway:servers:invoke` | Invoke Dynatrace MCP tools |
| `mcp-gateway:servers:read` | List available MCP servers |

Add `document:documents:write` only if you want the skill to deploy the notebook directly via `dtctl apply`. Without it, the skill writes the JSON file and you import it manually through the Dynatrace UI (recommended).

### 4. Configure credentials per directory

The skill needs credentials in both environment variables and in a proper context for `dtctl`

Inside each tenant directory:

1. create a file named `.dtctl.yaml` with the below contents. `dtctl` searches upward from the current directory for `.dtctl.yaml` on every invocation, so the correct tenant is selected automatically with no global state changes.
    ```yaml
    apiVersion: dtctl.io/v1
    kind: Config
    current-context: <context name; same as below>
    contexts:
        - name: <context name>
          context:
            environment: <full environment url without trailing slash>
            token-ref: <token reference name used below>
            safety-level: readonly
            description: <human-friendly description>
    tokens:
        - name: <token reference name>
          token: <token>
    ```
    > `safety-level: readonly` is **highly** recommended.  It prevents accidental writes via `dtctl` to the tenant. Remove it only if you need `dtctl apply` to deploy the notebook directly.

2. create a `.claude` directory and a file named `settings.local.json` in it.  This will provide credentials to the MCP server that claude will use
    ```json
    {
      "env": {
        "DT_ENVIRONMENT": "<environment url without the trailing slash>",
        "DT_PLATFORM_TOKEN": "<token>"
      },
      "permissions": {
        "allow": [
          "mcp__plugin_dynatrace_dynatrace__execute-dql",
          "mcp__plugin_dynatrace_dynatrace__query-problems",
          "mcp__plugin_dynatrace_dynatrace__get-problem-by-id"
        ]
      }
    }
    ```

## Usage

Start claude code from the directory you created for the tenant.

```
/dt-log-source-audit [--tenant URL] [--token TOKEN] [--days N]
```

| Argument | Default | Description |
|---|---|---|
| `--tenant` | `$DT_ENVIRONMENT` | Dynatrace tenant base URL |
| `--token` | `$DT_PLATFORM_TOKEN` | Dynatrace platform token |
| `--days` | `7` | Lookback window for log source queries |

*If `--tenant` and `--token` are omitted, the skill resolves credentials from the active `dtctl` context in the current directory, then falls back to environment variables.*

**Example** - Use URL and token from config files, 7-day lookback:
```
/dt-log-source-audit
```

## Outputs

Both output files are written to the current working directory. If they already exist from a prior run, they are overwritten.

### `se-logs-summary-internal.md` — internal inventory

Offline markdown document for SE/analyst use. Contains gap analysis and internal notes — not for direct customer distribution.

- **Extension-Generated Logs** — logs written directly by Dynatrace extensions; ingestion and dashboards are managed by the extension as a unit
- **OTLP-Ingested Logs** — logs from OTel-instrumented services pushed via the OTLP endpoint; service and trace correlation noted
- **OneAgent File-Tailed Log Sources** — one subsection per technology, with log source paths and record counts
- **Cloud-to-Cloud Forwarded Log Sources** — organized by cloud platform (AWS / Azure / GCP); uses CloudWatch log group, Event Hub namespace, etc. as identifiers
- **Generic Log Ingest API Sources** — residual logs pushed via `/api/v2/logs/ingest` with no other origin marker
- **Summary** — bullet list of all technology categories found across all ingestion paths
- **OpenPipeline Configuration** — one row per pipeline; includes bucket assignments, retention periods, and any metric extraction keys
- **Anomaly Detector Classification** — detectors grouped into tiers: log-direct, log-derived metric, log-adjacent, and no log connection
- **Dashboard Coverage Cross-Reference**
  - *Extension-Managed Technologies* — extension → dashboard mapping
  - *OTLP-Ingested Services* — already visible in APM/trace context; no dedicated log dashboard needed
  - *Technologies WITH Dashboards* — file-tailed sources that have a matching dashboard
  - *APM-Correlated Log Sources* — file-tailed sources linked to a service or trace; already accessible in APM context
  - *Coverage Gaps* — file-tailed technologies with no dashboard, not APM-correlated, not OTLP, and not extension-managed
  - *Dashboards Without Matching Log Sources* — may be metric-only or not yet onboarded to log shipping

### `logs-inventory-notebook.json` — customer-facing notebook

Seven-section Dynatrace Notebook. Positive framing only — gaps and internal notes stay in the internal document.

| # | Type | Content |
|---|---|---|
| 1 | Markdown | Intro paragraph, Log Usage Dashboard link, and generated timestamp |
| 2 | Live DQL | Technology table — collection path, record count, and Explore link per technology |
| 3 | Markdown | APM Correlation — log sources linked to a monitored service or distributed trace |
| 4 | Markdown | Log-Powered Dashboards — dashboards that query logs directly, with descriptions and links |
| 5 | Markdown | Anomaly Detection — detectors powered by log data (direct, derived metric, or log-adjacent), plus active problems callout |
| 6 | Live DQL | Recent Davis Problems from log-connected detectors |
| 7 | Markdown | OpenPipeline Configuration — pipeline table with ingest sources, volume, and bucket assignments |

### Deploying the notebook

**Via UI import:**
Notebooks → Import → select `logs-inventory-notebook.json`. Note: UI import expects the bare content format, not the `dtctl apply` wrapper format. The skill writes the correct format based on whether the write scope is available.

**Via `dtctl` (requires `document:documents:write`):**
```bash
dtctl apply -f logs-inventory-notebook.json -o yaml
```

**Don't forget to click the button in the top-right that says "7 sections", and choose "Run all" to run all the live queries in the document**


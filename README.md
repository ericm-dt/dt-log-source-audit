# dt-log-source-audit

A Claude Code skill that audits log collection in a Dynatrace tenant and produces two output documents: an internal inventory and a customer-facing notebook.

## What it does

Run `/dt-log-source-audit` in Claude Code against any Dynatrace tenant. The skill:

1. Queries all active log ingestion paths (OneAgent file tailing, cloud-to-cloud forwarding, OTLP, extensions, generic API ingest)
2. Classifies technologies, dashboards, OpenPipeline configurations, and anomaly detectors
3. Produces two output files in the current directory

**Output A — `se-logs-summary-internal.md`**
An offline inventory for internal/analyst use. Includes all technologies sending logs, dashboard coverage, pipeline configs, anomaly detector classification, and gap analysis. Intended for Dynatrace SE and pre-sales use — not for direct customer distribution.

**Output B — `logs-inventory-notebook.json`**
A customer-facing Dynatrace Notebook that showcases what is working. Positive framing only — no gaps. Deployed via `dtctl apply` or imported through the Dynatrace UI.

## Installation

Claude Code loads skills from `~/.claude/skills/`. Clone this repository into that directory:

```bash
git clone https://github.com/your-org/dt-log-source-audit ~/.claude/skills/dt-log-source-audit
```

The directory name (`dt-log-source-audit`) becomes the slash command name. After cloning, `/dt-log-source-audit` is immediately available in any Claude Code session — no restart required.

To update the skill later:
```bash
cd ~/.claude/skills/dt-log-source-audit && git pull
```

## Prerequisites

### 1. Install dynatrace-for-ai tooling

The skill uses two tools from the [dynatrace-for-ai](https://github.com/Dynatrace/dynatrace-for-ai/) ecosystem:

- **`dtctl`** — Dynatrace CLI for settings reads, dashboard fetches, and notebook deployment
- **Dynatrace MCP server** — for DQL query execution and problem queries (configured in Claude Code's MCP settings)

Both tools read credentials from the same two environment variables.

### 2. Set credentials

```bash
export DT_ENVIRONMENT=https://your-tenant.apps.dynatrace.com
export DT_PLATFORM_TOKEN=dt0s01.XXXX...
```

Or configure a per-directory dtctl context (recommended when working with multiple tenants):

```bash
# In each tenant's working directory, create a .dtctl.yaml:
dtctl ctx create --name my-tenant --environment https://your-tenant.apps.dynatrace.com --token dt0s01.XXXX...
dtctl ctx use my-tenant
```

The `.dtctl.yaml` file is picked up automatically by `dtctl` on every invocation, keeping contexts isolated per directory.

### 3. Provision a token

Create a Dynatrace platform token (**Access Management → Access Tokens**) with these IAM scopes:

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

Add `document:documents:write` if you want the skill to deploy the notebook directly via `dtctl apply`. Without it, the skill writes the JSON file and you import it manually through the Dynatrace UI.

## Usage

```
/dt-log-source-audit [--tenant URL] [--token TOKEN] [--days N]
```

| Argument | Default | Description |
|---|---|---|
| `--tenant` | `$DT_ENVIRONMENT` | Dynatrace tenant base URL |
| `--token` | `$DT_PLATFORM_TOKEN` | Dynatrace platform token |
| `--days` | `7` | Lookback window for log source queries |

If `--tenant` and `--token` are omitted, the skill resolves credentials from environment variables and then from the active `dtctl` context.

**Example:**
```
/dt-log-source-audit --days 14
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

## Outputs

Both output files are written to the current working directory. If they already exist from a prior run, they are overwritten.

- `se-logs-summary-internal.md` — internal inventory, human-readable markdown
- `logs-inventory-notebook.json` — Dynatrace Notebook JSON, ready to deploy

### Deploying the notebook

**Via `dtctl` (requires `document:documents:write`):**
```bash
dtctl apply -f logs-inventory-notebook.json -o yaml
```

**Via UI import (fallback):**
Notebooks → Import → select `logs-inventory-notebook.json`. Note: UI import expects the bare content format, not the `dtctl apply` wrapper format. The skill writes the correct format based on whether the write scope is available.

## Running against multiple tenants

Each tenant's audit should run from its own working directory with a `.dtctl.yaml` pointing to that tenant's context. This ensures `dtctl` and the MCP tools query the same tenant and prevents credential mismatch.

```
audits/
  tenant-a/
    .dtctl.yaml
    se-logs-summary-internal.md   # generated
    logs-inventory-notebook.json  # generated
  tenant-b/
    .dtctl.yaml
    ...
```

Never copy outputs from one tenant directory into another — entity IDs, volume figures, and detector names are tenant-specific.

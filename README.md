# Competitive Intelligence Monitor

Monitor competitor websites daily, detect pricing and feature changes, and auto-generate executive briefings — fully automated with Playwright scraping and persistent memory tracking.

## Workflow Diagram

```
                    ┌─────────────┐
                    │ load-config │  Read competitors.yaml + ensure dirs
                    └──────┬──────┘
                           │
                    ┌──────▼──────────┐
                    │ scrape-competitors │  Playwright MCP: pricing, features,
                    │    (Haiku)         │  changelogs → data/snapshots/
                    └──────┬────────────┘
                           │
                    ┌──────▼──────────┐
                    │ detect-changes  │  Memory MCP diff against history
                    │    (Sonnet)     │  → data/changes/
                    └──────┬──────────┘
                           │
          ┌────────────────┼────────────────┐
          │ critical        │ notable         │ routine
          ▼                 ▼                 │
   ┌──────────────┐         │                 │
   │ analyze-impact│◄────────┘                │
   │   (Sonnet)   │                           │
   └──────┬───────┘                           │
          │                                   │
          ▼                                   │
   ┌──────────────────┐◄──────────────────────┘
   │ generate-briefing │  Writes reports/daily/
   │     (Haiku)       │  + reports/weekly/ on Mondays
   └──────┬────────────┘
          │              ┌──────────────────┐
          ▼        rework│                  │
   ┌──────────────────┐  └──────────────────┘
   │ validate-briefing │→ rework → generate-briefing
   │    (Sonnet)       │  (max 3 attempts)
   └──────────────────┘
          │ pass
          ▼
       [done] ✓
```

## Quick Start

```bash
cd examples/competitive-intel
ao daemon start

# Run on demand
ao workflow run competitive-intel

# Schedules run automatically:
# - Daily at 7 AM: competitive-intel
# - Monday at 8 AM: weekly-deep-dive
```

## Agents

| Agent | Model | Role |
|---|---|---|
| **scraper** | claude-haiku-4-5 | Navigates competitor sites via Playwright MCP, extracts structured pricing/feature/changelog data |
| **change-detector** | claude-sonnet-4-6 | Diffs today's scrape against Memory MCP history, classifies changes (critical/notable/routine) |
| **analyst** | claude-sonnet-4-6 | Strategic impact assessment — threat/opportunity analysis with sequential reasoning |
| **briefing-writer** | claude-haiku-4-5 | Produces clean executive briefings from templates (daily + weekly trend reports) |

## AO Features Demonstrated

| Feature | Where Used |
|---|---|
| **Playwright MCP** | Scraping JS-rendered competitor pricing pages |
| **Memory MCP** | Persistent knowledge graph for change tracking across runs |
| **Scheduled workflows** | Daily 7 AM + Monday 8 AM automated runs |
| **Decision routing** | `detect-changes` verdict (critical/notable/routine) routes to different next phases |
| **Rework loops** | `validate-briefing` loops back to `generate-briefing` if quality fails (max 3x) |
| **Multi-model pipeline** | Haiku for scraping/writing (cost-efficient), Sonnet for analysis (reasoning-heavy) |
| **Command phases** | `load-config` uses bash to bootstrap directory structure |
| **Retry policy** | Scraping phase retries up to 2x with 30s backoff for flaky sites |

## Requirements

### MCP Servers (auto-installed via npx)
- `@playwright/mcp` — browser automation for scraping
- `@modelcontextprotocol/server-memory` — persistent change tracking
- `@modelcontextprotocol/server-filesystem` — read configs, write reports
- `mcp-fetch` — RSS and static page fetching via HTTP
- `@modelcontextprotocol/server-sequential-thinking` — structured reasoning

### Configuration
Update these files before running:

**`config/competitors.yaml`** — Add your real competitors with their actual URLs:
```yaml
competitors:
  - id: my-competitor
    name: "Acme Corp"
    urls:
      pricing: "https://acmecorp.com/pricing"
      features: "https://acmecorp.com/features"
      blog_rss: "https://acmecorp.com/blog/feed.xml"
```

**`config/our-product.yaml`** — Update with your actual pricing and features for the competitive matrix.

### Output

```
reports/
├── daily/
│   ├── 2024-01-15.md    ← Today's executive briefing
│   └── 2024-01-14.md
└── weekly/
    └── 2024-W03.md      ← Monday trend report
```

## Directory Structure

```
competitive-intel/
├── .ao/workflows/
│   ├── agents.yaml          # scraper, change-detector, analyst, briefing-writer
│   ├── phases.yaml          # 6-phase pipeline
│   ├── workflows.yaml       # competitive-intel + weekly-deep-dive
│   ├── mcp-servers.yaml     # playwright, memory, filesystem, fetch, sequential-thinking
│   └── schedules.yaml       # daily 7 AM + Monday 8 AM
├── config/
│   ├── competitors.yaml     # Competitors to track (edit this!)
│   └── our-product.yaml     # Your product for comparison matrix
├── templates/
│   ├── daily-briefing.md    # Daily report template
│   └── weekly-briefing.md   # Weekly trend report template
├── data/
│   ├── snapshots/           # Raw scraped data: YYYY-MM-DD/<competitor>.json
│   ├── changes/             # Detected changes: YYYY-MM-DD.json
│   └── analysis/            # Strategic analysis: YYYY-MM-DD.json
└── reports/
    ├── daily/               # Daily briefings: YYYY-MM-DD.md
    └── weekly/              # Weekly reports: YYYY-WW.md
```

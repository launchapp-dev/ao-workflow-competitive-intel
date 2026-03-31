# Competitive Intelligence Monitor — Workflow Plan

## Overview
Competitive intelligence pipeline that scrapes competitor websites via Playwright MCP,
tracks product/pricing/feature changes over time in a persistent Memory MCP knowledge graph,
detects meaningful shifts, and generates executive briefing reports. Runs on a daily schedule
with weekly deep-dive trend analysis. Designed for product teams, strategy analysts, and
founders who need to stay on top of competitor moves without manual monitoring.

## Agents

| Agent | Model | Role |
|---|---|---|
| **scraper** | claude-haiku-4-5 | Navigates competitor websites via Playwright MCP, extracts pricing pages, product listings, feature tables, changelog/blog posts |
| **change-detector** | claude-sonnet-4-6 | Compares scraped data against stored history in Memory MCP, identifies what changed — new products, price changes, removed features, new blog posts |
| **analyst** | claude-sonnet-4-6 | Interprets detected changes with strategic reasoning — assesses competitive implications, market positioning shifts, threat level |
| **briefing-writer** | claude-haiku-4-5 | Produces clean executive briefing markdown reports with prioritized findings, competitive matrix, and recommended actions |

## MCP Servers

| Server | Package | Purpose |
|---|---|---|
| playwright | `@playwright/mcp` | Real browser scraping — navigate competitor sites, handle JS-rendered pages, extract structured content |
| memory | `@modelcontextprotocol/server-memory` | Persistent knowledge graph — track competitors as entities, store historical snapshots of pricing/features/products as relations |
| filesystem | `@modelcontextprotocol/server-filesystem` | Read competitor config, write scraped data and reports |
| fetch | `@modelcontextprotocol/server-fetch` | Fetch competitor RSS feeds, changelog pages, API docs as markdown |
| sequential-thinking | `@modelcontextprotocol/server-sequential-thinking` | Structured reasoning for strategic analysis |

## Phase Pipeline

### Phase 1: `load-config`
- **Mode:** command
- **What:** Read `config/competitors.yaml` to get the list of tracked competitors, their URLs, and monitoring targets
- **Command:** `cat config/competitors.yaml`
- **Validates:** Config file exists and is well-formed

### Phase 2: `scrape-competitors`
- **Agent:** scraper (claude-haiku-4-5)
- **MCP:** playwright, fetch, filesystem
- **What:** For each competitor in config:
  1. Navigate to pricing page via Playwright, extract plan names, prices, feature lists
  2. Navigate to product/features page, extract current product lineup and capabilities
  3. Fetch changelog/blog RSS via fetch MCP for recent announcements
  4. Save structured results to `data/snapshots/YYYY-MM-DD/<competitor-id>.json`
- **Output:** JSON per competitor: `{ competitor_id, timestamp, pricing: [...], products: [...], features: [...], announcements: [...] }`

### Phase 3: `detect-changes`
- **Agent:** change-detector (claude-sonnet-4-6)
- **MCP:** memory, filesystem, sequential-thinking
- **What:** Load today's scraped snapshots and compare against stored history in Memory MCP:
  - Query memory for each competitor's last known state
  - Diff pricing (new plans, price increases/decreases, removed tiers)
  - Diff features (new capabilities, deprecated features, renamed products)
  - Diff announcements (new blog posts, changelog entries since last check)
  - Store current state as new snapshot in Memory MCP
  - Write change summary to `data/changes/YYYY-MM-DD.json`
- **Decision contract:** `{ verdict: "critical" | "notable" | "routine", reasoning: "..." }`
  - `critical` — major pricing change (>15%), new product launch, feature directly competing with us
  - `notable` — moderate pricing shift (5-15%), new features, significant blog announcements
  - `routine` — minor updates, no meaningful competitive impact

### Phase 4: `analyze-impact`
- **Agent:** analyst (claude-sonnet-4-6)
- **MCP:** memory, filesystem, sequential-thinking
- **What:** For each detected change, assess strategic impact:
  - Market positioning: how does this shift the competitive landscape?
  - Threat assessment: does this threaten our market share or differentiation?
  - Opportunity identification: does this create gaps we can exploit?
  - Trend analysis: is this part of a broader pattern across competitors?
  - Write analysis to `data/analysis/YYYY-MM-DD.json`
- **Output:** `{ changes: [{ change, impact: "high"|"medium"|"low", category, recommendation }] }`
- **Routing:** Runs on `critical` or `notable` verdicts. Skipped on `routine`.

### Phase 5: `generate-briefing`
- **Agent:** briefing-writer (claude-haiku-4-5)
- **MCP:** filesystem, memory
- **What:** Produce executive briefing report:
  - **Daily briefing:** Top changes ranked by impact, competitive positioning matrix, action items
  - **Weekly briefing (Monday):** Trend summary across all competitors, market movement chart (ASCII), strategic recommendations
  - Briefing format: executive summary (3 bullets), detailed findings, competitive matrix, recommended actions
- **Output:** Write to `reports/daily/YYYY-MM-DD.md` or `reports/weekly/YYYY-WW.md`
- **Routing:** Always runs (even on `routine` — produces a "no significant changes" brief)

### Phase 6: `validate-briefing`
- **Agent:** analyst (claude-sonnet-4-6)
- **MCP:** filesystem
- **What:** Review the generated briefing for:
  - Factual accuracy — do claims match the scraped data?
  - Completeness — are all significant changes covered?
  - Actionability — are recommendations specific and useful?
  - Formatting — is the briefing clean and scannable?
- **Decision contract:** `{ verdict: "pass" | "rework", reasoning: "..." }`
  - `rework` loops back to `generate-briefing` with feedback

## Workflow Routing

```
load-config → scrape-competitors → detect-changes
                                       │
                       ┌───────────────┼───────────────┐
                       ▼               ▼               ▼
                   (critical)      (notable)       (routine)
                       │               │               │
                       ▼               ▼               │
                  analyze-impact ◄─────┘               │
                       │                               │
                       ▼                               │
                  generate-briefing ◄──────────────────┘
                       │
                       ▼
                  validate-briefing
                       │
                  pass │ rework
                       │    └──► generate-briefing
                       ▼
                    [done]
```

## Schedules

| Schedule | Cron | Workflow | Purpose |
|---|---|---|---|
| daily-monitor | `0 7 * * *` | competitive-intel | Daily competitor check at 7 AM |
| weekly-deep-dive | `0 8 * * 1` | competitive-intel | Weekly trend analysis every Monday 8 AM |

## Supporting Files

### `config/competitors.yaml`
Sample competitor tracking config:
```yaml
competitors:
  - id: competitor-alpha
    name: "Competitor Alpha"
    urls:
      pricing: "https://competitor-alpha.com/pricing"
      features: "https://competitor-alpha.com/features"
      changelog: "https://competitor-alpha.com/changelog"
      blog_rss: "https://competitor-alpha.com/blog/rss"
    monitoring:
      track_pricing: true
      track_features: true
      track_announcements: true
    notes: "Direct competitor — same market segment, similar pricing"

  - id: competitor-beta
    name: "Competitor Beta"
    urls:
      pricing: "https://competitor-beta.io/plans"
      features: "https://competitor-beta.io/product"
      changelog: "https://competitor-beta.io/releases"
    monitoring:
      track_pricing: true
      track_features: true
      track_announcements: true
    notes: "Upmarket competitor — enterprise focus"

  - id: competitor-gamma
    name: "Competitor Gamma"
    urls:
      pricing: "https://competitor-gamma.dev/pricing"
      features: "https://competitor-gamma.dev/docs"
    monitoring:
      track_pricing: true
      track_features: true
      track_announcements: false
    notes: "Open-source competitor — free tier threat"

settings:
  critical_price_change_threshold: 15   # % change to trigger critical alert
  notable_price_change_threshold: 5     # % change to trigger notable alert
  max_announcement_age_days: 7          # Only track announcements from last 7 days
```

### `config/our-product.yaml`
Our own product info for competitive comparison:
```yaml
product:
  name: "Our Product"
  plans:
    - name: "Starter"
      price: 29
      currency: "USD"
      billing: "monthly"
      key_features: ["feature-a", "feature-b", "5 seats"]
    - name: "Pro"
      price: 99
      currency: "USD"
      billing: "monthly"
      key_features: ["feature-a", "feature-b", "feature-c", "25 seats", "API access"]
    - name: "Enterprise"
      price: null
      billing: "custom"
      key_features: ["all features", "unlimited seats", "SSO", "dedicated support"]
  differentiators:
    - "Best-in-class onboarding"
    - "Real-time collaboration"
    - "API-first architecture"
```

### `templates/daily-briefing.md`
```markdown
# Competitive Intelligence Briefing — {{date}}

## Executive Summary
{{executive_summary}}

## Alert Level: {{alert_level}}

## Key Changes Detected
{{changes_section}}

## Competitive Positioning Matrix
| Feature | Us | {{competitor_columns}} |
|---|---|---|
{{matrix_rows}}

## Recommended Actions
{{recommendations}}

---
*Generated by AO Competitive Intelligence Monitor*
```

### Directory Structure
```
examples/competitive-intel/
├── .ao/workflows/
│   ├── agents.yaml
│   ├── phases.yaml
│   ├── workflows.yaml
│   ├── mcp-servers.yaml
│   └── schedules.yaml
├── config/
│   ├── competitors.yaml        # Competitors to monitor
│   └── our-product.yaml        # Our product info for comparison
├── templates/
│   ├── daily-briefing.md       # Daily report template
│   └── weekly-briefing.md      # Weekly trend report template
├── data/
│   ├── snapshots/              # Raw scraped data per day per competitor
│   ├── changes/                # Detected changes per day
│   └── analysis/               # Strategic analysis per day
├── reports/
│   ├── daily/                  # Daily briefings (YYYY-MM-DD.md)
│   └── weekly/                 # Weekly trend reports (YYYY-WW.md)
├── PLAN.md
├── CLAUDE.md
└── README.md
```

## Key Design Decisions

1. **Playwright MCP for scraping** — Competitor pricing pages are almost always JS-rendered SPAs.
   Playwright handles dynamic content that fetch MCP cannot. Falls back to fetch MCP for
   RSS feeds and static changelog pages.

2. **Memory MCP for historical tracking** — Knowledge graph naturally models competitors as entities
   with pricing/feature snapshots as relations over time. No database setup required. Persists
   between runs so change detection works across days/weeks.

3. **Fetch MCP for RSS/changelogs** — Lighter-weight than Playwright for static content like
   blog RSS feeds and changelog pages. Faster and less resource-intensive.

4. **Three-tier alert system (critical/notable/routine)** — Not every change warrants the same
   attention. Critical changes (major pricing shifts, new product launches) get full strategic
   analysis. Routine changes just get logged. This keeps briefings high-signal.

5. **Haiku for scraping and writing, Sonnet for analysis** — Scraping is structured extraction
   that doesn't need deep reasoning. Briefing writing follows templates. But change detection
   and strategic analysis need Sonnet's stronger reasoning. Cost-optimized for daily runs.

6. **Separate change-detection and analysis phases** — Detection is objective (what changed?),
   analysis is subjective (what does it mean?). Separating them makes the pipeline testable
   and lets us skip analysis on routine days.

7. **Our-product config for comparison** — Including our own product info enables the competitive
   matrix and gap analysis. Agents can compare competitor changes against our positioning.

# Competitive Intelligence Monitor — Agent Context

## What This Project Does

Automated daily monitoring pipeline that:
1. Scrapes competitor websites (pricing, features, changelogs) via Playwright MCP
2. Compares against historical state stored in Memory MCP knowledge graph
3. Detects meaningful changes (pricing shifts, new products, feature launches)
4. Generates prioritized executive briefings with strategic recommendations

Runs daily at 7 AM. Weekly deep-dive every Monday at 8 AM.

## Directory Layout

```
config/
  competitors.yaml     ← WHO to monitor and WHAT URLs to scrape
  our-product.yaml     ← Our pricing/features for competitive matrix comparison

data/
  snapshots/YYYY-MM-DD/<competitor-id>.json   ← Raw scraped data per run
  changes/YYYY-MM-DD.json                     ← Detected changes per day
  analysis/YYYY-MM-DD.json                    ← Strategic impact analysis

reports/
  daily/YYYY-MM-DD.md    ← Executive briefings
  weekly/YYYY-WW.md      ← Weekly trend reports

templates/
  daily-briefing.md      ← Format for daily reports
  weekly-briefing.md     ← Format for weekly reports
```

## Alert Level System

Changes are classified into three tiers:

| Level | Triggers | Action |
|---|---|---|
| **CRITICAL** | Price change >15%, new competing product launch | Full analysis + immediate briefing |
| **NOTABLE** | Price change 5-15%, new features, significant announcements | Full analysis + briefing |
| **ROUTINE** | Minor updates, no competitive impact | Briefing only (no analysis phase) |

## Memory MCP Schema

The Memory MCP stores competitors as entities with these naming conventions:
- `<competitor-id>-pricing` — current pricing state
- `<competitor-id>-features` — current feature set
- `<competitor-id>-products` — current product lineup
- `<competitor-id>-snapshot-YYYY-MM-DD` — daily historical snapshots

Relations capture the full JSON snapshot as the relation description.

## Snapshot JSON Schema

Each `data/snapshots/YYYY-MM-DD/<competitor-id>.json`:
```json
{
  "competitor_id": "competitor-alpha",
  "timestamp": "2024-01-15T07:00:00Z",
  "source_urls": { "pricing": "...", "features": "..." },
  "pricing": [
    { "plan": "Starter", "price_monthly": 29, "price_annual": 24,
      "currency": "USD", "features": ["..."] }
  ],
  "products": [{ "name": "...", "description": "...", "is_new": false }],
  "features": ["capability 1", "capability 2"],
  "announcements": [{ "title": "...", "date": "...", "summary": "..." }],
  "scrape_errors": []
}
```

## Agent Responsibilities

- **scraper (Haiku)**: Structured extraction only — no analysis, no editorializing
- **change-detector (Sonnet)**: Objective diffing + classification — what changed, not what it means
- **analyst (Sonnet)**: Strategic interpretation — threats, opportunities, recommendations
- **briefing-writer (Haiku)**: Pure formatting — takes analysis output, applies templates

## Cost Optimization

Haiku is used for scraping and writing (structured tasks, no deep reasoning needed).
Sonnet is used for analysis and change detection (requires reasoning and comparison).
This keeps daily runs cost-efficient while maintaining quality for the analytical work.

## Runbook

**Run manually:**
```bash
ao workflow run competitive-intel
```

**Check today's briefing:**
```bash
cat reports/daily/$(date +%Y-%m-%d).md
```

**Add a new competitor:**
Edit `config/competitors.yaml` and add the new entry. Memory MCP will treat the
first run as a baseline and start diffing from the next run.

**Force a re-scrape:**
Delete `data/snapshots/$(date +%Y-%m-%d)/` and re-run the workflow.

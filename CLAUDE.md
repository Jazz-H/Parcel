## Purpose & direction

> DRAFT: confirm

**For:** Jazz, as a buy-and-hold real-estate investor; also a public portfolio project (`docs/portfolio-entry.md`).
**Job:** turn officially published housing data (Redfin, Zillow ZORI) into a refreshable SQLite star schema of monthly
metro metrics that a Power BI report reads to answer **market selection** (where to look) and **timing** (heating or
cooling).
**Direction:** the Power BI report assembled and published to web, and the portfolio entry finished (`PLAN.md` Steps
B to D); then the stretch items: Census enrichment, the Deal Screener (`fact_listing`), threshold alerts.
**Never:** scraping (official, published data only); a view that doesn't answer selection, timing or deal context
(`PLAN.md`'s hard rule); secrets in the repo (`.env` is git-ignored).
**Constraints:** Python 3.12 run as a module (`python -m parcel.run`), not installed; SQLite plus a committed sample in
`data/sample/`; a weekly GitHub Actions refresh on GitHub-hosted runners; public sources and free tiers only; the Power
BI report is assembled by hand from `powerbi/MEASURES.md`. Budget and hosting beyond that: unknown.

Layout: By-Type (pipeline stages in `parcel/`: `ingest/` is I/O to the sources, `transform/` the domain logic,
`db/` storage; two Areas today, the **Market Data** pipeline and the **Report**; the **Deal Screener** would be the third
and the switch to By-Feature, ADR 0001)

Plan and status: `PLAN.md`. Source findings: `docs/data-spike.md`. Report spec: `powerbi/MEASURES.md`. Terms:
`GLOSSARY.md`.

## Agent skills

Matt Pocock's skills come from the `mattpocock-skills` plugin (`claude-plugins-official`), turned on for every Claude
Code session in this repo by `.claude/settings.json`; it updates itself.

### Issue tracker

Issues and specs live in this repo's GitHub Issues (gh CLI). See `docs/agents/issue-tracker.md`.

### Triage labels

The five default triage labels (needs-triage, needs-info, ready-for-agent, ready-for-human, wontfix). See
`docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` and `docs/adr/` at the repo root, created only when a term or decision gets settled. See
`docs/agents/domain.md`.

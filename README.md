# Grokbot-Credit-Check

An autonomous OSINT due-diligence skill for **Grok Bot** (and Cursor) designed to audit startups, AI platforms, and cloud/SaaS vendors against verifiable public primary sources.

## Why This Exists

Marketing pages and press releases are easy to inflate. Primary technical, legal, financial, and social records are much harder to fake—especially when triangulated together.

`Grokbot-Credit-Check` runs an **Orchestrator + Role-Based Subagent Swarm** that cross-examines:
- **Marketing LP vs. Technical Docs vs. Job Postings**
- **DNS / IP / CNAME / TLS / Shared-IP Co-Location**
- **Statutory Balance Sheets, Corporate Registries & Government Filings**
- **X Social Graphs** (VC/angel circles, sponsor-to-case-study ties, and zero-overlap stealth operators)
- **Pricing, Artifact Provenance, Legal Addenda & Real User Complaints**

## Key Design Principles

- **Orchestrator + Role-Based Subagents**: Splits Phase 1 into 5 dedicated parallel investigation streams (1 angle per subagent) so nothing gets shallowly skimmed.
- **Zero-Stop Autonomous Execution**: Explicitly prohibits the bot from pausing mid-investigation to ask *"Would you like me to also check X?"*. Anomalies automatically trigger Phase 2 deep-dive subagents until every public lead is exhausted.
- **Strict OSINT & Evidence-First**: Public sources only. Every material finding requires a primary URL, date, and exact quote, with verified facts strictly separated from inferences and public-info limits.

## Usage

Import `SKILL.md` into your Grok Bot skill library (or place it in your Cursor skills directory) and invoke it with a target company, product name, or domain:

```text
/startup-credit-check <Company or Service Name> (<domain>)
```

## Disclaimer

This skill is intended strictly for lawful open-source due diligence and competitive analysis using publicly available information. Always verify findings directly against primary sources before making business or legal decisions.

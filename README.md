# Grokbot-Credit-Check

A Grok Bot skill for running OSINT credit checks on people active on X—with Japanese startups and their founders as the main use case.

## What It Does

Using an Orchestrator + role-based subagent swarm, it cross-checks public claims against primary sources without stopping mid-investigation:

- **X social graph & background** (interactions, circles, past projects, stealth collaborators)
- **Japanese corporate registries & financial filings** (statutory balance sheets, NTA registry, government portals)
- **Infrastructure & DNS reality** (shared IPs, marketing vs. docs vs. job postings)
- **Pricing, terms/SLA & real user feedback**

## Usage

Import `SKILL.md` into Grok Bot (or Cursor) and run:

```text
/startup-credit-check <@handle, person, or startup name>
```

## Note

Public primary sources only. Verify findings directly before making business or legal decisions.

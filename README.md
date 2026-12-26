# Grokbot-Credit-Check

A Grok Bot skill for running OSINT credit checks on people active on X—with startups and their founders as the main use case.

## What It Does

Using an Orchestrator + role-based subagent swarm, it cross-checks public claims against primary sources without stopping mid-investigation:

- **X, GitHub & LinkedIn background** (social graphs, career histories, past projects, stealth collaborators)
- **Corporate registries & financial filings**
- **Infrastructure & DNS reality** (shared IPs, marketing vs. docs vs. job postings)
- **Pricing, terms/SLA & real user feedback**

Every report leads at the top with a **`0–10` Credibility Score**, a decisive **one-line deal verdict** (*safe to transact* vs. *walk away*), and the primary-source rationale behind the score.

## Usage

Import `SKILL.md` into Grok Bot (or Cursor) and run:

```text
/startup-credit-check <@handle, person, or startup name>
```

## Note

Public primary sources only. Verify findings directly before making business or legal decisions.

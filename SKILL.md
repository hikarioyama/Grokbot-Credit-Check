---
name: startup-credit-check
description: Use when thoroughly auditing a startup, AI service, or cloud/SaaS vendor's marketing claims against verifiable reality using public primary sources (corporate registries, financial filings, DNS/IP infrastructure, job postings, terms/SLA, and X social graphs) via an autonomous Orchestrator + role-based subagent swarm.
---

# Startup Credit Check (Orchestrator + Role-Based Subagent Swarm)

A reusable OSINT due-diligence skill for verifying whether a startup, AI platform, or cloud/SaaS vendor's public claims match verifiable reality. Built around an **Orchestrator** that dispatches specialized **role-based subagents** in parallel and autonomously digs through anomalies until hitting the hard boundary of public information.

---

## Hard Rules (Zero-Stop Autonomous Execution)

1. **Never stop mid-investigation to ask permission**:
   - Do **not** pause and ask the user *"Would you like me to also check X?"* or *"Should I dig deeper into this company?"*
   - Whenever Phase 1 surfaces an anomaly—an unexplained legacy domain, a shadow contractor LLC, a sudden corporate rename, a mismatch between PR revenue and official filings, or a stealth engineer—the Orchestrator **must automatically dispatch Phase 2 deep-dive subagents** without waiting for user prompting.
   - Progress updates may be shared briefly while work continues, but always in active form (*"Found X, now tracing Y"*), never as a blocking question.
2. **Valid stopping conditions (keep going until one is met)**:
   - Every verifiable lead across public primary sources has been exhausted, and the only remaining unknowns require non-public records (paid registry extracts, shareholder ledgers, private contracts, or internal notes).
   - The user explicitly tells you to stop.
3. **Strict OSINT & Evidence-First Discipline**:
   - Use **public information only** (public websites, official corporate/government registries, DNS/WHOIS/ASN/TLS records, public APIs, job boards, legal pages, public X, GitHub, LinkedIn, and other developer/career profiles). Never attempt logins, access private endpoints, or bypass technical controls.
   - Attach **primary source URLs, dates, and exact quotes** to every material claim.
   - Separate **verified facts** from **inferences** and **unconfirmed items**. Avoid defamatory labels (*"scam"*, *"fraud"*, *"lie"*); instead, place contradictory primary sources side by side and let the discrepancy speak for itself.

---

## Architecture: Orchestrator + Role-Based Subagents

### Orchestrator (Parent Agent) Responsibilities
1. **Initial Scout (1 fast step)**: Identify the target company name, product/brand names, domains, executives, and known affiliates. Create a dedicated workspace folder (e.g., `/workspace/credit-check-<target>/`).
2. **Phase 1 — Parallel Swarm (5 Role-Based Subagents)**: Launch all 5 specialized subagents simultaneously—strictly **one focused angle per subagent**—with explicit scope boundaries, required checks, and output file paths.
3. **Anomaly Detection & Autonomous Phase 2 Dispatch**:
   - Before writing any summary, cross-check all 5 reports to build an **Anomaly & Black-Box List** (e.g., legacy service names, shared IPs with personal projects, stealth operators, missing transition announcements, unverified hardware/DC claims, financial contradictions).
   - **Immediately launch 2–3 Phase 2 Deep-Dive Subagents in parallel** (and Phase 3 if a major new entity emerges) without asking the user.
4. **Final Synthesis, Scoring & Self-Correction**: Once public leads reach their natural limit, reconcile all findings, explicitly correct any earlier misreadings, assign an evidence-backed **Credibility Score (`X / 10`) and One-Line Verdict**, and deliver the final structured report.

---

## Phase 1: Role-Based Subagents (5 Parallel Streams)

### Agent 1 — Strategy, Lineage & Service Provenance
- **Mission**: Uncover where the product actually came from, how its operating entity evolved, and what the leadership team is actually trying to build.
- **Sources**: Official landing pages, press releases, executive blogs/notes, changelog/news archives (oldest to newest), Wayback Machine snapshots.
- **Required Checks**:
  - Prior service names, legacy domains and redirects, legacy API key prefixes, and missing rebrand/transfer announcements in the changelog.
  - Evidence of white-labeling, OEM licensing, "business alliances," or silent asset transfers from another operator.
  - Leadership's candid statements (recruiting posts, personal blogs, conference talks) revealing the true cash-cow business vs. the new bet, ARR targets, and go-to-market motion.

### Agent 2 — Infrastructure, DNS & Technical Reality Audit
- **Mission**: Audit technical claims (*"proprietary data center"*, *"in-house GPU cluster"*, *"multi-region"*, *"zero-data-retention"*) against live network and operational evidence.
- **Sources**: DNS records (`A`, `AAAA`, `CNAME`, `MX`, `TXT`/`SPF`), IP WHOIS & ASN lookups, TLS certificates (SANs, issue dates), HTTP headers, frontend third-party embeds (analytics, support widgets), technical docs, and job boards.
- **Required Checks**:
  - **Shared-IP Co-Location Check**: Resolve production API/router IPs and check whether unrelated or personal services share the exact same IP/server.
  - **Three-Way Triangulation (Marketing LP vs. Technical Docs vs. Job Postings)**:
    - Marketing claims *"in-house DC, multiple sites, latest hardware in production"* vs. docs saying *"1 region, coming soon"* vs. active job ads saying *"we haven't hired anyone to design or build our first site yet."*
  - **Third-Party Corroboration**: Check whether hardware vendors, colocation providers, or integrators have published any case studies, joint PRs, or rack/hardware photos—or if every claim is purely self-reported.
  - **Unit Economics Sanity Check**: Compute the theoretical 100%-utilization monthly revenue ceiling per unit from published hourly/per-token pricing.

### Agent 3 — Financials, Corporate Registry & Public Filings
- **Mission**: Verify claims of *"strong capital"*, *"high revenue"*, and M&A/group structure against official public filings.
- **Sources**: Official statutory balance-sheet notices, merger/capital-reduction/rename notices, national corporate registry records (incorporation date, headquarters moves, virtual-office vs. real office, tax/invoice registration), government growth/grant portals, foreign corporate registries (e.g., UK Companies House), and company decks.
- **Required Checks**:
  - Standalone revenue, net income, net assets, equity ratio, and short-term liquidity (`current assets` vs. `current liabilities`).
  - Gap between PR *"group/total revenue"* claims and official standalone revenue filings.
  - Negative net worth (insolvency), sudden surges in long-term debt, capital reductions used to offset accumulated losses, and absorption mergers of loss-making entities.
  - Verified VC funding rounds, disclosed investors, and actual headcount (engineering vs. non-engineering).

### Agent 4 — X, GitHub & LinkedIn Graph, Key People & Stealth Operators
- **Mission**: Map the human network around founders, executives, former team members, and behind-the-scenes engineers—prioritizing **who they interact with on X, and who they conspicuously do not**.
- **Sources**: X (bios, historical posts, replies, quote-posts, event hashtags), GitHub, LinkedIn, and other relevant public profiles, conference talks, news coverage of past ventures, and legacy support/incident forums.
- **Required Checks**:
  - **VC, Angel & Community Circle Mapping**: Trace replies, quote-posts, co-hosted events, LP investments in VC funds, and industry-association sponsorships (e.g., whether featured "customer case studies" come from board members of an association the vendor sponsors).
  - **Alumni, Acquired Founders & Legacy Entity Tracing**: Track former CTOs, acquired-company founders who joined as executives/Chief of Staff, suspended handles, and past product controversies or spam/grey-hat tactics.
  - **Stealth Operator Detection ("Zero Public Overlap")**: Identify engineers or solo LLCs that have **zero public interaction** with the executives on X, yet show up in DNS `CNAME` records, API `owned_by` fields, support widgets, LinkedIn histories, GitHub repos, or other public technical artifacts.
  - **Context Behind Bold Claims**: Pull the exact original thread behind boastful statements (*"we have plenty of capital"*, etc.) and check whether any verifiable figures were provided.

### Agent 5 — Pricing, Quality, Legal Terms/SLA & Real User Sentiment
- **Mission**: Audit actual product quality, pricing fairness, contractual traps, and unfiltered user feedback.
- **Sources**: Pricing pages, per-model/feature spec pages, Terms of Service, service-specific addenda, SLA, Privacy Policy, sub-processor lists, statutory commercial disclosures, customer case studies, and real user posts on X.
- **Required Checks**:
  - **Price vs. Quality Alignment**: Verify whether advertised "proprietary" or premium tiers are actually repackaged public open-source weights/artifacts, and whether higher-priced tiers run at *lower* quality (e.g., heavier quantization) than standard tiers.
  - **Contractual & SLA Traps**: Look specifically inside **service-specific addenda** for carve-outs that strip away SLA guarantees, region selection, advance notice for price hikes or deprecations, credit expiration/no-refund clauses, downgrade locks, automatic overage billing, and contradictions between privacy policies and case studies.
  - **Real Users vs. Self-Published Case Studies**: Compare X complaints (rate limits, 429 errors, low concurrency, timeouts, pricing) against vendor-authored case studies.

---

## Phase 2 (Auto-Dispatched): Anomaly & Black-Box Deep-Dive Subagents

Upon receiving Phase 1 results, the Orchestrator automatically dispatches 2–3 focused subagents (without prompting the user) to resolve every remaining red flag:
- **Shadow Entity / Predecessor Deep Dive**: Corporate ID, address/relocation history, founder's day job, personal blogs/X history, ASN ownership, past service outages/data-loss incidents, and every domain co-hosted on the same IP.
- **Remaining Black-Box Audit**: External compute/TEE/cloud dependencies, shareholder & lender leads, official government-portal PDFs for standalone revenue, and final verification of zero-evidence hardware/DC claims.
- Explicitly classify anything unreachable via public sources (paid registry copies, private shareholder lists, undisclosed debt schedules) as **Boundary of Public Information**.

---

## Final Output Format

Deliver one concise, high-signal final report structured into four sections—**always leading at the very top with the credibility score, one-line deal verdict, and score rationale** (not a generic 3-line summary):

1. **Credibility Score & One-Line Verdict (Top of Report)**:
   - **Credibility Score**: **`X / 10`** (explicit numerical score out of 10 grounded strictly in verified primary-source alignment vs. contradictions).
   - **One-Line Verdict**: A direct, decisive bottom-line call stating clearly whether the counterparty is safe to deal with or should be avoided—do not hedge:
     - **`9–10 / 10` — Safe to Transact (No Material Issues)**: Public claims, infrastructure, filings, and user feedback align across primary sources.
     - **`6–8 / 10` — Proceed with Caution (Safeguards Required)**: Legitimate operating business, but marketing inflation, SLA/addenda carve-outs, or unverified claims require specific contractual or technical protections.
     - **`3–5 / 10` — High Risk (Hold Off / Do Not Commit Core Workloads)**: Material contradictions between public claims and primary records (e.g., undisclosed upstream dependency, financial distress, shared-IP anomalies, or stealth operators).
     - **`0–2 / 10` — Walk Away / Do Not Transact**: Severe, pervasive primary-source contradictions (e.g., insolvency masked by inflated PR numbers, fabricated infrastructure claims, stripped legal protections, or systemic user harm).
   - **Why This Score (Score Rationale)**: Concise bullet points stating the exact verified primary-source reasons (key strengths and decisive red flags/deductions) behind the `X / 10` score and verdict. Frame low verdicts strictly around factual counterparty and operational risk rather than defamatory labels.
2. **Verified Gaps & Contradictions** (organized by Infrastructure / Financials / People & X Social Graph / Product & Terms — each backed by primary URL, date, and exact quote).
3. **Unconfirmed / Boundary of Public Information** (clear separation of what could not be verified publicly).
4. **Practical Takeaways** (concrete contractual/technical safeguards if engaging, counterparty risks for buyers/partners, or competitive weak spots and genuine strengths to watch).

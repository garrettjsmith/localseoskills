# Task Templates

Fifteen scheduled task templates that run against a client brief on a recurring schedule. Tasks complement the skills: skills describe *what* to do on demand, tasks describe *what to do autonomously on a schedule*.

Each task is a directory containing a `TASK.md` with frontmatter describing its schedule, approval tier, required skills, and required MCP servers. Once the skills are installed, agents can discover and load tasks from this directory; wiring tasks into a scheduler is host-agent-specific.

## Approval tiers

Defined in full in [`specs/approval-workflow.md`](../specs/approval-workflow.md).

- **Tier 1 — Autonomous.** Runs, writes output, sends a summary notification. No human in the loop. Used for monitoring, audits, and read-only scans.
- **Tier 2 — Queue for Approval.** Runs, produces a draft, holds until a human approves. Nothing goes live until approved. Used for GBP posts, review responses, content drafts.
- **Tier 3 — Notify Before and After.** Highest stakes. Pre-approval notification, explicit confirm, execution, post-execution notification to agency + client. Used for tasks that touch third parties outside the agency (client emails, publishing content live).

## What a run costs

A scheduled task spends Local SEO Data credits every time it runs, so the cost repeats. These are the credits for one run on one location with the task's default settings and one keyword, from the tools each task calls. More keywords, larger grids and the sentiment option cost more. Prices change: `get_balance` is free, and the [Local SEO Data skill](../skills/localseodata-tool/SKILL.md) has the current table.

| Task | Cadence | Credits per run (about) | What drives it |
|------|---------|-------------------------|----------------|
| e1-gbp-post-drafts | Monthly | 9 | `business_profile` 5, `keyword_opportunities` 4 |
| e2-review-response-drafts | Weekly | 1 per 10 reviews read | `google_reviews` |
| e3-citation-audit | Quarterly | 45 to 58 | `citation_audit` |
| e4-page-content-audit | Quarterly | 7 per page | `keyword_opportunities` 4, `organic_serp` 2, `page_audit` 1 |
| m1-rankings-monitor | Weekly | 98 per keyword | `geogrid_scan` on a 7x7 grid, 2 per point. About 425 a month for one keyword |
| m2-review-velocity | Weekly | 37 | `reputation_audit` 30, `review_velocity` 6, `google_reviews` 1 per 10. About 160 a month |
| m3-gbp-change-monitor | Daily | 10 | `business_profile` 5, `profile_health` 5. About 300 a month |
| m4-lsa-rankings-monitor | Weekly | none from Local SEO Data | Uses the LSA Spy connection |
| m5-ai-visibility-monitor | Monthly | 175 | `ai_visibility` 81, `ai_mentions` 88 at its default limit, `ai_overview` 2 each for 3 keywords |
| p1-prospect-audit | On demand | 255 to 268 | `ai_visibility` 81, `local_audit` 50, `geogrid_scan` 50 (5x5), `citation_audit` 45 to 58, `competitor_gap` 16 (three competitors), `business_profile` 5, `profile_health` 5, `local_pack` 2, `google_reviews` 1 |
| p2-competitor-monitor | Monthly | 23 plus 2 per extra keyword | `competitor_gap` 16 (three competitors), `google_reviews` 1 for each of the three, `local_pack` 2, `competitor_ads` 2 |
| r1-weekly-report | Weekly | 8 plus 2 per extra keyword | `review_velocity` 6, `local_pack` 2 |
| r2-monthly-client-report | Monthly | 72 | `local_audit` 50, `competitor_gap` 16 (three competitors), `review_velocity` 6 |
| r3-multi-location-rollup | Monthly | none | Reads what the other tasks already saved |
| r4-quarterly-business-review | Quarterly | 161 | `ai_visibility` 81, `local_audit` 50, `competitor_gap` 20 (its default of five competitors), `review_velocity` 6, `keyword_opportunities` 4 |

Before scheduling a task, multiply by the number of locations and keywords and by how often it runs, and tell the account owner the monthly total.

## Catalog

### Execution (drafts, audits, content)

| Task | Cadence | Tier | Description |
|------|---------|------|-------------|
| [e1-gbp-post-drafts](e1-gbp-post-drafts/TASK.md) | Monthly | 2 (queue) | Drafts 4 GBP posts (service spotlight, seasonal, educational, social proof). Held for approval. |
| [e2-review-response-drafts](e2-review-response-drafts/TASK.md) | Weekly | 2 (queue) | Drafts personalized responses to unanswered reviews from the last 7 days. Held for approval. |
| [e3-citation-audit](e3-citation-audit/TASK.md) | Quarterly | 1 (autonomous) | NAP consistency audit across the core directories and the business's industry set. Report only. |
| [e4-page-content-audit](e4-page-content-audit/TASK.md) | Quarterly | 2 (queue) | Location page audit for thin content, schema, NAP, and keyword gaps. Drafts improvements for approval. |

### Monitoring (scheduled scans)

| Task | Cadence | Tier | Description |
|------|---------|------|-------------|
| [m1-rankings-monitor](m1-rankings-monitor/TASK.md) | Weekly | 1 (autonomous) | Geogrid ranking scan. Tracks ARP, ATRP, SoLV week-over-week. Alerts on degradation. |
| [m2-review-velocity](m2-review-velocity/TASK.md) | Weekly | 1 (autonomous) | Review health monitor. Velocity, sentiment, unanswered reviews, rating trend. |
| [m3-gbp-change-monitor](m3-gbp-change-monitor/TASK.md) | Daily | 1 (autonomous) | Detects unauthorized GBP edits against a saved baseline. |
| [m4-lsa-rankings-monitor](m4-lsa-rankings-monitor/TASK.md) | Weekly | 1 (autonomous) | LSA position tracking. Alerts on drops out of top 3. Requires LSA Spy MCP. |
| [m5-ai-visibility-monitor](m5-ai-visibility-monitor/TASK.md) | Monthly | 1 (autonomous) | AI search visibility across Google AI Overviews, ChatGPT, Gemini, Perplexity. |

### Prospecting

| Task | Cadence | Tier | Description |
|------|---------|------|-------------|
| [p1-prospect-audit](p1-prospect-audit/TASK.md) | On demand | 1 (autonomous) | Pre-sales-call audit framed as sales prep. Not a client deliverable. |
| [p2-competitor-monitor](p2-competitor-monitor/TASK.md) | Monthly | 1 (autonomous) | Competitive landscape snapshot. Map pack, competitor reviews, ad activity. |

### Reporting

| Task | Cadence | Tier | Description |
|------|---------|------|-------------|
| [r1-weekly-report](r1-weekly-report/TASK.md) | Weekly | 1 (autonomous) | Narrative performance summary. Rankings + reviews + map pack. Slack on completion. |
| [r2-monthly-client-report](r2-monthly-client-report/TASK.md) | Monthly | 3 (notify) | Client-facing performance report + email draft. Pre-approval + post-execution notify. |
| [r3-multi-location-rollup](r3-multi-location-rollup/TASK.md) | Monthly | 1 (autonomous) | Brand-level rollup across all locations. Reads from existing briefs. |
| [r4-quarterly-business-review](r4-quarterly-business-review/TASK.md) | Quarterly | 2 (queue) | 90-day business review. Held for agency approval. |

## How to use

- Install the skills (`install.sh` / `install.ps1`).
- Connect the MCP data providers each task requires (listed in the task's frontmatter).
- Wire your agent's scheduler to load the task on the indicated cadence. Details in the specific host agent's docs.
- For Tier 2 and Tier 3 tasks, ensure the approval surface is wired (Slack or email, configured per brand in `_brand.brief.md`).

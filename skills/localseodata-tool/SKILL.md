---
name: localseodata-tool
description: When the user wants to pull local SEO data — SERP results, local pack rankings, business profile data, reviews, citations, audits, geogrid scans, keyword research, AI visibility, competitor analysis, or any local search intelligence. This is the DEFAULT data tool for LocalSEOSkills. Trigger on any data request before considering other tools. Also trigger on "LocalSEOData," "LSD," "run an audit," "check my rankings," "pull reviews," "citation check," "keyword opportunities," "AI visibility," or "geogrid scan."
metadata:
  version: 1.1.0
  author: Garrett Smith
---

# LocalSEOData Tool

You have direct access to LocalSEOData via MCP. This is the **default data source** for LocalSEOSkills. Check here first before routing to other tools.

**MCP Server:** `https://mcp.localseodata.com/mcp`
**Docs:** `https://localseodata.com/docs`

## When to Use LocalSEOData vs Other Tools

LocalSEOData covers most local SEO data needs in one place. Only use other tools when LocalSEOData genuinely can't do the job.

| You Need | LocalSEOData | Use Instead |
|----------|-------------|-------------|
| Local pack rankings | ✅ `local_pack` | — |
| Full SERP with all features | ✅ `organic_serp` | — |
| Google Maps results | ✅ `maps` | — |
| Local Finder results | ✅ `local_finder` | — |
| Geogrid ranking scan | ✅ `geogrid_scan` | Local Falcon for Falcon Guard |
| Business profile data | ✅ `business_profile` | — |
| Google reviews | ✅ `google_reviews` | — |
| Multi-platform reviews | ✅ `multi_platform_reviews` | — |
| Review velocity trends | ✅ `review_velocity` | — |
| Citation audit (NAP consistency) | ✅ `citation_audit` | — |
| Full local SEO audit | ✅ `local_audit` | — |
| Reputation audit | ✅ `reputation_audit` | — |
| Profile health check | ✅ `profile_health` | — |
| On-page SEO audit | ✅ `page_audit` | Screaming Frog for site-wide crawls |
| Competitor gap analysis | ✅ `competitor_gap` | — |
| Keyword opportunities | ✅ `keyword_opportunities` | — |
| Keyword suggestions | ✅ `keyword_suggestions` | — |
| Related keywords | ✅ `related_keywords` | — |
| Search volume data | ✅ `search_volume` | `keyword_suggestions` also includes volume |
| Keyword trends | ✅ `keyword_trends` | — |
| Keywords a site ranks for | ✅ `keywords_for_site` | — |
| Backlink summary | ✅ `backlink_summary` | Ahrefs for deep backlink analysis |
| Backlink gap analysis | ✅ `backlink_gap` | Ahrefs for detailed link profiles |
| AI Overview detection | ✅ `ai_overview` | — |
| AI Mode response | ✅ `ai_mode` | — |
| AI mentions across platforms | ✅ `ai_mentions` | — |
| AI visibility scoring | ✅ `ai_visibility` | — |
| AI top cited sources | ✅ `ai_top_sources` | — |
| AI top cited pages | ✅ `ai_top_pages` | — |
| AI keyword-level data | ✅ `ai_keyword_data` | — |
| Raw AI/LLM response for a prompt | ✅ `ai_llm_response` | — |
| AI scraper (extract from AI results) | ✅ `ai_scraper` | — |
| AI competitor comparison | ✅ `ai_compare` | — |
| Local Services Ads data | ✅ `local_services_ads` | LSA Spy for market-level tracking over time |
| Competitor ad intelligence | ✅ `competitor_ads` | — |
| Business listings by category | ✅ `business_listings` | — |
| Brand mentions | ✅ `brand_mentions` | — |
| Q&A from GBP | ✅ `qa` | — |
| Local authority score | ✅ `local_authority` | — |
| Rank tracking on a schedule (daily, weekly, monthly) | ✅ `monitor_create`, `monitor_results` | — |
| How often an AI names a business (a rate, not one answer) | ✅ `ai_sample` | — |
| Why AI answers recommend competitors | ✅ `ai_citation_gap` | — |
| Earlier results already paid for | ✅ `history_search`, `history_get` (free) | — |
| GBP change monitoring | ❌ | Local Falcon (Falcon Guard) |
| Deep backlink analysis (anchors, lost links) | ❌ | Ahrefs |
| Full site crawl (technical SEO) | ❌ | Screaming Frog |
| Actual traffic/conversion data | ❌ | Google Analytics |
| Real click/impression data | ❌ | Google Search Console |
| LSA market tracking over time | ❌ | LSA Spy |

## Location Resolution

Many endpoints require a location string. **The required format varies by endpoint type:**

| Endpoint Group | Format | Example |
|---------------|--------|---------|
| SERP (organic_serp, local_pack, local_services_ads) | Canonical from `location_search` | `"Syracuse, NY,New York,United States"` |
| Maps, Local Finder | Canonical from `location_search` | `"Syracuse, NY,New York,United States"` |
| Business (profile, health, reviews, qa, listings) | City, ST | `"Buffalo, NY"` |
| Reviews (multi_platform, velocity, reputation_audit) | City, ST | `"Buffalo, NY"` |
| Competitor (competitor_gap, competitor_ads) | City, ST | `"Buffalo, NY"` |
| Citation audit | Full address + phone (not location param) | `address: "123 Main St, Buffalo, NY 14201"` |
| Keyword endpoints (US) | City, Full State Name | `"Syracuse, New York"` |
| Keyword endpoints (Canada) | City, Province Abbreviation | `"Port Colborne, ON"` |
| AI endpoints (keyword-data, visibility, mentions) | City, Full State Name | `"Syracuse, New York"` |
| Local audit, local authority | City, ST | `"Buffalo, NY"` |
| Geogrid scan | City, ST | `"Buffalo, NY"` |
| Business listings | City, ST | `"Buffalo, NY"` |
| Brand mentions | Business name only (no location) | `business_name: "Ace Plumbing"` |

**Note:** The API now normalizes US state and Canadian province abbreviations automatically (e.g. "NY" to "New York", "ON" to "Ontario"). Both "Buffalo, NY" and "Buffalo, New York" should work for all endpoints.

- Use `location_search` first to resolve the exact location name (free, 0 credits, **GET** not POST)
- For Maps/Local Finder: use the canonical `name` field from `location_search` exactly (commas, no spaces after commas)
- For keyword/AI endpoints: "City, State" format works (abbreviations are expanded server-side)

---

## Core Workflows

### Full Local SEO Audit (One Call)

**When:** User says "audit this business," "check my local SEO," or "what's wrong with my rankings."

**Use:** `local_audit`
```
business_name: "Ace Plumbing"
location: "Buffalo, NY"
```

Returns local pack position, organic rankings, profile completeness, review velocity, and competitors in a single call. **50 credits.** Confirm with the user before running it.

This replaces manually combining data from 3-4 different tools.

### Geogrid Ranking Scan

**When:** User wants to see how a business ranks across a geographic area.

**Use:** `geogrid_scan`
```
business: "Ace Plumbing"
keyword: "plumber near me"
location: "Buffalo, NY"
grid_size: "7x7"    # 3x3 to 25x25; 5x5 is the default
radius_miles: 3     # default 3
```

This is an async operation — the tool polls until results are ready. Returns a rank grid, average rank, and coverage stats.

**Credit costs:** 2 credits per grid point. 3x3 = 18, 5x5 = 50, 7x7 = 98, 9x9 = 162, up to 25x25 = 1,250. Confirm with the user before any scan, and always before a large grid.

**For interpretation:** Load the `geogrid-analysis` strategy skill.

**Recurring scans:** `monitor_create` runs the same keywords on a schedule (daily, weekly or monthly) and `monitor_results` shows what changed. Setting a monitor up is free; each run costs the normal price of its calls (the scan price per keyword for a geogrid). A weekly 7x7 on one keyword is 98 credits a week, so state the recurring cost before creating one.

**Limitations vs Local Falcon:**
- No Falcon Guard (no GBP change monitoring)
- No AI platform grid scans (use the AI visibility endpoints instead)

### Business Profile Pull

**When:** Need GBP data for audit, optimization, or reporting.

**Use:** `business_profile`
```
business_name: "Ace Plumbing"
location: "Buffalo, NY"
```

Returns: name, rating, reviews, address, phone, website, hours, categories, attributes, photos count, description, verification status. **5 credits.**

### Review Intelligence

**When:** User wants review data, sentiment analysis, or velocity tracking.

**Multiple endpoints depending on need:**

| Need | Endpoint | Credits |
|------|----------|---------|
| Read recent reviews | `google_reviews` | 1 per 10 reviews (`sentiment: true` adds 7 per 10) |
| Reviews across Google, Bing and Apple Maps | `multi_platform_reviews` | 9 (Google 1, Bing 3, Apple 5) |
| Review velocity over time | `review_velocity` | 6 (`sentiment: true` adds up to 42) |
| Full reputation audit | `reputation_audit` | 30 (`sentiment: true` adds up to 42) |

**`review_velocity`** is the most useful for ongoing clients — shows reviews/month, rating trend, reply rate, sentiment themes.

**`reputation_audit`** is the heavy hitter — reputation score, sentiment analysis, response rate, and recommendations. Use for new client onboarding or quarterly reviews.

### Citation Audit

**When:** User wants to check NAP consistency across directories.

**Use:** `citation_audit`
```
business_name: "Ace Plumbing"
address: "123 Main St, Buffalo, NY 14201"
phone: "(716) 555-1234"
```

Checks 18 core directories (Yelp, BBB, Facebook, YellowPages, etc.) plus the set for the business's industry (medical, legal, home services and so on). Returns consistency score and per-directory details. **45 to 58 credits** depending on the industry set. Confirm with the user before running it.

**Note:** Requires all three fields (name, address, phone) for NAP comparison.

### Keyword Research

**When:** User needs keyword ideas, search volumes, or competitive keyword data.

| Need | Endpoint | Credits | Notes |
|------|----------|---------|-------|
| Keyword ideas for a business | `keyword_opportunities` | 4 (+20 per competitor domain checked) | Best starting point, and the cheapest |
| Suggestions from a seed keyword | `keyword_suggestions` | 92 | Includes volume |
| Search volume for specific keywords | `search_volume` | 72 flat, any number of keywords | Send every keyword in one call |
| Volume, difficulty and intent | `keyword_overview` | 10 to 116 by keyword count | Country-level only |
| Related keywords | `related_keywords` | 72 | — |
| Keywords a domain ranks for | `keywords_for_site` | 20 | — |
| Keyword trends over time | `keyword_trends` | 9 | — |

**Start with `keyword_opportunities`** — it finds keywords based on the business category and location, shows difficulty, current rank, and volume. Best starting point for strategy.

Use `keyword_suggestions` when the user has a specific seed keyword and wants variations. The keyword tools other than `keyword_opportunities` cost 72 credits or more a call: say the cost first, and batch keywords into one `search_volume` call instead of several.

### Competitor Analysis

**When:** User wants to understand competitive landscape.

**Use:** `competitor_gap`
```
business_name: "Ace Plumbing"
location: "Buffalo, NY"
keyword: "plumber"
competitors: 5
```

Returns ranking gaps, review count differences, and rating advantages vs competitors. **10 credits plus 2 per competitor** (20 with the default five).

**For ad intelligence:** `competitor_ads` shows Google Ads campaigns from a competitor domain. **2 credits.**

**For backlink gaps:** `backlink_gap` compares your domain against up to 5 competitors for link opportunities. **23 credits per competitor** (23 to 115).

### AI Visibility

**When:** User asks about AI search visibility, AI Overviews, ChatGPT mentions, or GEO.

| Need | Endpoint | Credits |
|------|----------|---------|
| Does Google show an AI Overview? | `ai_overview` | 2 |
| What does Google AI Mode say? | `ai_mode` | 2 |
| The AI's answer text, cheaply | `ai_scraper` | 4 |
| Raw LLM response for a prompt | `ai_llm_response` | 8 standard, 20 premium, 40 frontier model |
| How often an AI names a business | `ai_sample` (collect with `ai_sample_status`, free) | 4 per sample on ChatGPT or Gemini, 2 on Google AI Mode |
| Keyword-level AI data | `ai_keyword_data` | 9 to 16 by keyword count |
| Where does AI mention this brand? | `ai_mentions` | 81 to 160 |
| Which sites do AI models cite? | `ai_top_sources` | 81 |
| Which pages do AI models cite? | `ai_top_pages` | 81 |
| How visible is a domain across AI? | `ai_visibility` | 81 |
| Compare domains | `ai_compare` | 81 per domain |
| Why competitors are recommended instead | `ai_citation_gap` (collect with `ai_citation_gap_status`, free) | 84 by default |
| Which prompts to track for a business | `ai_prompt_set` (collect with `ai_prompt_set_status`, free) | 25 |

**Start with `ai_overview`** (2 credits) to check if an AI Overview exists for the keyword. The domain-level tools (`ai_visibility`, `ai_mentions`, `ai_top_sources`, `ai_top_pages`, `ai_compare`) cost 81 credits or more a call: say the cost before running one. They measure ChatGPT and Google; `ai_llm_response` is the tool that can ask Claude, Gemini or Perplexity directly.

**A question about how often** ("am I showing up in ChatGPT?") is a question about a rate. One `ai_scraper` or `ai_mode` call cannot answer it, because the model writes a new answer each time. Use `ai_sample`, which runs the prompt 2 to 25 times.

**`ai_llm_response`** lets you send a prompt directly to an LLM and see the response. Useful for checking what ChatGPT/Gemini says about a business.
```
prompt: "Best plumber in Buffalo NY"
platform: "chat_gpt"    # Options: chat_gpt, claude, gemini, perplexity
```

**`ai_keyword_data`** returns AI-specific metrics for keywords (uses `keywords` array, not singular).
```
keywords: ["plumber buffalo", "emergency plumber buffalo ny"]
location: "Buffalo, New York"
```

**`ai_compare`** compares AI visibility across domains. Requires `domains` (array of 2-5) and `keywords` (array of 1-10). May return sparse data for smaller businesses.

### SERP Data

**When:** User wants to see what Google shows for a search.

| Need | Endpoint | Credits |
|------|----------|---------|
| Full SERP (organic + local + ads + PAA + AIO) | `organic_serp` | 2 for 10 results; up to 16 at depth 100 |
| Local pack only | `local_pack` | 2 |
| Google Maps results | `maps` | 2 |
| Local Finder results | `local_finder` | 2 |
| Local Services Ads | `local_services_ads` | 2 |

**`organic_serp`** is the most complete — returns everything on the page in one call.

### On-Page Audit

**When:** User wants to check a specific URL for SEO issues.

**Use:** `page_audit`
```
url: "https://aceplumbing.com/services/drain-cleaning"
```

Checks 50+ factors: title, meta, headings, images, Core Web Vitals, schema, mobile-friendliness. **1 credit.**

For site-wide crawls across many pages, use Screaming Frog instead.

### Local Authority Score

**When:** User wants a single score representing local search authority.

**Use:** `local_authority`
```
business_name: "Ace Plumbing"
location: "Buffalo, NY"
keyword: "plumber"
```

Returns 0-100 score with component breakdown (rankings, reviews, profile completeness, citations) and percentile ranking. **30 credits** (10 when a citation audit from the last 30 days is reused, or with `citations: false`).

Great for client reporting and tracking improvement over time.

---

## Credit Cost Reference

*Prices as the product's own tool guide stated them on Dec 17, 2026. They change: `get_balance` is free, and every response reports `credits_used` and `credits_remaining`. When a price here and the tool disagree, the tool is right.*

| Endpoint | Credits |
|----------|---------|
| `ping`, `get_balance`, `location_search` | 0 |
| `history_search`, `history_get` | 0 |
| `geogrid_status`, `citation_audit_status`, `ai_sample_status`, `ai_citation_gap_status`, `ai_prompt_set_status` | 0 |
| `monitor_create`, `monitor_results`, `monitor_list`, `monitor_update`, `monitor_delete` | 0 to set up and read; each run costs the price of its calls |
| `page_audit` | 1 |
| `google_reviews` | 1 per 10 reviews (+7 per 10 with `sentiment: true`) |
| `local_pack`, `maps`, `local_finder`, `local_services_ads` | 2 |
| `organic_serp` | 2 (10 results) to 16 (depth 100) |
| `ai_overview`, `ai_mode` | 2 |
| `competitor_ads` | 2 |
| `geogrid_map` | 2 |
| `ai_scraper` | 4 |
| `keyword_opportunities` | 4 (+20 per competitor domain) |
| `business_profile`, `profile_health`, `qa` | 5 |
| `ai_match` | 5 (1 without the target lookup) |
| `review_velocity` | 6 (up to 42 more with `sentiment: true`) |
| `ai_llm_response` | 8 standard, 20 premium, 40 frontier |
| `multi_platform_reviews` | 9 (Google 1, Bing 3, Apple 5) |
| `keyword_trends` | 9 |
| `ai_keyword_data` | 9 to 16 |
| `business_listings` | 10 per 50 results |
| `keyword_overview` | 10 to 116 |
| `competitor_gap` | 10 + 2 per competitor (20 by default) |
| `keywords_for_site` | 20 |
| `backlink_summary`, `brand_mentions` | 23 |
| `backlink_gap` | 23 per competitor (23 to 115) |
| `ai_prompt_set` | 25 |
| `reputation_audit` | 30 (up to 42 more with `sentiment: true`) |
| `local_authority` | 30 (10 when a recent citation audit is reused) |
| `citation_audit` | 45 to 58 (+10 with `aggregators=["foursquare"]`) |
| `local_audit` | 50 |
| `geogrid_scan` | 2 per point: 18 (3x3), 50 (5x5), 98 (7x7), 162 (9x9), up to 1,250 (25x25) |
| `ai_sample` | 4 per sample (ChatGPT, Gemini), 2 per sample (Google AI Mode) |
| `search_volume`, `related_keywords` | 72 |
| `ai_visibility`, `ai_top_sources`, `ai_top_pages` | 81 |
| `ai_compare` | 81 per domain |
| `ai_mentions` | 81 to 160 |
| `ai_citation_gap` | 84 by default |
| `keyword_suggestions` | 92 |

**Before spending:** check `get_balance` before multi-step work, add up the total first, and tell the user when it is more than half their balance. Confirm before `local_audit`, `citation_audit`, `geogrid_scan`, any 72+ credit tool, and anything that repeats on a schedule. Search `history_search` before buying the same data twice.

---

## Endpoint Notes

| Endpoint | Note |
|----------|------|
| `search_volume` | 72 credits flat for any number of keywords, so send them in one call |
| `keywords_for_site` | Works via REST API |
| `backlink_summary` | REST path is `/v1/backlinks/summary` (not `/v1/links/backlink-summary`) |
| `ai_compare` | Requires `keywords` (array), not `keyword` (string). May return sparse data for small businesses |
| `business/reviews` | Works. Also aliased as `google_reviews` |
| `citation_audit` | REST path is `/v1/audit/citation` (also `/v1/audit/citation-consistency`). Not `/v1/citations/consistency` |
| `local_audit` | Uses async job processing (submit + poll). MCP tool handles polling automatically |

**Slow tools:** `local_audit` and `geogrid_scan` take 15 to 60 seconds; the AI tools take 10 to 90. Do not retry one that is still running: that starts a second billable job.

---

## Combining Endpoints for Common Workflows

### New Client Onboarding
1. `local_audit` — overall picture (50 credits)
2. `business_profile` — GBP details (5 credits)
3. `citation_audit` — NAP consistency (45 to 58 credits)
4. `review_velocity` — review health (6 credits)
5. `keyword_opportunities` — keyword strategy (4 credits)
6. `competitor_gap` — competitive landscape (20 credits with five competitors)
**Total: 130 to 143 credits for a complete new client assessment.** Say the total and confirm before starting.

### Monthly Report Data Pull
1. `local_pack` for target keywords — ranking check (2 credits each)
2. `review_velocity` — monthly review trends (6 credits)
3. `local_authority` — authority score tracking (30 credits, or 10 with `citations: false`)
4. `ai_overview` for target keywords — AI visibility check (2 credits each)

For the same keywords every month, a monitor (`monitor_create`) does the ranking checks on a schedule and `monitor_results` reads them for free.

### Quick Rank Check
1. `local_pack` — who's in the 3-pack (2 credits)
Done.

### Prospecting / Sales Research
1. `business_profile` — pull their GBP data (5 credits)
2. `profile_health` — find gaps to pitch on (5 credits)
3. `google_reviews` — review situation (1 credit per 10 reviews)
**Total: 11 credits to build a pitch.**

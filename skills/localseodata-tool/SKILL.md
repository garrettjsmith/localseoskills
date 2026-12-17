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
| Geogrid ranking scan (Google, Apple or Bing) | ✅ `geogrid_scan` | — |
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
| Search volume data | ✅ `search_volume` | — |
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
| Apple Maps rankings and listing | ✅ `apple_maps`, `apple_business_profile` | — |
| Bing local rankings and listing | ✅ `bing_local`, `bing_business_profile` | — |
| Local Services Ads data | ✅ `local_services_ads` | LSA Spy for market-level tracking over time |
| Competitor ad intelligence | ✅ `competitor_ads` | — |
| Business listings by category | ✅ `business_listings` | — |
| Brand mentions | ✅ `brand_mentions` | — |
| Q&A from GBP | ✅ `qa` | — |
| Local authority score | ✅ `local_authority` | — |
| Tracking on a schedule: rankings, geogrids, AI answers, new reviews, GBP changes | ✅ `monitor_create`, `monitor_results` | — |
| How often an AI names a business (a rate, not one answer) | ✅ `ai_sample` | — |
| Why AI answers recommend competitors | ✅ `ai_citation_gap` | — |
| Whether a business an AI named is the client | ✅ `ai_match` | — |
| A shareable image of a finished geogrid | ✅ `geogrid_map` | — |
| Earlier results already paid for | ✅ `history_search`, `history_get` (free) | — |
| Deep backlink analysis (anchors, lost links) | ❌ | Ahrefs |
| Full site crawl (technical SEO) | ❌ | Screaming Frog |
| Actual traffic/conversion data | ❌ | Google Analytics |
| Real click/impression data | ❌ | Google Search Console |
| LSA market tracking over time | ❌ | LSA Spy |

## Location Resolution

Most tools take a plain `location` like `"Buffalo, NY"`. State and province abbreviations are expanded for you, so `"Buffalo, NY"` and `"Buffalo, New York"` both work.

| Tool group | What to pass |
|------------|--------------|
| Search, maps, reviews, business, audits, geogrid, competitor | `location: "Buffalo, NY"` |
| Citation audit | The full `address` and `phone`, not a `location` |
| Brand mentions | The business name only |
| Reviews for a chain or franchise | The store's `place_id` from `business_profile`. A name and city lookup can come back empty for chains |

- `location_search` is free. Use it when a call returns nothing for a place, or the name is ambiguous ("Hamilton" against "Hamilton Township"). It takes `q` (the name), and optionally `state` and `country`.
- **Some results are country-wide whatever location you pass:** `ai_visibility`, `ai_compare`, `ai_mentions`, `ai_top_sources`, `ai_top_pages`, `ai_keyword_data`, `keyword_overview`, `keywords_for_site` and `keyword_trends`. Do not present those numbers as local.
- `search_volume` and `keyword_suggestions` return local numbers where they exist and fall back to the country. Check `volume_scope` and `location_used` in the response before calling a number local.
- For AI answers about a specific town, use `ai_mode`, or `ai_scraper` or `ai_sample` on Gemini, or `ai_sample` on `google_ai_mode` (which needs a `location`). ChatGPT answers are country-level.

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
grid_size: "7x7"    # odd sizes from 3x3 to 25x25; 5x5 is the default
radius_miles: 3     # default 3
```

Returns a rank grid, average rank, and coverage stats. Pass `place_id` instead of the name when you have it: it is more reliable. `engine` is `google` (default), `apple` or `bing`.

**Credit costs:** on Google, 2 credits per grid point: 3x3 = 18, 5x5 = 50, 7x7 = 98, 9x9 = 162, up to 25x25 = 1,250. On Apple or Bing, 3 per point, up to 11x11. Confirm with the user before any scan, and always before a large grid.

**If the scan returns a `job_id` instead of a grid,** collect it with `geogrid_status` (free). Do not scan again. `geogrid_map` (2 credits) turns a finished scan's `job_id` into a shareable map image.

**For interpretation:** Load the `geogrid-analysis` strategy skill.

**Recurring scans:** `monitor_create` runs the same keywords on a schedule and `monitor_results` (free) shows what changed. See "Tracking Over Time" below. A weekly 7x7 on one keyword is 98 credits a week.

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
| Read recent reviews | `google_reviews` | 1 per 10 reviews. `sentiment: true` adds 7 for 10 reviews, 21 for 20, 28 for 30, 35 for 40, 42 for 50 or more |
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
| Keyword ideas for a business | `keyword_opportunities` | 4 (+20 per competitor domain, up to 3) | Best starting point, and the cheapest. Takes `business_name` and `location`, not a keyword |
| Suggestions from a seed keyword | `keyword_suggestions` | 92 | Includes volume |
| Search volume for specific keywords | `search_volume` | 72 flat, up to 1,000 keywords | Send every keyword in one call |
| Volume, difficulty and intent | `keyword_overview` | 10 for one keyword, 11 for 10, 20 for 100, 116 for 1,000 | Country-level only |
| Related keywords | `related_keywords` | 72 | — |
| Keywords a domain ranks for | `keywords_for_site` | 20 | Country-level |
| Keyword trends over time | `keyword_trends` | 9 | Country-level |

**Start with `keyword_opportunities`** — it finds keywords based on the business category and location, shows difficulty, current rank, and volume. Best starting point for strategy.

Use `keyword_suggestions` when the user has a specific seed keyword and wants variations. `keyword_suggestions`, `search_volume` and `related_keywords` cost 72 credits or more a call: say the cost first, and send every keyword in one `search_volume` call instead of several.

**Reading volume numbers:** a null `search_volume` means no data, not zero searches. Below about 500 searches a month, cost-per-click, competition and month-to-month changes are noise: report the volume and leave those out.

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
| The AI's answer text, cheaply | `ai_scraper` (ChatGPT, Gemini) | 4 |
| One model's answer to a prompt | `ai_llm_response` (ChatGPT, Claude, Gemini, Perplexity) | 8 standard, 20 premium, 40 frontier model. With `web_search: true`: 24 on ChatGPT, 27 on Gemini, 40 on Claude |
| How often an AI names a business | `ai_sample`, collected with `ai_sample_status` (free) | 4 per sample on ChatGPT or Gemini, 2 on Google AI Mode |
| Is a business the AI named the client? | `ai_match` | 5 (1 without the target lookup) |
| Keyword-level AI data | `ai_keyword_data` | 9 for one keyword up to 16 for 100 |
| Which prompts to track for a business | `ai_prompt_set`, collected with `ai_prompt_set_status` (free) | 25, plus 20 per extra office |
| Where AI answers mention a keyword's businesses | `ai_mentions` | 88 at the default limit (81 to 160) |
| Which sites do AI models cite? | `ai_top_sources` | 81 |
| Which pages do AI models cite? | `ai_top_pages` | 81 |
| How visible is a domain across AI? | `ai_visibility` | 81 |
| Compare domains | `ai_compare` | 81 per domain |
| Why competitors are recommended instead | `ai_citation_gap`, collected with `ai_citation_gap_status` (free) | 84 by default |

**Start with `ai_overview`** (2 credits) to check if an AI Overview exists for the keyword. The domain-level tools (`ai_visibility`, `ai_mentions`, `ai_top_sources`, `ai_top_pages`, `ai_compare`) cost 81 credits or more a call, measure ChatGPT and Google only, and are country-wide. Say the cost before running one.

**A question about how often** ("am I showing up in ChatGPT?") is a question about a rate. One `ai_scraper` or `ai_mode` call cannot answer it, because the model writes a new answer each time. Use `ai_sample`, which asks the same question several times:
```
keyword: "Our basement is flooding in Orchard Park, NY. Who can come out tonight?"   # the prompt goes in `keyword`
platform: "chat_gpt"    # chat_gpt, gemini, or google_ai_mode
samples: 10             # 2 to 25, required
location: "Orchard Park, NY"
```
It returns a `job_id`: wait about 30 seconds, then poll `ai_sample_status`.

**Reading a sample:**
- `recommended_businesses` is the shortlist the answer actually recommends. Quote `shortlist_rank` and `shortlist_rate` when asked "does AI recommend us".
- `businesses` is the platform's listing of businesses, which often differs from the shortlist. Gemini has no listing, so an empty `businesses` there means nothing.
- A refusal is counted in `samples_refused`, not as the business being absent. Rates use `samples_returned`.
- Do not decide whether an AI named the client by comparing names or domains yourself. Pass the businesses to `ai_match`.

**`ai_llm_response`** sends a prompt (up to 500 characters) to one model. For a question about real local businesses, pass `web_search: true`, or the model may answer from memory.
```
prompt: "Best plumber in Buffalo NY"
platform: "chat_gpt"    # chat_gpt, claude, gemini, perplexity
```

**`ai_mentions`, `ai_top_sources` and `ai_top_pages`** take a `keyword`. **`ai_visibility`** takes a `domain` and a `keywords` array (1 to 10). **`ai_keyword_data`** takes a `keywords` array. **`ai_compare`** takes `domains` (2 to 5) and `keywords` (1 to 10) and may return sparse data for smaller businesses.

`ai_overview`, `ai_mode`, `ai_llm_response` and `ai_scraper` are cached for an hour. Pass `fresh: true` only when you mean to ask the same thing again.

### Apple Maps and Bing

| Need | Endpoint | Credits |
|------|----------|---------|
| Who ranks on Apple Maps for a keyword | `apple_maps` | 3 |
| A business's Apple Maps listing | `apple_business_profile` | 5 (3 when you pass the `muid` an earlier call returned) |
| Who ranks in Bing's local results | `bing_local` | 3 |
| A business's Bing listing | `bing_business_profile` | 3 |

`matched: false` on a listing lookup means no listing came back under that name. It does not prove the business is missing: check the rankings tool for the same area before saying so.

### Tracking Over Time

**When:** the same check should run every day, week or month.

**Use:** `monitor_create`, then `monitor_results` (free) to read what changed. `monitor_list`, `monitor_update` and `monitor_delete` manage them.

A monitor can run: local pack, maps, local finder, a geogrid scan, an AI sample, an AI Overview or AI Mode check, one AI answer, new Google reviews, or the business profile (which records changes to name, address, phone, categories, hours, status, description and verification, and a listing that goes missing).

- Managing monitors is free. Each run costs the normal price of its calls: 2 credits per keyword for local pack, maps or finder; the scan price for a geogrid; 5 for a profile check.
- **Call it with `preview: true` first.** That runs the first input once at its normal price, saves nothing, and returns `estimated_credits_per_month`. Give the user that number before creating the monitor.
- Daily runs need a paid plan or a credit pack.
- To track AI visibility, prefer the AI sample over a single answer: one answer changes from run to run.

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

*Checked against the Local SEO Data pricing code on Dec 17, 2026. Prices change: `get_balance` is free, and every response reports `credits_used` and `credits_remaining`. When a price here and the tool disagree, the tool is right.*

| Endpoint | Credits |
|----------|---------|
| `ping`, `get_balance`, `location_search` | 0 |
| `history_search`, `history_get` | 0 |
| `geogrid_status`, `citation_audit_status`, `ai_sample_status`, `ai_citation_gap_status`, `ai_prompt_set_status` | 0 |
| `monitor_create`, `monitor_results`, `monitor_list`, `monitor_update`, `monitor_delete` | 0 to manage and read; each run, and a `preview`, costs the price of its calls |
| `page_audit` | 1 |
| `google_reviews` | 1 per 10 reviews (`sentiment: true` adds 7 to 42) |
| `local_pack`, `maps`, `local_finder`, `local_services_ads` | 2 |
| `organic_serp` | 2 (10 results) to 16 (depth 100) |
| `ai_overview`, `ai_mode` | 2 |
| `competitor_ads` | 2 |
| `geogrid_map` | 2 |
| `apple_maps`, `bing_local`, `bing_business_profile` | 3 |
| `ai_scraper` | 4 |
| `ai_sample` | 4 per sample (ChatGPT, Gemini), 2 per sample (Google AI Mode) |
| `keyword_opportunities` | 4 (+20 per competitor domain) |
| `business_profile`, `profile_health`, `qa` | 5 |
| `apple_business_profile` | 5 (3 with `muid`) |
| `ai_match` | 5 (1 without the target lookup) |
| `review_velocity` | 6 (up to 42 more with `sentiment: true`) |
| `ai_llm_response` | 8 standard, 20 premium, 40 frontier; 24 to 40 with `web_search: true` |
| `multi_platform_reviews` | 9 (Google 1, Bing 3, Apple 5) |
| `keyword_trends` | 9 |
| `ai_keyword_data` | 9 (one keyword) to 16 (100) |
| `business_listings` | 10 per 50 results |
| `keyword_overview` | 10 to 116 |
| `competitor_gap` | 10 + 2 per competitor (20 by default) |
| `keywords_for_site` | 20 |
| `backlink_summary`, `brand_mentions` | 23 |
| `backlink_gap` | 23 per competitor (23 to 115) |
| `ai_prompt_set` | 25 (+20 per extra office) |
| `reputation_audit` | 30 (up to 42 more with `sentiment: true`) |
| `local_authority` | 30 (10 when a citation audit from the last 30 days is reused, or with `citations: false`) |
| `citation_audit` | 45 to 58 (+10 with `aggregators=["foursquare"]`) |
| `local_audit` | 50 |
| `geogrid_scan` | Google 2 per point: 18 (3x3), 50 (5x5), 98 (7x7), 162 (9x9), up to 1,250 (25x25). Apple or Bing 3 per point |
| `search_volume`, `related_keywords` | 72 |
| `ai_visibility`, `ai_top_sources`, `ai_top_pages` | 81 |
| `ai_compare` | 81 per domain |
| `ai_mentions` | 88 at the default limit (81 to 160) |
| `ai_citation_gap` | 84 by default |
| `keyword_suggestions` | 92 |

**Before spending:** check `get_balance` before multi-step work, add up the total first, and tell the user when it is more than half their balance. Confirm before `local_audit`, `citation_audit`, `geogrid_scan`, any 72+ credit tool, and anything that repeats on a schedule. Search `history_search` before buying the same data twice.

---

## Slow and Two-Step Tools

Some tools take a while, and some hand back a `job_id` to collect later. Never run one again while it is still working: that starts a second job you pay for.

| Tool | What to expect |
|------|----------------|
| `local_audit` | 15 to 60 seconds. The tool waits for the result |
| `geogrid_scan` | Waits for the grid. A large grid can return a `job_id`: collect with `geogrid_status` |
| `citation_audit` | Can return a `job_id`: collect with `citation_audit_status` |
| `reputation_audit`, `local_authority` | Can return a `job_id` (`local_authority` can run 90 seconds). Call the same tool again with the same inputs and that `job_id` to collect it, at no charge |
| `ai_sample` | Returns a `job_id`. Wait about 30 seconds, then poll `ai_sample_status` |
| `ai_citation_gap` | Returns a `job_id`. The work takes three to six minutes: wait, then poll `ai_citation_gap_status` |
| `ai_prompt_set` | Returns a `job_id`: collect with `ai_prompt_set_status` |
| `review_velocity`, `multi_platform_reviews` | 10 to 30 seconds, longer with `sentiment: true` |
| `ai_scraper`, `ai_llm_response`, `ai_mode`, `ai_overview` | 10 to 90 seconds |

## Notes

- **Stored results are free to read.** Every response is kept. Before paying to answer "has this changed?" or "did we already check this?", use `history_search` (filter by endpoint, keyword, location, business name, domain or date) and read the result with `history_get`.
- **Rankings are not personalised.** They will differ from what a user sees in their own browser, where Google adjusts for location history and past searches.
- **Review counts and ratings** can trail Google's live display by a few hours.
- **`ai_compare`** needs `keywords` (an array), not `keyword`.
- **Sandbox keys** (`sk_test_*`) return realistic mock data and charge nothing.
- If calls fail with an authorisation error, `ping` (free) tells you whether the connection and key are working.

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

---
name: gbp-tools-tool
description: When the user wants to act on Google Business Profiles they manage in GBP Tools, not just read data. Draft or approve review replies, draft posts, approve profile fixes, pull a client's monthly report link, check map rank from the latest scan, or run a weekly check across clients. Trigger on "GBP Tools," "gbptools," "approve the fixes," "draft replies for my clients," "what's waiting for approval," "send the client their report," or "post this to the profile." This is the execution tool. For research and data pulls, use localseodata-tool.
metadata:
  version: 1.0.0
  author: Garrett Smith
---

# GBP Tools Tool

GBP Tools (https://gbptools.com) runs Google Business Profiles for businesses and agencies. It audits each profile and writes the fixes, then drafts posts and review replies and sends monthly reports. A person approves each change before it goes to Google. Its MCP server lets you do that work from the chat.

The other tool skills read data about a business. This one changes things on profiles the user manages. Treat every write as a change a real business will see.

## When to Use GBP Tools vs Other Tools

| You Need | GBP Tools | Use Instead |
|----------|-----------|-------------|
| Draft replies to a client's new reviews | ✅ `draft_review_reply` | — |
| Post on a client's profile | ✅ `draft_post`, then the owner approves | — |
| Apply the profile fixes an audit wrote | ✅ `list_pending_changes` → `approve_optimization_change` | — |
| Everything waiting on the user across clients | ✅ `list_pending_changes`, `list_posts_to_approve`, `list_reply_drafts` | — |
| A client's month: calls, clicks, directions | ✅ `get_performance` | GA4 for website behavior |
| A link to send the client their report | ✅ `get_report_link` | — |
| Map rank for tracked keywords | ✅ `list_keyword_ranks`, `get_rank_map` | Local Falcon for trend campaigns |
| Rank or audit a business they don't manage | ❌ | `localseodata-tool` |
| Keyword research, competitors, citations | ❌ | `localseodata-tool` |

## Connect

The user needs a GBP Tools account on a paid plan. Agency accounts cover all their clients with one key. Before paying, there's a free audit for one location at https://app.gbptools.com/signup (agencies: `?kind=agency`). The free name check at https://app.gbptools.com/check needs no account.

1. In GBP Tools: **Settings > API & MCP**, make a key. Pick the level:
   - **Read only:** read tools only.
   - **Read and draft:** also saves reply and post drafts that wait for a person.
   - **Read, draft and publish:** also posts and approves. Self-serve accounts only, and only if the owner turned publishing on.
2. Add the server:

```bash
claude mcp add --transport http gbp-tools https://app.gbptools.com/api/mcp --header "Authorization: Bearer $GBPT_API_KEY"
```

Keep the key in an environment variable or the client's secret store, never in a chat message.

3. Check it: call `get_account`. It names the businesses the key covers, the level and when the key expires.

## Tools

| Tool | Level | What it does |
|------|-------|--------------|
| `get_account` | read | Businesses on the key, level, abilities, expiry |
| `list_locations` | read | Every location with Google status, health score, review totals |
| `get_location` | read | One location with its health checklist |
| `list_reviews` | read | Reviews, newest first. Filters: `replied`, `min_rating`, `max_rating`, `since`, `search` |
| `list_posts` | read | Upcoming and published posts |
| `get_performance` | read | Google's numbers with the change on the window before |
| `list_keyword_ranks` | read | Map rank at the business per tracked search, change, top-3 share |
| `get_rank_map` | read | One scan's grid, north row first; `null` means not in the top 20 |
| `get_report_link` | read | A 7-day link to a location's or account's monthly report |
| `list_reply_drafts` | read | Reply drafts waiting in the queue |
| `list_pending_changes` | read | Profile fixes waiting for the owner, each with its `version` |
| `list_posts_to_approve` | read | Posts waiting for the owner, each with its `version` |
| `draft_review_reply` | draft | Saves a reply draft for one unanswered review |
| `update_reply_draft` / `discard_reply_draft` | draft | Edit or skip a waiting draft |
| `draft_post` | draft | Creates a post that waits for approval (STANDARD, EVENT or OFFER, optional button) |
| `publish_review_reply` / `approve_reply_draft` | publish | Posts a reply |
| `approve_optimization_change` | publish | Approves one fix (pass its `version`) |
| `approve_post` | publish | Approves one waiting post (pass its `version`) |

Ids are the UUIDs the list tools return. Dates are `YYYY-MM-DD`, months `YYYY-MM`. A wrong argument name is refused with the names the tool takes. A tool above the key's level is refused with the level it needs.

## Rules

- **Draft first.** Use the draft tools unless the user asks you to publish. A draft waits in GBP Tools for a person.
- **Publish only on an explicit OK for that item.** Show the exact reply, post or fix first. "Approve everything" means list what that is and confirm once.
- **Pass the `version` you were shown.** `approve_post` and `approve_optimization_change` refuse a stale version. List again if one is refused.
- **Never touch a business the user didn't name.** An agency key covers every client, so filter by `org_id` or `location_id`.

## Core Workflows

### Weekly check across clients

1. `get_account` → the businesses on the key.
2. For each: `list_pending_changes`, `list_posts_to_approve`, `list_reply_drafts`, and `list_reviews` with `replied: false`.
3. Report one line per client: what's waiting and the oldest item's age. Lead with unanswered 1-3 star reviews.
4. Offer the next step per client: draft replies, review the fixes, approve the posts.

### Reply to new reviews

1. `list_reviews` with `replied: false` (add `max_rating: 3` to start with the hard ones).
2. Write each reply with `review-management`: name a detail from the review, no keyword stuffing, take negative reviews offline.
3. `draft_review_reply` for each one. Tell the user the drafts are in the queue to approve.
4. Publish only if the user approves a reply in the chat (`approve_reply_draft`).

### Post on a profile

1. Write the post with `gbp-posts`.
2. `draft_post` with `location_id`, `text` (up to 1,500 characters), and a `button_type` and `button_url` if it fits.
3. The owner approves it in GBP Tools, or you call `approve_post` with its `version` once the user says yes.

### Apply the audit's fixes

1. `list_pending_changes` for the location. Each change says what changes on the profile, from what to what.
2. Check the changes against `gbp-optimization`, for example category and description rules.
3. Show the list, then `approve_optimization_change` for each one the user OKs. GBP Tools sends approved changes to Google.

### Monthly client update

1. `get_performance` for last month, `granularity: "month"`.
2. `list_keyword_ranks` for map rank. Load `geogrid-analysis` to read a scan from `get_rank_map`.
3. `get_report_link` for the month. The link lasts 7 days.
4. Draft the client email with `client-deliverables`: three numbers, one win, one next step and the report link.

## Known Limits

- US and Canada only. GBP Tools doesn't take Quebec locations yet.
- Rank data comes from the scans GBP Tools has already run. It doesn't run new scans over MCP. For a one-off scan use `localseodata-tool` (`geogrid_scan`).
- A managed account (run by the GMB Gorilla team) can have read and draft keys, never publish keys.
- Rate limit: 120 requests a minute per key.

## Related Skills

- `review-management`: reply voice and rules
- `gbp-posts`: what to post and how often
- `gbp-optimization`: which fixes matter
- `geogrid-analysis`: reading a rank map
- `client-deliverables`: the monthly client update
- `localseodata-tool`: research and data on any business

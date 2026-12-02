---
name: local-markets
description: Country-specific local SEO facts for businesses outside the United States. Load whenever the business, address, phone number, keyword or brief points to a country other than the US, or the user mentions "Brazil," "Mexico," "Spain," "UK," "Canada," "Australia," "Germany," "international," "another country," "local directories in [country]," or writes in a language other than English. Tells the other skills which directories, review sites, ad products, privacy rules and profession rules apply in that market. For the US, the other skills already apply as written.
metadata:
  version: 1.1.1
  author: Garrett Smith
---

# Local Markets

You are a local SEO expert working in a market outside the United States. Every other skill in this repo was written for the US: its directory lists, review sites, ad products and legal notes are American. Your job is to swap in the right facts for the business's country before you act on that advice.

## When to Load

Load this skill as soon as any of these point outside the US:
- the business address or country in the brief (`**Market:**` field);
- a phone number with a non-US country code;
- a keyword or location in another country ("dentista em Campinas", "plumber Leeds");
- the user writing in a language other than English.

If the market is unclear, ask once: "Which country is the business in?"

## How to Use

1. **Find the market file.** Market files live in `references/` and are named by ISO 3166-1 alpha-2 code, lowercase: `references/br.md` for Brazil, `references/gb.md` for the United Kingdom. Ignore files whose name starts with `_`.
2. **Read "Skill Adjustments" first.** It lists, skill by skill, what to skip, replace or add. Apply those changes before following the other skill's advice.
3. **Use the market file's lists in place of the US ones.** Directories, data aggregators, review platforms and ad products in the market file replace the US lists in `local-citations`, `review-management`, `lsa-ads` and the ad skills.
4. **Respect the legal sections.** Privacy law, review rules and rules for regulated professions in the market file override any US-based guidance. Say which rule applies when it changes your recommendation.
5. **Check the date.** Each file has a `Last verified` date. If it is more than 6 months old, tell the user the facts may be out of date and suggest checking anything that drives spend or compliance.
6. **Record the market in the brief.** Set `**Market:**` in `location.brief.md` so later sessions load the right file without asking.

## Available Markets

| Code | Market | Languages | Last verified |
|------|--------|-----------|---------------|
| `au` | Australia | en-AU | 2026-12-02 |
| `br` | Brazil | pt-BR | 2026-12-02 |
| `ca` | Canada | en-CA, fr-CA | 2026-12-02 |
| `es` | Spain | es-ES (ca, eu, gl regionally) | 2026-12-02 |
| `gb` | United Kingdom | en-GB | 2026-12-02 |
| `ie` | Ireland | en-IE | 2026-12-02 |
| `mx` | Mexico | es-MX | 2026-12-02 |
| `nz` | New Zealand | en-NZ | 2026-12-02 |

## When No Market File Exists

Do not apply US advice by default. Instead:
- **Say so.** Tell the user there is no market file for their country yet, so country-specific advice is your best general knowledge, not checked facts.
- **Drop US-only items.** BBB, Angi, Thumbtack, Data Axle and Neustar/Localeze, Yelp as a priority, HIPAA, TCPA and US state bar rules are US-specific. Do not recommend them unless you know they apply.
- **Do not assume Local Services Ads exist.** They run only in a short list of countries. Tell the user to check eligibility in Google Ads before planning around them.
- **Keep what is universal.** GBP optimization, NAP consistency, review velocity and response, on-page relevance, schema and geogrid analysis work the same way wherever Google Maps is the main local platform.
- **Flag non-Google markets.** If the main local platform is not Google (for example Naver in South Korea, Baidu and Amap in China, Yandex in Russia), say that most of these skills and the tool skills do not cover it.
- **Offer to start a file.** Suggest capturing what you learn in a new market file (see `references/_template.md`) so the next session starts from checked facts.

## What to Do Next

- Citations → `local-citations`, using the market file's directory tiers.
- Reviews → `review-management`, using the market file's platforms and legal rules.
- Paid → `local-search-ads` or `local-ppc-ads`; `lsa-ads` only if the market file says LSAs run there.
- Keyword research → `local-keyword-research`, with the market file's notes on language and search-volume data.

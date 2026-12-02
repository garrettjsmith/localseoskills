# Translations

Plain-language guides to the skills, in languages other than English. These are for **people**: business owners and practitioners who want to understand what each skill does before they use it.

Agents never load this folder, and the installers don't ship it. Country facts that agents need, such as directories, review sites, ad availability and advertising law, go in market files under `skills/local-markets/references/` instead. See [AGENTS.md](../AGENTS.md#markets-and-translations).

## Layout

One folder per locale, named with a BCP 47 tag (`pt-BR`, `es-MX`, `de-DE`, `fr-FR`, `ja-JP`):

```
i18n/
└── pt-BR/
    ├── README.md              # Index in the target language, and who maintains it
    ├── guides/
    │   └── {skill-name}.md    # One guide per skill, same file name as the skill folder
    ├── use-cases.md           # Situations common in that market, with the skills to use in order
    └── timelines/             # Optional: illustrated, self-contained HTML timelines
        ├── index.html
        └── {NN}-{slug}.html
```

A locale doesn't need every skill on day one. A partial set with an accurate index is better than a full set that's out of date.

## Guide Format

Every guide starts with this header so outdated ones can be found:

```yaml
---
skill: gbp-optimization
skill_version: 1.1.0          # From the skill's frontmatter when you wrote or last checked the guide
market: br                    # Market file this guide's examples rely on, if any
last_reviewed: 2026-12-02
---
```

Then four sections, in the target language:
1. What the skill is
2. What it's for
3. How to use it (prerequisites, example prompts, related skills)
4. What it produces

Keep skill names, tool names and prompts that agents read (`gbp-optimization`, `local_pack`) in English, in code formatting.

## Use Cases and Market Facts

Use cases explain **which skills to use, in what order**, for situations common in that market. They should point to the market file for facts rather than repeat them. If you find a fact the market file is missing, such as a directory, a law or a platform, add it to the market file. That way agents benefit too, in every language.

## Keeping Guides Current

- When a skill's version changes, any guide whose `skill_version` is older may be out of date.
- Maintainers review each locale every one to two months, with AI help: compare each guide against the current `SKILL.md`, fix what changed, and update `skill_version` and `last_reviewed`.
- A guide more than two minor versions behind its skill gets a note at the top saying it may be out of date until someone reviews it.

## HTML Timelines

Optional. If you add them:
- self-contained: no CDNs, web fonts, remote images or scripts that load anything;
- readable on mobile and in dark mode;
- linked from the locale's `README.md`.

## Locales

| Locale | Market file | Maintainer | Status |
|--------|-------------|------------|--------|
| pt-BR | `br` | — | Proposed in garrettjsmith/localseoskills#13 |

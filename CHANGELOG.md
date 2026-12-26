# Changelog

All notable changes to Local SEO Skills are documented here. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions use [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Individual skill versions are tracked in [VERSIONS.md](VERSIONS.md).

## [1.1.0] — Unreleased

### Added
- `local-markets` reference skill: one market file per country with platforms, directories, review sites, LSA availability, privacy and profession advertising law, address formats, tool coverage and per-skill adjustments. Ships with a template and eight reviewed market files: Brazil (`br`, based on the use cases contributed in garrettjsmith/localseoskills#13), the United Kingdom (`gb`), Ireland (`ie`), Canada (`ca`), Australia (`au`), New Zealand (`nz`), Mexico (`mx`) and Spain (`es`). Every compliance and spend fact is checked against a primary source.
- README section "Markets Outside the US".
- Sources and open questions moved to `meta/markets/{code}.md`, so the files agents load hold facts only.
- Monthly market review: procedure in `meta/markets/REVIEW.md`, run by a scheduled task that opens a `Market review YYYY-MM` PR.
- `evals/markets`: nine plugin eval cases for `local-markets` (run with `claude plugin eval . --tag markets`).
- `i18n/` spec for human-facing translations of the skill guides. Not installed; agents use market files.
- `**Market:**` field in the location brief template.
- The plugin connects the Local SEO Data MCP server on install (`.mcp.json`, `https://mcp.localseodata.com/mcp`). Claude Code opens a browser sign-in the first time a tool is used; no API key goes in any file.
- Plugin icon and privacy policy link for the plugin directory.
- `grades-tool`: work on the reviews of businesses managed in Grades.com over its MCP server (`https://mcp.grades.com/mcp`): reviews that need a reply, reply drafts, posting approved replies, review requests, review reports, rule checks on a review and what AI assistants say about the business. Replies and requests go out only after the user's explicit yes.

### Changed
- `install.sh` and `install.ps1` link each skill into `~/.claude/skills/<name>`, the only depth Claude Code scans. Skills used to land two folders deep, where Claude Code never found them. Links to skills removed upstream are pruned on the next run.
- The installers connect the data server with sign-in instead of asking for an API key. An older install with a key in the server URL has it replaced.
- With the plugin installed, the installers stop and say so, and tell anyone who ran them before to uninstall, so skills don't show up twice.
- Counts updated: 41 skills (13 tool skills), 67 Local SEO Data tools. The generic agent and flow tools are off the server's tool list for now; the README no longer describes them.
- README: new sections for the plugin directory review. "What the Local SEO Data Server Can Do in Your Name" lists the tools that spend credits, send (webhooks, Slack, email) or delete (monitors, flows). "Business Contact Data: Sources, Basis and Opt-Out" says where contact details come from, the legal basis, that personal inboxes are never returned, and how to be removed. "Our Own Promotion in Results" says which billing and monitoring lines Local SEO Data adds to results.
- `brief`, `dispatch`, `local-citations`, `review-management` and `lsa-ads` send non-US businesses to `local-markets` instead of applying US-only advice.
- `lsa-ads`: lists the 11 countries where LSAs run (US, Canada, UK, Ireland and seven other European countries) and stops for any other country. UK lawyer and estate agent LSAs are treated as London-only unless the eligibility checker says otherwise.
- `lsa-ads`, `lsa-spy-tool` and the glossary: Google Guaranteed, Google Screened and License Verified by Google were replaced by one Google Verified badge on 20 October 2025, and the Google Guarantee money-back program ended. Old names are kept as triggers.
- `gbp-optimization`: new section "Moves, Rebrands and Ownership Changes". A substantial name or address change means marking the old profile permanently closed and creating a new one, then asking support to move reviews. Covers Google's conflicting help pages, a decision table and a close-and-create checklist. `local-markets` (Brazil) now points to it.
- `review-management`: warns that health regulators in New Zealand, Australia and Ontario restrict testimonials, which can rule out review campaigns for health practices.
- Market files: New Zealand now says LSAs don't run there (Google's official list), and UK, Ireland and Brazil use the Google Verified badge and the 11-country list.

### Fixed
- `localseodata-tool`: every credit price corrected against the product's own tool guide (Dec 17, 2026). The largest gaps: `search_volume` 72 (was 1), `keyword_suggestions` 92 (was 2), `ai_visibility` 81 (was 10), `business_profile` 5 (was 2), the SERP tools 2 (was 1). Removed `business_qa` (no such tool) and the note that two tools were not on MCP yet. Added the tools the skill never mentioned: monitors for scheduled tracking, the Apple Maps and Bing tools, `ai_sample`, `ai_citation_gap`, `ai_prompt_set`, `ai_match`, `keyword_overview`, `geogrid_map` and the free history lookups. Geogrids run from 3x3 to 25x25 on Google, and up to 11x11 on Apple or Bing. Location format, country-wide results, and the tools that return a job to collect later are now described as the tools behave.
- Recurring geogrid scans and GBP change monitoring were described as Local Falcon only. Local SEO Data does both through monitors; corrected in `dispatch`, `geogrid-analysis`, `local-seo-audit`, `multi-location-seo`, `local-falcon-tool`, the registry, the routing doc and the README. Five skills that listed Local Falcon as the only geogrid option now list both.
- Citation audit described as 18 core directories plus the business's industry set, 45 to 58 credits (was "20 directories, 50 credits") in `dispatch`, `local-citations`, the registry and the citation task. Prospect research is 11 credits (was 5).
- `tasks/README.md`: new table of what each scheduled task costs per run.
- Uploading the repo zip as a plugin in Claude failed with "Zip file contains path with invalid characters". Brand assets named `*@2x.png` are renamed to `*-2x.png`, and CI now rejects file names outside `[A-Za-z0-9._/-]`.
- `claude mcp add` syntax: `-s http` was parsed as `--scope http`, not `--transport http`. Fixed to `--transport http --scope user`.
- PowerShell `ConvertFrom-Json -AsHashtable` replaced with PS 5.1-compatible PSObject-to-hashtable conversion. The previous code would fail on stock Windows 10/11 PowerShell (5.1) and could silently overwrite existing MCP server configs.
- Non-atomic JSON write in both installers: now uses temp-file-then-rename to prevent corruption on kill mid-write.
- Silent backup-then-overwrite on JSON parse failure now prints a message telling the user their config was backed up.
- Linux Claude Desktop path (`~/.config/Claude/`) now handled in install.sh alongside macOS path.
- Re-install idempotency: both installers now skip `claude mcp add` and note existing Desktop config entries instead of erroring or duplicating.

### Security
- v1.0.1 shipped `curl | bash` and `irm | iex` one-liners in the README, reversing a prior explicit stance against piped-execution installers. This was a deliberate UX decision for install friction parity across platforms, but was not documented as a policy change. Now acknowledged here and in SECURITY.md.

## [1.0.1] — 2026-05-04

### Added
- Post-install MCP auto-setup: prompts to connect LocalSEOData, configures Claude Code CLI or Claude Desktop config automatically. Falls back to manual instructions when neither is available.

### Fixed
- Windows CI happy-path uses USERPROFILE instead of RUNNER_TEMP
- PowerShell uninstall happy-path uses -Force flag instead of piping yes
- CI false failures on first run

## [1.0.0] — 2026-04-17

Initial public release.

### Added
- Claude Code plugin marketplace manifest (`.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`). Enables one-command install via `/plugin install local-seo-skills@garrettjsmith-localseo` in Claude Code 1.0.33+ and the Claude Desktop plugin browser.
- Install and uninstall scripts for macOS, Linux, and Windows (`install.sh`, `install.ps1`, `uninstall.sh`, `uninstall.ps1`). Idempotent updates, atomic clone-to-temp-then-move, concurrency lockfile, pre-flight writability check, briefs auto-backup to `$HOME/.claude/lss-briefs-backup-<timestamp>`, and multi-layer dangerous-path guards on uninstall (trusted-home derivation, 8.3 short-name rejection, UNC/device-namespace rejection, reparse-point rejection on the target and descendants, and origin-URL / dirty-worktree / detached-HEAD checks before `git reset --hard`).
- Brand assets (`assets/`): wordmark, cover image, social preview image, logo mark, and favicons. SVG masters with PNG renders matching localseoskills.com brand tokens.
- Task index at `tasks/README.md`.

### Changed
- Full README rebuild: install moved to the top, 5-badge row, table of contents, 6 platform-specific install paths, outcome-driven Quick Start examples, "What Makes This Different" section surfacing the briefs, scheduled tasks, and LocalSEOData moats, 15-row scheduled task template table.
- `VERSIONS.md` regenerated from frontmatter: 26 strategy + 12 tool + 1 meta (`brief`) skill, every entry backed by the corresponding `SKILL.md`'s `metadata.version`.

### Security
- Pre-v1 versions of `uninstall.sh` contained a path-traversal guard that missed `$HOME/../../Library`, `/System/Library`, case variants on case-insensitive filesystems, and several Linux/macOS top-level roots. The v1 guard resolves `INSTALL_DIR` against a trusted home derived from `id -un` (bash) or Win32 `[Environment]::GetFolderPath` (PowerShell), rejects paths containing `..` segments outright, refuses top-level or descendant reparse points, and compares against an expanded blocklist using case-insensitive equality + prefix matching.

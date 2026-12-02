# Monthly Market Review

The procedure for the recurring review of the market files. A scheduled task runs it once a month in a cloud session; a maintainer can also run it by hand ("follow meta/markets/REVIEW.md"). The output is one pull request for a maintainer to read and merge. The review never merges anything itself.

## Scope

- Every market in `skills/local-markets/references/` (skip files starting with `_`).
- Each market's maintainer file in `meta/markets/{code}.md`.
- Translations in `i18n/` (step 5).

## Steps

1. **Branch.** Start from the latest `main`: `market-review/YYYY-MM`.

2. **Recheck sources, one market at a time.** For each source in `meta/markets/{code}.md`:
   - Open it. If it moved, find the new primary page and replace the link.
   - Compare it with the market file. Fix any fact that changed. Search for news since the last check: new laws in force, regulator guidance replaced, Google product changes (LSA countries and categories, verification, badges).
   - Update the source's "(checked YYYY-MM-DD)" date.
   - Always recheck, whatever changed: search engine share, Google's LSA country list, and every rule in "Reviews → Rules", "Privacy and Outreach Law" and "Regulated Professions".

3. **Work the open questions.** Try to resolve each item in "Open Questions". A resolved item moves into the market file (with its source added to the meta file) or is dropped. Add new questions for anything found but not confirmed.

4. **Keep the reviewed bar.** A file stays `Status: reviewed` only if it still meets the definition in `AGENTS.md` ("Markets and Translations"). If a high-stakes fact can no longer be confirmed, remove it from the market file and list it as an open question; don't mark it "(unverified)" in a high-stakes section. Set `Last verified` to today in both the market file and the meta file, and in the "Available Markets" table in `skills/local-markets/SKILL.md`.

5. **Translations.** For each guide in `i18n/{locale}/guides/`, compare its `skill_version` with `VERSIONS.md`. List guides that are behind in the PR description; update them only if the change is small and the language is one you can write well.

6. **Check the evals still hold.** Run the markets suite:
   ```bash
   claude plugin eval . --tag markets --trust-plugin --no-publish --max-cost-usd 10
   ```
   A case that fails means either the market file regressed or the fact it tests changed. Fix the file, or update the case and say why in the PR. Don't loosen a grader just to get a pass.

7. **Version and changelog.** If any market file changed, bump `local-markets` (patch for corrections, minor for a new market) in its `SKILL.md`, `VERSIONS.md` and `CHANGELOG.md`.

8. **Open the PR.** Title: `Market review YYYY-MM`. Body:
   - What changed, per market, with the source for each change.
   - Open questions resolved, added and still open.
   - Eval results (cases passed with and without the plugin, cost).
   - Guides behind their skill.
   If nothing changed beyond check dates, still open the PR, titled `Market review YYYY-MM (no changes)`, so the dates are recorded.

## Rules

- Primary sources first: the regulator, the statute text, Google's own help pages. Use secondary sources (law firms, trade press) only to find the primary one, or when no primary source exists, and say so in the meta file.
- Facts only in market files. Links, check dates and doubts go in the meta file.
- Market files stay in English and under 300 lines.
- Commits are authored by the repository owner's git identity, as configured in the session.

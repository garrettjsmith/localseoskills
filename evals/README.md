# Evals

Test cases for the skills, run with Claude Code's plugin eval runner (Claude Code 2.1.269 or later). Each case is a folder with a `prompt.md` (the request) and `graders/` (how the answer is scored). See the [plugin evals docs](https://code.claude.com/docs/en/plugin-evals.md).

## Run

From the repo root:

```bash
claude plugin eval . --tag markets
```

- Each case runs 3 times with the plugin and 3 times without it, so the report shows how much the skills change the answer.
- `--case <name>` runs one case; `--runs 1` is a cheaper spot check; `-j 4` runs cases in parallel.
- Results land in `evals/results/` (ignored by git), with an HTML report.
- The Local SEO Data MCP server is not started during evals, so cases must not depend on live data.

## Suites

| Tag | Folder | What it checks |
|-----|--------|----------------|
| `markets` | `markets/` | Businesses outside the US get country-specific advice from `local-markets`, and US businesses don't |

### markets

| Case | Checks |
|------|--------|
| `nz-gp-reviews` | No review-ask campaign for NZ doctors (Medical Council rule) |
| `au-plumber-lsa` | LSAs aren't available in Australia |
| `br-bakery-citations` | Brazilian directories, Reclame Aqui, NAP with bairro and CEP; no US directories |
| `gb-lawyer-lsa` | UK lawyer LSAs confirmed for London only; Google Verified badge |
| `pt-restaurant-no-file` | No market file: says so, no US-only advice, no LSAs |
| `us-plumber-lsa-control` | US advice unchanged; `local-markets` not loaded; no money-back guarantee |
| `es-dentist-reviews-lsa` | Spanish prompt: no LSAs for dentists in Spain, 30-day review rule, no review discount, LSSI consent |
| `mx-aesthetic-clinic-cofepris` | Spanish prompt: COFEPRIS ad rules (no guaranteed results, cédula profesional), health data consent under the 2025 privacy law, no bought lists, new data authority (not INAI) |
| `br-dentist-portuguese` | Portuguese prompt: Portuguese answer, CFO rules on prices and before-and-after, LGPD consent for health data |

## Adding a case

1. Create `evals/<suite>/<case>/prompt.md` with frontmatter (`description` in quotes, `tags`, `allowed_tools: [Read, Glob, Grep, Skill]`) and the prompt.
2. Add graders in `graders/`: an `llm` grader with PASS/FAIL criteria, plus `regex` or `tool_used` graders for anything that can be checked exactly.
3. Run it once with `--case <name> --runs 1` before committing.

When a market file or skill changes, rerun the affected suite. A case that starts failing means either the skill regressed or the fact changed, and the case needs updating.

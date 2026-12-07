# Repo Reality Check: coreyhaines31/marketingskills

*First real run of Repo Reality Check · Fatima Mahdi System · 4 Dec 2026*

## Verdict: **Pilot**

It's a real, actively maintained and well-engineered marketing skills library. It is free under MIT. Use it as a reference and run a bounded pilot. Don't adopt it wholesale as a team's marketing operating system. Three things decide it:

- **Strongest positive signal:** it ships constantly and tests itself. The latest commit was 1 Dec 2026, there were ten releases in 12 days, and it has seven CI workflows, including skill validation and regression tests.
- **Largest risk:** the author's businesses and paid partners are built into the product. There is a partner registry, and a skill recommends the maintainer's own tool. That is disclosed, but it shapes the advice.
- **Most important gap:** fit for Arabic and Gulf work. It was not checked across all 53 skills, and the README doesn't promise it.

## Inputs and audit snapshot

| Item | Value |
|---|---|
| Repository | https://github.com/coreyhaines31/marketingskills |
| Claim reviewed | README pitch ("Marketing skills for Claude Code and AI agents…"), 53 skills, free and MIT |
| Intended use | A marketing team or advisor using it as a daily AI toolkit (example use, set by Adam) |
| Constraints | Assumed: nothing posts or runs without human approval; client data stays private; bilingual Arabic/English work |
| Audited commit | `68882ca594fc09dccb6385118df4b06ded66a26e` (main, 2026-12-01) |
| Observed | 4 Dec 2026, 11:44 Riyadh |
| Review mode | Static only. GitHub API and raw files read; no code run, nothing installed |
| Access limits | Only the latest 100 commits, 10 releases, 30 contributors and 50 issues/PRs were sampled; star-history timing not checked |

## What it actually is

It is a folder of 53 Markdown skills (SKILL.md files with references and evals). Around them sit packaging for Claude Code and Codex plugins, a set of vendor CLI scripts under `tools/clis/`, form-tracking JavaScript snippets, and a partner registry that feeds the README and the website. The skills themselves are instructions, not running software. The code parts are the CLIs, the snippets and the CI scripts.

## Claim-versus-evidence

| Label | Claim | Evidence | What is actually supported | Limits |
|---|---|---|---|---|
| **Proof** | 53 marketing skills | [skills/ tree at commit](https://github.com/coreyhaines31/marketingskills/tree/68882ca594fc09dccb6385118df4b06ded66a26e/skills) (53 folders) | The skills exist and are organised one per folder | Existence, not quality of advice |
| **Proof** | Free and MIT-licensed | [LICENSE](https://github.com/coreyhaines31/marketingskills/blob/68882ca594fc09dccb6385118df4b06ded66a26e/LICENSE), API licence key `mit` | Commercial use allowed | Partner tools they point to are paid |
| **Proof** | Works with Claude Code and Codex | [.claude-plugin/plugin.json](https://github.com/coreyhaines31/marketingskills/blob/68882ca594fc09dccb6385118df4b06ded66a26e/.claude-plugin/plugin.json), [.codex-plugin/plugin.json](https://github.com/coreyhaines31/marketingskills/blob/68882ca594fc09dccb6385118df4b06ded66a26e/.codex-plugin/plugin.json) | Plugin packaging exists for both | Install not run |
| **Promise** | The skills improve marketing results | README | Nothing independent shows outcomes | No case data in repo |
| **Proof** | Skills are tested | [regression-tests.yml](https://github.com/coreyhaines31/marketingskills/blob/68882ca594fc09dccb6385118df4b06ded66a26e/.github/workflows/regression-tests.yml), per-skill `evals/evals.json`, `evals/triggers/` | Trigger and behaviour evals exist and run in CI | Evals check behaviour, not business results |
| **Promise** | Partners do not influence core recommendations | README | Said, not shown | See finding on tool-awareness evals |

## Findings

1. **Product reality.** **Proof:** this is a mature instruction library with real engineering around it: validation, packaging, hidden-content and version checks ([workflows](https://github.com/coreyhaines31/marketingskills/tree/68882ca594fc09dccb6385118df4b06ded66a26e/.github/workflows)). **Proof:** `product-marketing` is the shared foundation the other skills read first, a pattern worth copying.
2. **Traction and authenticity.** **Proof (observed 4 Dec):** 64,257 stars, 9,497 forks, 411 watchers. Created 15 Jan 2026. **Proof:** 30+ contributors, with the owner at 1,203 contributions and the next at 233. **Gap:** star-growth timing not checked. The forks, contributors and active pull requests point to real use, but that is not proof of how many people use it day to day.
3. **Maintenance.** **Proof:** releases v2.14.21 → v2.14.30 between 19 Nov and 1 Dec 2026. 93 of the last 100 commits are by Corey Haines. **Risk:** a bus factor of about one. **Proof:** 32 of the last 50 items are open pull requests, so a review backlog is building.
4. **Engineering quality.** **Proof:** CI validates every skill and packages releases. **Proof:** the community profile scores 57% (no code of conduct, no PR template).
5. **Security and privacy.** **Proof:** `tools/clis/*.js` call vendor APIs (ActiveCampaign, Ahrefs, Adobe Analytics and others) and need your API keys. That is fine, but treat them as code with access to your accounts and review them before use. **Proof:** `skills/conversion-tracking/assets/snippets/*.js` are scripts meant for live websites, and they need a developer's review before going on a client site. **Proof:** a hidden-content check runs on PRs but is still **warn-only** ([check-hidden-content.yml](https://github.com/coreyhaines31/marketingskills/blob/68882ca594fc09dccb6385118df4b06ded66a26e/.github/workflows/check-hidden-content.yml)), so injected instructions in a contributed skill would not block a merge.
6. **Licence and commercial.** **Proof:** MIT. **Proof:** there is a paid "Verified Partners" registry ([partners.json](https://github.com/coreyhaines31/marketingskills/blob/68882ca594fc09dccb6385118df4b06ded66a26e/partners.json)) that feeds the README, `tools/REGISTRY.md` and the website. **Proof:** `seo-audit` names Magister, "built by this repository's maintainer", as a tool option ([SKILL.md line 473](https://github.com/coreyhaines31/marketingskills/blob/68882ca594fc09dccb6385118df4b06ded66a26e/skills/seo-audit/SKILL.md#L473)). **Proof, a good sign:** the maintainer tests whether skills disclose this. [`evals/tool-awareness/magister.json`](https://github.com/coreyhaines31/marketingskills/blob/68882ca594fc09dccb6385118df4b06ded66a26e/evals/tool-awareness/magister.json) checks that answers name alternatives and the maintainer link. **Promise:** "partners don't influence the core recommendations".
7. **Fit for the intended use.** **Proof:** it covers the full B2B/SaaS growth stack well (CRO, SEO, pricing, lifecycle, ads). **Gap:** Arabic, right-to-left layout and Gulf market context. **Gap:** it is written for SaaS, so EdTech, agency or Saudi enterprise work needs adapting. **Proof:** it doesn't post or send anything by itself; the actions come through CLIs that you run.

## Reproducibility and safety

Read-only. I used the GitHub API (metadata, commits, releases, contributors, community profile, workflows, tree, issues) and raw files at the pinned commit. Nothing was cloned into a project, installed or executed, and no keys were used.

## Scorecard

| Dimension | Score | Why |
|---|---:|---|
| Product reality | 4 | Real, organised, foundation-skill design |
| Engineering quality | 4 | Validation, evals, packaging in CI |
| Maintenance | 4 | Very active, but one-person heavy |
| Security and privacy | 3 | Vendor CLIs and site snippets need review; hidden-content check warn-only |
| Adoption evidence | 4 | Stars, forks, outside contributors, PR traffic. Usage depth is a Gap |
| Documentation and reproducibility | 4 | Clear README, nine install paths |
| Licence and commercial clarity | 3 | MIT is clear; partner and own-tool influence is disclosed but present |
| Fit (bilingual Gulf marketing team) | Gap | Arabic and regional fit not verified |

The scores are weighted towards security and fit for a client-facing team. No overall number is given because fit is a Gap.

## Recommendation: Pilot

A two-week pilot with five skills on internal work only: `product-marketing`, `copywriting`, `seo-audit`, `pricing`, `customer-research`.
- **Pass if** the outputs need fewer than two rounds of edits, hold up in Arabic after adapting, and recommend no paid tool without alternatives.
- **Don't** run `tools/clis` with client API keys, or install the tracking snippets on a live site, until a developer has reviewed them.
- **Exit:** delete the skills folder. Nothing else changes.

## Open gaps and the smallest next check

1. **Arabic and Gulf fit.** Run `copywriting` and `content-strategy` on one real Arabic brief and compare with our own skills.
2. **Partner influence in practice.** Ask five tool questions and count how often a partner or Magister is named first.
3. **Star growth pattern.** Look at the star-history chart for sudden jumps (context only).
4. **CLI safety.** Have a developer read the CLI scripts we would actually use, one by one.

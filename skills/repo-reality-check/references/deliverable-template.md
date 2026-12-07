# Repo Reality Check report template

Fatima Mahdi System · © 2026 Fatima Mahdi · CC BY-NC 4.0 + own-use permission (free to use with credit, including in your own business or job; no selling).

Use this structure, adjusting depth to the repository and adoption risk. Prefix every substantive finding or conclusion with **Proof**, **Promise** or **Gap**. Put a direct link beside every **Proof** item.

## Executive verdict

- Recommendation: **Adopt / Pilot / Watch / Avoid / Not enough evidence**
- One-paragraph decision tied to the intended use.
- The strongest positive signal, largest risk, and most important unknown.

## Inputs and audit snapshot

| Item | Value |
|---|---|
| Repository | Canonical URL |
| Social claim | URL or supplied text |
| Intended use | User's stated outcome |
| Constraints | Environment, budget, privacy, skill, and other limits |
| Audited commit | Full SHA and direct link |
| Observed | Date and relevant timezone |
| Review mode | Static only, or explicitly authorized isolated runtime checks |
| Access limits | Missing, private, rate-limited, or inaccessible evidence |

## What it actually is

Explain the architecture and value in plain language: original core, wrapper, integration layer, UI, orchestration, model or dataset, hosted-service dependency, and where computation and data go.

## Claim-versus-evidence matrix

| Label | Promotional claim | Evidence inspected | What is actually supported | Limitations / prerequisites |
|---|---|---|---|---|
| **Proof / Promise / Gap** | Exact or faithfully paraphrased claim with source | Direct links | Narrow conclusion | Costs, hardware, APIs, setup, or missing proof |

## Findings

Organize evidence under these headings:

1. Product reality and hidden dependencies
2. Traction and authenticity
3. Maintenance and governance
4. Engineering quality and reproducibility
5. Security, privacy, and supply chain
6. License and commercial constraints
7. Fit for the intended use

For each section, lead with the most decision-relevant facts. Include positive evidence as well as risks.

## Reproducibility and safety statement

State exactly what was inspected, what was executed, what was not executed, and why. If runtime testing occurred, describe the isolation, commit, commands at a safe level, network/secret posture, and observed result. Never imply runtime verification from static review.

## Scorecard

| Dimension | Score | Evidence-backed rationale |
|---|---:|---|
| Product reality | 0–5 / Gap / N/A | Concise rationale with citations |
| Engineering quality | 0–5 / Gap / N/A | |
| Maintenance | 0–5 / Gap / N/A | |
| Security and privacy | 0–5 / Gap / N/A | |
| Adoption evidence | 0–5 / Gap / N/A | |
| Documentation and reproducibility | 0–5 / Gap / N/A | |
| License and commercial clarity | 0–5 / Gap / N/A | |
| Intended-use fit | 0–5 / Gap / N/A | |

Explain any weighting. Do not manufacture an overall score when important dimensions are unknown.

## Red flags and positive signals

List only material items, ordered by likely impact. Keep the evidence label and citation on each item.

## Recommendation and adoption conditions

Give the decision, why it follows from the evidence, and any conditions before adoption. For **Pilot**, define a bounded pilot with pass/fail criteria, time/cost ceiling, data restrictions, rollback or exit path, and unresolved security checks. Mention alternatives only when they materially improve the user's decision.

## Unknowns and next checks

List unresolved questions in priority order. For each, name the smallest safe check or maintainer question that would resolve it. Separate facts that are unavailable from facts that could be tested only with additional authorization, budget, hardware, or credentials.

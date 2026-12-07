# Investigation framework

Fatima Mahdi System · © 2026 Fatima Mahdi · CC BY-NC 4.0 + own-use permission (free to use with credit, including in your own business or job; no selling).

Use this reference for a full repository audit. Scale depth to the adoption risk and the user's intended use.

## Evidence hierarchy

From strongest to weakest:

1. Safe, reproducible observation in a controlled environment, when explicitly authorized.
2. Commit-pinned source, tests, build artifacts, signed releases, and workflow results.
3. Maintainer discussions backed by code, commits, or release evidence.
4. Project-controlled documentation, README text, demos, badges, and websites.
5. Social posts, third-party summaries, star counts, and anecdotes.

Lower rungs show that a claim was made, not that it is true: they produce a **Promise**, not **Proof**. A passing workflow verifies only the jobs and assertions it actually ran. A dependency scanner finding is evidence of a detected risk; a clean scan is not proof of security.

## 1. Establish identity and snapshot

- Confirm the canonical repository and whether it is a fork, mirror, template, archived project, or monorepo component.
- Record repository URL, owner, default branch, audit date, examined commit SHA, creation date, latest commit date, latest release, license, and archive status.
- Note inaccessible pages, truncated history, private submodules, large-file pointers, generated source, or other visibility limits.
- Identify the project's declared maturity: experiment, beta, production-ready product, reference implementation, or research artifact.

## 2. Convert promotion into testable claims

Extract each material promise from the social post, README, website, screenshots, and demo. Normalize vague language into an observable proposition without strengthening it.

For each claim, capture:

- exact claim and source;
- type: feature, performance, compatibility, privacy, cost, ease of use, security, scale, originality, or maintenance;
- relevant implementation path;
- relevant tests, CI job, release artifact, or runtime observation;
- prerequisites, paid services, special hardware, manual steps, and limitations;
- evidence label and conclusion.

Do not collapse several claims into one result. "Local," "private," and "free" are separate claims.

## 3. Product reality and architecture

- Trace advertised entrypoints through the implementation. Identify core logic, adapters, configuration, generated code, and missing paths.
- Determine whether the project contains original technology, integrates upstream components, wraps a hosted API, orchestrates command-line tools, or mainly provides UI and prompts. Describe wrappers neutrally; judge whether their integration value fits the claim.
- Identify server calls, telemetry, model downloads, authentication, feature flags, license checks, quotas, and data leaving the machine.
- Check whether the default path works in principle or depends on undocumented files, manual edits, private packages, unavailable models, or stale APIs.
- Compare the polished demo path with the shipped default configuration. Look for hard-coded samples, mocked outputs, precomputed assets, omitted latency, and editing that hides setup.
- Identify platform, architecture, runtime, memory, storage, GPU, and network requirements.
- Estimate recurring and one-time costs using cited current pricing only when cost matters to the use case.

Presence of code verifies implementation existence, not successful operation. Reserve end-to-end verification for an actually observed, safely reproduced path.

## 4. Traction and authenticity

- Record stars, forks, watchers, contributors, releases, open/closed issues, open/merged pull requests, and downstream use when accessible, with observation date.
- Examine star growth timestamps if accessible. Flag abrupt or concentrated changes as anomalies, not proof of manipulation.
- Compare attention with evidence of use: independent contributors, substantive bug reports, repeat maintainers, package downloads, dependents, deployments, integrations, citations, or user discussions.
- Sample star and fork patterns only when needed. Do not infer bots or purchased popularity without direct evidence.
- Separate genuine popularity from project health. A new project may have little usage evidence; a mature project should show stronger adoption signals.

## 5. Maintenance and governance

- Review commit cadence over the project's lifetime, not only the latest commit.
- Inspect recent releases and whether tags correspond to source and changelogs.
- Sample issues and pull requests for maintainer response time, unresolved regressions, release blocking bugs, and abandoned contributions.
- Identify the bus factor, contributor concentration, ownership changes, sponsorship, and commercial entity if relevant.
- Check contribution guidance, code of conduct where relevant, support policy, security policy, vulnerability reporting, and roadmap signals.
- Distinguish quiet-but-stable software from abandoned software by considering scope, unresolved defects, dependency drift, and supported platforms.

## 6. Engineering quality and reproducibility

- Inspect source organization, boundaries, error handling, logging, configuration, types or schemas, and migration strategy where relevant.
- Inspect meaningful tests by behavior and coverage of critical paths. Do not equate the existence of a test directory with adequate testing.
- Review CI jobs, triggers, branch coverage, required checks when visible, matrix breadth, pinned environments, caching, and whether failures are ignored.
- Check build and release reproducibility, versioning, changelog quality, artifact provenance, checksums/signatures, and whether package metadata points to the same source.
- Compare documentation and examples against current APIs and default branches.
- Identify generated, vendored, minified, or binary material that limits reviewability.

## 7. Security, privacy, and supply chain

Perform static inspection by default.

- Map trust boundaries, privileged operations, network destinations, data collection, storage, encryption claims, authentication, authorization, and secret handling.
- Review dependency manifests and lockfiles for pinning, dependency age, unmaintained packages, remote code references, git dependencies, typosquatting risk, and incompatible licenses.
- Inspect install/build/release scripts for lifecycle hooks, downloads, `curl | shell` patterns, shell injection, unsafe temporary files, broad filesystem changes, and privilege escalation.
- Inspect CI workflows for untrusted pull-request execution, overly broad token permissions, secret exposure, mutable third-party actions, artifact poisoning, and unsafe interpolation.
- Search source and history when practical for committed secrets or sensitive sample data, but never display live credentials. Describe and redact any suspected secret.
- Review security policy, advisories, disclosed vulnerabilities, remediation speed, and supported versions.
- Evaluate update mechanisms, plugin systems, deserialization, file extraction, path handling, template evaluation, command execution, SSRF, and input validation according to the software's attack surface.
- For AI projects, examine prompt/data exfiltration paths, model provenance, unsafe model loading, generated-code execution, tool permissions, and claims about local processing.

Never state that software is secure because no vulnerability was found. State the scope and limitations of the review.

## 8. License and commercial constraints

- Verify that a license file exists, applies to the relevant code, and matches package metadata where applicable.
- Identify source-available, non-commercial, field-of-use, attribution, copyleft, patent, trademark, or model/data license constraints.
- Check licenses of bundled assets, weights, datasets, and major dependencies when they affect the intended use.
- Identify paid APIs, hosted control planes, subscription gates, quotas, vendor lock-in, and features available only outside the repository.
- Do not provide definitive legal conclusions; identify concrete terms and recommend counsel for material ambiguity.

## 9. Adoption fit

Evaluate against the user's actual constraints (and any standing `{{CONSTRAINTS}}` set in SKILL.md):

- functional coverage and gaps;
- setup complexity and required skills;
- platform and hardware compatibility;
- performance and scale evidence;
- privacy, data residency, and compliance;
- total cost, including external APIs and operations;
- maintainability, extensibility, observability, backup, upgrade, and exit path;
- integration risk and migration cost;
- likelihood and impact of project abandonment.

When no use case was supplied, provide a general viability assessment and label the final adoption fit a **Gap**.

## Scoring anchors

Score each dimension from 0 to 5 only after writing the evidence-backed findings:

- **0 — Critical failure:** missing or unacceptable for the intended use.
- **1 — Very weak:** serious gaps or mostly unsupported claims.
- **2 — Weak:** partial evidence with material risk.
- **3 — Adequate:** credible for a limited pilot; notable gaps remain.
- **4 — Strong:** good evidence and manageable limitations.
- **5 — Exceptional:** independently reproducible, mature, and well supported for the intended use.

Score product reality, engineering quality, maintenance, security/privacy, adoption evidence, documentation/reproducibility, license/commercial clarity, and use-case fit. Use `N/A` when a dimension genuinely does not apply and **Gap** when evidence is insufficient. Do not average unknowns into a numeric total. Weight dimensions by the user's use case and explain the weighting; a raw average is optional and never the verdict.

## Verdict anchors

- **Adopt:** evidence supports production use within stated constraints, with manageable risks.
- **Pilot:** promising but needs a bounded, reversible evaluation before commitment.
- **Watch:** not ready or not sufficiently evidenced; reassess after named milestones.
- **Avoid:** material defects, risks, or mismatch outweigh plausible value.
- **Not enough evidence:** access or evidence gaps prevent a responsible decision.

## Stopping rules

Stop and report limitations when the repository or material evidence is inaccessible, the claimed project cannot be identified, or safe verification would require credentials, payment, private data, production access, or untrusted execution without explicit authorization. Do not substitute speculation for a blocked check.

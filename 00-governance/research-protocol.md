# Research Protocol
Version: 0.2 | Status: Proposed

## Design
Begin with a systematic mapping study; follow with focused systematic reviews and multivocal review of industrial and open-source evidence. Use experiments to test selected claims. Do not label the review exhaustive unless search coverage supports that claim.

## Search
Search ACM Digital Library, IEEE Xplore, SpringerLink, Google Scholar, arXiv, public repositories and official documentation where accessible. Record database, exact query, date, filters, result counts and access limitations. Start with no lower publication-date bound; include foundational work and recent developments. Example query families: ("program analysis" OR "semantic recovery" OR "semantic lifting") AND ("legacy" OR "verification"); "specification inference"; "active automata learning"; "business rule extraction"; "neuro-symbolic program analysis". Adapt syntax per database; use backward and forward snowballing.

## Selection
Include work with a concrete recovery method, representation, evaluation or relevant theoretical result. Exclude unrelated semantic search, unsupported promotional claims as proof, duplicates and inaccessible full texts from full-text conclusions. Record screening decisions and exclusion reasons. Human lead reviews ambiguous decisions and a sample of AI screening; do not claim independent dual review.

## Extraction
Assign stable source IDs. Record bibliographic metadata, DOI/URL, version, source type, method, inputs, outputs, semantic scope, assumptions, guarantees, scale, evaluation design, limitations and exact page/section evidence. Separate author claims from independently reproduced findings. Mark unknown values explicitly.

## Assessment
For each method/tool assess semantic domain, granularity, automation, formalization, soundness, completeness, composability, traceability, scalability, language support and verification readiness. Use the normative [Capability Assessment Framework](../01-foundations/capability-assessment-framework.md): none, partial, full, unknown, not_applicable. Define requirements and scope before rating. Record scope and evidence for each rating; do not aggregate into an arbitrary overall score. Assess evidence strength separately: theoretical result, prototype, benchmark, industrial evidence, or unverified claim. These categories are not a universal ranking.

## Gap validation
Record gap ID, capability, expected outcome, observed limitation, sources, counterevidence, scope, confidence and potential impact. Distinguish fundamental limits, engineering limits, integration gaps and evidence gaps. A missing search result is not proof of absence.

## Experiments
Predefine hypothesis, corpus, reference semantics, baselines, metrics, environment, tool versions, seeds and resource limits. Keep reference semantics independent of candidate generation where feasible. Report failures, unknowns, timeouts and exclusions. Measure correctness and coverage against known reference obligations, not unknown total semantics. Publish reproducible scripts and licensed/synthetic inputs only.

## Quality and change control
Verify citations against primary sources; do not invent references. Record protocol amendments with rationale and date. Human approval is required before treating AI-generated conclusions as validated. Report access bias, publication bias and single-reviewer limitations.

## Pilot and data management
Follow the [pilot protocol](../02-literature/pilot-search-protocol.md) and [data dictionary](../02-literature/data-dictionary.md). Freeze the protocol only after pilot calibration and human approval. Pilot evidence remains provisional until reviewed.

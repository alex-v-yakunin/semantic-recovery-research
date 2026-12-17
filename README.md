# Semantic Recovery Research

## Research Goal
Investigate the state of the art in automated semantic recovery of legacy software systems to identify existing capabilities, fundamental limitations, engineering gaps, and opportunities for further research and development.

The research focuses on recovering software semantics in a form suitable for automated software transformation and formal equivalence verification. The ultimate objective is to determine whether new methods, technologies, or integrated solutions are needed to enable verification-ready semantic recovery at industrial scale.

## Research Questions
1. What semantics can existing methods recover automatically?
2. Which methods and representations enable recovery?
3. Which tools implement these methods?
4. What correctness, completeness and scalability guarantees exist, under which assumptions?
5. Which scientific and engineering problems remain unresolved?
6. Which gaps justify further R&D rather than adoption or integration of existing solutions?
7. To what extent can existing semantic recovery methods produce machine-interpretable, formally defined representations of legacy software semantics suitable for automated transformation and equivalence verification?

## Scope
Legacy software, including mainframe and distributed applications; computational, data, state, business-rule, transactional, interaction, error and temporal/concurrency semantics. Transformation and equivalence verification define downstream requirements, not a predetermined architecture. Verification readiness is a research dimension, not a predefined maturity level. No particular semantic representation is assumed.

## Research outputs
- [State of the Art Report](reports/state-of-the-art.md) — first substantive deliverable.
- Capability landscape: methods, representations, tools and evidence.
- Gap catalog: limitations, counterevidence and unresolved problems.
- R&D opportunities: justified hypotheses and subsequent experiments.

## Working material
- [Research approach](research/approach.md)
- [Literature and evidence](literature/)
- [Capability matrix](capabilities/capability-matrix.csv)
- [Gap register](gaps/gap-register.csv)
- [Contribution guidelines](CONTRIBUTING.md)

## Status
Research-first reset. Begin literature investigation now; no mandatory foundation release or further governance sprint. Superseded governance documents remain in Git history. No validated research findings yet.

Public repository: use licensed public or synthetic material only; never publish confidential client or employer assets.

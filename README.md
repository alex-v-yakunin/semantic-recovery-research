# Semantic Recovery Research

## Problem statement

Legacy modernization requires the preservation of relevant software semantics across changes in technology and architecture.

Information about these semantics may be distributed across implementation artifacts, runtime observations, data, external dependencies, and operational environments.

This research investigates the extent to which existing methods can recover these semantics, represent them explicitly, and establish the correctness and completeness of the recovered representations within defined boundaries.

## Working definition

Semantic recovery is the process of deriving explicit representations of the semantics of an existing software system from implementation artifacts, runtime observations, and environmental knowledge.

Semantic recovery primarily concerns implemented semantics: the meaning and behavior of the existing implementation under defined environmental assumptions. Runtime observations provide evidence of implemented semantics but may not reveal them completely. Intended semantics may require additional domain knowledge and independent evidence.

Recovered representations may differ in semantic coverage, abstraction, correctness, and completeness. This working definition is subject to refinement through literature analysis.

## Research goal

Investigate the state of the art in automated semantic recovery of legacy software systems.

Identify existing capabilities, established limitations, unresolved scientific and engineering problems, and candidate R&D opportunities.

Determine whether existing methods can support automated software transformation and formal equivalence verification under industrial conditions, and whether additional research or engineering development is justified.

## Research questions

**PRQ:** To what extent can existing methods automatically recover legacy software semantics in representations suitable for software transformation and formal equivalence verification?

- RQ1: What semantic aspects can existing methods recover?
- RQ2: What recovery methods and techniques exist?
- RQ3: What semantic representations do these methods use or produce?
- RQ4: What tools and technologies implement these methods?
- RQ5: What correctness and completeness guarantees exist, and under which assumptions?
- RQ6: What evidence establishes industrial applicability and scalability, and what limitations remain?
- RQ7: What scientific and engineering problems remain unresolved?
- RQ8: Which unresolved problems justify further R&D?

## Scope

The research covers legacy software, including mainframe and distributed applications. It considers computational, data, state, business rule, transactional, interaction, error, temporal, and concurrency semantics.

The primary scope includes recovery methods, semantic representations, and assessment of recovery correctness and completeness. Software transformation and equivalence verification are potential downstream uses and sources of requirements. The design of transformation and verification engines is outside the initial scope. The research does not assume a particular architecture or semantic representation.

### Research context and boundaries

![Research context: legacy system evidence informs semantic recovery, whose representations may support transformation and equivalence verification.](assets/research-context.svg)

The diagram illustrates potential downstream uses, not mandatory processing stages. Different representations may serve different uses. Recovery correctness does not establish target-system equivalence by itself.

## Research outputs

- [State-of-the-art report](reports/state-of-the-art.md): the first substantive deliverable.
- Capability landscape: methods, representations, tools, and supporting evidence.
- Gap catalog: limitations, counterevidence, evidence gaps, and unresolved problems.
- Candidate R&D opportunities: evidence-based hypotheses and, where justified, subsequent experiments.

## R&D decision outcomes

Distinguish between adoption of existing methods (Adopt), combination of existing capabilities (Integrate), extension of existing methods (Extend), development of new methods (Invent), and deferral when evidence, feasibility, or value is insufficient (Defer).

Decisions may differ by capability and scope. The research does not assume that a new platform is necessary.

## Working material

- [Research approach](research/approach.md)
- [Literature and evidence](literature/)
- [Capability matrix](capabilities/capability-matrix.csv)
- [Gap register](gaps/gap-register.csv)
- [Contribution guidelines](CONTRIBUTING.md)

## Status

Literature investigation is the next activity. No research findings have been validated.

Public repository: use appropriately licensed public or synthetic material only. Never publish confidential client or employer assets.

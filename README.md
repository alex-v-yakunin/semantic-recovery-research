# Semantic Recovery Research

## Problem Statement
Legacy modernization requires understanding and preserving relevant software semantics while transforming existing implementations into new technological and architectural environments. These semantics may be implicit in source code, data structures, runtime behavior, external dependencies, and operational environments.

It remains unclear to what extent existing methods can recover these semantics automatically, represent them explicitly, and provide sufficient evidence of their correctness and completeness. This research investigates these capabilities and limitations to identify unresolved scientific and engineering problems.

## Working Definition
Semantic recovery is the process of deriving explicit representations of the meaning and behavior of an existing software system from available implementation artifacts, runtime observations, and environmental knowledge. Recovered representations may capture different semantic aspects, levels of abstraction, and degrees of correctness and completeness. This working definition is subject to refinement through literature analysis.

## Research Goal
Investigate the state of the art in automated semantic recovery of legacy software systems to identify existing capabilities, fundamental limitations, engineering gaps, and opportunities for further research and development.

Determine whether new methods, technologies, or integrated solutions are needed to enable semantic recovery suitable for automated software transformation and formal equivalence verification at industrial scale.

## Research Questions
**PRQ:** To what extent can existing methods automatically recover legacy software semantics in representations suitable for software transformation and formal equivalence verification, and what limitations remain unresolved?

- RQ1: What semantic aspects can be recovered?
- RQ2: What recovery methods and techniques exist?
- RQ3: What semantic representations are used?
- RQ4: What tools and technologies implement these methods?
- RQ5: What correctness and completeness guarantees exist, and under which assumptions?
- RQ6: What are the scalability and practical applicability limitations?
- RQ7: What scientific and engineering problems remain unresolved?
- RQ8: Which unresolved problems represent promising R&D opportunities?

### Research Conceptual Model

```mermaid
flowchart TD
    D["Semantic domains"] --> C["Recovery capability"]
    M["Recovery methods"] --> C
    R["Semantic representations"] --> C
    T["Tools and technologies"] --> C
    E["Available evidence"] --> A["Capability assessment"]
    C --> A
    A --> S["Supported capabilities"]
    A --> L["Demonstrated limitations"]
    A --> U["Evidence gaps"]
```

Conceptual relationships, not a validated taxonomy or a prescribed architecture. Evidence gaps are not necessarily capability gaps.

## Scope
Legacy software, including mainframe and distributed applications; computational, data, state, business-rule, transactional, interaction, error and temporal/concurrency semantics. The primary scope includes recovery methods, representations and verification of recovery correctness. Transformation and equivalence verification are downstream consumers and sources of requirements; designing their engines is outside the initial scope. No particular architecture or semantic representation is assumed.

### Research Context and Boundaries

```mermaid
flowchart TD
    S["Implementation artifacts"] --> R
    O["Runtime observations"] --> R
    E["Environmental and domain knowledge"] --> R
    subgraph Scope["Primary research scope"]
        R["Semantic recovery"] --> P["Recovered semantic representations"]
        P --> C["Assessment of recovery correctness and completeness"]
    end
    P --> T["Software transformation"]
    P --> V["Equivalence verification"]
    T -. "Requirements" .-> R
    V -. "Requirements" .-> R
```

The diagram illustrates potential downstream uses, not mandatory processing stages. Different representations may serve different uses; recovery correctness does not itself establish target-system equivalence.

## Research outputs
- [State of the Art Report](reports/state-of-the-art.md) — first substantive deliverable.
- Capability landscape: methods, representations, tools and evidence.
- Gap catalog: limitations, counterevidence and unresolved problems.
- R&D opportunities: justified hypotheses and subsequent experiments.

## R&D Decision Outcomes
Distinguish adoption of existing methods (Adopt), combination of existing capabilities (Integrate), extension of existing methods (Extend), development of new methods (Invent), or deferral where evidence, feasibility or value is insufficient (Defer). Outcomes may differ by capability and scope; a new platform is not a predetermined outcome.

## Working material
- [Research approach](research/approach.md)
- [Literature and evidence](literature/)
- [Capability matrix](capabilities/capability-matrix.csv)
- [Gap register](gaps/gap-register.csv)
- [Contribution guidelines](CONTRIBUTING.md)

## Status
Begin literature investigation. No validated research findings yet. Superseded governance documents remain in Git history.

Public repository: use appropriately licensed public or synthetic material only; never publish confidential client or employer assets.

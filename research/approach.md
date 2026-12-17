# Research Approach

The README is authoritative for goal, scope and research questions. Investigate existing capabilities before proposing architecture. Begin with a focused exploratory literature review, then expand coverage where evidence warrants it. Record actual search queries, source identifiers, primary-source locators, scope, assumptions and limitations using existing registers as needed. Distinguish theoretical guarantees, empirical results and vendor claims; absence of evidence is not evidence of absence. Human review is required before treating AI-generated findings as validated.

First deliverable: State of the Art Report. Progress from scientific foundations to methods, representations, tools, demonstrated capabilities, limitations and candidate R&D opportunities. Experiments follow evidence-backed hypotheses. Do not claim systematic or exhaustive coverage until the actual search supports it.

## Investigation depth
Phase 1 — Broad Landscape: map scientific foundations, methods, representations, tools and fundamental limitations across legacy technologies without restricting the initial search to a particular language.

Phase 2 — Focused Investigation: select semantic domains and legacy technologies based on evidence from Phase 1; examine correctness guarantees, scalability, industrial applicability and specific gaps. CA Gen and COBOL are candidate cases, not mandatory boundaries.

### Research Workflow

```mermaid
flowchart TD
    B["Broad landscape"] --> F["Focused investigation"]
    F --> C["Capability assessment"]
    C --> G["Gap analysis"]
    G --> D["Evidence-based R&D decision"]
    G -. "Additional evidence needed" .-> F
    F -. "Scope refinement" .-> B
    D --> A["Adopt"]
    D --> I["Integrate"]
    D --> X["Extend"]
    D --> N["Invent"]
    D --> W["Defer"]
```

The workflow is iterative. Decisions are scoped to individual capabilities or problems and may coexist; insufficient evidence can justify deferral.

## Research dimensions
Investigate semantic coverage, correctness, completeness, automation, formalization, machine interpretability, analyzability, transformability, verifiability, scalability and traceability as research dimensions, not maturity levels or universal requirements. Coverage describes the semantic domains addressed; correctness concerns correspondence to actual semantics; completeness concerns the extent of recovery within a declared scope and reference property set. Automation records required human effort; traceability links recovered properties to implementation and evidence. Record unknowns rather than infer guarantees. Do not assume a single representation is needed for transformation and verification.

## Completion criterion
Produce a source-traceable synthesis that answers the primary and supporting research questions within declared search limits, distinguishes demonstrated limitations from evidence gaps, considers counterevidence, and supports scoped Adopt, Integrate, Extend, Invent or Defer decisions with rationale and uncertainty. Where evidence is insufficient, explicitly defer the decision. Do not require a new platform or a positive R&D finding.

Refine assessment criteria only when actual research requires it.

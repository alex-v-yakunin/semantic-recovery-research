# Capability Assessment Framework
Version: 0.2 | Proposed

Unit of assessment: method/tool version × semantic domain × granularity × input conditions × target representation. Record scope, assumptions and evidence IDs.

Capability support: none (evidence establishes no applicable requirement is supported), partial (at least one requirement supported and at least one not supported), full (all applicable requirements supported), unknown (evidence insufficient to distinguish the preceding ratings), not_applicable (no applicable requirement, with rationale). Define a nonempty requirement set and declared scope before rating; record per-requirement evidence. Restricted scope is recorded separately and is not a rating. Do not infer none from absence of evidence. Evidence type is separate: formal result, prototype, benchmark, industrial case, documentation, unverified claim. Record independent reproduction separately.

Assess automation (manual/assisted/automatic), formal semantics (explicit/partial/absent/unknown), soundness and completeness (guarantee and conditions, or unknown), scalability (measured size/time/resources), traceability (source mapping), composability (defined interfaces and assumptions), and language coverage. No aggregate score.

## Verification readiness (L5)
For each scoped model record pass/fail/unknown for: V1 machine-readable representation; V2 defined formal interpretation; V3 explicit domain and environmental assumptions; V4 traceability to source/evidence; V5 expressible equivalence obligations; V6 supported verification procedure with documented limits; V7 explicit unknowns and abstraction direction. L5-ready only when all pass for the declared fragment. Independently assess recovery correctness and proof outcomes. A tool can support L5 without recovering all semantics.

Calibrate with a pilot before freezing criteria. Record disagreements and revisions.

## L5 decision rules
V1: parseable documented format; V2: formal interpretation for every relevant construct; V3: stated input/environment assumptions; V4: evidence/source mapping for relevant claims; V5: explicit property and observation relation expressible; V6: identified verification procedure and limitations; V7: documented unknowns and abstraction direction, or justified exactness. Pass requires positive evidence; fail requires evidence of unmet criterion; unknown means insufficient evidence. Overall ready only if all pass, not_ready if any fail, otherwise unknown. This is readiness of a scoped model, not proof of equivalence. Record each criterion separately in the matrix.

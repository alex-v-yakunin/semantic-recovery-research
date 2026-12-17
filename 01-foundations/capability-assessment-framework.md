# Capability Assessment Framework
Version: 0.1 | Proposed

Unit of assessment: method/tool version × semantic domain × granularity × input conditions × target representation. Record scope, assumptions and evidence IDs.

Capability support: none (explicitly unsupported), limited (restricted cases), partial (some required properties), full (all stated requirements within declared scope), unknown (insufficient evidence). Do not infer none from absence of evidence. Evidence type is separate: formal result, prototype, benchmark, industrial case, documentation, unverified claim. Record independent reproduction separately.

Assess automation (manual/assisted/automatic), formal semantics (explicit/partial/absent/unknown), soundness and completeness (guarantee and conditions, or unknown), scalability (measured size/time/resources), traceability (source mapping), composability (defined interfaces and assumptions), and language coverage. No aggregate score.

## Verification readiness (L5)
For each scoped model record pass/fail/unknown for: V1 machine-readable representation; V2 defined formal interpretation; V3 explicit domain and environmental assumptions; V4 traceability to source/evidence; V5 expressible equivalence obligations; V6 supported verification procedure with documented limits; V7 explicit unknowns and abstraction direction. L5-ready only when all pass for the declared fragment. Independently assess recovery correctness and proof outcomes. A tool can support L5 without recovering all semantics.

Calibrate with a pilot before freezing criteria. Record disagreements and revisions.

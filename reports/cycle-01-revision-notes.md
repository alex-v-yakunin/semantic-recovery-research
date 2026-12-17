# Cycle 01 — Evidence strengthening and revision

Date: December 17, 2026  
Baseline: `9ce2419faae1183e46d70fb1d1bbba99cf73a2e0`  
Disposition: Revised candidate package for human review; not validated findings.

## Review dispositions

| Review ID | Action performed | Residual limitation | Disposition |
|---|---|---|---|
| CR-01 | Retrieved full-text representations for seven previously excerpt-only sources and selected new sources. Rechecked key passages of the Philips case. Separated metadata, abstracts, author manuscripts and full-text access. | Full-text access is not complete appraisal. Rice primary PDF remained inaccessible. A-COBREX and recent enterprise translation evidence remain abstract-level. Proofs and experiments were not independently audited. | Mitigated; open for human review |
| CR-02 | Expanded evidence from 29 to 59 records; linked F01–F06, G01–G06 and IQ1–IQ8 through a supplementary claim-to-evidence map. Preserved IDs and original CSV schemas. | The wider landscape is not atomized into claim-level evidence. Some linked evidence is inherited; one record is superseded and excluded from substantive mapping. | Mitigated; core traceability implemented |
| CR-03 | Added relational and regression verification, a program equivalence seminar report, a conversion-verification survey, a model-learning review, a COBOL-to-Java comparison case, operational semantics, linearizability, transaction concepts and a COBOL rule-extraction framework. | Distributed systems and transactional recovery remain coverage gaps; no claim of systematic coverage. | Mitigated |
| CR-04 | Introduced explicit working inclusion criteria; separated structural recovery, semantic recovery, inference and verification. Retained the repository definition. | Criteria are project-defined and require human review. | Addressed in candidate report |
| CR-05 | Replaced the unqualified trace-set illustration with input-indexed observations, explicit input correspondence and conditions for transferring an equivalence claim. Labeled it an illustrative model. | Not a general formalism for divergence, nondeterminism, refinement, concurrency or distributed systems. | Addressed in candidate report |
| CR-06 | Reclassified G01–G06 by evidence gap, literature coverage gap and method/engineering limitation. Recorded counterevidence and follow-up. | No novel research problem or R&D opportunity established. | Addressed in candidate report |
| CR-07 | Executed 25 additional web queries and limited citation-led checks (Philips case to model-learning review, survey to primary conversion study, learning literature to Angluin). Recorded actual searches and access limits. | No native bibliographic database query, full screening export, or exhaustive backward/forward search. | Partially addressed |

## Material changes to evidence interpretation

- Exact regular-language learning requires the teacher assumptions in Angluin's model; finite execution traces alone do not provide that teacher.
- The Philips learned-model comparison does not imply implementation equivalence without a justified model–implementation correspondence.
- Alive2 checks bounded refinement for LLVM IR, not arbitrary program equivalence.
- Regression verification and relational program logics are alternatives to a separate comprehensive semantic recovery stage, not alternatives to semantics or proof obligations.
- The Sneed and Verhoef conversion study compares selected paths. It is not an exhaustive equivalence proof.
- A-COBREX fuzzy matching and LLM-as-judge scores are empirical metrics under specific evaluation definitions, not formal recovery completeness or equivalence.
- The WCRE 2013 tool paper (S016; DOI ending 6671329) and framework paper (S039; DOI ending 6671316) are distinct. The accessed mirror has a misleading title. The substantive attribution in E016 was withdrawn; E057–E059 cite the framework text. S016 and E016 are retained for audit history.

## Artifact and integration decisions

The revision preserves baseline documents, source IDs, evidence IDs, and the original three register schemas. New IDs append to the existing sequences. Supplemental tables provide details and traceability without changing the repository schemas. The scope remains exploratory. No platform, canonical IR, or product architecture is proposed. The report retains the original 14-section structure. No repository write was performed.

## Remaining integration gates

1. Human review of primary-source locators, evidence wording, conditions, and bibliographic identity for principal findings. Check inherited records separately; do not treat AI source rechecks as human validation.
2. Obtain and appraise missing primary texts for any detailed claim retained beyond the available abstract; otherwise downgrade or remove that claim. Audit proof assumptions where formal guarantees affect the next research cycle.
3. Decide whether to integrate the package as explicitly provisional research material. Do not mark the findings validated on the basis of this revision. A systematic review is not an integration prerequisite for a clearly labeled exploratory report.

The proposed next focused investigation is recovery assurance and equivalence relations, with direct verification as a comparator. Its scope and feasibility should be reviewed after the above gates. This revision does not open Cycle 02.

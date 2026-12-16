# Research Charter
Version: 0.1 | Status: Proposed | Date: 2026-12-16

## Mission
Determine how existing methods recover legacy software semantics in machine-readable, formally defined representations suitable for equivalence verification.

## Objectives
1. Map methods, representations, tools and evidence.
2. Assess capabilities and limitations against explicit criteria.
3. Identify evidence-backed research gaps and opportunities.
4. Validate selected hypotheses with reproducible experiments.

## Scope
Source and runtime analysis of legacy software, including computational, data, state, business-rule, transactional, interaction, error and temporal semantics. Consider COBOL, CA Gen, PL/I, C/C++, Java and other relevant ecosystems; initial experiments may use a restricted public or synthetic corpus. Transformation and verification are downstream consumers, not primary implementation targets.

## Target
L5 means verification-ready for an explicitly defined semantic fragment and contract: formal meaning, machine readability, traceability, explicit assumptions and support for generating verification obligations. It does not imply complete recovery or universal decidability.

## Non-goals
Universal equivalence proofs, premature platform design, vendor ranking without evidence, and use of confidential assets.

## Roles
Human research lead approves scope, evidence judgments and publication. AI assistant supports search, extraction, synthesis and experimental design; AI output is not independent evidence.

## Success criteria
A traceable capability landscape, evidence-backed gap catalog, prioritized hypotheses, and reproducible pilot results. Negative findings are valid outcomes.

## Constraints
Public repository; respect licenses, confidentiality and source access restrictions. Time and budget to be confirmed. No architecture commitment before gap assessment.

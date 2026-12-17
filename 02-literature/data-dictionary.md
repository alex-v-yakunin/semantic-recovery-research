# Research Data Dictionary
Version: 0.1 | Proposed

UTF-8 CSV with header, comma delimiter, standard CSV quoting. Stable unique IDs: SEARCH-001, SRC-001, SCR-001, EVD-001, CAP-001, GAP-001. Existing RQ1–RQ8 identifiers remain unchanged. Dates ISO 8601. Multi-ID fields use semicolon-separated IDs. Unknown factual values use unknown; blank only for optional fields not yet populated. Never reuse IDs.

| Register | Primary key | References | Required content |
|---|---|---|---|
| search-log | search_id | none | database, query, date, filters, result count or unknown, access limitations, reviewer |
| source-register | source_id | search_id | title, authors, year, DOI or URL, source type, version, access status |
| screening-register | screening_id | source_id | stage, decision, reason, reviewer, date, protocol version |
| evidence-register | evidence_id | source_id, research_question_id | locator, claim, method, scope, assumptions, limitations, evidence type, verification status, reviewer |
| capability-matrix | capability_id | evidence_ids | method/version, domain, granularity, scope, requirements, per-requirement evidence, support, V1–V7 and rationale, assessment status |
| gap-register | gap_id | capability_ids, evidence_ids | expected outcome, limitation, counterevidence, gap type, scope, impact, status |

Screening stages: title_abstract, full_text; decisions: include, exclude, uncertain. Evidence verification: provisional, checked, rejected. Assessment/gap status: proposed, reviewed, rejected. Support: none, partial, full, unknown, not_applicable. V1–V7: pass, fail, unknown. Readiness: ready, not_ready, unknown. Requirement evidence and L5 rationale fields use labeled text with evidence IDs. Check unique IDs, references, allowed values and required fields before baseline acceptance. Header-only files are templates, not evidence.

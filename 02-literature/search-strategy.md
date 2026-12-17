# Search Strategy
Version: 0.2 | Proposed

Run pilot queries before freezing database-specific strings. Search ACM DL, IEEE Xplore, SpringerLink, Google Scholar and arXiv where accessible; separately search official tool docs and repositories. Record exact query, date, filters, counts and access restrictions. No initial lower date bound. Query families: program analysis AND legacy; semantic lifting; specification inference; active automata learning; business rule extraction; neuro-symbolic program analysis; transaction semantics recovery. Expand synonyms using pilot results and citation snowballing.

Deduplicate by DOI, then normalized title/year. Screen title/abstract, then full text; record include/exclude/uncertain and reason at each stage. Include concrete recovery methods, representations, evaluations or relevant theory. Exclude unrelated semantic search and duplicates. Record inaccessible texts separately. Human reviews ambiguous cases and a sample of AI decisions. Freeze revised criteria before main screening; document amendments.

Execute the [pilot search protocol](pilot-search-protocol.md) before freezing the main search strategy. Use the [data dictionary](data-dictionary.md) for all register entries.

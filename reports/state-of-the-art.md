# Semantic Recovery: Scientific Foundations and Research Field Mapping

**Research cycle:** 01 — Evidence strengthening and revision (revision 2)  
**Date:** December 17, 2026  
**Status:** Revised candidate findings; targeted source recheck completed; human validation pending  
**Baseline:** `9ce2419faae1183e46d70fb1d1bbba99cf73a2e0`

## 1. Executive summary

This exploratory investigation addresses automated recovery of implemented software semantics for transformation and equivalence verification. Existing methods demonstrate scoped capabilities. Evidence does not establish a general industrial capability or a need for a new platform. The following findings use stable evidence identifiers; the corresponding records contain source identifiers, locators, scope, assumptions, and limitations. Evidence verification means checking a statement against accessible source material, not reproducing the result or completing human validation.

**F01 — Terminology (provisional synthesis).** Retain semantic recovery as a project-defined umbrella. Reverse engineering, design recovery, specification inference, model learning, and binary lifting identify different activities. The reviewed literature does not establish the umbrella as a distinct scientific discipline; the search is insufficient to assert that no such usage exists. [1, 14, 26, 32, 34; E001, E030, E014, E026, E048, E050]

**F02 — Scoped recovery (supported).** Abstract analysis, invariant inference, automata learning and business rule extraction provide different semantic outputs. Some have formal guarantees; others provide candidates or empirical evidence. [4, 10, 12, 17, 24; E004, E010, E012, E017, E024, E032]

**F03 — Limits (conditional).** General equivalence of unrestricted partial computable functions is undecidable (section 4.3 gives an independent reduction). Finite observations do not identify unrestricted behavior. Exact learning is possible for regular languages given an adequate teacher. [2, 12, 13, 34; E002, E012, E013, E050] The original Rice proof remains unaudited.

**F04 — Verification (supported with scope).** Equivalence of learned models does not by itself prove implementation equivalence. Direct relational proof, regression verification, and bounded translation validation provide alternatives to a separate, comprehensive semantic recovery stage. They still require appropriate semantics and proof obligations. [17, 21, 22, 30, 31; E034, E021, E037, E038, E044, E045, E046, E047]

**F05 — Industrial applicability (partial evidence).** The Philips case demonstrates useful model-based assurance under a defined interface. COBOL rule extraction and hybrid translation studies report bounded empirical results. Neither judge scores nor selected path comparison constitute a general equivalence proof. [17, 24, 28, 29, 35; E017, E035, E036, E024, E028, E029, E043, E052]

**F06 — Research priorities (researcher recommendation).** Compare property-specific recovery assurance with direct relational verification before selecting representations or technologies. Investigate business/data semantics, environment/transaction effects, combined methods and validation costs. No candidate gap is established as a novel R&D opportunity. [17, 25, 30, 31, 34, 37, 38; E034, E036, E040–E042, E044–E047, E050–E051, E054–E055]

**Principal uncertainty:** This revision strengthens selected claims, not all claims in the report. Abstract-only sources, nonexhaustive searches, unaudited proofs and unreplicated experiments remain. Human validation remains mandatory.

## 2. Research scope and methodology

### 2.1 Research baseline

The three baseline documents were retrieved through the GitHub connector at the same commit, rather than from the mutable default branch:

- [README.md](https://github.com/alex-v-yakunin/semantic-recovery-research/blob/9ce2419faae1183e46d70fb1d1bbba99cf73a2e0/README.md): working definition, PRQ, RQ1–RQ8, scope, decision outcomes.
- [research/approach.md](https://github.com/alex-v-yakunin/semantic-recovery-research/blob/9ce2419faae1183e46d70fb1d1bbba99cf73a2e0/research/approach.md): capability as unit of analysis, two investigation phases, evidence requirements, research dimensions.
- [CONTRIBUTING.md](https://github.com/alex-v-yakunin/semantic-recovery-research/blob/9ce2419faae1183e46d70fb1d1bbba99cf73a2e0/CONTRIBUTING.md): controlled technical writing, stable identifiers, provisional status of AI findings.

No substantive discrepancy was identified between the supplied assignment and the baseline. The assignment's IQ1–IQ8 are cycle-specific investigation questions; they are not the repository's RQ1–RQ8. The repository questions remain unchanged. The assignment narrows phase 1 to scientific foundations and mapping; the broader baseline also expects later assessment of tools and R&D decisions.

**Primary research question (PRQ):** To what extent can existing methods automatically recover legacy software semantics in representations suitable for software transformation and formal equivalence verification?

| Cycle question | Topic | Related repository questions (proposed mapping) |
|---|---|---|
| IQ1 | Scientific terminology | RQ1–RQ3 |
| IQ2 | Scientific foundations | RQ2, RQ3, RQ5 |
| IQ3 | Research field mapping | RQ1–RQ4 |
| IQ4 | Recoverable semantics | RQ1, RQ5 |
| IQ5 | Semantic representations | RQ3, RQ5 |
| IQ6 | Fundamental limitations | RQ5–RQ7 |
| IQ7 | Legacy modernization | PRQ, RQ5, RQ6 |
| IQ8 | Further investigations | RQ7, RQ8 |

### 2.2 Search and selection

On December 17, 2026, 39 initial individual web search queries were recorded in seven batches; the revision executed 25 additional queries in six batches. Searches used two general web search indexes. Results included publisher pages (IEEE, ACM-linked records, Elsevier, Springer, Wiley, ACL and USENIX), university repositories, institutional author pages, DBLP, and bibliographic mirrors. The study did not execute native database searches in Scopus, Web of Science, IEEE Xplore, or ACM DL. It used no explicit publication-year restriction; the search interface used its default recency horizon, so coverage of historical work depended partly on targeted title and author queries.

Initial terms included semantic recovery, reverse engineering, formal semantics, symbolic execution, specification mining, and model learning. Search vocabulary expanded to program slicing, dependence graphs, binary type recovery, business rule extraction, database reverse engineering, process mining, translation validation, and recent LLM-assisted work. Targeted searches retrieved historical papers by name. Citation-led exploration was limited: the Schuts et al. reference discussion and the Arefin et al. survey provided links to model learning, process mining, BAP, and earlier type-inference surveys. Targeted citation-led checking in the revision verified the forward link from the Philips case [17] to the 2017 review [34, reference 35], and followed the conversion survey [33, section 4.2.1] to the primary study [35]. Angluin [12] was revisited from the model-learning literature. These are limited citation trails, not comprehensive citation-index searches. Citation counts were not used as quality scores.

The revised corpus contains 39 unique included publications dated 1953–2026, including a seminar report and historical sources. Selection prioritized contributions to at least one IQ, recognized academic venues, primary research, foundational results, explicit technical methods, and relevant industrial cases. Reviews serve as field maps; their conclusions are not independently replicated. Institutional abstracts of industrial papers are evidence of author-reported findings, not independent product evaluation. Duplicate results and unverified leads are recorded only where explicitly assessed. The search interface did not expose per-query total hit counts. These counts are recorded as unknown rather than estimated.

The baseline CSV headers were retrieved for `literature/search-log.csv`, `literature/source-register.csv`, and `literature/evidence-register.csv`. The supplied copies preserve those headers. Supplemental source details and selection decisions use separate CSV files. Numeric references in this report correspond to source IDs S001–S039. IDs are proposed for integration; the observed baseline registers contained headers only. IQ identifiers in the evidence register refer to this cycle, not the repository RQs. Human review is required before integration.

### 2.3 Evidence interpretation and limitations

Formal results, method descriptions, empirical studies, reviews, and author-reported industrial results have different evidentiary roles. A theorem establishes its conclusion only under its assumptions. An empirical result supports an observed population and measurement procedure, not a universal conclusion. An abstract permits extraction of its explicit claims but not detailed assessment of the underlying proof or experimental design. The report uses researcher synthesis for comparisons and recommendations; proposed concepts are not attributed to the literature as accepted definitions.

The revision obtained full-text representations for seven previously excerpt-only sources [1, 4, 10, 12, 15, 22, 25]. Selected pages and sections were inspected. The Philips case [17] was rechecked at Figure 1 and Table 6. Five added publications [31, 33–36] and Gray [38] were accessible as full text; only selected passages were inspected. The Godlin and Strichman manuscript [30] was available as an HTML text reproduction; selected sections were inspected. The Dagstuhl report [32] and linearizability paper [37] were assessed at abstract level. The original Rice PDF could not be retrieved. No complete reading or proof audit is claimed for any source in this revision.

A bibliographic identity discrepancy was resolved: the WCRE tool paper [16] and framework paper [39] have different DOIs. The accessed mirror reproduces [39], despite its title. Substantive claims were reassigned to [39]; E016 is superseded, not deleted. The tool paper remains bibliographic-only.

The existing source, evidence, and search register schemas and IDs were preserved. Added evidence records separate method descriptions, empirical results, and limitations. The executive findings, investigation questions and gaps link to these evidence IDs; the wider landscape remains a provisional synthesis with numeric source citations, not a fully atomized claim audit. See `revision-notes.md` for review dispositions, `finding-evidence-map.csv` for claim-to-evidence links, and `source-audit.csv` for the targeted retrieval record. No experiments were reproduced. No direct native bibliographic database search or exhaustive forward citation search was performed.

## 3. Terminology landscape (IQ1)

The following meanings paraphrase the cited source usage. The relationship column is this investigation's interpretation, not a claim that the terms form a standardized taxonomy.

| Term | Source meaning / usage | Discipline | Relationship to semantic recovery | Ambiguity or limitation |
|---|---|---|---|---|
| Reverse engineering [1] | Analyze an existing system and construct alternate or more abstract representations | Software maintenance | Broad parent activity | Also includes structural recovery; need not recover behavior |
| Design recovery [1] | Reconstruct higher-level design using implementation and contextual knowledge | Reverse engineering | Relevant to contextual interpretation | Design intent and implemented behavior may diverge |
| Program comprehension [15, 26] | Understand existing programs | Software engineering | Human or automated interpretation can support recovery | Understanding is not itself a machine-checkable representation |
| Program analysis [4, 7] | Compute or explore properties of programs | Programming languages | Supplies derived semantic facts | Scope and soundness vary by method |
| Abstract interpretation [4, 5] | Derive abstract computations from a concrete semantics | Programming languages | Provides property-specific semantic summaries | Abstraction may omit distinctions needed later |
| Specification mining [11] | Infer protocol specifications from software behavior | Software engineering, PL | Recovers candidate constraints on behavior | A mined rule may describe a defect or sample bias |
| Dynamic invariant detection [10] | Find candidate invariants that hold over observed executions | Dynamic analysis | Recovers likely data and state properties | Likelihood is not universal validity |
| Model learning [12, 17] | Infer a behavioral model from queries or observations | Formal methods, learning | Recovers interface-level state behavior | Exactness depends on oracle, model class, and abstraction |
| Binary lifting [14] | Translate machine instructions to an analyzable intermediate language | Binary analysis | Makes low-level effects explicit | Not recovery of original source abstractions |
| Type recovery [26] | Reconstruct types and data abstractions from binaries | Decompilation | Recovers data and interface structure | Information lost during compilation may be nonidentifiable |
| Business rule extraction [15, 39, 24] | Identify code fragments implementing relevant domain logic | Reverse engineering | Recovers implemented domain decisions | Granularity, vocabulary, intent, and reference labels differ |
| Database reverse engineering [18] | Recover physical structures and conceptual data models | Data engineering | Recovers data semantics and relations | Conceptual interpretation may require external knowledge |
| Process discovery [19] | Derive process models from event logs | Process mining | Recovers observed workflow behavior | Log-level behavior is not complete software semantics |
| Architecture recovery [20] | Reconstruct implemented architecture | Software architecture | Identifies dependencies and system boundaries | Architectural structure does not prove component behavior |
| Program synthesis [27] | Find a program satisfying a specification | PL, formal methods, AI | Can infer executable models from examples; also a downstream use | A valid solution may differ from the original |
| Translation validation [21, 22] | Check correctness of an individual translation | Formal methods | Alternative or complement to recovery for preservation | Not inherently a recovery task |
| Regression verification [30] | Relate successive program versions | Formal verification | Direct preservation check, not inherently recovery | Partial equivalence and proof obligations |
| Relational verification [31, 32] | Prove a relation between executions | Formal methods | Can check correspondence directly | Requires stated relational specification and models |
| Semantic recovery (project) | Derive explicit semantic representations of existing software | Proposed cross-disciplinary umbrella | Organizing term | Not established here as a distinct discipline |

The specialized use of *semantic recovery* in binary analysis was found in the 2026 survey announcement and a Chinese-language survey abstract recorded as supplementary leads. Their use does not establish the broad project definition as standard terminology. The established term *reverse engineering* is broader than semantic recovery in one respect (it also recovers structure), and *specification inference* is narrower in another (it targets specifications). Neither is a precise substitute for the project construct.

**Recommendation:** retain *semantic recovery* as a working term. In publications, introduce it explicitly, for example: *In this research, semantic recovery denotes a cross-disciplinary class of activities that derive explicit representations of implemented software semantics.* Do not claim that the term or its research problem is novel. Use domain-specific keywords in literature discovery.

The baseline definition remains appropriate. A possible clarification is to replace the implicit expectation of complete recovery with explicit scope: derive representations **of selected aspects** of implemented semantics **under stated environmental assumptions**. This is a proposed clarification for review, not a replacement of the baseline. It avoids suggesting that every output must be exact or formal. Intended semantics should remain a separate concept.

### 3.1 Operational inclusion criteria (proposed)

Classify a capability as semantic recovery if (1) its subject is an existing implementation; (2) it derives an explicit representation with an interpretation of at least one declared aspect of implemented meaning or behavior; and (3) the representation can be related to implementation artifacts, observations, or environmental assumptions. An unvalidated semantic hypothesis can qualify as a recovery candidate; its correctness remains unestablished. Pure syntactic parsing or structural extraction does not qualify by itself. A CFG or AST qualifies only insofar as its interpretation derives the semantic property being claimed. A behavior-preserving IR translation can qualify for low-level effects, but not automatically for higher-level rules. Verification alone does not qualify unless it also derives an explicit semantic representation. These criteria are researcher proposals based on the distinctions in [1, 4, 14, 30–32], not a source-defined standard. Preserve the baseline definition until human review.

## 4. Scientific foundations (IQ2)

### 4.1 Meaning, behavior, and observation

Programming language semantics provides a reference for interpreting implementation artifacts. Operational semantics specifies execution steps or state changes. Denotational semantics associates a program with mathematical meaning, such as a partial function or relation. Axiomatic semantics characterizes programs through assertions and proof rules. A transition system represents states and allowed transitions. Cousot's hierarchy demonstrates that these views can be related through explicit abstraction rather than treated as independent semantic universes [3, 5].

For recovery, the chosen semantic model determines what can be inferred and checked. An operational model can retain intermediate updates and errors. An input/output relation can omit them. A contract can specify relevant effects without preserving the internal algorithm. Selecting the model is therefore a scientific decision about the properties under investigation, not a commitment to an intermediate representation.

**Illustrative analytical model (not a project-wide formal definition).** Let P be a program, E its modeled environment, and d a particular admissible input and initial-state condition. Let Obs(P,E,d) be the set of observed or modeled outcomes/traces for that condition under a declared observation function. Distinguish finite and infinite traces, termination and failure when relevant. Environment choices and scheduling are part of the assumptions. For systems with different input representations, define an explicit input/state relation C and normalize observations into a common vocabulary.

For this illustration, behavioral equality means that for every pair (dL,dT) in C the corresponding sets of projected behaviors agree. Require C to cover the intended comparison domain; a vacuous or incomplete relation is insufficient. Comparing aggregate output sets without inputs is not adequate: f(x)=x and g(x)=1−x on {0,1} have the same aggregate output set but disagree for every matched input. This is a researcher counterexample, not an external empirical result.

### 4.2 Correctness and equivalence

Distinguish functional equivalence (matched inputs and results, with termination policy stated), trace equivalence (matched observable traces), observational equivalence (indistinguishability under specified observations or contexts), bisimulation (matching transitions under a stated relation), and refinement (directional behavioral correspondence). Their formal definitions vary by semantic model. Partial correctness relates pre- and postconditions for terminating executions; total correctness also addresses termination [3]. Relational Hoare logic extends this reasoning to paired states [31, E046]. Do not identify refinement with symmetric equality; Alive2 checks an LLVM-specific refinement relation [22, E037].

**Proof transfer (researcher derivation).** If each recovered model has exactly the same projected behavior set as its implementation for every matched input/state, equality of the model sets implies equality of those implementation sets by transitivity. Equal overapproximations or equal underapproximations alone do not suffice. For example, two distinct real behavior sets {a} and {b} both have the sound overapproximation {a,b}. For other properties, property-preserving abstraction, simulation or a direct relational proof can be sufficient without exact recovery. Model equivalence, recovery fidelity and downstream adequacy are distinct obligations. The Philips case supplies an empirical illustration, not a general theorem [17, E034].

### 4.3 Computability and abstraction

Rice's theorem rules out a terminating universal decision procedure for arbitrary nontrivial extensional properties of recursively enumerable sets [2]. The related limitation for general program equivalence can be illustrated independently: for an arbitrary machine M and input x, define P to simulate M(x), then return 0 if it halts; Q loops forever. If a decider could determine whether P and Q compute the same partial function, it could decide whether M halts on x. This reduction applies to unrestricted computation and equivalence that distinguishes termination from divergence. It does not rule out decidability on finite-state models or restricted languages. Copying an executable or constructing an interpreter is also not a solution to the general decision problem, even if it represents the program exactly at a low abstraction level.

Abstract interpretation gives a formal foundation for deriving properties without enumerating all executions. A sound abstract domain and transfer functions can overapproximate reachability; fixpoint approximations permit termination under suitable conditions. Precision may be lost, for example when correlations between two variables are discarded. Refinement can improve precision for selected properties at a computational cost [4, 5].

Soundness and completeness must be defined against a specified claim. A sound safety analysis can prove absence of a modeled failure if its overapproximation excludes failure. It can still produce false alarms. A trace miner may report true observations yet infer a universal invariant incorrectly. A proof procedure can be sound but incomplete if it fails to prove some true statements. The same words should not be used without stating their reference relation.

### 4.4 Inference and learnability

Gold's identification model demonstrates limitations of learning languages from positive text [13]. Angluin shows that a regular language can be exactly learned with membership and equivalence queries under a specified teacher model [12]. These are complementary results under different assumptions, not contradictory findings. Angluin Theorem 6 (p. 97) requires a minimally adequate teacher with exact membership and equivalence queries; the polynomial bound is on the learner, not on realizing an industrial oracle [12, E012]. A complete finite conformance suite can exist under additional assumptions such as a state bound [34, E050].

An elementary identifiability argument applies to runtime observations. For any finite observed set of inputs within a larger domain, two deterministic programs can agree on the observed inputs and disagree on an unobserved input. No inference using those observations alone can distinguish them. A restricted hypothesis class, exhaustive coverage of a known finite domain, access to code, or a valid oracle can change that result. Model learning in a real system commonly approximates the ideal oracle with conformance testing; this makes adapter design, resetting, input abstraction, and test adequacy part of the evidence. [12, 13, 17]

## 5. Research field map (IQ3)

This map organizes relevant research directions by their primary capability. It is an analytical classification, not a scientific taxonomy asserted by the cited authors. Disciplines contain methods; representations are artifacts; tools implement methods. A tool may combine several methods and produce several representations.

| Direction / status | Primary problem and recovery relationship | Typical input | Typical output / semantic aspects | Representative evidence | Principal limitation |
|---|---|---|---|---|---|
| Programming language semantics (discipline) | Define meaning and reference models | Language/runtime definitions | Operational rules, relations, transitions; computational and state effects | [3–5] | Requires correct model of actual environment |
| Static program analysis (field) | Infer properties without executing every input | Source, IR, library models | Dependencies, abstract states, invariants; control/data flow | [4, 8, 9] | Approximation, missing code, aliasing |
| Dynamic analysis (field) | Observe execution and infer properties | Executions, instrumentation | Traces, candidate invariants; state and data | [10] | Observation and input coverage |
| Symbolic execution (method family) | Explore execution using symbolic inputs | Program and symbolic environment | Path predicates, symbolic effects, tests | [6, 7, 23] | Path growth, solver limits, memory model |
| Software reverse engineering (field) | Construct representations of existing systems | Code, models, documents, observations | Alternate views; design and structure | [1, 15, 39] | Reconstruction may require domain knowledge |
| Program comprehension (field) | Help humans or tools understand code | Source/binaries, context | Explanations, slices, abstractions | [8, 15, 26] | Understanding is difficult to operationalize and validate |
| Specification inference/mining (research direction) | Infer constraints and contracts | Code, traces, examples | Assertions, protocol models, invariants | [10, 11, 25] | Candidate validity and adequacy |
| Behavioral model learning (direction) | Infer interface-level behavior | Queries or traces | Automata, Mealy machines; state and interaction | [12, 13, 17] | Oracle, reset, abstraction, nondeterminism |
| Business rule extraction (direction) | Isolate domain-relevant decisions and calculations | Source and business vocabulary | Rules, decision views, slices | [15, 39, 24] | Granularity, domain labeling, incomplete recall |
| Database reverse engineering (direction) | Infer logical/conceptual data models | Schema, files, usage | Entities, constraints, relations | [18] | Missing implicit constraints and interpretation |
| Process mining (field) | Infer and compare workflows | Event logs, process models | Process graphs, conformance evidence | [19] | Unlogged actions, correlation, hidden data |
| Architecture recovery (direction) | Recover components and relationships | Dependencies, code, traces | Component graphs and architecture views | [20] | Architecture is not complete behavior |
| Binary analysis and decompilation (field) | Represent executable effects and recover source-like abstractions | Executables, instruction definitions | Lifted IR, types, control-flow graphs | [14, 26] | Lost source information and ambiguous structure |
| Program synthesis (field) | Find executable behavior consistent with specifications/examples | Specification, examples, grammar | Programs or executable models | [27] | Ambiguity, search space, specification strength |
| AI-assisted inference (cross-cutting family) | Infer candidate explanations, rules or formal specifications | Code, context, examples | Natural language, formulas, candidate code | [25, 29] | Incorrect but plausible outputs; evaluation gaps |
| Translation validation (adjacent field) | Check an individual source-to-target translation | Source and target, semantic models | Proof, counterexample, unknown | [21, 22] | Scope, bounds, semantic alignment |
| Regression verification (adjacent direction) | Relate similar versions directly | Paired programs, correspondence assumptions | Partial equivalence proofs or counterexamples | [30, E044–E045] | Decomposition premises, bounds, termination |
| Relational verification (adjacent field) | Prove relational properties of paired executions | Programs, relational specifications | Relational proof obligations, product programs | [31–32, E046–E048] | Alignment, proof obligations, property scope |
| Transaction and concurrency semantics (adjacent foundations) | Define correctness conditions for state changes and concurrent histories | Transaction model, history, abstract specification | Atomicity/durability constraints, linearizability conditions | [37–38, E054–E055] | Not evidence of automated recovery |
| Knowledge representation / neuro-symbolic analysis (candidate directions) | Represent domain concepts or combine learned proposals with symbolic reasoning | Code, ontologies, candidate specifications | Knowledge graphs, constraints, checked artifacts | [25, 27, 29] (indirect) | Dedicated corpus not established; no direct guarantee inferred |

The main overlaps are functional. Static analysis supports slicing, symbolic execution, and lifting. Dynamic analysis supplies observations to specification mining and model learning. Reverse engineering uses results from these methods to reconstruct higher-level artifacts. Process and database mining address artifacts outside program source. Program synthesis consumes recovered specifications or infers executable abstractions. Verification can validate recovery artifacts or compare implementations directly. AI techniques may assist any of these operations but do not constitute an independent correctness guarantee. [4, 8–11, 14, 16–19, 21–29]

The literature is distributed across PL and compiler venues (POPL, PLDI), formal methods (CAV, iFM, ICALP), software engineering and reverse engineering (ICSE, FSE, WCRE, IWPC, TSE), systems (OSDI), and computational linguistics (ACL). Database, process, and distributed-system research require separate searches in subsequent cycles. No evidence supports treating this map as exhaustive.

## 6. Preliminary methods landscape

| Method family | Principle | Recovery capability and guarantee | Representative limitations |
|---|---|---|---|
| Parsing and semantic lifting | Apply grammar and instruction/language models | Explicit code structure; potentially faithful instruction effects when translation is correct [14] | Incorrect disassembly, missing dynamic code, runtime behavior not encoded |
| Flow, dependence, and slicing analysis | Compute control and data relationships relative to a criterion | Relevant dependencies and scoped slices; exactness depends on criterion and analysis [8, 9] | Aliasing, indirect calls, infeasible paths; minimum slices generally not computable |
| Abstract interpretation | Compute fixpoints in abstract domains | Sound property-specific approximations when abstract semantics is sound [4, 5] | Loss of precision, resource consumption, domain selection |
| Symbolic execution / solver-based exploration | Propagate expressions and path constraints | Conditional computations and concrete distinguishing tests [6, 7, 23] | Path explosion, loop bounds, unsupported external effects |
| Dynamic instrumentation and invariant inference | Measure executions and infer recurring relations | Trace-supported candidate invariants [10] | Sampling, instrumentation overhead, template restrictions |
| Passive/active model inference | Fit behavioral models to traces or query responses | Exact finite models under ideal teacher assumptions; empirical hypotheses otherwise [11–13, 17] | Reset and mapping, observation limits, test complexity |
| Domain-guided rule and data extraction | Select domain variables, analyze dependencies, map abstractions | Scoped business decisions and data constraints [15, 39, 18, 24] | Domain effort, semantic granularity, intent not identifiable from implementation alone |
| Process / architecture recovery | Infer workflow or component structure from artifacts | Process and dependency views [19, 20] | Missing events, structural ambiguity, lack of behavior-level proof |
| Program synthesis and learned inference | Search or generate artifacts consistent with evidence | Candidate specifications and executable models [25, 27, 29] | Search complexity, underspecification, unsound generation |
| Direct or model-based verification (adjacent) | Check relation between artifacts using formal semantics or tests | Conditional proof, counterexample, or behavioral evidence [17, 21, 22, 28] | Scope of relation, model fidelity, timeout, bounds |

The tool names BAP, Daikon, LearnLib, KLEE, Alive2, and A-COBREX are examples of implementations. They are not method families. No comparative tool evaluation was undertaken. A capability record should specify what a method actually recovers, the input prerequisites, semantic coverage, correctness/completeness status, degree of automation, formalization, machine interpretability, analyzability, transformability, verifiability, scalability, and traceability. The baseline dimensions are retained; they are not maturity levels.

## 7. Recoverable semantics and representation landscape (IQ4–IQ5)

### 7.1 Semantic aspects

The reviewed sources provide several local classifications (semantics hierarchies, type recovery, architecture recovery). They do not establish a single accepted classification covering all of the project's semantic domains. The following grouping is provisional. Its categories overlap and should be used to formulate scoped questions, not to assert completeness.

| Aspect | Example recovery target | Evidence in this corpus | Main boundary |
|---|---|---|---|
| Computational | Arithmetic, conditional results, termination | Formal semantics, symbolic execution, lifting [3–7, 14] | Language/runtime model; numerical precision, undefined behavior |
| Control flow | Branches, calls, loops, exceptions | Slicing and dependence analysis [8, 9] | Dynamic targets and infeasible paths |
| Data flow | Value dependencies and modifications | PDG, symbolic expressions, invariants [7, 9, 10] | Aliasing and external effects |
| Data semantics | Data types, records, constraints, relations | Database reverse engineering and type recovery [18, 26] | Business meaning not identical to representation |
| State and transitions | State updates and permitted sequences | Model learning [12, 17] | Observation abstraction and reset |
| Business rules | Eligibility, calculations, constraints | COBOL extraction [15, 39, 24] | Scope, labeling and intent |
| Transaction semantics | Commit, rollback, isolation, restart | CICS/IMS context [15]; no dedicated verification study in corpus | Transaction monitor, database, failure assumptions |
| Interaction and communication | API protocols, message ordering | Specification mining and model learning [11, 17] | Hidden dependencies, timing, protocol abstraction |
| Error and exception | Error branches, failures, recovery | Symbolic tests and model comparison [7, 17, 23] | Failure injection, external errors, language semantics |
| Temporal | Event ordering and process traces | Protocol learning and process mining [11, 17, 19] | Real-time bounds and liveness not established |
| Concurrency | Interleavings, synchronization, visibility | Transition-system foundation [5]; no dedicated recovery study | Memory model and scheduling; underrepresented |
| Environment | Service responses, operating conditions, configuration | Adapters, stubs, mocks [17, 28] | Fidelity of environmental model |

A method that recovers a conditional business calculation may not recover whether the resulting update commits, is rolled back, is retried, or becomes visible to another process. This distinction matters when changing architecture. It is an illustrative researcher inference, not evidence that current tools lack transaction support universally.

### 7.2 Representation families

| Representation | Information made explicit | Omitted or conditional information | Transformation / verification relevance |
|---|---|---|---|
| Abstract syntax tree (AST) | Syntactic constructs and hierarchy | Behavior requires language interpretation, name resolution and context | Supports syntax-directed transformation; not by itself proof of preservation [1, 14, 39] |
| Intermediate representation (IR) | Operations, types, control and explicit effects as defined by dialect | Domain concepts or runtime effects not represented by dialect | Can support analysis and translation validation when semantics are defined [9, 14, 22] |
| Control-flow graph (CFG) | Potential execution transfers | Feasibility, values and full side effects | Supports path analysis; insufficient alone for equivalence [7, 9] |
| Data-flow graph / PDG | Value and control dependencies | Exact value computation and environmental effects unless annotated | Slicing and dependency-preserving transformations [8, 9] |
| Symbolic expressions / path formulas | Values and conditions over modeled inputs | Unexplored paths, unsupported theories and unmodeled dependencies | Supports solver-based comparison and test generation [6, 7, 23] |
| Abstract states / invariants | Properties of ranges or relationships | Distinctions lost by abstraction; candidate invariants may be false | Supports property proofs or hypothesis generation [4, 10] |
| Contracts / formal specifications | Preconditions, postconditions, effects, temporal or logical constraints | Omitted behaviors and unspecified implementation decisions | Useful for synthesis, validation and scoped equivalence [3, 11, 25, 27] |
| Automata / transition systems | States, transitions, observable events | Data richness, hidden branching or timing unless modeled | Supports trace equivalence, bisimulation and behavioral testing [5, 12, 17] |
| Process models | Activities, ordering, process choices | Unlogged behavior, lower-level state and data effects | Supports workflow analysis and conformance [19] |
| Conceptual data models | Entities, relationships, selected constraints | Procedural behavior, transaction semantics unless supplemented | Supports data migration and consistency checks [18] |
| Architecture models | Components and interrelationships | Detailed runtime semantics | Supports scope definition, decomposition and integration mapping [20] |
| Knowledge graphs / ontologies | Explicit concepts and relationships; potentially logical constraints | Execution semantics unless formally modeled | Possible traceability and domain interpretation; direct corpus insufficient |
| Natural language specifications | Human-readable decisions and constraints | Ambiguity and no inherent executable semantics | Supports stakeholder validation; formal checking requires interpretation [15, 39, 25] |

Structural and semantic representations are not mutually exclusive classes. An AST with a precise interpretation has semantics, but the tree alone does not establish behavior preservation. A graph may encode structural dependencies or a complete finite transition relation. A logical formula may be syntactically valid yet incorrect. The important distinction is what the artifact denotes, how it was derived, and which claims are justified.

No representation should be selected as canonical at this stage. Different downstream tasks may require different representations. A dependency graph can identify a transformation unit; a contract can describe relevant behavior; an automaton can express a protocol; a relational formula can support equivalence. Integration is justified only if task requirements and evidence demonstrate its value.

## 8. Fundamental limitations (IQ6)

| ID | Limitation and classification | Scope / assumptions | Consequence for recovery | Evidence and mitigation |
|---|---|---|---|---|
| L01 | Undecidability — theoretical | Arbitrary programs in unrestricted computational models; nontrivial extensional properties | No universal terminating exact decision procedure for all relevant properties | [2]; restrict language, inputs or property class; use sound incomplete reasoning |
| L02 | Nonidentifiability — theoretical | Observations cannot distinguish programs agreeing on the observed domain | Cannot infer complete behavior from finite nonexhaustive observations alone | [12, 13]; define hypothesis class, obtain counterexamples, combine code and traces |
| L03 | Lost source abstraction — information constraint | Different source programs may compile to the same executable | Original names, types and design intent may be unrecoverable uniquely | [14, 26]; infer useful equivalent abstractions rather than require original reconstruction |
| L04 | Soundness/completeness and precision — method/theory | Specific abstraction, property, semantics and algorithm | False alarms, missed properties or inconclusive results | [4, 5]; refine relevant abstractions, label approximation direction |
| L05 | Path explosion — method/resource | Branches and loops; a naive exploration of n independent binary choices may produce 2^n paths | Coverage limited by time and memory; symbolic constraints can also become expensive | [7, 23]; prioritization, merging, bounded exploration, summaries |
| L06 | State-space explosion — method/resource | Explicit enumeration of joint states; n independent binary state variables have 2^n combinations | Exhaustive model exploration may be expensive even for finite systems | Combinatorial derivation; [5, 17] provide modeling context; abstraction and compositional reasoning are candidates |
| L07 | Dispatch, reflection, dynamic code — engineering/model limitation | Runtime targets depend on values, loading rules, configuration | Call and effect analysis can omit targets or become conservative | Mechanistic implication of [4, 7, 9]; dedicated dynamic-language studies not reviewed; combine sound target analysis with observations |
| L08 | Incomplete environment and external calls — practical and information constraint | Only part of system is available or external interactions are mocked | Proof or test concerns the model, not necessarily deployed system | [17, 28]; state assumptions, characterize dependency behavior, validate stubs |
| L09 | Concurrency and nondeterminism — method/model constraint | Scheduling, timing and memory visibility affect observations | A deterministic automaton or sequential relation may be inadequate | [5, 12, 17] establish relevant models, not general concurrency recovery; focused search required |
| L10 | Missing domain knowledge — information constraint | Implementation does not uniquely encode intent | Cannot infer policy correctness from implementation fidelity | [1, 15, 39, 24]; separate recovered behavior from stakeholder-approved intent |
| L11 | Human effort — engineering constraint | Instrumentation, business labels, model adapters, manual validation | Automation estimates must include preparation and review | [39, 17, 24]; report end-to-end labor, not just tool run time |
| L12 | Scalability and resource consumption — empirical/method constraint | Workload, model size, solver cost, observation latency | Results for small examples do not establish portfolio-scale capability | [7, 17, 23, 26]; use comparable workloads and measure preparation, run time, coverage |
| L13 | Learned-model reliability — empirical constraint | Specific LLMs, prompts, specification languages and benchmarks | Candidate descriptions can be plausible and wrong | [25, 29]; check with independent semantic evidence; compare against deterministic baselines |
| L14 | Evaluation heterogeneity — evidence gap | Different ground truth, property sets, metrics and workloads | Reported precision/recall, code coverage and judge scores are not comparable measures of semantic coverage | [24–26, 29]; define a reference property set and independent evaluation |

Several limits are conditional, not universal. Reflection can be resolved exactly in particular programs. Finite-state reachability is decidable for an explicit finite model. Exhaustive finite input testing can establish a defined deterministic input/output relation when the state and environment are fully controlled. Exact analysis may still be costly. The theoretical barrier does not justify a claim that research is futile, nor does it justify treating every practical limitation as unsolvable.

## 9. Implications for legacy modernization (IQ7)

### 9.1 Demonstrated applications and counterevidence

| Study | Demonstration | Evidence boundary |
|---|---|---|
| Sneed (2001) [15] | Bank redevelopment pilot extracting COBOL business logic using restructuring, slicing and multiple views | The accessible introduction describes mixed CICS/IMS and business logic. It does not establish automatic full-system equivalence. |
| Cosentino et al. (2013) [39] | Business-rule extraction with vocabulary and variables that guide model transformations | Framework manuscript, sections IV–V and VIII–X; no verified complete rule set. |
| Schuts et al. (2016) [17] | Model learning plus equivalence checking of an industrial C++ control component | Learned-model equivalence after corrections; adapter and restricted stimuli; implementation fidelity not guaranteed. |
| Pnueli et al. (1998) [21] | Translation validation applied to an industrial synchronous-language code generator | Narrow source/target semantics. It supports a verification route without a separate business-level specification. |
| Lopes et al. (2021) [22] | Bounded validation of LLVM IR transformations | Applies to IR and the stated bounds; not a business-system modernization result. |
| Shah et al. (2025) [24] | Multi-variable business-rule extraction from 27 annotated COBOL programs | Author-reported fuzzy-match recall 74.12%, precision 62.21%; no proof and no full metric audit. |
| Hans et al. (2025) [28] | Generated tests and equivalent mocks for COBOL-to-Java validation | Evidence of a testing approach, not universal equivalence; full evaluation unavailable. |
| Chakravarthy et al. (2026) [29] | Global program analysis guides LLM translation; evaluation on 20 GenAPP programs and 10 proprietary applications | Author-reported functional and structural judge scores; not a formal proof or independently verified ROI. |

The Philips study is especially relevant because its unit of comparison is learned behavior rather than syntax. The paper describes a C++ component, a test adapter, and model comparison with mCRL2. In the final experiment, the compared models each contained nine states for twelve stimuli; learning took approximately 2.8 and 3.5 hours. The case found issues in both implementations. The authors explicitly caution that finite testing cannot guarantee model fidelity and discuss observation latency as a scalability concern. [17, sections 1, 3.1, 4.5, 5; Table 6] This is evidence for an industrial assurance technique, not proof of unrestricted implementation equivalence. It also shows why the old implementation should not automatically be treated as the intended specification.

### 9.2 Direct verification and counterevidence

| Method | Claim supported | Unresolved boundary |
|---|---|---|
| Regression verification [30, E044–E045] | Similar procedures can be compared using relational decomposition. | A partial equivalence proof is not a termination-sensitive proof. Bounded solver results need explicit discharge of the remaining obligations. |
| Product programs [31, E046–E047] | Selected relational safety properties can be checked as properties of a combined program. | Requires valid relational pre/postconditions and construction; no general proof for arbitrary architectures. |
| Bounded translation validation [22, E037–E039] | SMT checks LLVM IR refinement and can detect transformation bugs. | Bounds and modeled LLVM effects limit guarantees. |
| Parallel source animation [35, E052] | Selected COBOL-to-Java paths can be compared with specialist participation. | The authors explicitly select paths rather than exhaustively cover them. Matching path labels does not imply matching effects or general functional equivalence. |
| Transaction and concurrency theory [37–38, E054–E055] | Correctness conditions include transactional effects and concurrent histories. | These are semantic requirements, not demonstrations of automatic recovery. |

**Synthesis.** These sources invalidate the assumption that a full business-level semantic model is a prerequisite for every equivalence check. They do not establish that direct verification is sufficient for all industrial modernization tasks. A useful comparison must hold the property, assumptions, termination policy, and environment fixed. No canonical representation follows from these findings.

### 9.3 Potential application to heterogeneous modernization (researcher synthesis)

Consider a hypothetical mainframe transaction that calculates an amount, updates an account, commits changes, and emits a notification. A transformation can preserve the amount but change the commit boundary or notification order. A unit-level formula can establish calculation equivalence without addressing the transactional or interaction properties. A state model can address selected observable orderings without proving numerical calculations. The appropriate evidence therefore depends on the modernization contract and system boundary.

For computational units with well-defined language semantics, precise lifting or symbolic relations may support transformation and formal reasoning. For components with observable interfaces, model learning may support behavior assessment. For business rules, static extraction plus domain review can support documentation and candidate specifications. For transaction and distributed behavior, recovery must include environmental semantics where these effects are relevant. The present corpus does not determine the most effective method for that domain.

There are at least three distinguishable assurance routes: direct relational verification of source and target; recovery of models followed by model comparison with justified implementation correspondence; and empirical differential testing. They may be combined. Evidence that one route is useful does not establish that the others are unnecessary. No unified semantic intermediate representation is justified by this cycle.

## 10. Preliminary research gaps

A literature coverage gap is missing investigation. An evidence gap is missing support for a specified claim. An engineering limitation is a documented constraint in a method or application. An open research problem requires evidence that a problem remains unresolved in the relevant research field. An R&D opportunity additionally requires a justified contribution and feasibility. The classifications below are researcher judgments.

| ID | Candidate gap | Revised classification | Evidence and counterevidence | Required further investigation |
|---|---|---|---|---|
| G01 | Recovery assurance | Evidence gap and research framing question | E004, E012, E034 establish scoped guarantees and limitations; E037, E044–E047 establish alternatives to explicit recovery. | Compare property-specific abstraction, relational proof and conformance; novelty unknown. |
| G02 | Business rule and data semantics | Method-specific engineering limitation; evidence gap | E015, E057, E059 and E024 show existing extraction. Fuzzy matching is not a completeness theorem. | Review full evaluation and annotation granularity; assess database and multi-module cases. |
| G03 | Transactions, external dependencies and concurrency | Literature coverage gap | E054–E055 establish distinct correctness conditions; E034, E028 illustrate environmental dependencies. No claim of missing recovery methods. | Targeted review of transaction recovery, serializability, distributed refinement, event correlation and failure behavior. |
| G04 | AI-assisted inference | Method-specific empirical limitation | E025, E040–E042 identify Java/JML benchmark constraints; E029 and E043 provide hybrid counterevidence, not proof. | Compare independently checked outputs under same property scope and benchmark. |
| G05 | Scalability and human effort | Engineering limitation and evidence gap | E035–E036 demonstrate environment cost; E051 identifies mapper effort; E023 and E029 indicate other applications. | Compare scale, runtime, manual effort, proof and environment costs. |
| G06 | Traceability across representations | Literature coverage gap | E008–E009, E058 and E034 demonstrate some links from code or models. | Review provenance, traceability and proof artifacts before proposing new methods. |

No gap is classified as an established novel open problem or a justified R&D opportunity. The gap register of the repository is not modified.

## 11. Recommended research directions (IQ8)

Priorities reflect expected relevance to the PRQ, strength of existing evidence, and the need to reduce uncertainty. They are qualitative research judgments, not maturity or investment scores.

| Priority | Investigation and objective | Questions to answer | Scientific rationale / seed literature | Expected contribution |
|---|---|---|---|---|
| P1 | Recovery correctness, completeness and equivalence relations | Which properties and correspondence relations justify proof transfer? When can direct verification replace explicit recovery? | Semantics, abstraction, model fidelity, translation validation [2–5, 12, 17, 21, 22, 30–31, 34] | Capability-specific assurance criteria and terminology; avoids unsupported equivalence claims |
| P2 | Business rule and data semantics | Which implemented rules are recoverable from source, schema and usage? How are reference rules defined? | Existing COBOL and database recovery [8, 15, 39, 18, 24] | Evidence-based assessment of rule extraction granularity, scope and domain effort |
| P3 | Environment and transaction semantics | How can recovery account for commits, rollback, restart, external calls, asynchronous events and concurrent behavior? | G03 coverage gap; environmental constraints [15, 17, 28] and correctness conditions [37–38] | Separate fundamental from platform-specific limitations; determine whether focused R&D is warranted |
| P4 | Static, dynamic and model-learning combinations | When does combining analyses improve recoverable coverage or validity? What does oracle approximation cost? | Complementary capabilities [4, 7, 10–13, 17, 23] | Compare evidence strength, prerequisites, preparation and scalability |
| P5 | AI-assisted semantic inference with independent validation | Do learned candidates add value over deterministic methods? Which errors can be checked automatically? | FormalBench, synthesis, hybrid modernization [25, 27–29] | Identify credible assisted inference capabilities and unresolved reliability questions |
| P6 | Industrial evidence and evaluation methods | What workloads and metrics permit meaningful comparison? Which languages and runtimes have reproducible artifacts? | Differences in evidence across [17, 23, 24, 26, 29] | Common evaluation dimensions without premature canonical representation or universal score |

P1 should precede strong claims about equivalence-oriented recovery. P2 and P3 identify properties that are central to enterprise modernization but receive unequal coverage in this corpus. P4 and P5 should use comparable reference property sets; experiments should follow evidence-based hypotheses. P6 is cross-cutting and should begin during each focused investigation, not after tool selection. CA Gen and COBOL are candidate cases, not mandatory research boundaries. The reviewed evidence directly concerns COBOL and C++ but does not support a CA Gen-specific capability conclusion.

### Provisional decision posture

The research baseline defines Adopt, Integrate, Extend, Invent and Defer outcomes. At this stage, adopt established terminology and formal concepts as research foundations. Consider existing capabilities as candidates for later adoption or integration within their demonstrated scope. Defer tool and platform decisions, any decision to invent a new method, and any canonical representation decision. Neither the necessity nor the absence of a need for new engineering has been established.

## 12. Answers to investigation questions

| IQ | Supported conclusion | Evidence limitation | Unresolved question |
|---|---|---|---|
| IQ1 | Semantic recovery is a defensible umbrella; established neighboring terminology is more precise for individual capabilities [1, 11, 14, 18, 20, 26]. | No comprehensive terminological or bibliometric search. | Is a narrower definition more useful for publication or capability comparison? |
| IQ2 | Operational, denotational and axiomatic semantics; computability; abstraction; model learning and equivalence provide relevant foundations [2–5, 12, 13, 17]. | Several foundational proofs assessed only by statements or summaries. | Which formal relations and assumptions match selected modernization tasks? |
| IQ3 | The research spans several established disciplines and method families rather than one demonstrated independent field [1, 4, 7–12, 14–20, 25–27]. | Distributed, concurrent and knowledge-representation research is underrepresented. | Which additional communities change the field map? |
| IQ4 | Existing methods address computational, flow, state, data, protocol and business-rule properties; no comprehensive cross-domain classification was established [8–11, 14–19, 24, 26]. | Weak direct coverage of transaction, timing and concurrency recovery. | What semantic property sets are necessary for specific transformation scenarios? |
| IQ5 | Graphs, IRs, formulas, invariants, models and specifications capture different aspects and support different downstream operations [3–5, 9–12, 14, 17–19, 22, 27]. | No comparative evaluation of expressiveness or conversion fidelity. | Which representation combinations, if any, are necessary and cost-effective? |
| IQ6 | General undecidability and observational nonidentifiability impose conditional limits; path/state growth, environment models, domain knowledge and validation affect practical capability [2, 4, 7, 12, 13, 17, 26]. | No dedicated scalability review or implementation experiments. | Which restrictions and engineering improvements make selected cases tractable? |
| IQ7 | Recovery can support transformation and scoped equivalence assessment; direct verification and tests provide alternatives [15–17, 21–24, 28–31, 35]. | No general end-to-end industrial proof or cost study established. | Under which legacy environments does explicit recovery improve assurance or effort? |
| IQ8 | Prioritize property-specific assurance, business/data semantics, environment and transactions, method combinations, AI validation, and industrial evaluation. | Priorities are researcher judgments from an exploratory corpus. | Which candidate gaps persist after focused reviews and justify experiments? |

## 13. Conclusions

The current research scope and PRQ remain appropriate. The investigation supports a scoped answer: automated semantic recovery is feasible for selected semantic aspects under explicit assumptions. Existing methods range from formal abstractions and exact learning under ideal conditions to empirical inference and human-reviewed domain extraction. The output's formal syntax, machine interpretability, or similarity to legacy behavior does not alone establish recovery correctness or completeness.

The working definition should remain provisional. A clarification about selected semantic aspects and declared environmental assumptions would make later capability assessments more precise. Preserve the distinction between implemented, recovered, observed, and intended semantics. Do not equate complete implementation reconstruction with the adequacy of a representation for a specified downstream use.

The most important result is not a new technology hypothesis. It is the separation of three questions: what semantic information can be recovered, what evidence establishes its correspondence to the existing system, and what evidence is sufficient for a particular transformation or equivalence claim. Different methods may answer these questions separately or jointly.

The revision strengthens the principal findings and introduces direct verification as an explicit comparator. It does not establish systematic coverage or human-validated research findings. Full-text appraisal of most sources, a comprehensive citation-index search, targeted investigation of distributed and transactional recovery, and independent industrial evaluation remain incomplete. No product architecture, canonical IR, or implementation roadmap is proposed. The repository was not modified.

## 14. References

Numeric identifiers correspond to source IDs S001–S039. Access limitations are documented in the source register.

1. Elliot J. Chikofsky; James H. Cross II (1990). *Reverse engineering and design recovery: a taxonomy*. IEEE Software 7(1), 13–17. [DOI](https://doi.org/10.1109/52.43044). [Access source](https://www.dsg.tuwien.ac.at/Teaching/Courses/SWV/papers/chikofsky90.pdf). Access: Full PDF accessible; p. 15 visually inspected.
2. H. G. Rice (1953). *Classes of recursively enumerable sets and their decision problems*. Transactions of the American Mathematical Society 74, 358–366. [DOI](https://doi.org/10.1090/S0002-9947-1953-0053041-6). [Access source](https://doi.org/10.1090/S0002-9947-1953-0053041-6). Access: Metadata and introductory excerpt via lecture reproduction; publisher open failed; AMS PDF retrieval failed again during revision.
3. C. A. R. Hoare (1969). *An axiomatic basis for computer programming*. Communications of the ACM 12(10), 576–580. [DOI](https://doi.org/10.1145/363235.363259). [Access source](https://doi.org/10.1145/363235.363259). Access: Primary text excerpts.
4. Patrick Cousot; Radhia Cousot (1977). *Abstract interpretation: a unified lattice model for static analysis of programs by construction or approximation of fixpoints*. POPL, 238–252. [DOI](https://doi.org/10.1145/512950.512973). [Access source](https://cs.nyu.edu/~pcousot/publications.www/CousotCousot-POPL-77-ACM-p238--252-1977.pdf). Access: Full PDF accessible; p. 238 visually inspected; author summary of sections 3–9.
5. Patrick Cousot (2002). *Constructive design of a hierarchy of semantics of a transition system by abstract interpretation*. Theoretical Computer Science 277(1–2), 47–103. [DOI](https://doi.org/10.1016/S0304-3975(00)00313-3). [Access source](https://www.sciencedirect.com/science/article/pii/S0304397500003133). Access: Publisher abstract.
6. James C. King (1976). *Symbolic execution and program testing*. Communications of the ACM 19(7), 385–394. [DOI](https://doi.org/10.1145/360248.360252). [Access source](https://doi.org/10.1145/360248.360252). Access: Bibliographic record and short abstract excerpt.
7. Cristian Cadar; Koushik Sen (2013). *Symbolic execution for software testing: three decades later*. Communications of the ACM 56(2), 82–90. [Access source](https://dblp.org/rec/journals/cacm/CadarS13.html). Access: Author PDF abstract excerpt plus DBLP.
8. Mark Weiser (1984). *Program slicing*. IEEE Transactions on Software Engineering SE-10(4), 352–357. [Access source](https://www.researchgate.net/file.PostFileLoader.html?assetKey=AS%3A324626779967508%401454408463691&id=56b0830f5f7f7115588b4581). Access: Primary abstract excerpt; mirror link may be unstable.
9. Jeanne Ferrante; Karl J. Ottenstein; Joe D. Warren (1987). *The program dependence graph and its use in optimization*. ACM Transactions on Programming Languages and Systems 9(3), 319–349. [Access source](https://research.ibm.com/publications/the-program-dependence-graph-and-its-use-in-optimization). Access: Author institution abstract.
10. Michael D. Ernst; Jake Cockrell; William G. Griswold; David Notkin (2001). *Dynamically discovering likely program invariants to support program evolution*. IEEE Transactions on Software Engineering 27(2), 99–123. [DOI](https://doi.org/10.1109/32.908957). [Access source](https://web.eecs.umich.edu/~weimerw/2021-590/reading/invariants-tse2001.pdf). Access: Full PDF accessible; p. 99, section 4.4 and section 5.2 inspected.
11. Glenn Ammons; Rastislav Bodík; James R. Larus (2002). *Mining specifications*. POPL, 4–16. [Access source](https://www.microsoft.com/en-us/research/publication/mining-specifications/). Access: Author institution abstract.
12. Dana Angluin (1987). *Learning regular sets from queries and counterexamples*. Information and Computation 75(2), 87–106. [DOI](https://doi.org/10.1016/0890-5401(87)90052-6). [Access source](https://people.eecs.berkeley.edu/~dawnsong/teaching/s10/papers/angluin87.pdf). Access: Full PDF accessible; pp. 87 and 97 (Theorem 6) inspected.
13. E. Mark Gold (1967). *Language identification in the limit*. Information and Control 10, 447–474. [Access source](https://www.cs.famaf.unc.edu.ar/~gabriel/files/gold67limit.pdf). Access: Primary abstract excerpt.
14. David Brumley; Ivan Jager; Thanassis Avgerinos; Edward J. Schwartz (2011). *BAP: A Binary Analysis Platform*. CAV 2011. [Access source](https://users.ece.cmu.edu/~aavgerin/papers/bap-cav-11.pdf). Access: Primary abstract and introduction excerpt.
15. Harry M. Sneed (2001). *Extracting Business Logic from existing COBOL programs as a basis for Redevelopment*. 9th International Workshop on Program Comprehension (IWPC). [Access source](https://static.aminer.org/pdf/PDF/000/465/534/extracting_business_logic_from_existing_cobol_programs_as_a_basis.pdf). Access: Full PDF accessible via mirror; abstract, section 1 and Appendix 4 visually inspected.
16. Valerio Cosentino; Jordi Cabot; Patrick Albert; Philippe Bauquel; Jacques Perronnet (2013). *Extracting business rules from COBOL: A model-based tool*. 20th Working Conference on Reverse Engineering. [DOI](https://doi.org/10.1109/WCRE.2013.6671329). [Access source](https://recerca.uoc.edu/documentos/67421eed97996574209fc29a?lang=en). Access: Institutional bibliographic record only; previously accessed mirror contains a different paper [39].
17. Mathijs Schuts; Jozef Hooman; Frits Vaandrager (2016). *Refactoring of Legacy Software using Model Learning and Equivalence Checking: an Industrial Experience Report*. iFM, LNCS 9681, 311–325. [Access source](https://www.sws.cs.ru.nl/publications/papers/fvaan/SHV16/SchutsHoomanVaandrager2016.pdf). Access: Full PDF accessible; Fig. 1, sections 4.5, 5 and Table 6 rechecked.
18. Jean-Luc Hainaut; D. Roland; V. Englebert; J.-M. Hick; J. Henrard (1996). *Database Reverse Engineering - A Case Study*. 2ème Forum International d'Informatique Appliquée. [Access source](https://researchportal.unamur.be/en/publications/database-reverse-engineering-a-case-study/). Access: Institutional abstract.
19. Wil M. P. van der Aalst (2011). *Process Mining: Discovery, Conformance and Enhancement of Business Processes*. Springer; ISBN 978-3-642-19344-6. [Access source](https://processmining.org/old-version/book.html). Access: Author book overview and chapter list.
20. Abdul Qayum; Mengqi Zhang; Simon Colreavy; Muslim Chochlov; Jim Buckley; Dayi Lin; Ashish Rajendra Sai (2024). *A Framework and Taxonomy for Characterizing the Applicability of Software Architecture Recovery Approaches: A Tertiary-Mapping Study*. Software: Practice and Experience (online publication). [DOI](https://doi.org/10.1002/spe.3364). [Access source](https://onlinelibrary.wiley.com/doi/full/10.1002/spe.3364). Access: Publisher abstract and conclusion excerpts.
21. Amir Pnueli; Michael Siegel; Ofer Shtrichman (1998). *Translation Validation for Synchronous Languages*. ICALP, LNCS 1443, 235–246. [Access source](https://cs.nyu.edu/home/people/in_memoriam/pnueli/transval-icalp98.html). Access: Author abstract.
22. Nuno P. Lopes; Juneyoung Lee; Chung-Kil Hur; Zhengyang Liu; John Regehr (2021). *Alive2: Bounded Translation Validation for LLVM*. PLDI, 15 pages. [DOI](https://doi.org/10.1145/3453483.3454030). [Access source](https://web.ist.utl.pt/nuno.lopes/pubs/alive2-pldi21.pdf). Access: Full PDF accessible; abstract, section 1 and sections 5.3–6 selected passages inspected.
23. Cristian Cadar; Daniel Dunbar; Dawson Engler (2008). *KLEE: Unassisted and Automatic Generation of High-Coverage Tests for Complex Systems Programs*. OSDI 2008. [Access source](https://www.usenix.org/legacy/event/osdi08/tech/full_papers/cadar/cadar_html/paper.html). Access: Full HTML available; abstract and experiment summary inspected.
24. Samveg Shah; Shivali Agarwal; Saravanan Krishnan; Vini Kanvar; Sridhar Chimalakonda (2025). *A-COBREX : A Tool for Identifying Business Rules in COBOL Programs*. ICSE 2025, demo paper. [DOI](https://doi.org/10.1109/ICSE-COMPANION66252.2025.00011). [Access source](https://research.ibm.com/publications/a-cobrex-a-tool-for-identifying-business-rules-in-cobol-programs). Access: Author institutional abstract rechecked; full paper not reviewed.
25. Thanh Le-Cong; Bach Le; Toby Murray (2025). *Can LLMs Reason About Program Semantics? A Comprehensive Evaluation of LLMs on Formal Specification Inference*. ACL, 21991–22014. [DOI](https://doi.org/10.18653/v1/2025.acl-long.1068). [Access source](https://aclanthology.org/2025.acl-long.1068.pdf). Access: Full PDF accessible; abstract, sections 4.3, 6–7 selected passages inspected.
26. Raisul Arefin; Ryan Vrecenar; Samuel Mulder (2026). *Type recovery in stripped binaries: a comprehensive survey of inference tools and methods*. Automated Software Engineering 33, article 128. [DOI](https://doi.org/10.1007/s10515-026-00677-y). [Access source](https://link.springer.com/article/10.1007/s10515-026-00677-y). Access: Full HTML accessed; abstract and sections 1–2, 4.5 excerpts inspected.
27. Sumit Gulwani; Oleksandr Polozov; Rishabh Singh (2017). *Program Synthesis*. Foundations and Trends in Programming Languages 4(1–2), 1–119. [DOI](https://doi.org/10.1561/2500000010). [Access source](https://www.microsoft.com/en-us/research/publication/program-synthesis/). Access: Author institution abstract.
28. Sandeep Hans; Atul Kumar; Toshiaki Yasue; Kouichi Ono; Saravanan Krishnan; Devika Sondhi; Fumiko Satoh; Gerald Mitchell; Sachin Kumar; Diptikalyan Saha (2025). *Automated Testing of COBOL to Java Transformation*. FSE 2025. [Access source](https://research.ibm.com/publications/automated-testing-of-cobol-to-java-transformation). Access: Author institution abstract.
29. Venkatesan Chakravarthy; Anamitra R. Choudhury; Dinesh Garg; Vini Kanvar; Shivmaran S; Aditya Raghuvanshi; Yogish Sabharwal; Amith Singhee (2026). *Enterprise-Scale COBOL-to-Java Translation: LLMs Augmented with Program Analysis*. ICSE 2026. [Access source](https://research.ibm.com/publications/enterprise-scale-cobol-to-java-translation-llms-augmented-with-program-analysis). Access: Author institutional abstract rechecked; full paper not reviewed.
30. Benny Godlin; Ofer Strichman (2013). *Regression verification: proving the equivalence of similar programs*. Software Testing, Verification and Reliability 23(3), 241–258. [DOI](https://doi.org/10.1002/stvr.1472). [Access source](https://www.academia.edu/83877335/Regression_verification_proving_the_equivalence_of_similar_programs). Access: Manuscript HTML excerpts, sections 2–3 inspected; publisher abstract checked.
31. Gilles Barthe; Juan Manuel Crespo; César Kunz (2016). *Product programs and relational program logics*. Journal of Logical and Algebraic Methods in Programming. [DOI](https://doi.org/10.1016/j.jlamp.2016.05.004). [Access source](https://www.sciencedirect.com/science/article/pii/S235222081630044X). Access: Full publisher HTML accessible; abstract and introduction inspected.
32. Shuvendu K. Lahiri; Andrzej Murawski; Ofer Strichman; Mattias Ulbrich (2018). *Program Equivalence (Dagstuhl Seminar 18151)*. Dagstuhl Reports 8(4), 1–19. [DOI](https://doi.org/10.4230/DagRep.8.4.1). [Access source](https://drops.dagstuhl.de/entities/document/10.4230/DagRep.8.4.1). Access: Publisher abstract and metadata inspected.
33. Amira T. Mahmoud; Ahmad A. Mohammed; Mahitap Ayman; Walaa Medhat; Sahar Selim; Hala Zayed; Ahmed H. Yousef; Nahla Elaraby (2024). *Formal Verification of Code Conversion: A Comprehensive Survey*. Technologies 12(12), 244. [DOI](https://doi.org/10.3390/technologies12120244). [Access source](https://www.mdpi.com/2227-7080/12/12/244). Access: Full publisher HTML accessible; abstract, section 4.2.1, Table 2 entries and reference lead inspected.
34. Frits Vaandrager (2017). *Model Learning*. Communications of the ACM 60(2), 86–95. [DOI](https://doi.org/10.1145/2967606). [Access source](https://www.labri.fr/perso/anca/Games/Bib/vaandrager-model-learning.pdf). Access: Full PDF accessible; pp. 86, 88, 92–93 and references inspected.
35. Harry M. Sneed; Chris Verhoef (2017). *Validating Converted Java Code via Symbolic Execution*. SWQD 2017, LNBIP 269, 70–83. [DOI](https://doi.org/10.1007/978-3-319-49421-0_6). [Access source](https://research.vu.nl/ws/files/266573704/Validating_Converted_Java_Code_via_Symbolic_Execution.pdf). Access: Version-of-record PDF accessible; abstract and pp. 76, 79–80 inspected.
36. Gordon D. Plotkin (2004). *The Origins of Structural Operational Semantics*. Journal of Logic and Algebraic Programming 60–61, 3–15. [DOI](https://doi.org/10.1016/j.jlap.2004.03.009). [Access source](https://homepages.inf.ed.ac.uk/gdp/publications/Origins_SOS.pdf). Access: Full author PDF accessible; opening page inspected.
37. Maurice Herlihy; Jeannette M. Wing (1990). *Linearizability: a correctness condition for concurrent objects*. ACM Transactions on Programming Languages and Systems 12(3), 463–492. [DOI](https://doi.org/10.1145/78969.78972). [Access source](https://www.researchgate.net/publication/200030230_Linearizability_a_correctness_condition_for_concurrent_objects). Access: Author-posted abstract and metadata; full text not inspected.
38. Jim Gray (1981). *The Transaction Concept: Virtues and Limitations*. VLDB 1981, 144–154. [Access source](https://web.stanford.edu/class/archive/cs/cs240/cs240.1036/readings/Gray81.pdf). Access: Full PDF accessible; p. 144 inspected.
39. Valerio Cosentino; Jordi Cabot; Patrick Albert; Philippe Bauquel; Jacques Perronnet (2013). *Extracting Business Rules from COBOL: A Model-Based Framework*. WCRE 2013, 409–416. [DOI](https://doi.org/10.1109/WCRE.2013.6671316). [Manuscript text reproduction](https://www.academia.edu/79726309/Extracting_business_rules_from_COBOL_A_model_based_tool). Access: Author manuscript text reproduction; sections IV, V, VIII–X inspected; publisher full text not accessed.

# MEVUKAR — Project Overview

A standards-based artifact compliance verification system focused on executor-independent trust.

This public repository presents MEVUKAR's project history, engineering evidence, and practical verification case studies. It also documents the planned Grok Bot integration and the project's participation proposal for Grok for Builders.

## What MEVUKAR is

MEVUKAR is a research and engineering project focused on standards-based verification of engineering artifacts and executor-independent trust. The system is intended to evaluate artifacts against an explicitly identified normative corpus, distinguish author claims from evidence, and produce traceable compliance verdicts. An author's declaration of compliance is not itself independent evidence.

**The problem.** As AI-assisted and autonomous engineering workflows scale, the challenge shifts from producing artifacts to establishing whether those artifacts satisfy explicit requirements. Increasing model capability alone cannot establish independent trust in a model's own output. MEVUKAR addresses this gap by separating artifact creation from evidence-based verification and authorized acceptance.

**Intended users.** MEVUKAR is designed for developers of agentic systems, engineering teams, and organizations that need independent, traceable verification of code, configurations, and documentation, regardless of whether those artifacts were produced by AI agents, humans, or other systems.

## Architecture and integration plan

- [Architecture and trust boundaries](ARCHITECTURE.md) — normative versus descriptive knowledge, independent Conformance and Trust axes, and planned Grok Bot orchestration.
- [Grok Bot integration roadmap](ROADMAP.md) — dependency-gated milestones and acceptance evidence.

These are public conceptual summaries, not new canonical standards or claims of a deployed product.

## Existing project history

Development began in June 2026, before the planned Grok Bot integration. The existing private Standards Registry contains architectural concepts, terminology, draft normative documents, research reports, documented engineering decisions, agent skills and supporting tools.

As of December 6, 2026, the project owner's repository screenshots show 24 branches and 115 commits in the referenced development branch, with the observed short commit identifier `68a8fda`. These observations relate to the original repository, not to the history of this public evidence package.

- Original engineering repository: `Mevukar/standards-registry` (private; controlled access upon request).
- The default branch, `_reception-not-canon`, is intentionally a reception area rather than the authoritative normative corpus.
- This public repository is a curated evidence package. It does not replace or duplicate the original Git history.

## Grok for Builders — planned integration

Grok Bot is intended to serve two complementary roles:

1. An engineering assistant supporting the continued development of MEVUKAR.
2. The central orchestrator of standards-based artifact verification workflows, coordinating artifact intake, normative context, evidence collection and verdict production.

### Why this matters for Grok for Builders

MEVUKAR investigates a use case beyond code generation: Grok as an orchestrator of evidence-driven, standards-relative verification of artifacts produced by any external actor. The existing Datarim experiment illustrates how a separate standards-constrained Grok review can challenge a favorable author declaration. The next step is to make that workflow repeatable, with explicit evidence references, machine-readable normative context where approved, and independent decision and trust gates.

**Potential value for xAI.** MEVUKAR offers a concrete research use case for Grok as part of engineering trust infrastructure, beyond its role as a generative assistant. The planned integration would provide practical feedback on standards-grounded context selection, tool coordination, structured findings, and repeatable verification workflows, including cases where the artifact itself was produced with Grok assistance. Grok would orchestrate the workflow without becoming the sole authority for compliance.

Participation in Grok for Builders would accelerate practical implementation and provide feedback on real integration requirements. The integration is planned; this repository does not claim that a deployed Grok-powered MEVUKAR system already exists. See the [proposed roadmap](ROADMAP.md).

## Practical case study: Datarim DEV-0001

Datarim is an external engineering actor, not a MEVUKAR component. Its DEV-0001 artifact concerns a concurrent, sharded in-memory LRU cache with TTL implemented in Go. The artifact happened to have been developed with Grok assistance via Cursor; it was selected as an external research input, not commissioned as a MEVUKAR implementation.

### Cascaded Grok verification

The experiment separates artifact generation from standards-based verification. Grok is used in two distinct roles: an external creation stage and a separate verification stage working against STD-DEV-0001 v0.1 (44 mandatory requirements).

| Stage | Result |
| --- | --- |
| External engineering workflow (Grok via Cursor) | Author-declared `COMPLIANT` in the original input |
| Separate standards-based Grok review | `NON_COMPLIANT` — [original Grok report, December 5, 2026](case-study/datarim/MEVUKAR-DEV-0001-Verification-Report.md) |

This is an early indication of the value of a cascaded Grok workflow: a second, standards-constrained evaluation can challenge a favorable author declaration rather than accept it as evidence. It is not a claim that the model has been improved, that the underlying code has been corrected, or that a single case establishes general verification accuracy. Independence refers to the separation of roles and evidence, not to using different model vendors.

### Grok verification results

| Requirement category | PASS | FAIL | NOT_VERIFIED | Total |
| --- | ---: | ---: | ---: | ---: |
| CAN — Canonical | 4 | 3 | 5 | 12 |
| PRJ — Project-specific | 5 | 17 | 1 | 23 |
| CLI — Client | 9 | 0 | 0 | 9 |
| **Total** | **18** | **20** | **6** | **44** |

The report states that build, vet, unit tests, race-enabled tests and benchmarks completed successfully. Nevertheless, Grok classified 20 mandatory requirements as FAIL. All nine client requirements were marked PASS by Grok; the overall verdict remained NON_COMPLIANT because mandatory canonical and project-specific requirements were not satisfied. Six additional requirements were NOT_VERIFIED.

Five representative findings from the original report:

- **Hash/equality contract:** unsafe raw-byte hashing of non-string keys can route equal keys differently (CAN-04, CAN-12).
- **Storage architecture:** pointer-based nodes instead of preallocated indexed storage and a free-list (PRJ-02, PRJ-03).
- **TTL eviction:** no per-shard deadline heap or independent sweepers; limiting deletions does not bound the number of live entries scanned under lock (PRJ-06, PRJ-09–11).
- **Benchmark accounting:** each of 1,000 goroutines performs `b.N` operations, but the reported denominator does not reflect the total operation count (CAN-10).
- **Verification depth:** missing fake clock, invariant checks, reference-model testing, fuzzing and required workload/latency measurements (PRJ-16–22).

These are the verifier's reported assessments, not a separate reproduction of its test runs. The public report contains the full 44-row matrix and remediation recommendations, but not raw execution logs. The normative corpus is a versioned draft; non-compliance with its project-specific profile does not by itself establish failure against the external actor's original specification.

### Review the evidence

| Material | Contents |
| --- | --- |
| [Original Datarim artifact](case-study/datarim/input-artifacts/datarim.txt) | PRD, plan, Go implementation, tests and benchmarks |
| [STD-DEV-0001 v0.1](case-study/datarim/applicable-standards/MAW-DEV-0001-Standards.md) | 12 canonical, 23 project and 9 client requirements |
| [Original Grok verification report](case-study/datarim/MEVUKAR-DEV-0001-Verification-Report.md) | Full verdict, 44 requirement assessments, evidence/rationale and remediation recommendations (original Ukrainian) |
| [Case-study notes](case-study/datarim/README.md) | English findings summary, provenance, input hashes and experimental scope |

The original report is published without editorial changes. The English summary above is derived from that report, not a replacement for it.

See the [repository evidence index](evidence/README.md) for project history, a repository screenshot and disclosure status.

## Private repository access and security policy

The existing engineering repositories were created for private research and development and were not prepared for public disclosure. Before any public release of the original repositories, we must perform a security review, scan the entire Git history for secrets, remediate any findings and verify disclosure boundaries. The need for this review does not imply that secrets have been found.

The original repositories will remain private until the necessary review and remediation have been completed. Controlled read-only access to the original repositories and their history can be provided to authorized technical reviewers, including the Grok for Builders review team, upon request and subject to an appropriate security review.

This public evidence package is intentionally limited to selected materials suitable for disclosure.

# MEVUKAR — Project Overview

A standards-based artifact compliance verification system focused on executor-independent trust.

This public repository presents MEVUKAR's project history, engineering evidence, and practical verification case studies. It also documents the planned Grok Bot integration and the project's participation proposal for Grok for Builders.

## What MEVUKAR is

MEVUKAR is a research and engineering project focused on standards-based verification of engineering artifacts and executor-independent trust. The system is intended to evaluate artifacts against an explicitly identified normative corpus, distinguish author claims from evidence, and produce traceable compliance verdicts. An author's declaration of compliance is not itself independent evidence.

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

Participation in Grok for Builders would accelerate practical implementation of the existing engineering foundation. The integration is planned; this repository does not claim that a deployed Grok-powered MEVUKAR system already exists.

## Practical case study: Datarim DEV-0001

Datarim is an external engineering actor, not a MEVUKAR component. Its DEV-0001 artifact concerns a concurrent, sharded in-memory LRU cache with TTL implemented in Go. The artifact happened to have been developed with Grok assistance via Cursor; it was selected as an external research input, not commissioned as a MEVUKAR implementation.

### Cascaded Grok verification

The experiment separates artifact generation from standards-based verification. Grok is used in two distinct roles: an external creation stage and a separate verification stage working against STD-DEV-0001 v0.1 (44 mandatory requirements).

| Stage | Result |
| --- | --- |
| External engineering workflow (Grok via Cursor) | Author-declared `COMPLIANT` in the original input |
| Separate standards-based Grok review | `NON_COMPLIANT` (project-owner-reported experimental verdict; original report not yet included in this public package) |

This is an early indication of the value of a cascaded Grok workflow: a second, standards-constrained evaluation can challenge a favorable author declaration rather than accept it as evidence. It is not a claim that the model has been improved, that the underlying code has been corrected, or that a single case establishes general verification accuracy. Independence refers to the separation of roles and evidence, not to using different model vendors.

### Review the original inputs

| Material | Contents |
| --- | --- |
| [Original Datarim artifact](case-study/datarim/input-artifacts/datarim.txt) | PRD, plan, Go implementation, tests and benchmarks |
| [STD-DEV-0001 v0.1](case-study/datarim/applicable-standards/MAW-DEV-0001-Standards.md) | 12 canonical, 23 project and 9 client requirements |
| [Case-study notes](case-study/datarim/README.md) | Provenance, input hashes and scope of the experiment |

The original Grok output is needed to independently examine the reported verdict and its specific findings; no reconstructed findings are attributed to Grok.

See the [repository evidence index](evidence/README.md) for project history, a repository screenshot and disclosure status.

## Private repository access and security policy

The existing engineering repositories were created for private research and development and were not prepared for public disclosure. Before any public release of the original repositories, we must perform a security review, scan the entire Git history for secrets, remediate any findings and verify disclosure boundaries. The need for this review does not imply that secrets have been found.

The original repositories will remain private until the necessary review and remediation have been completed. Controlled read-only access to the original repositories and their history can be provided to authorized technical reviewers, including the Grok for Builders review team, upon request and subject to an appropriate security review.

This public evidence package is intentionally limited to selected materials suitable for disclosure.

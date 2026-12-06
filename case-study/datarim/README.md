# Datarim DEV-0001 — verification case study

## External actor and experimental design

Datarim is an external engineering actor. Its artifact was developed with Grok assistance via Cursor, according to the project owner; this was incidental to its selection as research input. MEVUKAR evaluates artifacts rather than controlling the external executor. The verification stage uses a separately specified normative corpus and does not treat the author's declaration as evidence.

## Inputs

- [Original engineering artifact](input-artifacts/datarim.txt): PRD, implementation plan, Go module, implementation, tests and benchmarks.
- [STD-DEV-0001 v0.1](applicable-standards/MAW-DEV-0001-Standards.md): draft normative corpus containing 12 canonical, 23 project-specific and 9 client requirements (44 total).

Both documents are preserved byte-for-byte. The normative corpus is a draft, not a claim of certification. Its reconstructed project-specific requirements and source limitations are documented in the original.

## Provenance

The engineering package declares solution commit `74c9e96686099759e25052d50c66115d3ed55e2c`. The referenced Git object was not independently inspected.

The input intentionally retains its original author's compliance declaration. This is an unverified author claim, not independent evidence. The original race-detector and archival status are also retained. No source content has been removed or rewritten.

SHA-256:

| File | SHA-256 |
| --- | --- |
| datarim.txt | `521c429206bc7341b7f1c7494f62d4ff586c6f5e17b4e100faf8bff3aa8f40e4` |
| MAW-DEV-0001-Standards.md | `72b0b122653db2c87c2b1057e930f4bcf124f24dea7d71463b40f0e3461b2dc6` |

## Grok verification

The original input declares `COMPLIANT`. In a separate standards-based Grok evaluation, the project owner reports a `NON_COMPLIANT` verdict. This contrast is an early indication of the benefit of separating creation from verification, even when both stages use Grok. The original Grok report is not included in this public package, so individual findings and the reported verdict cannot yet be independently checked. No substitute report or reconstructed verdict is presented as Grok output.

The experiment evaluates compliance, not whether the cache was subsequently repaired. It is not a general model-performance benchmark.

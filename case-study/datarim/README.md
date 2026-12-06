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

The original input declares `COMPLIANT`. A separate standards-based Grok evaluation dated December 5, 2026 returned **NON_COMPLIANT**. The [original Grok verification report](MEVUKAR-DEV-0001-Verification-Report.md) is preserved without editorial changes (Git blob `d9f93b1269fd47a05d742738dbb655e885b6331b`).

| Requirement category | PASS | FAIL | NOT_VERIFIED | Total |
| --- | ---: | ---: | ---: | ---: |
| CAN — Canonical | 4 | 3 | 5 | 12 |
| PRJ — Project-specific | 5 | 17 | 1 | 23 |
| CLI — Client | 9 | 0 | 0 | 9 |
| **Total** | **18** | **20** | **6** | **44** |

### Representative findings (English summary)

- **Hash/equality contract:** unsafe raw-byte hashing of non-string keys can route equal keys differently (CAN-04, CAN-12).
- **Storage architecture:** pointer-based nodes instead of preallocated indexed storage and a free-list (PRJ-02, PRJ-03).
- **TTL eviction:** no per-shard deadline heap or independent sweepers; limiting deletions does not bound the number of live entries scanned under lock (PRJ-06, PRJ-09–11).
- **Benchmark accounting:** each of 1,000 goroutines performs `b.N` operations, but the reported denominator does not reflect the total operation count (CAN-10).
- **Verification depth:** missing fake clock, invariant checks, reference-model testing, fuzzing and required workload/latency measurements (PRJ-16–22).

The report records successful build, vet, unit tests, race-enabled tests and benchmark execution. It nevertheless identifies 20 failed mandatory norms and six unverified norms. The report's execution claims have not been independently reproduced for this publication; raw execution logs are not included. The project-specific criteria belong to the separately specified draft normative corpus, not necessarily to Datarim's original acceptance contract.

This contrast demonstrates the value of a separately scoped, standards-constrained evaluation stage in this case, even when both stages use Grok. It does not establish general model accuracy or guarantee that every individual assessment is correct.

The experiment evaluates compliance, not whether the cache was subsequently repaired. It is not a general model-performance benchmark.

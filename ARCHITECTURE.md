# MEVUKAR — Architecture and trust boundaries

**Status:** public conceptual overview, 2026-12-06. Non-normative; not a deployed-system specification. Derived from the project's June 2026 strategic framing and July 2026 candidate onboarding brief. The private Standards Registry retains the authoritative versioned engineering materials; this overview neither changes nor supersedes them.

## Purpose

MEVUKAR is a project-agnostic third-party artifact auditor. The unit of verification is an artifact, not the actor that produced it. Verification asks whether an artifact conforms to an identified normative corpus; validation asks whether it is suitable for its intended use. Conformance alone does not establish fitness for purpose.

## Diagram of trust

```mermaid
flowchart TD
    X["External actors: humans, agents, systems"] --> I["Artifact intake: identity, version, hash"]
    S["Standards Registry / Project Definition: normative context"] --> O
    I --> O["Grok Bot: planned orchestration"]
    O --> E["Evidence collection / candidate findings"]
    E --> A["A: Conformance — evidence vs. applicable norms"]
    S --> A
    A --> V["Rule-level verdicts / composition"]
    V --> B["B: Trust — provenance, integrity, authority"]
    B --> H["Authorized review / trusted verdict"]
    G["Governance: controlled changes to rules and authority"] --> S
    G --> B
```

Conceptual responsibilities, not deployed services or API routes. A and B are orthogonal: provenance and authorization do not prove correctness, and correctness does not prove provenance or authorization.

| Boundary | Responsibility |
| --- | --- |
| External actor | Produces the artifact; cannot determine its independent acceptance by declaring compliance. |
| Knowledge / Standards Registry | Versioned normative agreements and descriptive observations with distinct provenance classes. The registry stores norms, not pre-established truth about artifacts. |
| Conformance (A) | Compares observed evidence against applicable requirements. Target: standard-relative determinism where predicates can be formalized. |
| Trust (B) | Establishes provenance, integrity and authorized acceptance of judgments; no self-approval. |
| Governance | Controls changes to standards, authority and trust material. |
| Grok Bot (planned) | Coordinates scoped verification work, context selection, evidence collection and candidate findings. It does not independently change norms, grant authority or certify its own output. |

## Evidence and decisions

The project distinguishes observable evidence, declarations and candidate knowledge. An LLM response is not promoted to verified evidence merely because it is confident or agrees with another model. Deterministic extractors and executable checks are used where applicable; missing or contradictory evidence must remain explicit. A fixed standard and verified observations are the basis for reproducible rule evaluation, not an assumption of deterministic model output.

The target architecture separates normative and descriptive knowledge and keeps project-specific requirements outside the generic engine. Trust and conformance remain separately evaluated. The verifier itself is subject to verification; formalizing human intent, establishing the trusted root of the verifier and scaling delegated governance remain open engineering problems.

## Evidence from the current research case

[Datarim DEV-0001](case-study/datarim/README.md) is a manual, standards-based evaluation of an external Grok-assisted artifact. Its published Grok report uses the case-specific PASS / FAIL / NOT_VERIFIED statuses. These labels and the aggregate verdict are governed by [STD-DEV-0001 v0.1](case-study/datarim/applicable-standards/MAW-DEV-0001-Standards.md), not by this overview. The broader reference architecture uses PASS / FAIL / UNVERIFIED as its conceptual rule-level vocabulary.

The case demonstrates role separation, not an operational deployment of the complete trust architecture. Raw test logs and the original invocation configuration are not included. No generalized accuracy or deterministic LLM behavior is claimed.

See [the integration roadmap](ROADMAP.md) for the proposed next steps.

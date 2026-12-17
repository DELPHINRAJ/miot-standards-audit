# Scoring rubric (C1–C5) and decision rules

This file restates the five-criterion rubric (Table IV of the article) and the worked scoring guideline (Supplementary Table S3). Every score in `data/standards_scores.csv` was assigned with these rules. Abbreviations follow Table II of the article.

## Scale
Each criterion is scored **High (H)**, **Medium (M)**, **Low (L)**, or **N/A**.
- **N/A** means the criterion has no referent for that specification. N/A records are left out of that criterion's denominator.
- **L†** (C3 only) means a *gap by scope*: the specification is the protocol on one side of a named MIoT boundary, or defines a boundary element such as a gateway or base station, but declares the crossing out of scope. L† counts as Low in all totals. For an L† record, C5 is judged on the dependency across that boundary.

## Ambiguity rule
When a specification spans two adjacent levels, the higher level is assigned only if the primary text supports that level's **entire** defining condition. Otherwise the next lower applicable level is used, and any material split is recorded in the specification's remaining-MIoT-gap entry.

## Criteria

| ID | Criterion | High | Medium | Low | N/A |
|---|---|---|---|---|---|
| C1 | Conformance strength | Mandatory requirements backed by a defined conformance-test, certification, type-approval, procurement, or conformity-assessment regime. | Requirements mandatory; assessment or test support incomplete. | Requirements normative but not precise or testable enough for repeatable assessment. | Conformity assessment outside the document's declared function (rare). |
| C2 | Implementation completeness | Structures, parameters, states, timing, error handling, and procedures suffice for independent interoperable implementation. | Core structures and procedures defined; some behavior, timing, exceptions, or error handling left open. | Architecture or requirements only; not enough to implement interoperably. | Instrument is regulatory, identity-oriented, or otherwise not intended to define implementation behavior. |
| C3 | MIoT boundary interworking | Named MIoT boundary fully mapped in normative text: addressing, encapsulation, data/state mapping, error behavior, security context (as applicable). | Adjacent domain and a partial or optional mapping identified; required boundary behavior incomplete. | Boundary handoff applicable or claimed, but no normative mapping; L† when the specification sits at the boundary but declares the crossing out of scope. | No role at any named MIoT boundary. |
| C4 | Security integration readiness | Defines or normatively binds scope-appropriate identity, authentication, integrity, confidentiality, replay protection, authorization, and key management. | References an external security mechanism, but the binding is incomplete or not adapted to the MIoT boundary. | Security applicable, but no usable native or external binding. | Nothing exchanged that needs securing, or security sits in a mandatory companion specification scored separately. |
| C5 | Cross-body lifecycle coordination | Shared registry, joint working group, synchronized versioning, dependency management, or coordinated change control in formal form. | Documented liaison or normative cross-reference; shared lifecycle control incomplete. | Relevant cross-body dependency with no documented coordination. | Declared scope creates no cross-body dependency. |

Notes:
- For a High on C3, portability within one protocol or service domain is not enough; a normative mapping across a named MIoT boundary is required.
- Because the eligibility gate I2 (traceable governance, Table III of the article) already requires maintenance within each body, C5 assesses coordination **between** bodies.

## Representative examples (Supplementary Table S3)

| Criterion | Level | Representative audit example |
|---|---|---|
| C1 | High | IEC 61162-460: mandatory safety/security requirements with associated test provisions. |
| C1 | Medium | ISO/IEC 30140-1: normative requirements without a complete conformance or test regime. |
| C1 | Low | ISO/IEC 30143: application-profile requirements lack sufficiently testable conformance provisions. |
| C2 | High | IEC 61162-460: implementable gateway/security procedures and associated test provisions. |
| C2 | Medium | ISO/IEC 30140-3: entities and interfaces are defined, but complete message behavior remains open. |
| C2 | Low | ISO/IEC 30140-1: requirements-level specification without implementable exchange behavior. |
| C3 | High | None in the audited corpus. |
| C3 | Medium | IEC 63173-2 SECOM: ship–shore exchange is defined, but the subsea-to-SECOM mapping remains incomplete. |
| C3 | Low | STANAG 5066: maritime beyond-line-of-sight (BLOS) networking is defined, but no normative mapping to the subsea tier is provided. |
| C3 | Low (L†) | JANUS (STANAG 4748): defines the acoustic side of IWF-1 and IWF-2; the handoff to VDES or shipboard IP lies outside its declared scope. |
| C4 | High | IEC 61162-460: normative certificate-based security for shipboard networks. |
| C4 | Medium | IEC 63173-2 SECOM: secure ship–shore exchange is defined, but no acoustic-domain trust binding is provided. |
| C4 | Low | ISO/IEC 30140-4: interoperability requirements are defined without an applicable security binding. |
| C5 | High | IHO S-100: shared registries and product-allocation mechanisms support cross-body lifecycle coordination. |
| C5 | Medium | IEC 61162-1: documented dependency with the NMEA 0183 ecosystem, but no complete shared lifecycle control. |
| C5 | Low | ITU-R M.2092-2 (VDES): revised in 2026 with no documented alignment with the JANUS acoustic boundary. |

## Summary index
For each criterion, Index = (2H + M) / (2n), where n is the number of applicable (non-N/A) specifications. The index ranges from 0 to 1.

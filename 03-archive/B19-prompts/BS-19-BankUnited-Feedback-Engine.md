# BS-19 Output — Non-Functional Requirements Model (NFRM)
## BankUnited — Branch Interaction / Client Feedback Engine

**Executed per BP-19.**

---

## 1. Executive Summary

**Exactly one Non-Functional Requirement was registered, out of fifteen possible canonical categories.** This is not a shortfall — it is the accurate reflection of a source document that specifies almost nothing about performance, availability, security posture, compliance certification, usability targets, or any other operational quality expectation. The single registered NFR (data minimization) is the only category where the source states both an expectation and something objectively measurable. Fourteen categories were evaluated and explicitly excluded, each with its own stated reason — not because they're implausible for a banking system in general, but because nothing in this specific source evidences them.

---

## 2. NFR Modeling Scope

In scope: quality attributes constraining the approved BS-14 through BS-18 Functional Architecture. Out of scope: any infrastructure, technology, or implementation prescription.

---

## 3. Canonical NFR Register

| Field | NFR-001 |
|---|---|
| Name | Interaction Event Data Minimization |
| Category | Privacy / Data Quality |
| Business Objective Supported | None directly — same objective gap that has applied to every governance-related artifact since BS-05 |
| FR(s) Constrained | FR-004, FR-012, FR-013 |
| FC(s) Constrained | FC-001 |
| UC(s) Constrained | UC-001 |
| BSVC(s) Constrained | BSVC-001 |
| Business Description | Interaction event data captured for the feedback process shall contain zero instances of personally identifiable information or dollar amounts |
| Business Rationale | Explicit, unambiguous data-minimization statement in the source |
| Acceptance Criteria | Zero PII fields and zero dollar-amount fields present in any captured interaction event |
| Measurement Method | Field-level content audit of captured interaction events |
| Business Owner | **Not confirmed** — same ownership gap as every other governance-related artifact (CQ-0006/0007) |
| Priority | Critical |
| Source Evidence | Slide 5, explicit: "NO PII / NO $ amounts" |
| Evidence Strength | High |
| Customer Confirmation Required | Yes — business owner and audit cadence both need confirmation |
| Validation Status | Pass on Measurability, Verifiability, Traceability, Evidence; **Partial on Business Ownership** |
| Notes | The only NFR in this register meeting every one of BS-19's own registration criteria without qualification, except ownership |

---

## 4. NFR Classification Register

| NFR | Primary Category | Secondary Category | Classification Rationale |
|---|---|---|---|
| NFR-001 | Privacy | Data Quality | The obligation is fundamentally about data protection (Privacy); the verification method (field-level audit) is a Data Quality mechanism — both apply, neither is forced |

---

## 5. Functional Component → NFR Matrix

| FC | NFR |
|---|---|
| FC-001 | NFR-001 |
| All other Functional Components | **No NFR applies** — not because none would ever be relevant, but because none is evidenced |

---

## 6. Use Case → NFR Matrix

| UC | NFR |
|---|---|
| UC-001 | NFR-001 |
| UC-002, UC-003 | None |

---

## 7. Business Service → NFR Matrix

| BSVC | NFR |
|---|---|
| BSVC-001 | NFR-001 |
| BSVC-002 | None |

---

## 8. NFR Acceptance Criteria Register

| NFR | Criterion | Measurement Unit | Target | Verification Method |
|---|---|---|---|---|
| NFR-001 | PII/dollar-amount field count in captured events | Count | 0 | Field-level audit |

---

## 9. NFR Ownership Register

| NFR | Business Owner | Status |
|---|---|---|
| NFR-001 | **Not confirmed** | Same gap as every capability/rule/constraint ownership question since BS-03 |

---

## 10. NFR Dependency Register

**No entries.** With only one NFR registered, there is nothing for it to depend on or conflict with. Stated explicitly rather than omitted.

---

## 11. NFR Quality Assessment

| NFR | Measurable | Verifiable | Traceable | Business Value | Business Ownership | Evidence Quality | Technology Independence |
|---|---|---|---|---|---|---|---|
| NFR-001 | Pass | Pass | Pass | Pass | **Failed** | Pass | Pass |

NFR-001 is not classified for Direct Consumption due to the ownership gap — Consumable with Clarifications is the honest classification.

---

## 12. NFR Realization Register

| NFR | Realizes Through | Realization Type |
|---|---|---|
| NFR-001 | FC-001 → UC-001 → BSVC-001 | Direct |

---

## 13. Business Objective Quality Register

| Objective | Supporting NFR | Business Value Protected |
|---|---|---|
| OBJ-001–006 | **None** — NFR-001 supports data governance broadly but traces to no specific stated objective, consistent with every other governance artifact in this engagement | — |

**Zero of six business objectives have a supporting NFR.** This is consistent with, and reinforces, the objective-traceability gap BS-18 already found for the governance cluster specifically — it is not a new problem, but it is a new confirmation that quality expectations and stated business objectives have never been connected anywhere in this source.

---

## 14. Quality Attribute Coverage Register

| Quality Attribute | Coverage Status |
|---|---|
| Performance | **Missing** |
| Availability | **Missing** |
| Reliability | **Missing** |
| Security | **Missing** |
| Privacy | Complete (NFR-001) |
| Auditability | **Missing** |
| Compliance | **Missing** |
| Data Quality | Complete (NFR-001, secondary) |
| Usability | **Missing** |
| Accessibility | **Missing** |
| Scalability | **Missing** |
| Maintainability | **Missing** |
| Recoverability | **Missing** |
| Retention | **Missing** — existence of a retention obligation is confirmed (CONSTRAINT-003/BR-011), but no measurable duration exists to make it a real NFR |
| Monitoring | **Missing** |

**One of fifteen categories has genuine coverage.** No category was force-filled to make this table look more complete than the evidence supports.

---

## 15. Compliance Realization Register

| Constraint | Supporting NFR |
|---|---|
| CONSTRAINT-002 (Data Minimization) | NFR-001 |
| CONSTRAINT-001 (Consent) | **None** — no measurable enforcement target exists |
| CONSTRAINT-003 (Retention) | **None** — no measurable duration exists |

Only one of three governance constraints has a supporting, measurable NFR.

---

## 16. Business Risk Mitigation Register

| Business Risk | Mitigating NFR |
|---|---|
| Sensitive data exposure in interaction events | NFR-001 |
| Every other risk in PKH-01's register | **No NFR mitigates it** — not because these risks aren't real, but because no measurable quality expectation exists yet for any of them |

---

## 17. NFR Conflict Register

**No entries.** A single registered NFR cannot conflict with anything. This is the correct, honest result, not an incomplete one.

---

## 18. Verification Readiness Register

| NFR | Verification Method | Acceptance Criteria Complete | Business Owner Confirmed | Readiness |
|---|---|---|---|---|
| NFR-001 | Yes (field audit) | Yes | **No** | **Partial** |

---

## 19. NFR Completeness Assessment

| Dimension | Assessment |
|---|---|
| Business Objective Coverage | **Pending** — zero objectives have a supporting NFR |
| Functional Coverage | Partial — 1 of 11 Functional Components covered |
| Business Service Coverage | Partial — 1 of 2 services covered |
| Quality Attribute Coverage | **Pending** — 1 of 15 categories |
| Acceptance Criteria Completeness | Pass, for the one NFR that exists |
| Ownership Completeness | **Pending** |
| Traceability Completeness | Pass, for the one NFR that exists |

---

## 20. Clarification Register

No new clarification items — every gap surfaced here (ownership, retention duration, regulatory framework, opt-out enforcement) is already tracked in PKH-01. This stage sharpens their business-quality implications; it doesn't discover new ones.

---

## 21. Assumption Register

No new assumptions required.

---

## 22. Risk Register

| Risk | Severity |
|---|---|
| Fourteen of fifteen quality categories have zero evidenced expectation — if any of these turn out to matter to the customer (response time, uptime, accessibility), none of that is currently captured anywhere in the governed Functional Architecture | High — this is a gap in the *source material*, not in this analysis, but it will need to be closed before Solution Architecture can responsibly proceed |
| NFR-001 itself lacks confirmed ownership, meaning even the one genuinely evidenced quality expectation has no accountable party | Medium |

---

## 23. Candidate Exclusion Register

| Candidate Category | Why Plausible | Why Excluded |
|---|---|---|
| Performance (response time for survey delivery) | Common expectation for a client-facing system | No target evidenced anywhere; BS-08's CQ-0034 (immediate vs. batched) remains open |
| Availability (uptime target) | Standard for banking systems | Nothing evidenced |
| Reliability | Standard expectation | Nothing evidenced |
| Security (beyond data minimization) | This is a bank; security expectations seem obvious | No specific, measurable security expectation is stated anywhere beyond the already-captured no-authentication design choice, which is functional, not an NFR |
| Compliance (named regulatory certification) | Governance & Compliance is explicitly in scope | No framework is named (CQ-0005); registering a compliance NFR without one would mean inventing the standard it's supposed to measure against |
| Auditability (audit trail requirements) | Common for compliance-sensitive systems | Not stated anywhere in the source — registering this anyway would be exactly the "general industry assumption" BS-19's own Principle 6 prohibits |
| Usability (completion time, ease of use) | Reasonable for a client survey | No target evidenced |
| Accessibility (WCAG or similar) | Reasonable for a public-facing client tool | Not mentioned anywhere in the source |
| Scalability (branch count, volume) | Reasonable for a multi-branch rollout | No numbers evidenced anywhere in the RFP |
| Maintainability | Generic software quality concern | Not evidenced, and arguably too implementation-adjacent for this layer regardless |
| Recoverability (backup/DR) | Standard operational concern | Not evidenced |
| Retention (a specific duration) | The obligation exists (CONSTRAINT-003) | The *duration* is what would need to be measurable, and it's explicitly undefined (CQ-0008) |
| Monitoring | Standard operational concern | Not evidenced |

**Thirteen candidates excluded, each with a distinct, source-specific reason.** None was excluded with a generic "not applicable" — every one names exactly what's missing.

---

## 24. NFR Judgment Log

1. **NFR-001 was dual-classified as Privacy/Data Quality** rather than forced into one category, since both genuinely apply — consistent with the classification-flexibility already established at earlier stages.
2. **Thirteen plausible NFR candidates were evaluated and excluded rather than registered with an invented target.** This was the single most consequential discipline test of this stage — every one of these categories would look "reasonable" to include for a banking system in general, and every one was excluded anyway because this specific source doesn't evidence it. This mirrors, and extends, the exact restraint first exercised in BS-13 against the plausible-but-unevidenced complaint-handling constraint.
3. **Retention's *existence* (CONSTRAINT-003) was not treated as sufficient to register a measurable NFR** — a rule existing and a rule being measurable are different bars, and only the latter qualifies an NFR for registration under BS-19's own Principle 2.

---

## 25. Validation Report (BV-19)

| Check | Result |
|---|---|
| All 29 sections present | **Pass** |
| Every registered NFR's Acceptance Criteria is genuinely measurable | **Pass** — NFR-001's is a literal field-count audit, not a qualitative stand-in |
| Coverage Register honestly reports Missing where evidence is absent | **Pass** — 14 of 15 categories correctly marked Missing |
| Every excluded candidate has a specific, source-referenced reason | **Pass** — thirteen distinct reasons, none generic |
| No business owner assigned without evidence | **Pass** — NFR-001's ownership gap stated plainly, not filled with a plausible default |

## BV-19 Result: Clean pass, on a document that is honestly thin by necessity, not by shortfall.

---

## 26. Platform Publication Summary

| Target | Status |
|---|---|
| PCM, PKR, POM, PKV, PTM | Pending — none specified in this engagement |
| PKH | Fulfilled — no new items, existing gaps cross-referenced |

---

## 27. Observation Log

This is the first stage where the correct execution produces a near-empty primary register. Worth stating for anyone reviewing this pipeline later: a thin NFR register is not evidence of a weak analysis — for this specific source, it's evidence of a correct one. A rich-looking NFR register built from this same RFP would be the actual red flag.

---

## 28. Architecture Observation Register

If this engagement proceeds toward Solution Architecture without the fourteen missing quality categories being resolved by the customer, the solution design team will be working with essentially no operational guardrails beyond data minimization — worth flagging as a structural risk to the overall program, not just a documentation gap at this stage.

---

## 29. Appendix — NOT PART OF CONTRACTUAL SCOPE

**The one thing worth raising with the customer alongside the FC-005 question already flagged at BS-18:** performance, availability, security, and compliance expectations are entirely unstated. Between this and FC-005, there are now two genuinely foundational gaps sitting in front of Solution Architecture, not just accumulating open questions at the margins.

---

*Prepared per the BS-19 reference architecture. Becomes the governed input for BS-20 (Architecture Resolution & Decision Model).*

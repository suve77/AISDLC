# BS-13 Output — Canonical Business Constraints & Compliance Model (CBCCM)
## BankUnited — Branch Interaction / Client Feedback Engine

**Inputs used:** RFP; BS-01 V2; BS-02; BS-03 V2; BS-04 V2; BS-05; BS-06; BS-07; BS-08; BS-09; BS-10; BS-11; BS-12; PKH-01.

**The central discipline test of this document, stated up front:** it would be very easy to assume a banking-complaint-handling regulatory obligation sits behind BR-005/BR-006 (the escalation rules) — U.S. banking regulators commonly expect timely complaint handling, and this is a bank. That assumption is plausible, and it might even be true. **It is not registered here**, because nothing in this specific source evidences it — the RFP frames escalation as a service-quality choice, not a stated compliance obligation. Importing real-world banking-regulatory knowledge to fill a gap the document itself doesn't fill would be a different, subtler kind of invention than anything excluded in BS-06 through BS-12 — those stages resisted completing an *internally plausible pattern*; this one resists importing *externally true domain knowledge* that the source simply doesn't invoke.

Six of BS-07's twelve rules (BR-002, BR-003, BR-004, BR-005, BR-006, BR-009, BR-010) were evaluated and found to have no evidenced constraint distinct from their own stated purpose — they are business design choices, not externally-driven obligations. Registering a "constraint" for each of them would just restate BS-07's existing Business Purpose column under a new name, which is precisely what Golden Rule 10 ("constraints explain WHY; rules define WHAT") is meant to prevent.

---

## A. Canonical Business Constraint Register

| Constraint ID | Constraint Name | Business Meaning | Business Rationale | Constraint Source | Applies To | Evidence Source | Evidence Level | Status |
|---|---|---|---|---|---|---|---|---|
| CONSTRAINT-001 | Client Consent Must Be Honored | A client's expressed withdrawal of consent to be surveyed must be respected in all future outreach | Client consent/privacy obligation — likely rooted in a data-privacy or consent-related regulatory framework, though none is named | Implied regulatory/legal (unnamed) | BR-007 | Slide 2, 5 | Medium — the obligation's existence is clear from the explicit opt-out capability; its specific legal basis is unconfirmed | Confirmed to exist; source unnamed (cross-ref CQ-0005) |
| CONSTRAINT-002 | Sensitive Data Minimization in Interaction Events | The data exchanged between systems describing an interaction must exclude PII and dollar amounts | Data protection/minimization obligation — likely privacy or security-compliance driven, though the specific framework is unnamed | Implied regulatory/legal (unnamed) | BR-008 (primary); BR-009 (supporting — minimal client identification is consistent with this same minimization posture) | Slide 5, explicit ("NO PII / NO $ amounts") | High — the constraint's existence is very directly evidenced; its specific legal basis is unconfirmed | Confirmed to exist; source unnamed (cross-ref CQ-0005) |
| CONSTRAINT-003 | Data Retention Obligation | Client feedback data must be retained (and presumably eventually purged) per a defined policy | Record-keeping obligation — commonly regulatory in financial services generally, though no specific framework or duration is named in this source | Implied regulatory/legal (unnamed) | BR-011 | Slide 2 | Medium — the obligation's existence is implied by the named capability; duration and specific framework are both unconfirmed | Confirmed to exist; duration and source unnamed (cross-ref CQ-0005, CQ-0008) |

**BR-012 (the general Data Privacy Rule) is not registered as a fourth, separate constraint.** It reads as the umbrella policy statement that CONSTRAINT-001, 002, and 003 collectively serve, rather than evidence of an additional distinct obligation.

---

## B. Business Constraint Classification Register

| Constraint | Classification |
|---|---|
| CONSTRAINT-001 | Privacy Constraint |
| CONSTRAINT-002 | Privacy Constraint |
| CONSTRAINT-003 | Regulatory Constraint |

No Legal, Corporate Policy, Customer Policy, Operational, Contractual, or Timing constraint is evidenced anywhere in the source at a level distinct from the rules themselves.

---

## C. Constraint ↔ Rule Matrix

| Constraint | Rule(s) |
|---|---|
| CONSTRAINT-001 | BR-007 |
| CONSTRAINT-002 | BR-008 (primary), BR-009 (supporting) |
| CONSTRAINT-003 | BR-011 |

---

## D. Constraint ↔ Decision Matrix

| Constraint | Decision |
|---|---|
| CONSTRAINT-001 | DEC-006 (Opt-Out Enforcement Decision — itself unconfirmed to exist, same caveat carried forward from BS-10/11) |
| CONSTRAINT-002 | **None** — data minimization is enforced structurally by the event contract's field design, not through a runtime evaluative decision. Not every constraint requires a decision; this one is enforced by construction. |
| CONSTRAINT-003 | **None registered — and this looks like a genuine gap, not just "no decision needed."** A retention obligation logically implies some point where a record's age is evaluated against a retention period and a purge/retain choice is made. BS-10 never registered any such decision. See Section J. |

---

## E. Constraint ↔ Process Matrix

| Constraint | Process |
|---|---|
| CONSTRAINT-001 | PROC-001.2 (should apply — unconfirmed, cross-ref CQ-0027), PROC-003 |
| CONSTRAINT-002 | PROC-001.1 (where the event contract is formed) |
| CONSTRAINT-003 | Cross-cutting — governs the data lifecycle of information captured across all of PROC-001, not tied to one stage |

---

## F. Constraint ↔ Information Matrix

| Constraint | Information |
|---|---|
| CONSTRAINT-001 | INFO-006 |
| CONSTRAINT-002 | INFO-004 |
| CONSTRAINT-003 | INFO-004, INFO-008, INFO-009, INFO-010 |

---

## G. Constraint ↔ Capability Matrix

| Constraint | Capability |
|---|---|
| CONSTRAINT-001 | CAP-008a (Opt-Out Management) |
| CONSTRAINT-002 | CAP-005 (Integration Layer), CAP-008b (Data Privacy Controls) |
| CONSTRAINT-003 | CAP-008c (Record Retention Controls) |

---

## H. Compliance Obligation Register

| Obligation | Compliance Owner | Evidence Source |
|---|---|---|
| Honor client consent to stop being surveyed | Unknown | Slide 2, 5 |
| Minimize sensitive data (PII/dollar amounts) in interaction events | Unknown | Slide 5, explicit |
| Retain client feedback data per a defined policy | Unknown | Slide 2 |

All three obligations lack a confirmed compliance owner — the seventh consecutive BS-xx stage to reach this same finding. This isn't presented as a new discovery; it's the same gap (PKH-01 CQ-0006/CQ-0007) confirmed once more, now specifically at the compliance-obligation level rather than the capability or rule level.

---

## I. Constraint Dependency Register

| Constraint | Depends On / Relates To | Evidence |
|---|---|---|
| CONSTRAINT-003 (Retention) | CONSTRAINT-002 (Minimization) | The data being retained is presumably the same PII/dollar-amount-excluded data bounded by the minimization constraint — retention doesn't appear to introduce a separate, broader data footprint |

CONSTRAINT-001 and CONSTRAINT-002 are independent obligations (consent and data minimization address different concerns) with no evidenced dependency between them.

---

## J. Constraint Knowledge Gap Register

| Gap | Constraint(s) Affected | PKH Status |
|---|---|---|
| Specific regulatory/legal framework | CONSTRAINT-001, 002, 003 | Existing — CQ-0005 |
| Retention duration | CONSTRAINT-003 | Existing — CQ-0008 |
| Compliance ownership | All | Existing — CQ-0006, CQ-0007 |
| **BS-10 never registered a decision for evaluating retention expiry, despite the Data Retention Obligation implying one must exist somewhere** | CONSTRAINT-003 | **New — CQ-0047** |

---

## K. Business Specification Updates

*Only permitted sections touched.*

- **Business Constraints:** new section, A–J above.
- **Compliance Context:** notes that only 3 of BS-07's 12 rules trace to a distinct evidenced constraint — the rest are business design choices, not compliance-driven — and that a plausible banking-complaint-handling obligation behind escalation was deliberately not registered for lack of evidence in this source.
- **Open Questions:** adds CQ-0047; cross-references CQ-0005, 0006, 0007, 0008 rather than duplicating any of them.

---

## L. Appendix — NOT PART OF CONTRACTUAL SCOPE

**AI Observations**
- This document found the fourth consecutive retroactive gap in an upstream register (BS-10 never modeled a retention-expiry decision), extending the pattern from BS-10 (found a BS-09 gap), BS-11 (found a BS-08/BS-10 gap), and BS-12 (found another BS-08 gap). All four share a common shape: earlier stages modeled the parts of the system that were *emphasized* in the source and under-modeled the parts that were merely *implied* by a named capability. A single consolidated addendum pass across BS-08, BS-09, and BS-10 once CQ-0041, 0043, 0044, and 0047 are answered would likely be more efficient than patching each stage separately.
- The excluded "complaint-handling" constraint is worth flagging to you directly as a template for what real customer-workshop scrutiny should look like: it's a case where the right answer might genuinely be "yes, that obligation exists" — but that has to come from the customer confirming it, not from this analysis assuming it because it's usually true of banks.

**Candidate Future Constraints**
- If a specific regulatory framework is named (CQ-0005), it will likely introduce constraints not visible in this pass — for example, a specific notice-and-disclosure requirement tied to data collection, which nothing in the current source hints at.

**Suggested Workshop Topics**
- Confirm whether a complaint-handling or fair-treatment regulatory obligation actually underlies the escalation rules (BR-005/006), since this was evaluated and excluded here for lack of evidence, not because it's implausible.
- Confirm retention duration and whether a retention-expiry decision needs to be modeled (CQ-0047).

---

## Validation

| Validation Item | State | Rationale |
|---|---|---|
| No invented constraints | Pass | 3 registered from 12 candidate rules; 6 rules evaluated and excluded as design choices, not obligations; one specific real-world-plausible constraint (complaint-handling) explicitly considered and excluded for lack of source evidence |
| No duplicated business rules | Pass | BR-007/008/011 are referenced by ID; their rule statements are not restated |
| No compliance controls | Pass | Obligations are stated as existing; no implementation, control, or enforcement mechanism is prescribed |
| No audit procedures | Pass | None introduced |
| No implementation logic | Pass | No technical detail introduced |
| Constraints traced to rationale | Pass | Section A's Business Rationale column populated for all 3 |
| Rules reused from BS-07 | Pass | Section C references BR-xxx without redefinition |
| Decisions reused from BS-10 | Pass, with a flagged gap | Section D references DEC-006; CONSTRAINT-003 correctly identifies a missing decision rather than inventing one |
| Knowledge gaps published to PKH | Pass | One new item (CQ-0047); all others correctly cross-referenced |

---

*Prepared per Clarium AISDLC BS-13 methodology. Becomes the authoritative source for Functional Specifications, Non-Functional Specifications, Security Specifications, Privacy Specifications, Compliance Specifications, Audit Specifications, Acceptance Criteria, and Test Strategy.*

---

## Closing note — Phase 3 complete

This is the eighth and final stage of Phase 3 (BS-06 through BS-13). Across these eight documents: 8 business processes/sub-processes, 12 business rules, 10 business events, 13 business information objects, 6 business decisions, 4 business exceptions, 3 lifecycle-bearing objects, and 3 business constraints were registered — alongside roughly 20 new PKH knowledge gaps and at least four instances of one BS-xx stage finding a genuine modeling gap in an earlier one (BS-09→BS-10, BS-08+BS-10→BS-11, BS-08→BS-12, BS-10→BS-13). The recurring shape across all of it: this source document consistently says more about its exceptional/negative paths (escalation, opt-out, non-qualification) than its routine ones, and every layer of this model inherited that same asymmetry until a later stage's specific needs made it visible.

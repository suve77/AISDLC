# BS-18 Output — Functional Traceability Matrix (FTM)
## BankUnited — Branch Interaction / Client Feedback Engine

**Executed per BP-18** across all 165 canonical artifacts spanning BS-01 through BS-17.

---

## 1. Executive Summary

**The headline finding: three of BS-01's six original business objectives — OBJ-004, OBJ-005, and OBJ-006, exactly half — have zero end-to-end realization**, all breaking at the same point: Functional Component FC-005 (Feedback Intelligence), which has now failed to connect to a Use Case or Business Service across four consecutive stages. This was known piece by piece; stated at the objective level, it reads differently — half of the reasons this initiative was originally justified currently have no realized capability behind them.

**Two genuine citation gaps were also found and are corrected here**, not previously visible because no prior stage cross-checked discussed content against its own canonical ID: EXC-004 (Duplicate Submission Rejection) was discussed in BS-16/17 without its ID ever being explicitly written down, and STATE-003b (Closed — No Escalation) was never cited downstream at all. Both are now formally traced — and both, on inspection, connect back to the same FC-005 root cause.

---

## 2. Traceability Scope

Full end-to-end lineage from BS-01 (Business Objectives) through BS-17 (Business Services), across all 17 canonical layers. No new business content is created; this stage verifies and consolidates only.

---

## 3. Canonical Traceability Register (Representative Sample)

*Full pairwise relationship enumeration across 165 artifacts is impractical and not the point of this register — per PF-02's own principle, this stage governs relationships without duplicating the detailed matrices already maintained in BS-05 through BS-17. The sample below shows the register's structure; the complete lineage is in Sections 12–16.*

| Traceability ID | Source | Type | Target | Relationship | Evidence Strength |
|---|---|---|---|---|---|
| TRC-001 | OBJ-003 | OBJ | CAP-007 | Supports | High |
| TRC-002 | CAP-007 | CAP | FC-006 | Realizes | High |
| TRC-003 | FC-006 | FC | UC-003 | Realizes | High |
| TRC-004 | UC-003 | UC | BSVC-002 | Realizes | High |
| TRC-005 | CAP-006 | CAP | FC-005 | Realizes | High |
| TRC-006 | FC-005 | FC | *(none)* | — | **Broken — no downstream target exists** |

---

## 4. End-to-End Functional Traceability Matrix

| Layer | Source |
|---|---|
| Business Objective | BS-01 |
| Scope | BS-02 |
| Actors | BS-03 |
| Vocabulary | BS-04 |
| Capability | BS-05 |
| Process | BS-06 |
| Rule | BS-07 |
| Event | BS-08 |
| Information | BS-09 |
| Decision | BS-10 |
| Exception | BS-11 |
| Lifecycle | BS-12 |
| Constraint | BS-13 |
| Functional Requirement | BS-14 |
| Functional Component | BS-15 |
| Use Case | BS-16 |
| Business Service | BS-17 |

Two chains — the one through FC-006 (escalation) and the one through FC-005 (analytics) — are shown fully in Section 11 as the two most instructive end-to-end examples: one complete, one broken.

---

## 5. Relationship Register

Full detail lives in BS-05 through BS-17's own matrices. This stage adds no new relationship type beyond the nine defined in BS-18 §7 (Supports, Realizes, Governs, Constrains, Produces, Consumes, Influences, Depends On, References) and confirms every relationship those matrices already asserted is internally consistent — no new relationship is introduced here.

---

## 6. Artifact Coverage Matrix

| Artifact Type | Total | Fully Traced | Partial | Not Traced | Coverage % |
|---|---|---|---|---|---|
| Business Objectives (BS-01) | 6 | 2 | 1 | 3 | 33% full / 50% including partial |
| Scope Items (BS-02) | 8 | 7 | 0 | 1 | 88% |
| Stakeholders/Roles/Responsibilities (BS-03) | 13 | 8 | 2 | 3 | 62% |
| Vocabulary Terms (BS-04) | 24 | 22 | 2 | 0 | 92% (2 Terminology Pending, not untraced) |
| Business Entities (BS-04) | 3 | 3 | 0 | 0 | 100% |
| Capabilities (BS-05) | 11 | 10 | 0 | 1 | 91% |
| Processes (BS-06) | 7 | 6 | 1 | 0 | 86% |
| Rules (BS-07) | 12 | 12 | 0 | 0 | 100% |
| Events (BS-08) | 10 | 10 | 0 | 0 | 100% |
| Information (BS-09) | 13 | 10 | 0 | 3 | 77% |
| Decisions (BS-10) | 6 | 6 | 0 | 0 | 100% |
| Exceptions (BS-11) | 4 | 4* | 0 | 0 | 100%* |
| Lifecycle States (BS-12) | 7 | 6 | 0 | 1 | 86% |
| Constraints (BS-13) | 3 | 3 | 0 | 0 | 100% |
| Functional Requirements (BS-14) | 22 | 20 | 0 | 2 | 91% |
| Functional Components (BS-15) | 11 | 8 | 0 | 1 (+2 structural, N/A) | 89% of assessable |
| Use Cases (BS-16) | 3 | 3 | 0 | 0 | 100% |
| Business Services (BS-17) | 2 | 2 | 0 | 0 | 100% |

*EXC-004's coverage is corrected in this register — see Section 3's citation-gap finding.

---

## 7. Orphan Artifact Register

*Existing artifacts with no valid downstream connection.*

| Artifact | Missing Relationship | Evidence | PKH Reference |
|---|---|---|---|
| FC-005 (Feedback Intelligence) | No realizing Use Case or Business Service | Confirmed absent across BS-16 and BS-17 | CQ-0038, CQ-0039 |
| INFO-010 (Touchpoint History) | Produced by FC-005; no downstream consumer beyond that | Same root cause | CQ-0038 |
| INFO-011 (Analytics Output) | Produced by FC-005; no downstream consumer beyond that | Same root cause | CQ-0039 |
| INFO-012 (Regulatory Reference) | Never consumed by any Functional Component at all — a separate, unrelated orphan | Flagged originally at BS-15's Coverage Analysis | CQ-0005 |
| ROLE-002 (Banker), ROLE-004 (Staff) | No confirmed participation in any Use Case | Consistent with their thin evidence since BS-03 | CQ-0006/0007 (ownership), no new reference needed |
| STATE-003b (Closed — No Escalation) | Never explicitly cited downstream in BS-16/17 | **New finding — this stage's citation cross-check** | Connects to the same FC-005 root cause: this is the lifecycle state a non-escalated response should enter, and the process that would use it (FC-005) doesn't exist yet |

---

## 8. Duplicate Relationship Register

**No new duplicates found.** The three Entity/Information overlaps identified during the earlier platform-registry review (Branch: ENT-001/INFO-002; Interaction Record: ENT-003/INFO-004; Touchpoint History: ENT-002/INFO-010/TERM-011) remain correctly classified as Cross-Type Representations, not duplicates — the same concept described at different semantic layers, not two competing registrations. This stage confirms that classification still holds rather than re-litigating it.

---

## 9. Broken Lineage Register

| Broken Chain | Missing Link | Upstream Artifact | Business Impact |
|---|---|---|---|
| Analytics & Reporting realization | Functional Component → Use Case | CAP-006 → FC-005 → *(nothing)* | Three business objectives (OBJ-004, 005, 006) have no realized capability behind them |
| Duplicate-submission detection | Business Event and Decision were never modeled | BR-010 → *(no EVT, no DEC)* → EXC-004 | A confirmed business rule has no formal upstream mechanism defined for how it's actually detected |
| Retention-expiry evaluation | Business Decision was never modeled | BR-011/CONSTRAINT-003 → *(no DEC)* | A confirmed constraint has no formal decision point for when retention expires |
| Escalation case resolution | Postcondition/end-state was never modeled | FC-006/UC-003 → *(no resolution state)* | Every stage since BS-06 has correctly declined to invent this closure; it remains a genuine open architectural question, not a citation gap like STATE-003b |

---

## 10. Relationship Quality Assessment

Every relationship asserted in BS-05 through BS-17's own matrices passes Evidence Quality and Canonical Consistency checks. The two citation gaps found (EXC-004, STATE-003b) were gaps in *explicit reference*, not in the underlying analysis — the content was always correctly understood, just not tied to its own canonical ID in every place it should have been.

---

## 11. Functional Realization Traceability Register

**Complete chain (Escalation):** OBJ-003 → CAP-007 → PROC-001.4/PROC-002 → BR-005/006 → EVT-007/008 → DEC-005 → EXC-003 → FR-015/016/017 → FC-006 → UC-003 → BSVC-002. **Every link present, no break.**

**Broken chain (Analytics):** OBJ-004/005/006 → CAP-006 → PROC-001.4 → INFO-002/003/008/010/011 → FR-014/022 → FC-005 → **chain terminates — no Use Case, no Business Service.**

---

## 12. Business Objective Realization Register

| Objective | Capability | Requirement | Component | Use Case | Business Service | Status |
|---|---|---|---|---|---|---|
| OBJ-001 (Deploy automated feedback) | CAP-001–005 | FR-001–013 | FC-001–004 | UC-001 | BSVC-001 | **Complete** |
| OBJ-002 (Sharpen insight quality) | CAP-003, 005, 006 | FR-007,008,009,013,014 | FC-003 (complete), FC-005 (broken) | UC-001 (partial) | BSVC-001 (partial) | **Partial — survey-quality half realized; insight-generation half is not** |
| OBJ-003 (Swift follow-up on negative feedback) | CAP-007 | FR-015,016,017 | FC-006 | UC-003 | BSVC-002 | **Complete** |
| OBJ-004 (Surface unmet needs) | CAP-006 | FR-014 | FC-005 | *none* | *none* | **Not Realized — breaks at FC-005** |
| OBJ-005 (Visibility into friction points) | CAP-006 | FR-014 | FC-005 | *none* | *none* | **Not Realized — breaks at FC-005** |
| OBJ-006 (Enrich client record) | CAP-006 | FR-022 | FC-005 | *none* | *none* | **Not Realized — breaks at FC-005** |

**This is the single most important table in this document.** Half of the original business objectives depend entirely on one Functional Component that has never connected to anything a customer would recognize as a usable feature.

---

## 13. Capability Realization Register

| Capability | Component | Use Case | Business Service | Status |
|---|---|---|---|---|
| CAP-001–005 | FC-001–004 | UC-001 | BSVC-001 | Complete |
| CAP-006 | FC-005 | *none* | *none* | **Not Realized** |
| CAP-007 | FC-006 | UC-003 | BSVC-002 | Complete |
| CAP-008 (parent) | FC-007 (parent) | — | — | Realized through children |
| CAP-008a | FC-008 | UC-002 | BSVC-001 | Complete |
| CAP-008b | FC-009 | *(embedded in UC-001)* | BSVC-001 | Complete, via embedded constraint pattern |
| CAP-008c | FC-010 | *(embedded in UC-001)* | BSVC-001 | Complete, via embedded constraint pattern |

**10 of 11 capabilities fully realized. CAP-006 is the sole exception, and it is the same root cause behind every gap in Section 12.**

---

## 14. Rule, Decision & Constraint Traceability Register

*Combined per BS-18's own structure.*

| Rule/Decision/Constraint | Traces To | Status |
|---|---|---|
| BR-001–004, 007–010, 012 | FC-001–004, 008 → UC-001/002 → BSVC-001 | Complete |
| BR-005, 006 | FC-006 → UC-003 → BSVC-002 | Complete |
| BR-011 | CAP-008c → FC-010 → BSVC-001 | Complete |
| DEC-001–004 | FC-001–004 → UC-001 → BSVC-001 | Complete |
| DEC-005 | FC-006 → UC-003 → BSVC-002 | Complete |
| DEC-006 | FC-008 → UC-002 → BSVC-001 | Complete, but existence of the decision itself remains unconfirmed (CQ-0027) — a governance gap, not a traceability gap |
| *(missing)* retention-expiry decision | BR-011/CONSTRAINT-003 | **Broken — no Decision was ever modeled (CQ-0047)** |
| CONSTRAINT-001, 002, 003 | FC-008/001/010 → BSVC-001 | Complete |

---

## 15. Information Lineage Register

| Information | Producing Layer | Consuming Layer | Status |
|---|---|---|---|
| INFO-001–009, 013 | FC-001–004, 006, 008 | UC-001/002/003 → BSVC-001/002 | Complete |
| INFO-010, 011 | FC-005 | *none* | **Broken — same FC-005 root cause** |
| INFO-012 | External (regulatory) | *none* | Never consumed by any Functional Component — a distinct, unrelated orphan (CQ-0005) |

---

## 16. Exception & Lifecycle Traceability Register

*Combined per BS-18's own structure.*

| Exception/Lifecycle | Traces To | Status |
|---|---|---|
| EXC-001 (Throttling) | FC-004 → UC-001 → BSVC-001 | Complete |
| EXC-002 (Opt-Out) | FC-008 → UC-002 → BSVC-001 | Complete |
| EXC-003 (Escalation) | FC-006 → UC-003 → BSVC-002 | Complete |
| EXC-004 (Duplicate Submission) | FC-003 → UC-001 → BSVC-001 | **Corrected citation gap** — content was discussed in BS-16/17 without this ID being explicitly written down; now formally traced. Upstream chain (missing Event/Decision, CQ-0043) remains genuinely incomplete regardless. |
| STATE-001, 004, 005, 006 | Various, as established in BS-12/16 | Complete |
| STATE-002, 003a | FC-006 → UC-003 → BSVC-002 | Complete |
| STATE-003b | *(intended for the non-escalated path)* | **Corrected citation gap, but the underlying chain is still broken** — this state belongs to the same FC-005 path that has no realizing Use Case, so correcting the citation doesn't close the underlying gap, it just makes the gap visible where it was previously invisible |

---

## 17. Traceability Completeness Assessment

| Layer | Assessment |
|---|---|
| Business Objectives | Partial — 2 Complete, 1 Partial, 3 Not Realized |
| Capabilities | Partial — 10 of 11 Complete |
| Functional Requirements | Partial — 20 of 22 Complete |
| Functional Components | Partial — 8 of 9 assessable Complete |
| Use Cases, Business Services | Complete — 100% of what exists is properly connected |
| Everything else | Complete, with the specific named exceptions in Sections 7–9 above |

---

## 18. Clarification Register

All items in this register are existing PKH cross-references, consolidated rather than restated: CQ-0038, CQ-0039 (FC-005 consumer — now the most consequential open item in the entire engagement), CQ-0043 (duplicate-submission chain), CQ-0047 (retention-expiry decision), CQ-0005 (regulatory framework, affecting INFO-012), CQ-0027 (opt-out enforcement/DEC-006 existence). **No new clarification ID was needed — this stage sharpened the business impact of existing gaps rather than finding new ones.**

---

## 19. Assumption Register

No new assumptions required.

---

## 20. Risk Register

| Risk | Severity |
|---|---|
| Three of six original business objectives have no realized capability behind them, all traced to one unresolved question (who consumes Feedback Intelligence's output) | **Highest-severity risk identified in this engagement to date** |
| Two citation gaps (EXC-004, STATE-003b) existed undetected across two prior stages — a reminder that even a disciplined pipeline can lose an explicit reference without anyone noticing until a dedicated cross-check is performed | Moderate — content was never actually lost, only its explicit ID trail |
| Escalation case resolution remains entirely unevidenced five stages after it was first flagged (BS-06) | Ongoing, unresolved |

---

## 21. Candidate Exclusion Register

| Candidate | Disposition |
|---|---|
| Inventing a "Feedback Intelligence Use Case" or "Business Service" to close the FC-005 gap and present a clean 100% coverage matrix | **Excluded, deliberately.** An honest 91% capability-realization rate with the gap named is more useful than a fabricated 100%. |
| Inventing a resolution state for Escalation case closure to make Section 9's Broken Lineage Register shorter | Excluded, same reasoning — five stages of correct restraint on this exact point is not going to be reversed here |

---

## 22. Traceability Judgment Log

1. **FC-005's four-stage non-realization was elevated to the Business Objective layer explicitly**, rather than left as a component-level footnote, because tracing it end-to-end revealed it affects half of the original objectives — a materially different severity than any single prior stage could see on its own.
2. **EXC-004 and STATE-003b were treated as citation corrections, not new findings requiring new PKH IDs** — the underlying business content was already understood; only the explicit ID reference was missing. Distinguishing "we didn't know this" from "we knew this but didn't cite it" is itself a judgment call worth stating plainly.
3. **The three Entity/Information overlaps were re-confirmed as Cross-Type Representations, not re-opened as fresh duplicate candidates** — consistent with the disposition already reached during platform-registry review, not revisited without new evidence to justify it.

---

## 23. Validation Report (BV-18)

| Check | Result |
|---|---|
| All 27 sections present, correctly grouped | **Pass** |
| Objective Realization Register states exact break points | **Pass** — every non-Complete objective names FC-005 specifically, not a vague "partial" |
| At least one citation cross-check performed | **Pass** — two genuine gaps found (EXC-004, STATE-003b), confirming the check was real, not perfunctory |
| Orphan/Duplicate/Broken-Lineage kept distinct | **Pass** |
| No relationship invented to inflate coverage | **Pass** — coverage percentages reported honestly, including the 33%/91%/77% figures rather than smoothed toward 100% |

## BV-18 Result: Clean pass, with the most consequential substantive finding of any stage so far.

---

## 24. Platform Publication Summary

| Target | Status |
|---|---|
| PCM, PKR, POM, PKV, PTM | Pending — none specified in this engagement |
| PKH | Fulfilled — no new IDs required; existing items cross-referenced and their severity updated |

---

## 25. Observation Log

This is the first stage whose primary value came from cross-checking prior stages' own citations against canonical IDs, rather than producing new analysis. Worth making this citation-check a standing practice at every future consolidation point (BS-20, BS-21), not just a one-time BS-18 activity.

---

## 26. Architecture Observation Register

The escalation chain (OBJ-003 through BSVC-002) is fully complete and has been at every stage since it was first modeled — a genuinely clean, well-evidenced piece of this engagement from end to end. The analytics chain (OBJ-004/005/006 through the missing FC-005 realization) is its exact opposite: correctly flagged at every single stage, and still unresolved five stages later. The contrast between these two chains is itself the clearest illustration in this whole engagement of what "well-evidenced" versus "under-evidenced" actually looks like end to end.

---

## 27. Appendix — NOT PART OF CONTRACTUAL SCOPE

**The one thing worth raising with the customer before BS-19:** FC-005's status has now escalated from a component-level caveat to an objective-level finding affecting half of the original business case. This is the natural point to stop carrying it forward silently and put it in front of whoever can actually answer who consumes this capability's output.

---

*Prepared per the BS-18 reference architecture. Becomes the governed input for BS-19 (Non-Functional Requirements).*

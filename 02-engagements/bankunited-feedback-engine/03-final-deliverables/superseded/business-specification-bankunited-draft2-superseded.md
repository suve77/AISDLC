# Business Specification

> **Assembly note:** this is the second, complete consolidation pass — the first (after BS-14) left seven sections marked Not Yet Available. BS-15 through BS-21 closed most of that gap. What remains genuinely unavailable is named explicitly below, not glossed over.

---

# Document Information

| Field | Value | Status |
|---|---|---|
| Project Name | Branch Interaction – Feedback Engine | Draft — naming conflict with "Client Feedback Engine" still unresolved (DR-0005) |
| Version | 0.1 | Draft |
| Status | Draft — **Certification Deferred per BS-21** | — |
| Author / Reviewers | Not Yet Available | Pending |

---

# 1. Executive Summary

**Purpose:** Close the gap between when a client experiences something at a branch and when the bank becomes aware of it — making sentiment measurable, actionable, and traceable at the point of interaction.

**Business Objectives:** deploy automated, event-triggered feedback (OBJ-001); sharpen insight quality (OBJ-002); enable swift follow-up on negative feedback (OBJ-003); surface unmet needs (OBJ-004); improve friction visibility (OBJ-005); enrich the client record (OBJ-006).

**Success Criteria:** still fundamentally unquantified — no response-rate target, escalation SLA, or throttling ceiling exists anywhere in the source (DR-0001-adjacent gap, reconfirmed at every subsequent stage through BS-19).

---

# 2. Scope

**In Scope:** eight capabilities (CAP-001–008, with three governance sub-capabilities), realized through eleven Functional Components, three Use Cases, and two Business Services (BSVC-001 Client Feedback Engagement Service, BSVC-002 Client Experience Escalation Service).

**Out of Scope:** not customer-confirmed — DR-0002 (scope boundary) remains open.

**Assumptions:** ten tracked (AS-0001–0010), zero confirmed. Notably AS-0008 (no pre-existing survey system requires migration) has *decreased* confidence following BS-05's discovery of "regular" pre-existing survey language in the source.

**Dependencies:** BS-20 formalizes seven outstanding Customer Decisions (DR-0001–0007) that gate meaningful progress — build-vs-buy, scope boundary, governance sub-capability granularity, prioritization, terminology, whether FC-005 ships at all, and whether Solution Architecture may proceed without confirmed NFR targets.

---

# 3. Business Context

Client interactions occur across three pivotal moments (teller transaction, servicing interaction, account opening) — each belonging to pre-existing branch processes this initiative reacts to, not owns. The realized architecture groups into two business-facing services: one covering the full client relationship with the feedback mechanism (capture + consent), one covering the operational escalation response.

**Stakeholders:** Branch Client (STK-001, confirmed active in two Use Cases), Branch Manager (ROLE-001, confirmed active in one), Banker and Staff (ROLE-002/004, **zero confirmed participation in any Use Case** — evidenced roles with no active interaction in the realized model).

---

# 4. Personas

Still thin by design, not oversight — BS-16 confirmed only two of BS-03's actors have any active Use Case participation.

| | Branch Client | Branch Manager |
|---|---|---|
| Confirmed Goal | Provide feedback on branch experience (via UC-001); withdraw consent (via UC-002) | Address escalated negative feedback (via UC-003) |
| Pain Points | Not stated anywhere in source | Not stated anywhere in source |

---

# 5. Feature Overview

**BSVC-001 — Client Feedback Engagement Service:** the client-facing feature covering survey delivery, response capture, and opt-out management. Realizes 9 of 11 Functional Components.

**BSVC-002 — Client Experience Escalation Service:** the operational feature ensuring negative feedback reaches the Branch Manager.

**Not realized by any feature: FC-005 (Feedback Intelligence) — Analytics & Reporting and Touchpoint History.** No Use Case, no Business Service, across four consecutive architecture stages. This is the single most significant gap in this specification.

---

# 6. Business Rules

Twelve canonical rules (BS-07), unchanged since original derivation — full register in BS-07, cross-referenced through every subsequent stage without redefinition.

---

# 7. Functional Requirements

Twenty-two requirements (BS-14), now each traceable through to a realizing Use Case and Business Service. Twenty realize cleanly; two (FR-014, FR-022) terminate at the unrealized FC-005.

---

# 8. User Flows

**Now available**, from BS-16's Flow Registers.

**UC-001 (Client Responds to Feedback Survey) — Normal Flow:** client interaction occurs → context captured (PII/dollar amounts excluded) → frequency checked → channel determined → content selected → survey delivered → client responds, unauthenticated, once only.
**Alternate Flow:** frequency limit reached → contact suppressed this cycle.
**Exception Flow:** duplicate submission attempted → rejected.

**UC-002 (Client Opts Out) — Normal Flow:** client initiates opt-out (mechanism unconfirmed) → status recorded.

**UC-003 (Branch Manager Reviews Escalated Feedback) — Normal Flow:** alert received → case reviewed → *(flow terminates here — no evidenced next step, BS-06's oldest unresolved gap)*.

---

# 9. Use Cases

**Now fully available**, from BS-16.

| UC ID | Goal | Primary Actor | Trigger | Evidence |
|---|---|---|---|---|
| UC-001 | Capture client feedback | STK-001 | Pivotal client moment | High core / Medium sub-steps |
| UC-002 | Withdraw consent | STK-001 | Not evidenced | Low |
| UC-003 | Address negative feedback | ROLE-001 | Escalation alert | Medium |

Full preconditions, postconditions, and realization detail in BS-16.

---

# 10. Screen Specifications

**Not Yet Available.** No Solution Architecture or UI phase exists yet in this methodology.

---

# 11. Validation Rules

**Partial.** BS-16's Rule Realization Register identifies BR-001 (frequency), BR-010 (single submission) as Validation-type rules; no dedicated validation-rule specification (field-level, format-level) exists beyond this.

---

# 12. Reports

**Not Available — and now definitively so.** The Analytics & Reporting capability (CAP-006/FC-005) has no realized Business Service. This isn't a documentation gap; it's confirmed across BS-15 (Medium cohesion), BS-16 (no Use Case), BS-17 (no service), and BS-18 (three of six original business objectives trace entirely through this one unrealized capability).

---

# 13. Notifications

**Now available.** BSVC-002 realizes the escalation alert to the Branch Manager (EVT-008). No other notification type is evidenced anywhere in the source.

---

# 14. Security Requirements

**Thin, and now precisely so.** BS-19 found the Security NFR category entirely Missing. The only evidenced access-control fact is BR-009: clients are never authenticated, identified only by a hash to prevent duplicate submission.

---

# 15. Non-Functional Requirements

**Now available — one requirement, out of fifteen possible categories (BS-19).**

| NFR | Category | Requirement | Evidence |
|---|---|---|---|
| NFR-001 | Privacy / Data Quality | Zero PII or dollar-amount fields in captured interaction events | High, explicit |

Fourteen categories (Performance, Availability, Reliability, Security, Compliance, Auditability, Usability, Accessibility, Scalability, Maintainability, Recoverability, Retention duration, Monitoring) are explicitly evaluated and found unevidenced — not omitted, evaluated and excluded (BS-19 §Candidate Exclusion Register).

---

# 16. Integrations

**Conceptual only.** Integration Layer (CAP-005) captures interaction context from core/branch systems; no protocol or technology is specified, by design.

---

# 17. Data Requirements

Thirteen information objects (BS-09), enriched with BS-17's exchange patterns. **Known, unresolved overlap:** Branch, Interaction Record, and Touchpoint History are each independently described by both the Entity Register (BS-04) and Information Register (BS-09) without cross-reference — classified as Cross-Type Representation during platform review, not a true duplicate, but never formally reconciled in the source documents themselves.

---

# 18. Acceptance Criteria

**Partial.** BS-16's Postconditions Register is the closest available proxy — e.g., UC-001's postcondition ("interaction record and response exist; touchpoint history updated if FC-005 is ever realized; escalation triggered if negative") is acceptance-criteria-shaped but not formal Given/When/Then. **UC-003 has no evidenced postcondition at all** — there is currently no way to state what a "successfully completed" escalation review looks like.

---

# 19. Risks

Twenty-three deduplicated risks (BS-20), headlined by:
- **RK-0021 (Critical):** CAP-006 unrealized across six stages; three of six original objectives have no realized capability.
- **RK-0022 (Critical):** fourteen of fifteen NFR categories unevidenced.
- RK-0023–0026: consent-capability thinness, methodology citation gaps (self-corrected), persistent sequencing dependencies, six-stage-unresolved escalation closure.

Full register in BS-20.

---

# 20. Open Issues

**Fifty clarification items, zero resolved.** Seven Customer Decisions now formally tracked (BS-20):

| ID | Decision |
|---|---|
| DR-0001 | Build vs. buy |
| DR-0002 | Scope boundary |
| DR-0003 | Governance sub-capability granularity |
| DR-0004 | Prioritization |
| DR-0005 | Client vs. Customer terminology |
| DR-0006 | **Should FC-005 ship this release at all?** |
| DR-0007 | **Proceed with assumed operational targets, or confirm first?** |

---

# 21. Traceability Matrix

**Now fully available**, from BS-18 — the largest single gap closed since the first consolidation pass.

| Business Objective | Capability | Requirement | Use Case | Business Service | Status |
|---|---|---|---|---|---|
| OBJ-001 | CAP-001–005 | FR-001–013 | UC-001 | BSVC-001 | **Complete** |
| OBJ-002 | CAP-003,005,006 | FR-007,008,009,013,014 | UC-001 (partial) | BSVC-001 (partial) | **Partial** |
| OBJ-003 | CAP-007 | FR-015,016,017 | UC-003 | BSVC-002 | **Complete** |
| OBJ-004 | CAP-006 | FR-014 | *none* | *none* | **Not Realized** |
| OBJ-005 | CAP-006 | FR-014 | *none* | *none* | **Not Realized** |
| OBJ-006 | CAP-006 | FR-022 | *none* | *none* | **Not Realized** |

Full end-to-end lineage across all seventeen canonical layers is in BS-18.

---

# 22. Appendices

**Glossary:** 24 canonical terms (BS-04), two still Terminology Pending (Client/Customer; Low Score/Negative Feedback).

**Related Documents:** BS-01 through BS-21, PKH-01, PKH-02, PF-02 (five review passes), all execution packages (Reference Architecture + Fully Compliant Result pairs for BS-14 through BS-21).

**Certification status:** this specification's Functional Architecture layer carries **Certification Deferred** (BS-21) pending resolution of the seven Customer Decisions above.

---

*Assembled from BS-01 through BS-21, PKH-01, and PKH-02. Nine sections fully available at the first pass; now sixteen of twenty-two are substantively complete. Screen Specifications remain the one section with no path to completion within this methodology's current scope — that requires a Solution Architecture phase that doesn't yet exist.*

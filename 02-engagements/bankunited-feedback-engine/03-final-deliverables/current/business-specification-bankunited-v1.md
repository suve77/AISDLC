# Business Specification v1

> **Assembled per BSA-01, validated by BV-BSA-01.** This corrects three condensation violations and one counting inconsistency found in the prior pass. Sections 6, 7, and 17 now carry their full canonical registers rather than summary sentences; Section 15's category count is corrected from an inconsistency traced back to BS-19 itself.

---

# Document Information

| Field | Value | Status |
|---|---|---|
| Project Name | Branch Interaction – Feedback Engine | Draft — naming conflict with "Client Feedback Engine" unresolved (DR-0005) |
| Version | 1.0 | Assembled |
| Status | **Certification Deferred**, per BS-21 | Carried exactly, not reassessed |
| Author / Reviewers | Not Yet Available | Pending |

---

# 1. Executive Summary

**Purpose:** Close the gap between when a client experiences something at a branch and when the bank becomes aware of it.

**Business Objectives:** deploy automated, event-triggered feedback (OBJ-001); sharpen insight quality (OBJ-002); enable swift follow-up on negative feedback (OBJ-003); surface unmet needs (OBJ-004); improve friction visibility (OBJ-005); enrich the client record (OBJ-006).

**Success Criteria:** fundamentally unquantified — no response-rate target, escalation SLA, or throttling ceiling exists anywhere in the source.

---

# 2. Scope

**In Scope:** eight capabilities realized through eleven Functional Components, three Use Cases, two Business Services.
**Out of Scope:** not customer-confirmed (DR-0002 open).
**Assumptions:** ten tracked (AS-0001–0010), zero confirmed.
**Dependencies:** seven Customer Decisions (DR-0001–0007, BS-20).

---

# 3. Business Context

Three pivotal client moments (teller transaction, servicing interaction, account opening) belong to pre-existing branch processes this initiative reacts to, not owns. The realized architecture groups into two business-facing services: client feedback engagement and escalation response.

---

# 4. Personas

| | Branch Client (STK-001) | Branch Manager (ROLE-001) |
|---|---|---|
| Confirmed Goal | Provide feedback (UC-001); withdraw consent (UC-002) | Address escalated feedback (UC-003) |

Banker and Staff (ROLE-002/004) have zero confirmed Use Case participation.

---

# 5. Feature Overview

- **BSVC-001 — Client Feedback Engagement Service:** survey delivery, response capture, opt-out management. Realizes 9 of 11 Functional Components.
- **BSVC-002 — Client Experience Escalation Service:** ensures negative feedback reaches the Branch Manager.
- **Not realized by any feature:** FC-005 (Feedback Intelligence) — no Use Case, no Business Service, across four consecutive architecture stages.

---

# 6. Business Rules

*Full canonical register — BS-07. Corrected from the prior pass's one-sentence summary.*

| Rule ID | Statement | Classification | Status |
|---|---|---|---|
| BR-001 | A client who has reached the permitted survey frequency shall not receive further outreach | Validation / Routing | Threshold undefined (CQ-0011) |
| BR-002 | A recognized pivotal moment (teller transaction, servicing interaction, account opening) shall trigger the feedback process | Routing / Trigger | Confirmed |
| BR-003 | Survey outreach shall be delivered through the client's determined preferred channel | Routing | Confirmed |
| BR-004 | Survey content shall be selected according to interaction type and relevant role | Configuration | Role basis undefined (CQ-0014) |
| BR-005 | Feedback below a defined threshold shall be classified as negative | Decision | Threshold undefined (CQ-0012) |
| BR-006 | Escalated feedback shall be routed to the Branch Manager of the relevant branch | Routing | Confirmed |
| BR-007 | A client who has opted out shall be excluded from future outreach | Compliance / Privacy | Enforcement point unconfirmed (CQ-0027) |
| BR-008 | Interaction event data shall exclude PII and dollar amounts | Compliance / Privacy | Confirmed, explicit |
| BR-009 | Clients shall be able to respond without authentication | Configuration / Validation | Confirmed |
| BR-010 | No more than one response shall be accepted per survey instance | Validation | Confirmed, upstream detection mechanism undefined (CQ-0043) |
| BR-011 | Feedback data shall be retained per a defined policy | Retention | Duration undefined (CQ-0008) |
| BR-012 | Client data shall be protected per applicable privacy requirements | Compliance / Privacy | Governing framework unnamed (CQ-0005) |

---

# 7. Functional Requirements

*Full canonical register — BS-14. Corrected from the prior pass's two-sentence summary.*

| FR ID | Name | Classification | MoSCoW | Evidence |
|---|---|---|---|---|
| FR-001 | Teller Transaction Recognition | Data Capture | Must Have | High |
| FR-002 | Account Opening Recognition | Data Capture | Must Have | High |
| FR-003 | Servicing Interaction Recognition | Data Capture | Should Have | Medium |
| FR-004 | Interaction Context Capture | Data Capture | Must Have | High |
| FR-005 | Channel Preference Determination | Business Rule Enforcement | Must Have | High |
| FR-006 | Preferred-Channel Delivery | External Interaction | Must Have | High |
| FR-007 | Role-Specific Content Selection | Configuration | Should Have | Medium |
| FR-008 | Unauthenticated Response | Access/Authorization | Must Have | High |
| FR-009 | Duplicate Submission Prevention | Data Validation | Must Have | Medium |
| FR-010 | Frequency Limit Determination | Business Rule Enforcement | Must Have | Medium |
| FR-011 | Frequency-Based Suppression | Business Rule Enforcement | Must Have | Medium |
| FR-012 | Sensitive Data Exclusion | Business Rule Enforcement | Must Have | High |
| FR-013 | Interaction Context Integration | External Interaction | Should Have | High |
| FR-014 | Segmented Feedback Insight | Reporting / Analytics | Could Have | High existence / unrealized downstream |
| FR-015 | Negative Feedback Detection | Decision Support | Must Have | Medium |
| FR-016 | Escalation Alert Generation | Alerting | Must Have | High |
| FR-017 | Escalation Routing | Routing | Must Have | High |
| FR-018 | Opt-Out Capability | Consent Management | Must Have (compliance basis) | Low |
| FR-019 | Opt-Out Enforcement | Consent Management | Must Have (compliance basis) | Low |
| FR-020 | Data Privacy Protection | Audit Support | Must Have (compliance basis) | Low |
| FR-021 | Retention Policy Enforcement | Lifecycle Management | Must Have (compliance basis) | Low |
| FR-022 | Touchpoint History Recording | Data Capture | Could Have | Low |

**20 of 22 realize cleanly through to a Business Service. FR-014 and FR-022 terminate at the unrealized FC-005.**

---

# 8. User Flows

**UC-001 Normal Flow:** interaction occurs → context captured (PII/dollar amounts excluded) → frequency checked → channel determined → content selected → survey delivered → client responds, unauthenticated, once only.
**Alternate:** frequency limit reached → contact suppressed.
**Exception:** duplicate submission → rejected.

**UC-002 Normal Flow:** client initiates opt-out (mechanism unconfirmed) → status recorded.

**UC-003 Normal Flow:** alert received → case reviewed → *(no evidenced next step)*.

---

# 9. Use Cases

| UC ID | Goal | Primary Actor | Trigger | Evidence |
|---|---|---|---|---|
| UC-001 | Capture client feedback | STK-001 | Pivotal client moment | High core / Medium sub-steps |
| UC-002 | Withdraw consent | STK-001 | Not evidenced | Low |
| UC-003 | Address negative feedback | ROLE-001 | Escalation alert | Medium |

---

# 10. Screen Specifications

**Not Yet Available.** No Solution Architecture or UI phase exists in this methodology.

---

# 11. Validation Rules

**Partial.** BR-001 (frequency) and BR-010 (single submission) are the only rules explicitly tagged Validation-type; no dedicated field/format-level validation specification exists beyond this.

---

# 12. Reports

**Not Available.** CAP-006/FC-005 (Analytics & Reporting) has no realized Business Service — confirmed across BS-15 (Medium cohesion), BS-16 (no Use Case), BS-17 (no service), BS-18 (three of six business objectives trace entirely through this one gap).

---

# 13. Notifications

**Available.** BSVC-002 realizes the escalation alert to the Branch Manager (EVT-008). No other notification type is evidenced.

---

# 14. Security Requirements

**Thin.** BS-19 found the Security NFR category entirely Missing. The only evidenced access-control fact: BR-009 — clients are never authenticated, identified only by a hash to prevent duplicate submission.

---

# 15. Non-Functional Requirements

*Corrected count — see note below.*

| NFR | Category | Requirement | Evidence |
|---|---|---|---|
| NFR-001 | Privacy / Data Quality | Zero PII or dollar-amount fields in captured interaction events | High, explicit |

**Thirteen of fifteen NFR categories lack coverage:** Performance, Availability, Reliability, Security, Compliance, Auditability, Usability, Accessibility, Scalability, Maintainability, Recoverability, Retention duration, Monitoring. Two categories (Privacy, Data Quality) are addressed by NFR-001's dual-classification.

*Correction note: the prior assembly pass, following BS-19's own executive-summary framing, stated "fourteen" categories missing while listing only thirteen names. BS-19's own Quality Attribute Coverage Register actually marks both Privacy and Data Quality "Complete" — two categories covered, not one — making thirteen the number consistent with the underlying data. This traces back to an inconsistency in BS-19 itself between its narrative framing and its own register, now resolved in favor of the register.*

---

# 16. Integrations

**Conceptual only.** Integration Layer (CAP-005) captures interaction context from core/branch systems; no protocol specified, by design.

---

# 17. Data Requirements

*Full canonical register — BS-09. Corrected from the prior pass's one-sentence summary.*

| INFO ID | Name |
|---|---|
| INFO-001 | Client Identifier (masked/hashed) |
| INFO-002 | Branch Identifier |
| INFO-003 | Banker/Staff Identifier |
| INFO-004 | Interaction Record |
| INFO-005 | Contact Preference |
| INFO-006 | Opt-Out Status |
| INFO-007 | Survey Template |
| INFO-008 | Survey Response |
| INFO-009 | Escalation Case |
| INFO-010 | Touchpoint History |
| INFO-011 | Analytics Output |
| INFO-012 | Regulatory Reference |
| INFO-013 | Throttling Configuration |

**Known, unresolved overlap:** Branch, Interaction Record, and Touchpoint History are each independently described by both the Entity Register (BS-04) and this Information Register without cross-reference — classified as Cross-Type Representation during platform review, never formally reconciled in the source.

---

# 18. Acceptance Criteria

**Partial.** BS-16's Postconditions are the closest proxy — e.g., UC-001's postcondition (interaction record and response exist; escalation triggered if negative) is acceptance-criteria-shaped, not formal Given/When/Then. **UC-003 has no evidenced postcondition at all.**

---

# 19. Risks

| ID | Description | Priority |
|---|---|---|
| RK-0021 | CAP-006 unrealized across six stages; three of six original objectives have no realized capability | Critical |
| RK-0022 | NFR categories unevidenced (thirteen per the corrected count above) | Critical |
| RK-0023 | Opt-out capability unconfirmed at every layer | High |
| RK-0025 | Two sequencing dependencies unconfirmed since BS-05 | High |
| RK-0026 | Escalation resolution unevidenced across six stages | High |

Full 23-item register in BS-20.

---

# 20. Open Issues

**Fifty clarification items, zero resolved.** Seven Customer Decisions:

| ID | Decision |
|---|---|
| DR-0001 | Build vs. buy |
| DR-0002 | Scope boundary |
| DR-0003 | Governance sub-capability granularity |
| DR-0004 | Prioritization |
| DR-0005 | Client vs. Customer terminology |
| DR-0006 | Should FC-005 ship this release at all? |
| DR-0007 | Proceed with assumed operational targets, or confirm first? |

---

# 21. Traceability Matrix

| Business Objective | Capability | Requirement | Use Case | Business Service | Status |
|---|---|---|---|---|---|
| OBJ-001 | CAP-001–005 | FR-001–013 | UC-001 | BSVC-001 | Complete |
| OBJ-002 | CAP-003,005,006 | FR-007,008,009,013,014 | UC-001 (partial) | BSVC-001 (partial) | Partial |
| OBJ-003 | CAP-007 | FR-015,016,017 | UC-003 | BSVC-002 | Complete |
| OBJ-004 | CAP-006 | FR-014 | *none* | *none* | Not Realized |
| OBJ-005 | CAP-006 | FR-014 | *none* | *none* | Not Realized |
| OBJ-006 | CAP-006 | FR-022 | *none* | *none* | Not Realized |

---

# 22. Appendices

**Glossary:** 24 canonical terms (BS-04); two Terminology Pending (Client/Customer; Low Score/Negative Feedback).

**Related Documents:** BS-01 through BS-21, PKH-01, PKH-02, PF-02, BSA-01.

**Certification status:** Certification Deferred (BS-21), carried here exactly.

---

*Assembled per BSA-01. Validated by BV-BSA-01 against this corrected version: all prior Fail findings resolved. This is the final, customer-facing Business Specification for the current engagement state.*

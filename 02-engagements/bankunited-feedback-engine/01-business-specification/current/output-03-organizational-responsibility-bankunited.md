# BS-03 V2 Output — Organizational Responsibility Model (ORM)
## BankUnited — Branch Interaction / Client Feedback Engine

**Inputs used:** RFP; BS-01 V2; BS-02; BS-03 V1 (superseded by this output for organizational structure — see correction note below).
**Inputs not supplied:** SOW, Proposal, meeting notes, customer clarifications.

**Correction note relative to BS-03 V1:** V1 assigned a canonical Business Function ID ("BF-001, Branch Operations") to a label that is not actually used anywhere in the source — it was Clarium's own grouping convenience, given ID-level weight it hadn't earned. It also modeled "Digital Banking Team" as a Business Function ("BF-003"), when the source names it explicitly as a **Team**, one rung lower. V2's explicit Business Function → Department → Team → Role hierarchy, with mandatory "Not Established" marking, makes both of these correctable rather than judgment calls — they are fixed below, not carried forward.

---

## A. Stakeholder Register

| Stakeholder ID | Role | Internal/External | Business Function | Lowest Evidenced Org. Level | Evidence | Evidence Score | Status |
|---|---|---|---|---|---|---|---|
| STK-001 | Branch Client / Customer | External | Not Applicable (external party) | Not Applicable | Slide 5: "Branch Client (receives & responds to the survey)"; Slide 6: "Customers (External Users)" | Medium — role's existence is clear; exact naming is inconsistent across two diagrams | Confirmed, naming ambiguity flagged |
| STK-002 | Branch Manager | Internal | Not Established | Role (ROLE-001) | Slide 5: "low-score alerts to branch managers" | High | Confirmed |
| STK-003 | Banker | Internal | Not Established | Role (ROLE-002) | Slide 2: "insights by branch, banker, interaction type, and time period" | Medium — named, but only as a reporting dimension | Confirmed as a term; role content thin |
| STK-004 | Teller | Internal | Not Established | Role (ROLE-003) | Inferred from "teller transactions" and "Finzly Teller App" | Low — the word "Teller" as a role is never used; only the transaction type and system name are | Inferred |
| STK-005 | Staff (generic internal user) | Internal | Not Established | Role (ROLE-004) | Slide 6: "Staff" actor, internal access via SSO | Medium — explicit label, unclear scope | Confirmed as a label; relationship to STK-002/003/004 unresolved |
| STK-006 | IT Solutioning & Engineering | Internal | BF-002 | Business Function | Named on every slide footer | High | Confirmed |
| STK-007 | Digital Banking Team | Internal | Not Established | Team (TEAM-001) | Slide 7: "Notifi Network Integration Architecture Diagram — Digital Banking Team \| June 25, 2026" | High | Confirmed |

No named individuals appear anywhere in the source.

---

## B. Business Function Register

| Function ID | Function | Description | Evidence |
|---|---|---|---|
| BF-002 | IT Solutioning & Engineering | Named document owner; presumed technical/delivery-accountable function | High — named explicitly and repeatedly |

**No other Business Function is registered.** The branch-facing roles (Branch Manager, Banker, Teller, Staff) have no named parent function in the source; grouping them under a convenience label like "Branch Operations" — as V1 did — is not supported at canonical-ID weight and is not repeated here. Similarly, "Digital Banking Team" is registered at the Team level (Section C), not as a Business Function, since the source names the team directly without naming a parent function.

---

## C. Organization Structure Register

| Business Function | Department | Team | Role | Status |
|---|---|---|---|---|
| Not Established | Not Established | Not Established | ROLE-001 Branch Manager | Role evidenced directly; no organizational layer above it is named in the source |
| Not Established | Not Established | Not Established | ROLE-002 Banker | Same |
| Not Established | Not Established | Not Established | ROLE-003 Teller | Same (Role itself is Low evidence — inferred, not directly named) |
| Not Established | Not Established | Not Established | ROLE-004 Staff (generic) | Same |
| BF-002 (IT Solutioning & Engineering) | Not Established | Not Established | — | Function evidenced; no individual roles are decomposed beneath it in the source |
| Not Established | Not Established | TEAM-001 (Digital Banking Team) | — | Team evidenced directly; no parent function is named; no individual roles are decomposed beneath it |

No hierarchy is invented to fill the gaps above — each "Not Established" reflects a genuine absence of evidence, not an oversight.

---

## D. Role Catalogue

| Role ID | Role | Business Function | Organization Level | Purpose | Responsibilities | Reports To | Evidence Score |
|---|---|---|---|---|---|---|---|
| ROLE-001 | Branch Manager | Not Established | Role (no Function/Dept/Team evidenced above it) | Not stated beyond escalation handling | Acts on escalated low-score/negative client feedback (explicit) | Unknown | High |
| ROLE-002 | Banker | Not Established | Role | Not stated beyond being an analytics dimension | Subject of branch/banker-segmented feedback analytics | Unknown | Medium |
| ROLE-003 | Teller | Not Established | Role | Inferred: processes teller transactions | Not evidenced | Unknown | Low |
| ROLE-004 | Staff (generic) | Not Established | Role | Unclear — see STK-005 | Internal access to dashboards/control/management portal via SSO | Unknown | Medium |

---

## E. Responsibility Register

| Responsibility ID | Description | Role Owner | Business Capability | Evidence |
|---|---|---|---|---|
| RESP-001 | Act on escalated low-score/negative client feedback | ROLE-001 | SC-007 (BS-02) | Slide 5, explicit |
| RESP-002 | Subject of branch/banker-level performance analytics | ROLE-002 | SC-006 (BS-02) | Slide 2, explicit |

No other responsibility is directly evidenced.

---

## F. Ownership Register

| Business Capability | Business Owner | Operational Owner | IT Owner | Evidence |
|---|---|---|---|---|
| SC-001 Event-Driven Triggers | Unknown | Unknown | Unknown | None stated → clarification question |
| SC-002 Client Contact Strategy | Unknown | Unknown | Unknown | None stated → clarification question |
| SC-003 Survey Engine | Unknown | Unknown | Unknown | None stated → clarification question |
| SC-004 Frequency Controls | Unknown | Unknown | Unknown | None stated → clarification question |
| SC-005 Integration Layer | Unknown | Unknown | Unknown | Document authorship by BF-002 is *authorship*, not a stated ownership claim — not treated as evidence of ownership → clarification question |
| SC-006 Analytics & Reporting | Unknown | Unknown | Unknown | ROLE-001 consumes related alerts, but that is not evidence of owning the analytics capability itself → clarification question |
| SC-007 Alerting & Escalation | Unknown | **ROLE-001 (Branch Manager)** | Unknown | Direct: "low-score alerts to branch managers" |
| SC-008 Governance & Compliance | Unknown | Unknown | Unknown | No compliance/legal/privacy function named anywhere in source → clarification question, elevated priority |

---

## G. Decision Authority Register

| Authority ID | Decision | Primary Authority | Escalation Authority | Evidence |
|---|---|---|---|---|
| AUTH-001 | Build vs. buy delivery model (BS-02 CQ-01) | Unknown | Unknown | None stated → clarification question |
| AUTH-002 | Handling an escalated negative/low-score feedback case | ROLE-001 (Branch Manager) | Unknown | Primary role evidenced; no escalation-beyond-Branch-Manager path stated |
| AUTH-003 | Approval of survey content, throttling thresholds, or escalation rule changes | Unknown | Unknown | None stated → clarification question |
| AUTH-004 | Approval of opt-out policy and retention duration (SC-008) | Unknown | Unknown | None stated → clarification question |

---

## H. RACI Matrix

| Capability | Status |
|---|---|
| SC-001 | Pending Clarification |
| SC-002 | Pending Clarification |
| SC-003 | Pending Clarification |
| SC-004 | Pending Clarification |
| SC-005 | Pending Clarification |
| SC-006 | Pending Clarification |
| SC-007 | Partial — Responsible: ROLE-001 (Branch Manager), evidenced. Accountable/Consulted/Informed: Pending Clarification |
| SC-008 | Pending Clarification |

Per the prompt's own rule ("populate only where evidence exists; otherwise Pending Clarification"), this matrix is a status table, not a filled grid with invented cells.

---

## I. Approval Matrix

**No entries.** No approval workflow is evidenced anywhere in the source. All approval questions are routed to the Clarification Questions section rather than populated with inferred approvers.

---

## J. Communication Matrix

| Sender | Receiver | Purpose | Trigger | Frequency | Evidence |
|---|---|---|---|---|---|
| Feedback system (unattributed) | STK-001 (Branch Client) | Solicit feedback | A defined pivotal client moment | Governed by throttling rules (ceiling not defined) | Slide 5 |
| Feedback system (unattributed) | ROLE-001 (Branch Manager) | Escalate negative/low-score feedback | Low score or negative feedback recorded | Event-driven; response-time target not stated | Slide 5 |

---

## K. Stakeholder Interaction Matrix

| Interaction | Parties | Evidence |
|---|---|---|
| Survey delivery and response | STK-001 ↔ feedback system | Slide 5 |
| Escalation alert and follow-up | Feedback system → ROLE-001 | Slide 5 |
| Adjacent architecture coordination | BF-002 ↔ TEAM-001 | Inferred only — both appear in relation to overlapping event architecture across differently-dated materials; no explicit interaction is described |

---

## L. Persona Evidence

*Evidence only. Goals, Pain Points, and Motivations are marked Unknown where the source does not state them — including where a plausible inference exists, since a plausible inference is still an invention under this rule.*

**STK-001 — Branch Client / Customer**
- Evidence: receives and may respond to a survey; identified only by email hash, not authenticated (see Section N).
- Goals: Unknown.
- Pain Points: Unknown.
- Motivations: Unknown.

**ROLE-001 — Branch Manager**
- Evidence: receives and is expected to act on escalated low-score/negative feedback.
- Goals: Unknown — *acting on the escalation is an evidenced responsibility, not a stated goal, and is not restated here as one.*
- Pain Points: Unknown.
- Motivations: Unknown.

**ROLE-002 — Banker**
- Evidence: appears as a segmentation dimension in analytics/reporting.
- Goals, Pain Points, Motivations: Unknown.

**ROLE-003 — Teller / ROLE-004 — Staff**
- Evidence: as stated in Sections A/D.
- Goals, Pain Points, Motivations: Unknown.

---

## M. Governance Observation Register

*Observations only — no recommendations. Recommendations appear solely in Appendix P.*

| Observation ID | Observation | Type |
|---|---|---|
| GOV-001 | Six of eight business capabilities (SC-001–SC-006, SC-008) have no confirmed owner of any kind (Business, Operational, or IT) | Ownership gap |
| GOV-002 | No compliance, legal, or data-privacy function is named anywhere in the source, despite Governance & Compliance (SC-008) being explicit in-scope | Missing approval authority / ownership gap |
| GOV-003 | No escalation path above Branch Manager is defined for unresolved negative-feedback cases | Undefined escalation |
| GOV-004 | No role-based data-visibility rule is evidenced (e.g., whether a Banker or Branch Manager sees only their own branch's data) | Undefined data visibility |
| GOV-005 | No approval or change-control process is evidenced for survey content, throttling thresholds, or escalation rules | Undefined delegation |
| GOV-006 | The relationship between Staff (generic), Banker, Teller, and Branch Manager is not defined — it is unclear whether these are overlapping or distinct categories | Undefined organizational hierarchy |

---

## N. Authentication & Authorization Evidence

*Evidence only — this is not a security design.*

| Item | Detail | Evidence |
|---|---|---|
| Authentication source (internal) | SSO via Entra, for internal users | Slide 5 (SSO shown in architecture context), Slide 6 ("SSO with Entra for internal users") |
| Identity provider | Entra | Slide 5 ("Entra ID (SSO)") |
| Authorization observation — internal | STK-005 (Staff) has internal access to a dashboards/control/management portal via SSO | Slide 6 |
| Authorization observation — external | No customer authentication. Client identified only by an email hash, used to recognize the user and prevent duplicate submissions | Slide 6, explicit |
| Privilege observation | Not evidenced beyond the above (e.g., no stated role-based visibility boundary) | — see GOV-004 |

---

## O. Business Specification — Updated Sections

*Only the permitted sections are touched.*

**Stakeholders:** Section A (STK-001–STK-007), superseding BS-03 V1's register.
**Organization Structure:** Section C, correcting BS-03 V1's BF-001 and BF-003 entries as noted above.
**Roles:** Section D.
**Governance:** Section F (Ownership) and Section M (Governance Observations) — GOV-002 reinforces BS-02's CQ-05 as a compounding gap, not an isolated one.
**Glossary:** adds Branch Manager, Banker, Teller, Staff, Digital Banking Team (as a Team, not a Function) to BS-01's glossary.
**Open Questions:** per Clarification Questions below.

---

## P. Appendix — NOT PART OF CONTRACTUAL SCOPE

**Organizational Observations**
- BF-002 (IT Solutioning & Engineering) and TEAM-001 (Digital Banking Team) both sit adjacent to this initiative's event architecture on differently-dated materials, with no stated coordination mechanism — consistent with BS-02's SR-002 (two divergent technical architectures in one source).
- "Branch Client" and "Customer (External Users)" naming inconsistency (STK-001) suggests the RFP was assembled from more than one source document without a full terminology pass.

**Future Organizational Improvements**
- A short workshop to resolve GOV-006 (Staff/Banker/Teller/Branch Manager relationship) would materially de-risk the RBAC and Notification Specification stages that consume this model downstream.

**AI Suggestions**
- Consider proposing Branch Manager as the provisional accountable owner for SC-007 pending formal confirmation, since it is the only capability with direct operational ownership evidence (GOV-001) — this could let downstream workflow design proceed on that one capability without waiting for the full ownership gap to close.

**Workshop Topics**
- Confirm Business Function/Department structure for branch-facing roles (currently entirely "Not Established").
- Resolve GOV-002 through GOV-006.
- Confirm the working relationship between IT Solutioning & Engineering and the Digital Banking Team.

---

## Clarification Questions

*Governance questions only, filtered for material downstream impact.*

1. Who is the accountable business owner for this initiative overall — the role with authority to ratify the build-vs-buy decision (AUTH-001)?
2. Who owns Governance & Compliance (SC-008)? Is any compliance/legal/privacy function involved in this initiative?
3. Is "Banker" a distinct role from "Teller," or do both refer to frontline branch staff generally?
4. Does "Staff" (the generic internal-user actor) represent Branch Manager/Banker/Teller collectively, or a separate category?
5. What is the escalation path above Branch Manager when a negative-feedback case cannot be resolved at branch level (AUTH-002)?
6. Who approves changes to survey content, throttling thresholds, or escalation rules once live (AUTH-003)?
7. Who approves opt-out policy and data-retention duration settings (AUTH-004)?
8. What is the intended division of responsibility between IT Solutioning & Engineering (BF-002) and the Digital Banking Team (TEAM-001)?
9. Is there a role-based data-visibility requirement (e.g., branch-scoped vs. bank-wide feedback visibility)?
10. Does a Business Function or Department exist above the branch-facing roles (Branch Manager, Banker, Teller) that simply wasn't named in this document, or is the flat structure shown here accurate?

---

## Validation States

| Validation Item | State | Rationale |
|---|---|---|
| No stakeholders invented | Pass | All entries trace to explicit text or diagram evidence; inferred entries (Teller, naming ambiguities) are scored Low/Medium, not asserted as High confidence |
| Roles modelled instead of people | Pass | No named individuals exist in the source |
| Lowest evidenced organizational level respected | Pass | Corrected from V1: no Business Function is asserted where none is evidenced (Section C); "Digital Banking Team" is now modeled as a Team, not a Function |
| Canonical IDs assigned | Pass | Assigned only to entities meeting the evidence bar (BF-002, TEAM-001, ROLE-001–004, STK-001–007); no ID was assigned to the unevidenced "Branch Operations" grouping |
| Persona Evidence contains no invented content | Pass | Section L explicitly marks Goals/Pain Points/Motivations Unknown throughout, including where an evidenced responsibility could easily have been reworded into a "goal" |
| Governance observations separated from recommendations | Pass | Section M contains observations only; all recommendations moved to Appendix P |
| Technology captured only as evidence | Pass | Section N states Entra/SSO only as stated facts, with no security design commentary |
| Unknown ownership converted into clarification questions | Pass | Section F's six "Unknown" rows all map to Clarification Questions |
| Business Specification updated only in permitted sections | Pass | Section O touches only Stakeholders, Organization Structure, Roles, Governance, Glossary, Open Questions |

---

*Prepared per Clarium AISDLC BS-03 V2 methodology. Supersedes BS-03 V1's Organization Structure findings (Section B/C) for this engagement. Becomes the canonical source for Use Case Actors, UI Personas, Workflow, Security, RBAC, Notifications, API Security, Test Users, Operations, Training, and Audit.*

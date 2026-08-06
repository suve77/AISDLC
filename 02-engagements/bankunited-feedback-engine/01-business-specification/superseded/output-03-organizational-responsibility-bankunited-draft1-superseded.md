# BS-03 Output — Organizational Responsibility Model (ORM)
## BankUnited — Branch Interaction / Client Feedback Engine

**Inputs used:** RFP; BS-01 V2 (Business Understanding); BS-02 (Scope Confirmation & Commercial Baseline).
**Inputs not supplied:** SOW, Proposal, meeting notes, customer clarifications.

**Note on evidence density:** the source RFP is an architecture/solutioning deck, not an org chart or RACI document. It names a small number of roles and functions directly, and shows a few explicit interactions in its diagrams. It does **not** provide a department hierarchy, a decision-authority map, or an approval workflow. Per Golden Rule 1, this ORM does not fabricate that structure to make the deliverables look complete — gaps are shown as gaps.

---

## A. Stakeholder Register

| Stakeholder ID | Name/Role | Internal/External | Business Function | Department | Evidence | Status |
|---|---|---|---|---|---|---|
| STK-001 | Branch Client / Customer | External | — | — | Slide 5: "Branch Client (receives & responds to the survey)"; Slide 6: "Customers (External Users)" | Confirmed, **but named inconsistently across two diagrams** — see Open Questions |
| STK-002 | Branch Manager | Internal | BF-001 (proposed) | Unconfirmed | Slide 5: "Microsoft Teams (low-score alerts to branch managers)" | Confirmed |
| STK-003 | Banker | Internal | BF-001 (proposed) | Unconfirmed | Slide 2: "insights by branch, banker, interaction type, and time period" | Confirmed as a named reporting dimension; responsibilities beyond that are not stated |
| STK-004 | Teller | Internal | BF-001 (proposed) | Unconfirmed | Inferred from "teller transactions" (Slide 2, 3) and "Finzly Teller App" (Slide 5) | Inferred — the role itself is never named directly, only the transaction type and the system it's performed in |
| STK-005 | Staff (generic internal user) | Internal | Unconfirmed | Unconfirmed | Slide 6: "Staff" actor, "Internal access," SSO via Entra | Confirmed as a label; **unclear whether this is a catch-all for STK-002/003/004 or a separate category** — see Open Questions |
| STK-006 | IT Solutioning & Engineering | Internal | BF-002 | — | Document footer on every slide | Confirmed as document owner; not confirmed as business owner of any specific capability |
| STK-007 | Digital Banking Team | Internal | BF-003 | — | Slide 7: "Notifi Network Integration Architecture Diagram — Digital Banking Team \| June 25, 2026" | Confirmed to exist; relationship to this initiative's ownership is not stated |

No named individuals appear anywhere in the source. All entries above are roles, per Golden Rule 2.

---

## B. Business Function Register

| Function ID | Function | Description | Status |
|---|---|---|---|
| BF-001 | Branch Operations *(proposed label)* | Houses branch-facing roles (Branch Manager, Banker, Teller) and the client-facing interactions this initiative measures | Inferred — the source never uses this or an equivalent phrase; proposed as a grouping label only |
| BF-002 | IT Solutioning & Engineering | Named document owner; presumed technical/delivery-accountable function | Confirmed (named directly) |
| BF-003 | Digital Banking | Owns a related, separately-dated integration architecture (Notifi/Fiserv events) | Confirmed to exist; scope boundary with this initiative not stated |

---

## C. Department Register

**Status: Not Established.** The source provides no two-tier department-within-function structure (e.g., no distinction between a "Retail Branch Network" department and a "Private Banking" department under Branch Operations). Populating this register would require inventing a hierarchy the RFP doesn't support, which Golden Rule 1 rules out. This is carried forward as an Open Question rather than filled with a plausible-sounding guess.

---

## D. Role Catalogue

| Role ID | Role Name | Department | Business Function | Purpose | Responsibilities | Reports To |
|---|---|---|---|---|---|---|
| ROLE-001 | Branch Manager | Unconfirmed | BF-001 | Branch-level leadership (purpose beyond escalation handling not stated) | Receives and acts on low-score/negative-feedback escalations (explicit); broader responsibilities not evidenced | Unknown |
| ROLE-002 | Banker | Unconfirmed | BF-001 | Not stated beyond being a reporting/analytics dimension | Not evidenced beyond being measured by feedback analytics | Unknown (plausibly Branch Manager — **not confirmed**) |
| ROLE-003 | Teller | Unconfirmed | BF-001 | Processes teller transactions (inferred) | Not evidenced | Unknown |
| ROLE-004 | Staff (generic) | Unconfirmed | Unconfirmed | Unclear — see STK-005 | Internal access to dashboards/control/management portal via SSO | Unknown |

---

## E. Responsibility Register

| Responsibility ID | Description | Role Owner | Business Capability |
|---|---|---|---|
| RESP-001 | Act on escalated low-score/negative client feedback | ROLE-001 (Branch Manager) | SC-007 (Alerting & Escalation) — per BS-02 |
| RESP-002 | Subject of branch/banker-level performance analytics | ROLE-002 (Banker) | SC-006 (Analytics & Reporting) — per BS-02 |

No further responsibilities are directly evidenced in the source. All other role-to-capability links would be inference beyond what Golden Rule 1 supports and are instead raised as Open Questions.

---

## F. Ownership Register

*Cross-referenced to the Scope Baseline Register (SC-001–SC-008) established in BS-02.*

| Business Capability | Business Owner | IT Owner | Operational Owner | Status |
|---|---|---|---|---|
| SC-001 Event-Driven Triggers | Unknown | Unknown | Unknown | → Clarification question |
| SC-002 Client Contact Strategy | Unknown | Unknown | Unknown | → Clarification question |
| SC-003 Survey Engine | Unknown | Unknown | Unknown | → Clarification question |
| SC-004 Frequency Controls | Unknown | Unknown | Unknown | → Clarification question |
| SC-005 Integration Layer | Unknown | Weakly inferred: BF-002 (IT Solutioning & Engineering, as document author) | Unknown | Weak evidence only — not a stated ownership claim, just document authorship → Clarification question |
| SC-006 Analytics & Reporting | Unknown | Unknown | Weakly inferred: ROLE-001 (Branch Manager, as an alert consumer) — **not confirmed for full analytics scope** | → Clarification question |
| SC-007 Alerting & Escalation | Unknown | Unknown | **ROLE-001 (Branch Manager)** | Operational ownership confirmed by direct evidence; Business/IT ownership still unknown |
| SC-008 Governance & Compliance | Unknown — **no compliance/legal/privacy function is named anywhere in the source** | Unknown | Unknown | Critical gap → high-priority clarification question |

---

## G. Decision Authority Register

| Authority ID | Decision | Primary Authority | Escalation Authority | Status |
|---|---|---|---|---|
| AUTH-001 | Build vs. buy delivery model (carried from BS-02 CQ-01) | Unknown | Unknown | No decision-making body or role is named in the source for this decision → Clarification question |
| AUTH-002 | Handling of an escalated low-score/negative feedback case | ROLE-001 (Branch Manager) | Unknown | Primary confirmed; who Branch Manager escalates to if unresolved is not stated → Clarification question |
| AUTH-003 | Approval of survey template content or throttling threshold changes | Unknown | Unknown | Not addressed anywhere in the source → Clarification question |
| AUTH-004 | Approval of opt-out policy and data retention duration (governance, SC-008) | Unknown | Unknown | Not addressed anywhere in the source → Clarification question |

---

## H. RACI Matrix

*Per business capability (SC-001–SC-008). Populated only where directly evidenced; everything else marked as not evidenced rather than inferred, consistent with Golden Rule 7.*

| Capability | Responsible | Accountable | Consulted | Informed |
|---|---|---|---|---|
| SC-001–SC-006, SC-008 | Not evidenced | Not evidenced | Not evidenced | Not evidenced |
| SC-007 Alerting & Escalation | ROLE-001 (Branch Manager) — for acting on the alert | Not evidenced | Not evidenced | Not evidenced |

This matrix is intentionally sparse. A fuller RACI cannot be produced without inventing assignments the source does not support.

---

## I. Approval Matrix

**Status: No entries.** The source contains no explicit approval workflow (no stated approver for scope changes, template changes, policy changes, or exceptions). Rather than infer plausible approvers, this is raised entirely through the Clarification Questions in Section 8.

---

## J. Communication Matrix

| Sender Role | Receiver Role | Purpose | Trigger | Frequency |
|---|---|---|---|---|
| Feedback system (unattributed to a role) | STK-001 (Branch Client) | Solicit feedback | A defined pivotal client moment (teller transaction, servicing interaction, account opening) | Per throttling rules (ceiling not defined — see BS-02 CQ-04-adjacent) |
| Feedback system (unattributed to a role) | ROLE-001 (Branch Manager) | Escalate negative/low-score feedback | Low score or negative feedback recorded | Event-driven; response-time expectation not stated |

Other plausible communications (e.g., IT Solutioning & Engineering ↔ Digital Banking Team coordination) are not directly evidenced as a defined communication flow and are not included here.

---

## K. Stakeholder Interaction Matrix

| Interaction | Parties | Evidence |
|---|---|---|
| Survey delivery and response | STK-001 (Branch Client) ↔ feedback system | Slide 5 |
| Escalation alert and follow-up | Feedback system → ROLE-001 (Branch Manager) | Slide 5 |
| Adjacent architecture coordination | BF-002 (IT Solutioning & Engineering) ↔ BF-003 (Digital Banking Team) | Inferred only from both functions appearing in relation to overlapping event architecture (Slides 5–7); no explicit interaction is described — flagged as inferred, not confirmed |

---

## L. Persona Seeds

*Kept deliberately minimal. Golden Rule 1 applies here as much as anywhere else in this document — goals and pain points that "sound right" for a bank branch manager or client are not a substitute for evidence. Where the source gives no basis, that is stated rather than filled with a plausible invention.*

**Branch Client (STK-001)**
- Goals: not stated in the source.
- Responsibilities: none (external party); receives and may respond to a survey.
- Pain Points: not stated. (BS-01's inferred business-problem observations — e.g., that negative experiences may not currently be escalated — describe a gap in BankUnited's process, not a stated client pain point, and are not carried into this persona as if they were.)
- Success Measures: not stated.

**Branch Manager (ROLE-001)**
- Goals: act on negative client feedback (directly evidenced by the escalation-routing design).
- Responsibilities: per RESP-001.
- Pain Points: not stated in the source.
- Success Measures: not stated in the source.

**Banker (ROLE-002)**
- Goals, Responsibilities, Pain Points, Success Measures: not stated beyond being a reporting dimension (RESP-002).

**Teller (ROLE-003):** insufficient evidence to seed a persona beyond the role's inferred existence.

These seeds are intentionally thin. Meaningful UI personas will require direct stakeholder input, not further inference from this document.

---

## M. Authentication & Authorization Seeds

*Capturing only what is stated. This is not a security design.*

| Item | Detail | Evidence |
|---|---|---|
| Authentication Source (internal/staff) | SSO via Entra, for internal users | Slide 5 ("SSO" in architecture context diagram), Slide 6 ("SSO with Entra for internal users") |
| Role — internal access | STK-005 (Staff) — internal access to the internal portal (dashboards, control, management) | Slide 6 |
| Authorization Observations — external client | **No customer authentication.** The client is identified only by an email hash, used solely to recognize the user and prevent duplicate survey submissions | Slide 6, explicit "General Assumptions" |
| Privilege Observations | Not stated beyond the above — no evidence of role-based data visibility (e.g., whether a Banker sees only their own branch's data, or a Branch Manager only their own branch) | — |

Everything not captured above (specific authorization scopes per role, data-visibility boundaries) is not evidenced and is raised as a Clarification Question rather than assumed.

---

## N. Business Specification — Updated Sections

*Per Golden Rules, only the following sections are touched.*

### Stakeholder Section (new)
Populated per Section A above (STK-001–STK-007).

### Organization Structure (new, partial)
Business Functions per Section B (BF-001–BF-003). Department layer explicitly Not Established (Section C) — carried as an Open Question rather than invented.

### Roles (new)
Per Section D (ROLE-001–ROLE-004).

### Governance (new, partial)
Ownership gaps per Section F — most business capabilities (SC-001–SC-006, SC-008) have no confirmed owner. This is a material addition to BS-02's Estimation Readiness picture: an unresolved ownership gap on SC-008 (Governance & Compliance) reinforces BS-02's CQ-05 (regulatory framework) as a compounding, not isolated, gap.

### Glossary (Roles) — adds to BS-01 §11
| Term | Definition |
|---|---|
| Branch Manager | Role that receives and acts on escalated negative/low-score client feedback |
| Banker | Role used as a reporting/analytics segmentation dimension |
| Teller | Role inferred from "teller transactions" and the teller-facing system referenced in the architecture; not directly named in customer text |
| Staff | Generic internal-user label with SSO-based portal access; relationship to Branch Manager/Banker/Teller unconfirmed |

### Open Questions (adds to BS-01/BS-02, does not replace)
Per Section 8 below.

---

## O. Appendix — NOT PART OF CONTRACTUAL SCOPE

**Organizational Observations**
- IT Solutioning & Engineering (BF-002) and the Digital Banking Team (BF-003) both appear adjacent to this initiative's event architecture, on differently-dated materials, with no stated coordination mechanism between them — this mirrors the two-competing-architectures risk already flagged in BS-02 (SR-002) and may share a root cause.
- "Branch Client" and "Customer (External Users)" being used as two separate labels for what is presumably the same actor, across two different diagrams in the same document, is a small but real signal that the document was assembled from more than one source without a full terminology pass.

**Governance Risks**
- No compliance, legal, or data-privacy function is named anywhere in the source, despite Governance & Compliance (SC-008) being explicit in-scope capability. This is a governance gap, not just a documentation gap — someone will need to own opt-out policy, retention duration, and privacy compliance, and right now no candidate owner exists even provisionally.
- The absence of any Approval Matrix entries (Section I) means there is currently no evidenced change-control process for survey content, throttling thresholds, or escalation rules — a risk if this capability is expected to evolve after go-live.

**Future Organizational Improvements**
- A short workshop to populate the Department Register and confirm the Banker/Teller/Staff relationship would materially de-risk the later Role-Based Access Control and Notification Specification stages, both of which are named downstream consumers of this model.

**AI Suggestions**
- Consider proposing Branch Manager as the provisional accountable owner for SC-007 pending formal confirmation, since it is the one capability with direct operational evidence — this would let downstream RACI/workflow design proceed on that single capability without waiting for the full ownership gap to close.

---

## 8. Clarification Questions

*Governance questions only, filtered to those that materially affect downstream design (Golden Rule, Section 8 of the prompt). Individual names are not requested.*

1. Who is the accountable business owner for this initiative overall — the role with authority to ratify the build-vs-buy decision (AUTH-001)?
2. Who owns Governance & Compliance (SC-008)? Is there a named compliance/legal/privacy function involved in this initiative at all?
3. Is "Banker" a distinct role from "Teller," or are both used to mean frontline branch staff generally?
4. Does "Staff" (the generic internal-user actor in the architecture diagram) represent Branch Manager/Banker/Teller collectively, or a separate category of internal user?
5. What is the escalation path above Branch Manager when a negative-feedback case cannot be resolved at the branch level (AUTH-002)?
6. Who approves changes to survey content, throttling thresholds, or escalation rules once the system is live (AUTH-003)?
7. Who approves opt-out policy and data-retention duration settings (AUTH-004)?
8. What is the division of responsibility between IT Solutioning & Engineering and the Digital Banking Team for this initiative?
9. Is there a role-based data-visibility requirement (e.g., does a Banker or Branch Manager see only their own branch's feedback, or a broader set)?

---

## 9. Validation Checklist

- No stakeholders invented — all entries trace to explicit text or diagram evidence; inferred entries (Teller, Staff relationship, Branch Operations as a function label) are marked as such, not asserted.
- Roles modelled instead of people — satisfied; no named individuals exist in the source.
- Every role linked to a department — **not fully satisfied.** Department Register (Section C) is Not Established; roles are linked to a proposed Business Function only. This is a genuine limitation of the available evidence, not an oversight, and is carried forward as an Open Question rather than resolved by invention.
- Every department linked to a business function — not applicable, since no department exists yet.
- Every reusable concept has a canonical ID — satisfied (STK-, BF-, ROLE-, RESP-, AUTH- series assigned and cross-referenced to BS-02's SC- IDs).
- Unknown ownership captured as questions — satisfied (Section F, most capabilities routed to Section 8).
- No permissions invented — satisfied; Section M states only what is evidenced and routes the rest to Section 8.
- Business Specification updated only where allowed — satisfied (Section N touches only Stakeholder, Organization Structure, Roles, Governance, Glossary (Roles), and Open Questions).

---

*Prepared per Clarium AISDLC BS-03 methodology. Becomes the canonical source for Use Case Actors, UI Personas, Workflow Specification, Security Specification, Authentication, Authorization, RBAC, Notification Specification, API Security, Test Users, Training, Operations, Support, and Audit. No downstream prompt should redefine roles or organizational ownership established here — it should instead raise a new clarification question if evidence changes.*

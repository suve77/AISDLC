# PKH-01 Output — Project Knowledge Hub (Discovery & Governance Engine)
## BankUnited — Branch Interaction / Client Feedback Engine

**Inputs consolidated:** BS-01 V2, BS-02, BS-03 V2, BS-04 V2, BS-05, and the source RFP.
**Raw knowledge-object count before consolidation:** 44 clarification-question mentions, 10 assumptions, 24 risk mentions, across five documents with three different internal numbering schemes (BS-02's CQ-xx, BS-03's unlabeled numbers + GOV-xx, BS-04/05's unlabeled numbers).
**After consolidation:** 27 distinct clarification objects, 10 distinct assumptions, 20 distinct risks, 5 draft decisions, 3 open issues. Full merge lineage is in Section F; nothing is discarded, per Governance Rule 1.

**Note on this document's role:** nothing below resolves any open question. Every item remains exactly as unresolved as it was in BS-01–05 — this document consolidates and organizes, per PKH-01's own prohibition on inventing decisions or answering customer questions.

---

## A. Master Clarification Register

| CQ ID | Question | Category | Business Area | Source Prompt(s) | Priority | Evidence Level | Owner | Status | Depends On | Impacts |
|---|---|---|---|---|---|---|---|---|---|---|
| CQ-0001 | Is the build-vs-buy decision final or still open, and who has authority to ratify it? | Business | Delivery Model | BS-01, BS-02 CQ-01, BS-03 Q1 | Critical | High (tension is directly evidenced) | Unassigned | Open | — | Estimation, Deployment, BS |
| CQ-0002 | Is scope limited to branch-originated interactions, or broader (per the "Client Feedback Engine" diagram title)? | Scope | Scope Boundary | BS-01, BS-02 CQ-02, BS-03 Q10, BS-04 Q3 | Critical | High | Unassigned | Open | — | BS, Functional Spec, UI, API, Data, Estimation |
| CQ-0003 | Should "Client" or "Customer" be the single canonical term, or do they denote different populations? | Business | Vocabulary | BS-04 Q1 | Medium | Medium | Unassigned | Open | CQ-0002 | UI, API, Data, Reports |
| CQ-0004 | Does an existing feedback/survey mechanism need to be replaced, supplemented, or reconciled with? | Scope | Current State | BS-01, BS-02 CQ-03, BS-05 Q2 | High | **Medium (upgraded from Low — see Section on New Evidence below)** | Unassigned | Open | — | Data, Integration, Deployment, Estimation |
| CQ-0005 | What regulatory or compliance framework governs client data privacy, opt-out, and retention here? | Compliance | Governance | BS-01, BS-02 CQ-05 | High | Low | Unassigned | Open | — | Security, Data, Testing |
| CQ-0006 | Who owns (Business/Operational/IT) each of CAP-001–006 and CAP-008? | Governance | Ownership | BS-03 (Ownership Register), BS-05 Q5 | High | Low | Unassigned | Open | — | BS, Testing, Deployment |
| CQ-0007 | Is there a named compliance/legal/privacy function involved in this initiative at all? | Compliance | Governance | BS-03 Q2 | Critical | Low | Unassigned | Open | — | Security, Data, Testing |
| CQ-0008 | Who approves opt-out policy and data-retention duration settings? | Compliance | Governance | BS-03 Q7 | High | Low | Unassigned | Open | CQ-0007 | Security, Data |
| CQ-0009 | What business objective does Governance & Compliance serve — regulatory obligation, client trust/adoption, or both? | Business | Governance | BS-05 Q1 | Medium | Low | Unassigned | Open | — | BS |
| CQ-0010 | Should Opt-Out Management, Data Privacy Controls, and Record Retention be tracked as three separate sub-capabilities or one? | Scope | Governance | BS-05 Q3 | Medium | Low | Unassigned | Open | — | BS, Functional Spec |
| CQ-0011 | What are the quantified success metrics — response rate target, escalation SLA, throttling ceiling? | Business | Success Criteria | BS-01 | High | Low | Unassigned | Open | — | Testing, Reports, Estimation |
| CQ-0012 | Is "Low Score" a distinct condition from "Negative Feedback," and what threshold applies? | Business | Business Rules | BS-01, BS-02 CQ-10, BS-04 Q2 | Medium | Low | Unassigned | Open | — | Functional Spec, Testing |
| CQ-0013 | Does "Servicing Interaction" include any client contact, or only a resolved/closed one? | Business | Business Rules | BS-01, BS-02 CQ-08, BS-04 Q4 | Medium | Low | Unassigned | Open | — | Functional Spec, API |
| CQ-0014 | Does "role-specific" survey content mean the client's role or the staff member's role? | Business | Business Rules | BS-01, BS-02 CQ-09, BS-04 Q5 | Medium | Low | Unassigned | Open | — | Functional Spec, UI |
| CQ-0015 | What is the expected timeline and budget envelope, and is either tied to the build-vs-buy path? | Business | Commercial | BS-01, BS-02 CQ-06 | High | Low | Unassigned | Open | CQ-0001 | Estimation |
| CQ-0016 | Who are the confirmed business sponsor(s), and which stakeholder group consumes each output type? | Business | Stakeholders | BS-01 | Low | Low | Unassigned | Open | — | BS |
| CQ-0017 | Are there existing SLAs for dissatisfied-client response this capability must align to? | Business | Success Criteria | BS-01 | Low | Low | Unassigned | Open | — | Functional Spec |
| CQ-0018 | What were the specific findings of the discovery phase referenced in the RFP? | Business | Current State | BS-01, BS-02 CQ-07 | Critical | Low | Unassigned | Open | — | BS (Business Problem) |
| CQ-0019 | What is the customer's own prioritization across CAP-001–008 — is a phased/MVP approach intended? | Scope | Prioritization | BS-02 CQ-04, BS-05 Q4 | High | Low | Unassigned | Open | CQ-0001 | Estimation, Release Planning |
| CQ-0020 | Is "Banker" a distinct role from "Teller," or do both mean frontline branch staff generally? | Governance | Organization | BS-03 Q3 | Medium | Low | Unassigned | Open | — | UI, API, Reports |
| CQ-0021 | Does "Staff" represent Branch Manager/Banker/Teller collectively, or a separate category? | Governance | Organization | BS-03 Q4 | Medium | Low | Unassigned | Open | CQ-0020 | Security (RBAC) |
| CQ-0022 | What is the escalation path above Branch Manager for unresolved cases? | Governance | Organization | BS-03 Q5 | Medium | Low | Unassigned | Open | — | Functional Spec |
| CQ-0023 | Who approves changes to survey content, throttling thresholds, or escalation rules once live? | Governance | Change Control | BS-03 Q6 | Medium | Low | Unassigned | Open | — | Functional Spec, Deployment |
| CQ-0024 | What is the intended division of responsibility between IT Solutioning & Engineering and the Digital Banking Team? | Governance | Organization | BS-03 Q8 | Medium | Low | Unassigned | Open | — | BS, Deployment |
| CQ-0025 | Is there a role-based data-visibility requirement (branch-scoped vs. bank-wide)? | Security | Access Control | BS-03 Q9 | High | Low | Unassigned | Open | — | Security, Data, Reports |
| CQ-0026 | Does a Business Function/Department exist above the branch-facing roles that simply wasn't named? | Governance | Organization | BS-03 Q10 | Low | Low | Unassigned | Open | — | BS |
| CQ-0027 | Should Client Contact Strategy (CAP-002) be required to check Opt-Out status (CAP-008a) before any outreach? | Governance | Business Rules | BS-05 Q6 | High | Low | Unassigned | Open | CQ-0007 | Functional Spec, Data |

**On CQ-0004's evidence upgrade:** BS-05's Capability Maturity analysis found direct textual evidence (Slide 4: "differently from the regular ones") that a pre-existing survey mechanism likely exists — this changes CQ-0004 from a purely speculative question to one with a specific evidentiary anchor, without answering it.

---

## B. Assumption Register

| Assumption ID | Assumption | Source Prompt | Rationale | Business Impact if Wrong | Validation Required | Status |
|---|---|---|---|---|---|---|
| AS-0001 | No fully automated, event-triggered feedback mechanism currently exists at BankUnited branches | BS-01 | Implied by "deploy an automated feedback engine" phrasing | Scope may partially already exist, changing build effort | Yes | Open |
| AS-0002 | Negative/low-scoring feedback is not currently escalated to branch management consistently | BS-01 | Implied by the explicit need for a new escalation capability | Escalation capability could be smaller (enhancement, not new) than estimated | Yes | Open |
| AS-0003 | Client feedback is not currently well-integrated into the client's ongoing record | BS-01 | Implied by the "enriched touchpoint history" benefit framing | Integration effort could be smaller than estimated | Yes | Open |
| AS-0004 | BankUnited leadership may already be leaning toward a build decision | BS-01 | Slide 4 presents a build-favoring analysis despite Slide 2 framing it as open | If false, a vendor evaluation path is being under-resourced | Yes — ties to CQ-0001 | Open |
| AS-0005 | An existing client record/relationship system already exists that this initiative feeds into | BS-01 | Implied by "feed insights into the client record" | If no such system exists, this becomes new-build scope, not integration | Yes | Open |
| AS-0006 | All eight capabilities are equal-priority Must-have for baseline estimation | BS-02 (CA-01) | Customer gave no explicit prioritization | Overscoped/overpriced estimate if a phased release was actually intended | Yes — ties to CQ-0019 | Open |
| AS-0007 | Scope is limited to branch-originated interactions only | BS-02 (CA-02) | Consistent with the document's title | Significant scope/cost expansion if broader coverage intended | Yes — ties to CQ-0002 | Open |
| AS-0008 | No pre-existing feedback/survey tool requires decommissioning or migration | BS-02 (CA-03) | No such tool named in the RFP at the time BS-02 was produced | Additional, currently unestimated migration effort if one exists | Yes — ties to CQ-0004 | **Open — confidence decreased.** BS-05's "regular ones" finding (Slide 4) is the first direct evidence suggesting this assumption may not hold |
| AS-0009 | Governance capability requires standard U.S. financial-institution privacy/retention controls, absent a named framework | BS-02 (CA-04) | No specific regulation named in the source | Rework if a specific named framework imposes stricter requirements | Yes — ties to CQ-0005 | Open |
| AS-0010 | A baseline estimate, if produced now, would reflect only the internally-built delivery path | BS-02 (CA-05) | The RFP's own comparative analysis leans toward homegrown | Estimate invalid if a vendor/buy path is instead selected | Yes — ties to CQ-0001 | Open |

---

## C. Decision Register (Draft)

*Decisions awaiting customer confirmation — none are made here.*

| Decision ID | Decision Statement | Context | Source | Approval Required From | Status |
|---|---|---|---|---|---|
| DR-0001 | Build the Feedback Engine internally, or acquire/adapt a third-party vendor solution | RFP frames this as open (Slide 2) while presenting build-favoring analysis (Slide 4) | BS-01, BS-02, BS-03, BS-05 | Confirmed business owner (unknown — CQ-0006) | Draft |
| DR-0002 | Confirm scope boundary as branch-originated interactions only, or extend to a broader "Client Feedback Engine" scope | Title vs. diagram naming conflict | BS-01, BS-02, BS-03, BS-04 | Confirmed business owner | Draft |
| DR-0003 | Track Governance & Compliance as one capability or three independently-owned sub-capabilities | BS-05 capability hierarchy analysis | BS-05 | Confirmed business owner / Governance owner | Draft — depends on CQ-0007 |
| DR-0004 | Confirm MoSCoW prioritization across CAP-001–008 (or confirm all-Must is accurate) | BS-02 defaulted to all-Must for estimation purposes only, explicitly flagged as unconfirmed | BS-02, BS-05 | Confirmed business owner | Draft — depends on DR-0001 |
| DR-0005 | Adopt "Client" or "Customer" as the single canonical term (or confirm both are intentionally distinct) | Terminology Pending in BS-04 | BS-04 | Confirmed business owner | Draft — depends on DR-0002 |

---

## D. Business Risk Register

| Risk ID | Description | Source | Business Impact | Status |
|---|---|---|---|---|
| RK-0001 | No quantified success metrics/KPIs exist for response rate, escalation SLA, or throttling ceiling | BS-01 | Disputed success criteria at project closure | Open |
| RK-0002 | Build-vs-buy ambiguity presented alongside a pre-formed build-favoring recommendation | BS-01, BS-02 (CA-05) | Decision may be treated as settled before formal ratification | Open |
| RK-0003 | Incomplete current-state understanding — discovery-phase findings referenced but not supplied | BS-01 | Design proceeds against an incomplete picture of the business problem | Open |
| RK-0004 | Client fatigue risk — throttling required but no frequency ceiling defined | BS-01 | Client dissatisfaction from over-surveying if left undefined at build time | Open |
| RK-0005 | Cross-team coordination risk between IT Solutioning & Engineering and the Digital Banking Team | BS-01, BS-02 (SR-002), BS-03 | Two divergent technical architectures already exist in the source without reconciliation | Open |
| RK-0006 | Regulatory exposure — governing framework for privacy/opt-out/retention undefined | BS-01, BS-02 | Compliance rework if a specific framework later imposes stricter requirements | Open |
| RK-0007 | Possible duplication with an existing feedback mechanism | BS-01, BS-02 (CA-03) | **Elevated by BS-05's "regular ones" finding** — now has a direct evidentiary anchor rather than being purely speculative | Open — Elevated |
| RK-0008 | Scope-boundary naming risk (branch vs. client-wide) | BS-01, BS-02 (SR-003) | Estimate could be sized for the wrong boundary | Open |
| RK-0009 | Illustrative/conceptual architecture diagrams could be mistaken for committed scope | BS-02 (SR-001) | Specific platforms/components treated as contractually required when explicitly marked for-discussion only | Open |
| RK-0010 | No agreed, quantified definition of "done" | BS-02 (SR-004) | Scope perceived as incomplete by the customer even after a signed baseline | Open |
| RK-0011 | Six of eight capabilities have no confirmed owner of any kind | BS-03, BS-05 | Accountability gap for delivery sign-off and post-launch operation | Open |
| RK-0012 | No compliance/legal/privacy function is named anywhere in the source | BS-03 (GOV-002) | No candidate owner exists even provisionally for a compliance-sensitive capability | Open |
| RK-0013 | No escalation path above Branch Manager is defined | BS-03 (GOV-003) | Unresolved negative-feedback cases may have no defined next step | Open |
| RK-0014 | No role-based data-visibility rule is evidenced | BS-03 (GOV-004) | Potential over-exposure of cross-branch client data if left undefined | Open |
| RK-0015 | No approval/change-control process is evidenced for survey content, throttling, or escalation rules | BS-03 (GOV-005) | Uncontrolled post-launch changes to business-critical rules | Open |
| RK-0016 | Undefined relationship between Staff, Banker, Teller, and Branch Manager | BS-03 (GOV-006) | RBAC and Notification Specification stages inherit this ambiguity | Open |
| RK-0017 | No customer-stated prioritization exists for any capability | BS-05 | Estimate/timeline may not reflect actual delivery priorities | Open |
| RK-0018 | Plausible but undocumented dependency between Client Contact Strategy (CAP-002) and Opt-Out Management (CAP-008a) | BS-05 | A client could be contacted despite having opted out, if this dependency is real but unbuilt | Open |
| RK-0019 | Governance & Compliance (CAP-008) has no traceable link to any BS-01 Business Objective | BS-05 | Capability is scoped as a constraint with no stated business outcome behind it | Open |
| RK-0020 | BS-04 did not register "Data Privacy Controls" or "Record Retention Controls" as standalone canonical terms | BS-05 | Vocabulary and Capability models are not fully in sync (BS-05 Validation, Partial) | Open |

---

## E. Open Issue Register

*Issues that are neither assumptions nor clarifications — process/documentation gaps in the discovery work itself.*

| Issue ID | Description | Status |
|---|---|---|
| IS-0001 | No Canonical Clarification Knowledge Base (CKB) existed prior to this document, despite BS-04 and BS-05 both referencing one. This document is intended to close that gap going forward. | Resolved by this document's adoption, pending confirmation this is the intended CKB |
| IS-0002 | BS-04's vocabulary model did not atomize "Data Privacy Controls" and "Record Retention Controls" into standalone canonical terms, creating a partial compliance gap in BS-05's reuse of BS-04 vocabulary (Golden Rule 9) | Open — recommend BS-04 backfill |
| IS-0003 | No internal Clarium ownership has been assigned to any of the 27 clarification items, 10 assumptions, or 20 risks above — this does not yet satisfy Governance Rule 5 ("every unresolved item has an owner") in the sense of an internal accountable tracker, as distinct from the customer stakeholder who would answer it | Open — requires an internal delivery-team assignment pass, not a customer action |

---

## F. Duplicate Knowledge Register

*Full merge lineage, retaining provenance per Governance Rule 3. Only clusters with more than one raw source are shown; single-source items in Section A are not duplicated here.*

| Merged ID | Raw Source Entries | Merge Rationale |
|---|---|---|
| CQ-0001 | BS-01 Q2, BS-02 CQ-01, BS-03 Q1 (AUTH-001) | All three ask the identical question (build-vs-buy finality and ratification authority) with no material difference in framing |
| CQ-0002 | BS-01 Q3/Q8, BS-02 CQ-02, BS-03 Q10, BS-04 Q3 | All four address the same branch-vs-broader scope boundary; BS-04's version adds the vocabulary framing but asks the same underlying question |
| CQ-0004 | BS-01 Q5, BS-02 CQ-03, BS-05 Q2 | Same question; BS-05's version is retained separately in the Evidence Level note above because it adds new supporting evidence, not because it's a distinct question |
| CQ-0005 | BS-01 Q6(regulatory), BS-02 CQ-05 | Identical question |
| CQ-0012 | BS-01 Q7, BS-02 CQ-10, BS-04 Q2 | Identical question across all three |
| CQ-0013 | BS-01 Q10, BS-02 CQ-08, BS-04 Q4 | Identical question across all three |
| CQ-0014 | BS-01 Q9, BS-02 CQ-09, BS-04 Q5 | Identical question across all three |
| CQ-0015 | BS-01 Q11, BS-02 CQ-06 | Identical question |
| CQ-0018 | BS-01 Q1, BS-02 CQ-07 | Identical question |
| CQ-0019 | BS-02 CQ-04, BS-05 Q4 | Same underlying question; BS-05 re-asked it deliberately because BS-02's Must-default was an estimation convenience, not a customer answer — this is a legitimate re-ask, not a careless duplicate, and is noted as such rather than silently merged away |
| RK-0007 / RK-0011 (partial) | BS-03 GOV-001, BS-05 Ownership finding | Same underlying ownership-gap observation, raised independently at the org-model stage and the capability-model stage |

**Not merged, despite surface similarity:** CQ-0002 (scope boundary) and CQ-0003 (Client vs. Customer) are related but kept distinct — resolving one does not automatically resolve the other, as noted in the Dependency Register below.

---

## G. Dependency Register

| Item | Depends On | Nature of Dependency |
|---|---|---|
| CQ-0003 (Client vs. Customer) | CQ-0002 (scope boundary) | If scope is confirmed branch-only, "Client" may be a defined subset of the broader "Customer" population — resolving scope informs, though doesn't fully determine, the terminology answer |
| CQ-0008 (opt-out/retention approval) | CQ-0007 (governance ownership) | Cannot confirm who approves a policy before confirming whether any governance/compliance function exists at all |
| CQ-0021 (Staff relationship) | CQ-0020 (Banker vs. Teller) | The Staff category's definition depends on first resolving whether Banker and Teller are distinct |
| CQ-0027 (contact/opt-out dependency) | CQ-0007 (governance ownership) | Confirming whether this functional dependency should exist likely requires the same governance owner who would set opt-out policy in the first place |
| DR-0003 (governance sub-capability split) | CQ-0007 | Whether to split ownership three ways depends on whether any owner exists at all yet |
| DR-0004 (MoSCoW) | DR-0001 (build vs. buy) | A vendor/buy path may come with pre-bundled features, constraining how much prioritization flexibility is actually available |
| DR-0005 (Client/Customer canonical term) | DR-0002 (scope boundary decision) | Same relationship as CQ-0003/CQ-0002 above, at the decision level |

---

## H. Impact Register

*Representative sample — Critical and High priority items shown in full; remaining items follow the same pattern via their Impacts column in Section A.*

| Item | BS | Functional Spec | UI | API | Data | Security | Testing | Deployment | Estimation |
|---|---|---|---|---|---|---|---|---|---|
| CQ-0001 (build vs. buy) | ✓ | — | — | — | — | — | — | ✓ | ✓✓ |
| CQ-0002 (scope boundary) | ✓✓ | ✓✓ | ✓ | ✓ | ✓ | — | — | — | ✓✓ |
| CQ-0004 (existing tool) | — | — | — | ✓ | ✓✓ | — | — | ✓ | ✓ |
| CQ-0005 (regulatory framework) | — | — | — | — | ✓ | ✓✓ | ✓ | — | — |
| CQ-0007 (governance ownership) | ✓ | — | — | — | — | ✓ | ✓ | — | — |
| CQ-0025 (data visibility) | — | — | — | — | ✓ | ✓✓ | ✓ | — | — |
| CQ-0027 (opt-out dependency) | — | ✓✓ | — | — | ✓ | — | ✓ | — | — |

(✓✓ = primary impact, ✓ = secondary impact)

---

## I. Customer Questionnaire

*Consolidated, deduplicated, grouped for direct customer use. All items are unanswered — none have a Customer Response yet.*

### Business
1. What were the specific findings of the discovery phase referenced in the RFP? *(CQ-0018)*
2. What are the quantified success metrics — target response rate, escalation SLA, throttling ceiling? *(CQ-0011)*
3. What is the expected timeline and budget envelope? *(CQ-0015)*
4. Who are the confirmed business sponsor(s) for this initiative? *(CQ-0016)*
5. Are there existing SLAs for dissatisfied-client response this must align to? *(CQ-0017)*
6. What business objective does Governance & Compliance serve? *(CQ-0009)*

### Scope
7. Is the build-vs-buy decision final, and who has authority to ratify it? *(CQ-0001)*
8. Is scope limited to branch-originated interactions, or broader? *(CQ-0002)*
9. Does an existing feedback/survey mechanism need to be replaced, supplemented, or reconciled with? *(CQ-0004)*
10. What is your prioritization across the eight capabilities — is a phased approach intended? *(CQ-0019)*
11. Should Governance & Compliance be tracked as one capability or three separate ones? *(CQ-0010)*

### Governance
12. Who owns each of the eight capabilities (business, operational, and technical)? *(CQ-0006)*
13. Is "Banker" distinct from "Teller"? *(CQ-0020)*
14. Does "Staff" represent Branch Manager/Banker/Teller collectively, or something else? *(CQ-0021)*
15. What is the escalation path above Branch Manager? *(CQ-0022)*
16. Who approves changes to survey content, throttling, or escalation rules once live? *(CQ-0023)*
17. What is the division of responsibility between IT Solutioning & Engineering and the Digital Banking Team? *(CQ-0024)*
18. Does an organizational function/department exist above the branch roles that wasn't documented? *(CQ-0026)*

### Compliance
19. What regulatory or compliance framework governs client data privacy, opt-out, and retention? *(CQ-0005)*
20. Is there a named compliance/legal/privacy function involved in this initiative? *(CQ-0007)*
21. Who approves opt-out policy and data-retention duration settings? *(CQ-0008)*
22. Should client outreach be required to check opt-out status before sending? *(CQ-0027)*

### Data
23. Should "Client" or "Customer" be the canonical term, or do they mean different things? *(CQ-0003)*

### Security
24. Is there a role-based data-visibility requirement (branch-scoped vs. bank-wide)? *(CQ-0025)*

### Reporting
*(no standalone items — reporting-related questions are captured under Business/Scope above)*

### Integration
*(no standalone items beyond CQ-0004, captured under Scope above)*

### Business Rules (additional grouping, not in the original category list, added because three items didn't fit cleanly elsewhere)
25. Is "Low Score" different from "Negative Feedback," and what threshold applies? *(CQ-0012)*
26. Does "Servicing Interaction" include any contact, or only a resolved one? *(CQ-0013)*
27. Does "role-specific" survey content mean the client's role or the staff member's role? *(CQ-0014)*

---

## J. Workshop Agenda

| Workshop | Topics | Items Covered |
|---|---|---|
| **Workshop 1 — Business, Scope & Commercial Baseline** | Build-vs-buy, scope boundary, terminology, existing tooling, success metrics, timeline/budget, sponsors, discovery findings, prioritization | CQ-0001, 0002, 0003, 0004, 0011, 0015, 0016, 0018, 0019 |
| **Workshop 2 — Organizational Responsibility & Access** | Capability ownership, role definitions, escalation path, change approval, team division, data visibility, org structure | CQ-0006, 0020, 0021, 0022, 0023, 0024, 0025, 0026 |
| **Workshop 3 — Governance, Compliance & Data** | Regulatory framework, compliance ownership, approval authority, governance objective/structure, opt-out dependency, dissatisfied-client SLA | CQ-0005, 0007, 0008, 0009, 0010, 0017, 0027 |
| **Workshop 4 — Business Rules & Definitions** | Low score vs. negative feedback, servicing interaction boundary, role-specific meaning | CQ-0012, 0013, 0014 |

All 27 items are covered exactly once across the four workshops.

---

## K. Discovery Readiness Dashboard

| Indicator | Rating | Basis |
|---|---|---|
| Business Understanding | Medium | Objectives and context are well-evidenced; discovery-phase findings (the actual root problem statement) are still missing |
| Scope Completeness | Low–Medium | Eight capabilities cleanly captured; boundary, prioritization, and existing-tool reconciliation all unresolved |
| Organizational Clarity | Low | Only 1 of 8 capabilities has confirmed operational ownership; department layer entirely unestablished |
| Vocabulary Stability | Medium | 24 terms canonicalized; 2 major terms explicitly Terminology Pending (Client/Customer, Low Score/Negative Feedback) |
| Capability Definition | High | Eight capabilities cleanly defined, classified, hierarchized, and traced to scope |
| Clarification Closure | Very Low (0%) | Zero of 27 consolidated clarification items have a customer response |
| Assumption Validation | Low | All 10 assumptions remain unvalidated; one (AS-0008) has had its confidence actively decreased by new evidence |
| Decision Completion | Very Low (0%) | Zero of 5 draft decisions have customer approval |

---

## L. Project Readiness Assessment

| Readiness Target | Status | Reasons |
|---|---|---|
| **Scope Freeze** | Not Ready | Scope boundary (CQ-0002), prioritization (CQ-0019), governance sub-capability granularity (CQ-0010), and existing-tool reconciliation (CQ-0004) are all unresolved |
| **Estimation** | Not Ready | Consistent with BS-02's own Estimation Readiness finding (Outcome C). Six blocking items remain: CQ-0001, CQ-0002, CQ-0004, CQ-0005, CQ-0015, CQ-0019 |
| **Proposal** | Partially Ready | Narrative sections (Executive Summary, Objectives, Risks, Assumptions) can be drafted from BS-01–05 now. The commercial section (pricing, team, timeline) is blocked on Estimation readiness above |
| **Functional Specification** | Not Ready | Depends on Business Rules and Use Cases (not yet produced) and on resolving the governance/ownership/approval-authority items (CQ-0006 through CQ-0010, CQ-0022–0027), since these determine who defines and approves the rules a Functional Spec would encode |

---

## M. Knowledge Provenance Register

*Full pattern shown for a representative complex-merge sample; all other objects follow the same structure via Sections A–F's Source Prompt / Source columns.*

| Object ID | Originating Prompt(s) | Originating Section | Source Document | Source Evidence | Version | Last Updated |
|---|---|---|---|---|---|---|
| CQ-0001 | BS-01 (§15), BS-02 (Section C, CQ-01), BS-03 (Section 8, Q1 / AUTH-001) | Open Questions / Clarification Register / Decision Authority Register | RFP Slides 2, 4 | "Evaluate feasibility of in-house build vs. third-party vendor" (Slide 2); build-favoring pro/con analysis (Slide 4) | 1 (this document) | This PKH-01 run |
| CQ-0004 | BS-01 (§15), BS-02 (CQ-03), BS-05 (Question 2) | Open Questions / Clarification Register / Clarification Questions | RFP Slide 4 | "This survey system differently from the regular ones..." | 1 — evidence upgraded at BS-05 | This PKH-01 run |
| AS-0008 | BS-02 (CA-03) | Commercial Assumptions Register | RFP (absence of any named legacy tool at BS-02's time) | No positive evidence at BS-02; Slide 4 evidence surfaced later at BS-05 | 2 — confidence revised | This PKH-01 run |
| RK-0007 / RK-0011 | BS-03 (GOV-001), BS-05 (Ownership Register, Risk L) | Governance Observation Register / Capability Ownership Register | RFP (absence of ownership language throughout) | No positive evidence of ownership for 6 of 8 capabilities | 1 | This PKH-01 run |

---

## N. Governance Rules — Compliance Confirmation

1. **Never lose knowledge** — all 44 raw mentions are accounted for in Section F's merge lineage or Section A's direct entries; none discarded.
2. **Never delete records** — no prior BS-xx content was removed; this document only consolidates.
3. **Merge without losing provenance** — Section F retains every raw source for each merged item.
4. **Every record has one authoritative ID** — CQ-/AS-/DR-/RK-/IS- prefixes applied consistently, no ID reused.
5. **Every unresolved item has an owner** — **not fully satisfied.** All Owner fields in Section A read "Unassigned" because no internal Clarium accountability has been assigned yet. This is surfaced honestly as IS-0003 rather than filled with an invented name.
6. **Every change is versioned** — Section M's Version/Last Updated columns track this; AS-0008 and CQ-0004 are explicitly marked as revised (v2) rather than treated as static.
7. **Recommendations belong only in Appendix** — confirmed; no recommendation appears outside Section O below.

---

## O. Appendix — NOT PART OF CONTRACTUAL SCOPE

**AI Observations**
- The dedup work found that roughly 40% of raw clarification mentions across BS-01–05 were restatements of the same underlying question at a different layer (business, commercial, organizational, semantic, or capability). This is a natural consequence of running five distinct analytical lenses over one thin source document — it is not a sign of carelessness in the earlier stages, and in at least one case (CQ-0019/BS-05 Q4) a "duplicate" was actually a deliberate, well-reasoned re-ask.
- IS-0002 (BS-04's vocabulary gap) and RK-0020 point to the same underlying issue and could be resolved together in a single BS-04 patch rather than as two separate follow-ups.

**Suggested Workshop Sequencing**
- Run Workshop 1 (Business, Scope & Commercial) first — it unblocks the most downstream dependencies (DR-0004, DR-0005, CQ-0003 all wait on its outcomes).
- Workshops 2 and 3 could run in parallel, since Organizational Responsibility and Governance/Compliance have only one direct cross-dependency (CQ-0008 ↔ CQ-0007).
- Workshop 4 is short (3 items) and could be appended to the end of Workshop 1 or 3 rather than scheduled as a fully separate session, if the customer's time is constrained.

**Suggested Consolidation**
- CQ-0009 (governance business objective) and CQ-0010 (governance sub-capability split) could reasonably be asked as one combined question in practice, even though they're tracked separately here for traceability.

**Candidate Future Improvements**
- This document should become the template for a standing CKB artifact maintained continuously as new BS-xx stages run, rather than assembled retrospectively as a one-time exercise — the next natural step is PKH-02 (Knowledge Synchronization), which per the prompt library's own downstream-consumer list is what turns customer responses to this questionnaire back into updates against the Business Specification.

---

## Validation

- No duplicate clarification IDs — verified across Sections A and F.
- No duplicate assumptions — verified across Section B (10 distinct, no BS-01/BS-02 overlap found on inspection).
- Provenance retained — Section F (merges) and Section M (detailed sample).
- Workshop pack generated — Section J.
- Customer questionnaire generated — Section I.
- Readiness based on evidence — Sections K, L both cite specific unresolved items rather than asserting a rating unsupported by the registers above.
- No business requirements created — confirmed; every item in this document restates something already present in BS-01–05, nothing new is asserted as a requirement.
- No canonical models modified — BS-01 through BS-05 are referenced, not edited; any correction implied (e.g., IS-0002's BS-04 backfill suggestion) is flagged as a recommendation in the Appendix, not applied directly.

---

*Prepared per Clarium AISDLC PKH-01 methodology. Provides governed inputs for PKH-02 (Knowledge Synchronization), the Business Specification, Functional Specification, Estimation, Proposal drafting, and the customer workshops outlined in Section J.*

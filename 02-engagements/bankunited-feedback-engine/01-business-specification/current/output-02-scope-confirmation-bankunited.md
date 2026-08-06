# BS-02 Output — Scope Confirmation & Commercial Baseline
## BankUnited — Branch Interaction / Client Feedback Engine

**Inputs used:** RFP ("Branch interaction – Feedback Engine — RFP", BankUnited IT Solutioning & Engineering, June 2026); Business Specification BS-01 V2 output.
**Inputs not supplied:** SOW, Proposal, meeting notes, customer clarifications, Clarium assumptions. Where a deliverable depends on one of these, it is marked accordingly rather than filled with invented content.

---

## A. Scope Baseline Register

| ID | Description | Source | Customer / Clarium | Capability Area | MoSCoW | Status | Confidence | Traceability |
|---|---|---|---|---|---|---|---|---|
| SC-001 | Event-driven survey triggering after teller transactions, servicing interactions, and new account openings | RFP Slide 2 | Customer | Trigger Definition | Must* | Confirmed (explicit) | High | BS-01 §5, §8 |
| SC-002 | Client Contact Strategy — determine and use client's preferred channel (email, SMS, in-app) | RFP Slide 2 | Customer | Contact Management | Must* | Confirmed (explicit) | High | BS-01 §8, §9 |
| SC-003 | Survey Engine — configurable, role-specific survey templates | RFP Slide 2 | Customer | Survey Design | Must* | Confirmed (explicit) | High | BS-01 §9 |
| SC-004 | Frequency Controls — throttling logic to prevent over-surveying | RFP Slide 2 | Customer | Volume Management | Must* | Confirmed (explicit) | High | BS-01 §9 |
| SC-005 | Integration Layer — securely capture interaction context from core/branch systems | RFP Slide 2 | Customer | Data Capture | Must* | Confirmed (explicit) | High | BS-01 §9, §13 |
| SC-006 | Analytics & Reporting — insights by branch, banker, interaction type, time period | RFP Slide 2 | Customer | Insight Delivery | Must* | Confirmed (explicit) | High | BS-01 §9 |
| SC-007 | Alerting & Escalation — trigger follow-up for low scores or negative feedback | RFP Slide 2 | Customer | Response Management | Must* | Confirmed (explicit) | High | BS-01 §9 |
| SC-008 | Governance & Compliance — opt-out management, data privacy, record retention controls | RFP Slide 2 | Customer | Governance | Must* | Confirmed (explicit) | High | BS-01 §9, §13 |

*\*All eight items are listed by the customer under a single undifferentiated "In Scope Capabilities" heading with no stated prioritization. They are defaulted to Must here for baselining purposes only — this default is itself flagged in the Commercial Assumptions Register (CA-01) and the Clarification Register (CQ-04), since treating all eight as equally mandatory materially changes estimated effort if the customer would in fact accept a phased Should/Could split.*

**Not included in this register (and why):** the specific technology components shown in the Solution Architecture Flow, Architecture Context Diagram, and Proposed High-Level Architecture (Slides 3, 5, 6) are excluded from scope baselining. Slide 3 is explicitly footnoted "Conceptual flow for discussion; final design subject to build vs. buy decision," and Slide 5 is explicitly watermarked "Illustrative." Per Golden Rule 2, these cannot be treated as contractual scope — see Scope Risk Register, SR-001.

---

## B. Explicit Out-of-Scope Register

**No entries.** The supplied RFP does not state any explicit exclusion — by the customer or by Clarium (no Clarium proposal has been supplied to this stage). Per the Golden Rules, no exclusions are inferred or invented here.

Several boundary questions that *might* eventually resolve into out-of-scope items (e.g., whether pre-existing feedback tooling is replaced) are treated instead as open clarification items — see Section C — rather than asserted as exclusions.

---

## C. Client Clarification Register

*Filtered to items that materially affect estimation, per Golden Rule 7. Lower-impact items from BS-01 (e.g., existing SLA for dissatisfied-client response, detailed stakeholder consumption mapping) are omitted here as non-estimation-critical; they remain in the Business Specification's Open Questions for later stages.*

| ID | Question | Why Required | Category | Blocking? | Estimation Impact | BS Section | Expected Decision |
|---|---|---|---|---|---|---|---|
| CQ-01 | Is the build-vs-buy decision (Slide 2, Slide 4) final, or still open? Who has authority to ratify it? | Slide 2 frames this as an open evaluation; Slide 4 presents a build-favoring analysis. The two delivery paths carry entirely different cost/effort structures (internal engineering effort vs. vendor licensing + configuration). | Commercial / Delivery Model | Yes | Critical — changes the entire estimation basis | Scope | Customer confirms delivery model before estimation proceeds |
| CQ-02 | Is scope limited to branch-originated client interactions only, or does it extend more broadly, as the "Client Feedback Engine" title (used on the architecture diagram) may suggest? | Directly determines the number and type of source systems/interaction types the engine must integrate with. | Scope Boundary | Yes | Critical — changes integration breadth and trigger count | Scope | Customer confirms scope boundary and reconciles naming |
| CQ-03 | Does BankUnited operate an existing client feedback/survey mechanism (branch-level or enterprise) that this initiative replaces, supplements, or must reconcile with? | If a legacy tool must be decommissioned or data migrated, that is additional in-scope effort not currently represented anywhere in the register. | Scope Boundary | Yes | High — potential additional migration/decommission workstream | Scope, Dependencies | Customer confirms existence and disposition of any legacy tooling |
| CQ-04 | Are all eight listed capabilities (SC-001–SC-008) equally mandatory for an initial release, or should any be phased as Should/Could? | The RFP lists all capabilities under one undifferentiated heading. Full-scope-at-once vs. a phased MVP materially changes effort and timeline. | Prioritization | Yes | High — changes release scope and cost | Scope | Customer confirms MoSCoW split, if any, across SC-001–SC-008 |
| CQ-05 | What specific regulatory or internal compliance framework governs the required opt-out, data privacy, and retention controls (SC-008)? | Governance requirements are stated but the governing framework is not named; specific regulatory obligations can significantly change the design and review effort for this capability. | Compliance | Yes | High — governance capability effort is currently unbounded | Scope, Dependencies | Customer or Clarium compliance function confirms applicable framework |
| CQ-06 | What is the expected delivery timeline and budget envelope, and is either contingent on which delivery model (build vs. buy) is chosen? | Timeline compression/expansion and budget ceiling both directly shape a credible estimate; absent this, any estimate is effectively unconstrained. | Commercial | Yes | High — required to bound any estimate | Scope | Customer confirms target timeline and/or budget parameters |
| CQ-07 | What findings came out of the discovery phase referenced in the RFP ("Problem statement gathered in the discovery phase")? | The underlying business problem detail is not included in the supplied RFP; without it, capability sizing (particularly for SC-001, SC-006, SC-007) rests on inference rather than confirmed need. | Business Context | No | Medium — affects confidence of estimate, not its structure | Business Problem | Customer supplies discovery-phase output, or confirms none exists beyond what's stated |
| CQ-08 | What precisely qualifies as a "servicing interaction" for trigger purposes (SC-001) — any client contact, or only a resolved/closed one? | Changes the volume and integration surface for one of three named trigger types. | Trigger Definition | No | Medium — affects SC-001 and SC-005 sizing | Scope | Customer confirms trigger definition |
| CQ-09 | Does "role-specific" survey content (SC-003) refer to the client's role or the staff member's role (teller vs. banker)? | Changes the data model and template branching logic for the Survey Engine capability. | Survey Design | No | Medium — affects SC-003 sizing | Scope | Customer confirms intended meaning of "role" |
| CQ-10 | What quantitative threshold defines a "low score" or "negative feedback" for escalation purposes (SC-007)? | Affects the complexity of escalation logic and downstream alerting rules. | Business Rule | No | Low–Medium — narrow, contained scope item | Success Criteria | Customer confirms or defers to design-stage default |

**Blocking questions: 6 of 10 (CQ-01, CQ-02, CQ-03, CQ-04, CQ-05, CQ-06).**

---

## D. Commercial Assumptions Register

| ID | Assumption | Reason | Risk if Incorrect | Customer Confirmation Required? |
|---|---|---|---|---|
| CA-01 | All eight listed capabilities (SC-001–SC-008) are treated as equal-priority Must-have for baseline estimation | Customer did not differentiate priority in the source document | Overscoped/overpriced estimate if customer intended a phased release | Yes — see CQ-04 |
| CA-02 | Scope is assumed limited to branch-originated interactions only, consistent with the document's title | The "Client Feedback Engine" alternate naming is unresolved | Significant scope and cost expansion if broader client-wide coverage is intended | Yes — see CQ-02 |
| CA-03 | No pre-existing feedback/survey tool is assumed to require decommissioning or data migration | No such tool is mentioned in the supplied RFP | Additional, currently unestimated migration/integration effort if one exists | Yes — see CQ-03 |
| CA-04 | Governance capability (SC-008) is assumed to require standard U.S. financial-institution privacy/retention controls, absent a named specific framework | No specific regulation is named in the source | Rework or additional compliance effort if a specific named framework imposes stricter requirements | Yes — see CQ-05 |
| CA-05 | A baseline estimate, if produced ahead of full clarification, would reflect only the internally-built delivery path, since the RFP's own comparative analysis leans toward homegrown | Build-vs-buy is explicitly unresolved per the source | Estimate is invalid if a vendor/buy path is instead selected | Yes — see CQ-01 |

---

## E. Scope Risk Register

*(Scope risks only — commercial/delivery risks and business risks already captured in BS-01 are not repeated here.)*

| ID | Risk | Description |
|---|---|---|
| SR-001 | Illustrative architecture mistaken for committed scope | Slides 3, 5, and 6 present conceptual/illustrative technical architectures. If read as committed scope, specific platforms or components could be treated as contractually required when the source explicitly marks them as for-discussion only. |
| SR-002 | Two divergent technical directions in one source document | The supplied materials show a Microsoft-centric flow (Slide 5) and an AWS-centric flow (Slide 6) for what appears to be the same capability set. Left unreconciled, this risks double-counted or contradictory estimation inputs once a build path is chosen. |
| SR-003 | Undefined scope boundary (branch vs. client-wide) | The naming inconsistency identified in CQ-02 risks an estimate sized for branch-only triggers while the customer expects broader client-journey coverage, or vice versa. |
| SR-004 | No agreed definition of "done" | Success Criteria are qualitative only (per BS-01). Absent quantified acceptance thresholds, scope may be perceived as incomplete by the customer even after a signed baseline is delivered against. |

---

## F. Estimation Readiness Assessment

**Outcome: C — Below 90% Ready. Workshop Required.**

**Rationale:**
- 8 of 8 explicit capabilities are captured and traceable (strong foundation).
- 6 of 10 open clarification questions are Blocking, including both delivery model (CQ-01) and scope boundary (CQ-02) — these two alone are sufficient to invalidate any estimate produced before resolution.
- Two architecture directions in the source materials (SR-002) have not been reconciled.
- No quantified success criteria exist to anchor acceptance-based estimation.

**Recommendation:** convene a scoping workshop to resolve CQ-01 through CQ-06 before any estimate is issued. CQ-07 through CQ-10 can reasonably be resolved in parallel or deferred to detailed design without blocking a first-pass estimate, once CQ-01–CQ-06 are closed.

---

## G. Business Specification — Updated Sections

*Per the Golden Rules, only Scope, Out of Scope, Assumptions, Dependencies, Risks, and Open Questions are updated. All other BS-01 sections are unchanged and not reproduced here.*

### Scope (superseding BS-01 §9)
**In Scope:** SC-001 through SC-008, as defined in the Scope Baseline Register above (Section A).
**Out of Scope:** None confirmed — see Explicit Out-of-Scope Register (Section B). Previously "proposed" exclusions from BS-01 have been reclassified as open clarification questions (CQ-02, CQ-03) rather than asserted exclusions, per BS-02's stricter evidentiary rule.
**Scope Ambiguities:** Consolidated into the Client Clarification Register (Section C) — CQ-02, CQ-08, CQ-09.

### Assumptions (adds to BS-01 §12, Inferred subsection)
- CA-01 through CA-05 (Section D above) are added as commercial-estimation assumptions, distinct from the business-understanding assumptions already recorded in BS-01.

### Dependencies (adds to BS-01 §13)
- Resolution of CQ-01 (delivery model) and CQ-06 (timeline/budget) as commercial dependencies gating estimation readiness.
- Confirmation of any legacy feedback tooling (CQ-03) as a data/integration dependency.

### Risks (adds to BS-01 §14)
- SR-001 through SR-004 (Section E above) are added as scope-specific risks, distinct from the business risks already recorded in BS-01.

### Open Questions (supersedes BS-01 §15 for estimation purposes)
- CQ-01 through CQ-10 (Section C above) replace the prior undifferentiated Open Questions list for scope/commercial purposes. BS-01's non-estimation questions (e.g., stakeholder consumption mapping, existing dissatisfied-client SLA) remain valid but are out of scope for this BS-02 pass.

---

## H. Specification Progress Dashboard

| Metric | Value | Basis |
|---|---|---|
| Business Specification completion | ~27% (6 of 22 master template sections at Draft or better) | BS-01 V2 Initialization Matrix |
| Scope capture | 100% of explicitly stated capabilities baselined (8 of 8) | Section A |
| Scope confirmation | 0% (no scope item yet customer-confirmed following clarification) | Section C |
| Blocking clarification questions | 6 open (of 10 total) | Section C |
| Estimation readiness | Outcome C — below 90%, workshop required | Section F |

---

## I. Appendix — NOT PART OF CONTRACTUAL SCOPE

*The following are Clarium observations and recommendations only. None of this content forms part of the scope baseline in Sections A–H and must not be read into any customer-facing scope document.*

**Business Observations**
- The RFP itself contains an internal tension between framing build-vs-buy as an open decision (Slide 2) while presenting a build-favoring case (Slide 4) — this is likely to surface again during commercial negotiation and is worth surfacing proactively rather than waiting for it to become a point of friction.
- The coexistence of a Microsoft-centric and an AWS-centric architecture in the same document suggests two different internal groups (IT Solutioning & Engineering vs. a separate Digital Banking Team, per the differently-dated Notifi diagram) may not yet be fully aligned internally.

**AI Recommendations**
- Recommend resolving CQ-01 and CQ-02 before drafting any proposal response — both change the shape and price of the response materially enough that early resolution avoids a costly re-draft.
- Recommend a joint architecture-reconciliation conversation (customer + Clarium) addressing SR-002 ahead of, or as part of, the same workshop covering CQ-01/CQ-02.

**Phase-2 Opportunities**
- If scope is confirmed as branch-only for this phase, an enterprise-wide "Client Feedback Engine" (matching the alternate naming) could be scoped as a distinct future phase rather than folded into this baseline.

**Workshop Topics**
- Ratify build-vs-buy delivery model.
- Confirm scope boundary (branch-only vs. client-wide).
- MoSCoW prioritization pass across SC-001–SC-008.
- Confirm existing feedback/survey tooling landscape, if any.
- Confirm applicable regulatory/compliance framework.
- Confirm timeline and budget parameters.

---

## Validation Checklist

- No hallucinated scope — all Scope Baseline items trace to an explicit RFP statement.
- No new functionality added — architecture-diagram content explicitly excluded per SR-001.
- Every scope item traceable — Section A includes a Traceability column against BS-01.
- Every scope item has MoSCoW — all eight marked Must, with the uniform-Must assumption itself flagged (CA-01) rather than silently applied.
- Every ambiguity has a clarification question — CQ-01 through CQ-10 map to identified ambiguities; only non-estimation-material items were excluded, per Golden Rule 7.
- Business Specification updated only where required — Section G touches only Scope, Out of Scope, Assumptions, Dependencies, Risks, and Open Questions.

---

*Prepared per Clarium AISDLC BS-02 methodology. Feeds BS-03, BS-04, BS-05, BS-06 after commercial synchronization (i.e., after CQ-01–CQ-06 are resolved).*

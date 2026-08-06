# Business Specification — BS-01 V2 Output
## Business Discovery & Business Specification Initialization

**Customer-Supplied Document Reference:** "Branch interaction – Feedback Engine — RFP" (BankUnited IT Solutioning & Engineering, June 2026; dated July 31, 2026)

---

## 1. Project Information

| Field | Value | Status | Confidence | Evidence / Reason |
|---|---|---|---|---|
| Project Name | Branch Interaction – Feedback Engine | Draft | High | Title page. **Naming conflict:** architecture diagram titles the same initiative "Client Feedback Engine" — see Scope Ambiguities. |
| Module | Client Experience Management *(proposed label)* | Draft | Medium | Inferred from combined scope of teller, servicing, and account-opening touchpoints; not a term used verbatim by customer. |
| Feature | Automated Branch Feedback & Escalation *(proposed label)* | Draft | Medium | Synthesized from stated Objective; not a verbatim customer term. |
| Version | 0.1 | Draft | — | No version supplied by customer. |
| Status | Draft | Draft | — | Document is a first-pass discovery output, not reviewed. |
| Author | Pending | Pending | — | Reason: no author identified in supplied RFP. |
| Reviewers | Pending | Pending | — | Reason: no reviewer/approval list identified in supplied RFP. |

---

## 2. Executive Summary

**Status: Draft | Confidence: Medium**

BankUnited is seeking to introduce an automated feedback capability at the branch level, triggered by specific, meaningful client interactions rather than generic or periodic collection. The intent is to capture client sentiment close to the moment it is formed — immediately following a teller transaction, a servicing interaction, or a new account opening — route it through the client's preferred channel, and convert the resulting insight into timely action, particularly where the experience has been negative.

Beyond issue detection, this is framed as a broader listening mechanism: surfacing unmet client needs that could inform future products and services, identifying recurring friction across client journeys, and enriching the client record with a lasting history of touchpoints and sentiment.

A named, unresolved strategic question sits at the center of the initiative: whether BankUnited builds this internally or acquires it from a third-party vendor. The supplied document treats this as an open evaluation while simultaneously presenting analysis that leans toward a build decision — this tension is carried forward as a Critical open question rather than resolved here.

**Evidence:** Slide 2 (Demand), Slide 4 (Build Approach).

---

## 3. Purpose

**Status: Draft | Confidence: Medium**

The initiative exists to close the gap between when a client experiences something at a branch and when the bank becomes aware of how that experience was perceived — making client sentiment measurable, actionable, and traceable at the point of interaction rather than inferred indirectly.

---

## 4. Business Problem

**Status: Pending (partial) | Confidence: Low**

**Reason for Pending status:** The supplied document explicitly states the underlying problem statement was developed during a prior discovery phase, but that discovery's findings are not included here. This section cannot be marked Draft-complete until that material is supplied.

**What is responsibly inferable in the interim** (Inferred, not Confirmed):
- Automated, event-triggered feedback tied to specific client moments does not appear to fully exist today.
- Frequency-control ("throttling") language implies a present risk of client fatigue or lack of coordination across existing outreach.
- The explicit need for escalation on "low scores or negative feedback" implies negative experiences may not currently be surfaced to branch management consistently or quickly.
- The stated benefit of "enriched touchpoint history" implies feedback is not currently well-integrated into the client's ongoing record.

**Not established:** current feedback volume/method, whether legacy survey tooling exists, or quantified evidence of the pain (response rates, escalation times, attrition linkage).

---

## 5. Business Objectives

**Status: Draft | Confidence: Medium**

1. Deploy an automated client feedback capability, active at every branch, triggered by defined pivotal client moments (teller transactions, servicing interactions, new account openings).
2. Sharpen the quality and precision of client experience insight collected at branches.
3. Enable swift, meaningful follow-up on client feedback, particularly negative or low-scoring experiences.
4. Surface unmet client needs and demand signals to inform future product and service decisions.
5. Improve visibility into recurring points of friction across client journeys.
6. Enrich the ongoing client record with touchpoint and sentiment history.

**Evidence:** Slide 2 (Objective, Benefits). None of the above carry a quantified target in the source — see Success Criteria.

---

## 6. Success Criteria

**Status: Pending | Confidence: Low**

**Reason for Pending status:** capabilities are named but no measurable thresholds are defined. The items below are qualitative indicators only, not acceptance-ready criteria:

- Feedback engine active and correctly triggering against each defined pivotal moment, across all branches.
- Outreach delivered via each client's preferred channel.
- Throttling demonstrably prevents over-surveying (ceiling not defined).
- Low-score/negative feedback reliably triggers escalation to the correct owner (response-time target not defined).
- Governance controls (opt-out, privacy, retention) functioning and auditable.
- Reporting available by branch, banker, interaction type, and time period.

---

## 7. Business Context

**Status: Draft | Confidence: Medium**

BankUnited's branch network generates client interactions across at least three distinct business moments named explicitly by the customer: teller transactions, servicing/support interactions, and new account opening. Each sits within a different business capability area (transaction processing, client servicing, account origination) and may currently be measured separately from an experience standpoint — this initiative is intended to unify feedback collection across all three.

Feedback collected is expected to become part of the client's broader record, positioning this initiative as connective tissue between a point-in-time interaction and the bank's longer-term relationship management of that client.

This sits within a regulated banking environment; explicit inclusion of governance, opt-out management, data privacy, and retention controls signals BankUnited treats client-data handling as first-class scope, not an afterthought. The specific regulatory framework is not named — see Open Questions.

---

## 8. Proposed Business Process

**Status: Draft | Confidence: Medium**

Described at business-process level only; no systems, vendors, or technical mechanisms are named.

1. **Client Interaction occurs** at a branch — a teller transaction, a servicing interaction, or a new account opening.
2. **The interaction is recognized as a qualifying business event** — one of the defined pivotal client moments.
3. **Outreach eligibility is determined** — the client's contact preference, opt-out status, and recent survey frequency are checked so the client is not over-surveyed.
4. **A survey is delivered** to the client on their preferred channel, using content appropriate to the interaction type.
5. **The client responds** (or does not); the response and its interaction context are captured.
6. **Feedback is analyzed and reported** — segmented by branch, banker, interaction type, and time period.
7. **Negative or low-scoring feedback is escalated** to the appropriate follow-up owner (e.g., branch management) for timely action.
8. **The feedback and interaction context are added to the client's ongoing record**, building a history of touchpoints to inform future servicing.

**Evidence:** Slide 3 (Solution Architecture Flow), restated in business-process terms.

---

## 9. Scope

**Status: Draft | Confidence: Medium**

### In Scope (Explicit)
- Defining and acting on pivotal client moments: teller transactions, servicing interactions, new account openings.
- Determining and honoring client channel preference (email, SMS, in-app).
- Configurable, role-specific survey content.
- Frequency/throttling controls.
- Secure association of feedback with interaction context.
- Reporting/analytics by branch, banker, interaction type, and time.
- Alerting and escalation for low scores/negative feedback.
- Governance: opt-out management, data privacy, retention controls.

### Out of Scope (Proposed — Pending Customer Confirmation)
*None of the following are stated exclusions in the source document. They are proposed, drawn from the boundary of what is explicitly described, and must be confirmed with the customer rather than treated as settled.*
- Client feedback triggered by interactions other than the three named pivotal moments (e.g., digital-only or call-center-wide contact not tied to a branch moment) — **unless** the "Client Feedback Engine" naming is intended to extend scope beyond branch interactions.
- Replacement or decommissioning of any pre-existing feedback/survey tooling — not addressed in the source.
- Final selection between an internally built solution and a third-party vendor — explicitly still an open decision, not a scoped outcome.
- Definition of quantified success targets (response rate, escalation SLA, throttling ceiling) — not yet established.

### Scope Ambiguities
- **Naming conflict:** "Branch interaction" (title) vs. "Client Feedback Engine" (diagram) — does scope extend beyond branch-originated interactions?
- **"Role-specific" survey templates** — unclear whether "role" refers to the client's role or the staff member's role (teller vs. banker).
- **"Servicing interaction" boundary** — unclear whether this means any client contact or only a resolved/closed interaction.

---

## 10. Stakeholders

**Status: Draft | Confidence: Medium (mixed — see individual entries)**

| Stakeholder | Role in Initiative | Basis |
|---|---|---|
| Branch Clients | Survey respondents; subject of the feedback being measured | Explicit |
| Branch Managers / Branch Operations | Recipients and actioners of escalation alerts on negative feedback | Explicit (escalation routing) |
| Bankers / Tellers | Subject of performance analytics ("insights by ... banker") | Explicit |
| IT Solutioning & Engineering | Document owner; presumed delivery-accountable function | Explicit (document header) |
| Digital Banking Team | Likely dependency owner for interaction/event data outside branch systems | Inferred (referenced via a separately dated, related diagram) |
| Compliance / Data Privacy function | Likely required approver for opt-out, privacy, and retention design | Inferred (governance requirements are explicit; named approver is not) |
| Product & Service Strategy function | Likely consumer of "unmet client needs" insight | Inferred (Benefits section) |

---

## 11. Business Terminology

**Status: Draft | Confidence: High (terms are verbatim from source)**

| Term | Definition (as used by customer) |
|---|---|
| Pivotal client moment | A defined trigger event — teller transaction, servicing interaction, or new account opening — that initiates feedback outreach |
| Client Contact Strategy | The logic for determining and using each client's preferred outreach channel |
| Survey Engine | The capability that generates configurable, role-specific survey content |
| Throttling | Frequency-control logic that prevents a client from being surveyed too often |
| Escalation | The workflow triggered by low scores or negative feedback that alerts a follow-up owner |
| Opt-out management | The governance capability allowing clients to withdraw consent from being surveyed |
| Touchpoint History | The retained record of client feedback and interaction context, stored against the client record |
| Insight & Action | The analytics, reporting, and alerting stage of the process |

---

## 12. Assumptions

**Status: Draft | Confidence: Medium**

### Confirmed (explicit in source)
- Scope is triggered specifically by teller transactions, servicing interactions, and new account openings.
- Outreach must support email, SMS, and in-app channels by client preference.
- Survey content must be configurable and role-specific.
- Throttling/frequency control is a required capability.
- Opt-out management, data privacy, and retention are required governance capabilities.
- The problem statement behind this initiative came from a prior discovery phase not included here.
- Build-vs-buy is explicitly named as a still-open "key consideration."

### Inferred (flagged for validation)
- No fully automated, event-triggered feedback mechanism currently exists at BankUnited branches.
- Negative/low-scoring feedback is not currently escalated to branch management consistently.
- Client feedback is not currently well-integrated into the ongoing client record.
- BankUnited leadership may already be leaning toward a build decision, notwithstanding the "still open" framing.
- An existing client record/relationship system already exists, into which this initiative's output is expected to feed.

---

## 13. Dependencies

**Status: Draft | Confidence: Medium**

- **Business:** reliable recognition of when a pivotal client moment occurs; ability to determine client channel preference and opt-out status; an existing client record able to receive touchpoint history.
- **Organizational:** branch management as escalation actioners; IT Solutioning & Engineering as owning function; coordination with adjacent digital banking/servicing teams generating qualifying moments.
- **External:** coordination with the bank's core banking/servicing relationships to the extent client-moment data originates outside branch systems.
- **Regulatory:** client data privacy and consent obligations; data retention obligations — specific framework not named, see Open Questions.

---

## 14. Risks

**Status: Draft | Confidence: Medium**

1. Undefined success measurement — no quantified KPIs or thresholds; risk of disputed success criteria at closure.
2. Build-vs-buy ambiguity presented alongside a pre-formed build-favoring recommendation — risk the decision is treated as settled before formal ratification.
3. Incomplete current-state understanding — discovery findings referenced but not supplied.
4. Client fatigue risk — throttling required but no frequency ceiling defined.
5. Cross-team coordination risk — dependency on data/events from outside branch operations (servicing, digital banking).
6. Regulatory exposure — governing framework for privacy/opt-out/retention not defined.
7. Possible duplication — unclear whether other client feedback mechanisms already exist elsewhere in the bank.
8. Scope-boundary risk — the branch-vs-client naming conflict could lead to a mismatch between what is built and what is expected.

---

## 15. Open Questions

**Status: Draft | Confidence: High (questions are directly traceable to identified gaps)**

### Critical
1. What were the specific findings of the discovery phase referenced in the document? The problem statement itself is not supplied.
2. Is build-vs-buy genuinely still open, or has BankUnited already reached an internal direction? Who has authority to ratify this decision?
3. Is scope limited to branch-originated interactions only, or does it extend further, as the "Client Feedback Engine" naming may suggest?

### High
4. What are the specific, quantified success metrics for this initiative (response rate target, escalation SLA, throttling ceiling)?
5. Does BankUnited currently operate any client feedback/survey mechanism this initiative should replace, supplement, or reconcile with?
6. What regulatory or internal compliance framework governs client data privacy, opt-out, and retention here?
7. What defines a "low score" or negative feedback for escalation purposes?

### Medium
8. Who are the confirmed business sponsor(s), and which stakeholder group consumes each output type (alerts vs. dashboards vs. strategic insight)?
9. Does "role-specific" survey content refer to the client's role or the staff member's role?
10. What precisely qualifies as a "servicing interaction" for trigger purposes — any contact, or only a resolved one?

### Low
11. What is the expected timeline and budget envelope, and is either tied to the build-vs-buy path chosen?
12. Are there existing SLAs for responding to a dissatisfied client that this capability must align to?

---

## 16. Business Specification Initialization Matrix

**Status: Draft | Confidence: High** — tracks every section of the master Business Specification template so nothing is silently skipped at this stage.

| # | Master Template Section | Status at This Stage | Owner / Reason |
|---|---|---|---|
| — | Document Information | Draft (partial) | Version/Author/Reviewers Pending — not supplied by customer |
| 1 | Executive Summary | Draft | This document |
| 2 | Scope | Draft | This document (In/Out/Ambiguities); final confirmation → BS-02 |
| 3 | Business Context | Draft | This document |
| 4 | Personas | Not Applicable (yet) | Deferred to BS-03 Stakeholder Analysis, which builds on Section 10 above |
| 5 | Feature Overview | Pending | Deferred to BS-05 Business Capability Discovery |
| 6 | Business Rules | Pending | Deferred to BS-05 / BS-11; candidate rules noted implicitly in Scope Ambiguities (throttling ceiling, escalation threshold) |
| 7 | Functional Requirements | Pending | Deferred to BS-11 Functional Requirements |
| 8 | User Flows | Pending | Deferred to BS-11/BS-12 (process-to-flow translation of Section 8 above) |
| 9 | Use Cases | Pending | Deferred to downstream use-case authoring stage |
| 10 | Screen Specifications | Not Applicable (yet) | Implementation-adjacent; explicitly out of scope for BS-01 per Mandatory Rules |
| 11 | Validation Rules | Not Applicable (yet) | Downstream of Business Rules (BS-05/BS-11) |
| 12 | Reports | Pending | Downstream — analytics/reporting scope noted in Section 9 (In Scope) |
| 13 | Notifications | Pending | Downstream — channel/delivery scope noted in Section 9 (In Scope) |
| 14 | Security Requirements | Pending | Governance items noted in Section 9/13; full definition deferred |
| 15 | Non-Functional Requirements | Not Applicable (yet) | Explicitly implementation-adjacent; out of scope for BS-01 |
| 16 | Integrations | Not Applicable (yet) | Implementation technology; explicitly excluded per Mandatory Rules |
| 17 | Data Requirements | Pending | Business entities implied (client record, touchpoint history) but not yet formally modeled |
| 18 | Acceptance Criteria | Pending | Blocked on Section 6 (Success Criteria) being quantified first |
| 19 | Risks | Draft | This document |
| 20 | Open Issues | Draft | This document (Section 15, as Open Questions) |
| 21 | Traceability Matrix | Not Applicable (yet) | Cannot be populated until Functional Requirements/Use Cases/Acceptance Criteria exist |
| 22 | Appendices | Not Applicable (yet) | No references, Figma links, or diagrams supplied to catalogue |

---

*Prepared per Clarium AISDLC BS-01 V2 methodology. Feeds BS-02 (Scope Discovery), BS-03 (Stakeholder Analysis), BS-04, BS-05 (Business Capability Discovery), BS-06 (Current State Analysis), BS-11 (Functional Requirements).*

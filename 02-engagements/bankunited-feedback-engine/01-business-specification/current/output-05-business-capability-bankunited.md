# BS-05 Output — Canonical Business Capability Model (CBCM)
## BankUnited — Branch Interaction / Client Feedback Engine

**Inputs used:** RFP; BS-01 V2; BS-02; BS-03 V2; BS-04 V2.
**CKB note:** as flagged in BS-04 V2, no Canonical Clarification Knowledge Base has been established in this run. Clarification questions below cross-reference prior BS-xx IDs directly instead.

---

## A. Canonical Business Capability Register

| Capability ID | Capability Name | Definition | Business Outcome | Source | Evidence Level | Status |
|---|---|---|---|---|---|---|
| CAP-001 | Event-Driven Triggers | The ability to recognize a Pivotal Client Moment (TERM-001) and initiate the feedback process | Feedback capture begins at the moment it is most relevant | Slide 2 | High | Confirmed |
| CAP-002 | Client Contact Strategy | The ability to determine and use a client's preferred outreach channel | Outreach reaches the client through the channel they actually use | Slide 2 | High | Confirmed |
| CAP-003 | Survey Engine | The ability to generate configurable, role-specific survey content | Feedback captured is relevant to the specific interaction type | Slide 2 | High | Confirmed |
| CAP-004 | Frequency Controls | The ability to limit how often a given client is surveyed | Clients are not fatigued or alienated by excessive outreach | Slide 2 | High | Confirmed |
| CAP-005 | Integration Layer | The ability to securely capture interaction context from core/branch systems | Feedback is grounded in accurate interaction context | Slide 2 | High | Confirmed |
| CAP-006 | Analytics & Reporting | The ability to produce insight segmented by branch, banker, interaction type, and time period | Patterns and friction points become visible to the business | Slide 2 | High | Confirmed |
| CAP-007 | Alerting & Escalation | The ability to trigger follow-up on low-scoring or negative feedback | Negative experiences receive timely human attention | Slide 2 | High | Confirmed |
| CAP-008 | Governance & Compliance | The ability to manage opt-out, data privacy, and record retention for client feedback data | Client feedback data is handled lawfully and per client preference | Slide 2 | High | Confirmed |
| CAP-008a | Opt-Out Management | The ability for a client to withdraw consent from being surveyed | *(sub-capability of CAP-008)* | Slide 2, 5 | High | Confirmed |
| CAP-008b | Data Privacy Controls | The ability to protect client data used within the feedback process | *(sub-capability of CAP-008)* | Slide 2 | Medium — named directly, but with no further detail | Confirmed |
| CAP-008c | Record Retention Controls | The ability to govern how long client feedback data is retained | *(sub-capability of CAP-008)* | Slide 2 | Medium — named directly, but with no further detail | Confirmed |

**No capability beyond these eight (plus three sub-capabilities of CAP-008) is registered.** The five-stage flow (Client Interaction, Event Capture, Trigger & Orchestration, Survey Delivery, Insight & Action) is deliberately excluded here — BS-04 V2's Concept Catalog already classified these as **Business Process**, not Business Capability, and this register respects that classification rather than re-deriving it (Golden Rule 9).

---

## B. Capability Hierarchy

| Level 1 | Level 2 | Level 3 |
|---|---|---|
| CAP-001 Event-Driven Triggers | *(none evidenced)* | — |
| CAP-002 Client Contact Strategy | *(none evidenced)* | — |
| CAP-003 Survey Engine | *(none evidenced)* | — |
| CAP-004 Frequency Controls | *(none evidenced)* | — |
| CAP-005 Integration Layer | *(none evidenced)* | — |
| CAP-006 Analytics & Reporting | *(none evidenced)* | — |
| CAP-007 Alerting & Escalation | *(none evidenced)* | — |
| CAP-008 Governance & Compliance | CAP-008a Opt-Out Management, CAP-008b Data Privacy Controls, CAP-008c Record Retention Controls | *(none evidenced)* |

**Note on what was *not* treated as hierarchy:** the three named channels within CAP-002 (email, SMS, in-app) and the three named trigger types within CAP-001 (teller transaction, servicing interaction, account opening) are **not** modeled as Level 2 sub-capabilities. They are mutually exclusive variants of a single decision (which channel; which event type) rather than distinct, independently-ownable abilities — unlike CAP-008's three components, which are qualitatively different functions (a consent mechanism, a data-protection function, and a data-lifecycle function) that could reasonably be owned, tested, and prioritized separately. This distinction is a judgment call, stated explicitly rather than applied silently.

---

## C. Capability Classification Register

| Capability | Classification |
|---|---|
| CAP-001 Event-Driven Triggers | Core Business Capability |
| CAP-002 Client Contact Strategy | Supporting Capability |
| CAP-003 Survey Engine | Core Business Capability |
| CAP-004 Frequency Controls | Supporting Capability |
| CAP-005 Integration Layer | Supporting Capability |
| CAP-006 Analytics & Reporting | Reporting & Analytics Capability |
| CAP-007 Alerting & Escalation | Core Business Capability |
| CAP-008 Governance & Compliance | Governance Capability |
| CAP-008a Opt-Out Management | Compliance Capability |
| CAP-008b Data Privacy Controls | Compliance Capability |
| CAP-008c Record Retention Controls | Compliance Capability |

---

## D. Capability Scope Register

*Reconciled against BS-02's Scope Baseline Register (SC-001–SC-008).*

| Capability | In Scope | Out of Scope | Deferred | Pending Clarification |
|---|---|---|---|---|
| CAP-001–CAP-008, CAP-008a–c | ✓ (per BS-02, all eight SC items) | — | — | — |

**Important caveat carried from BS-02:** "In Scope" here reflects BS-02's baseline, in which all eight items were defaulted to Must-have because the customer gave no explicit prioritization (BS-02 CA-01, CQ-04). It does not mean the customer has confirmed all eight as equal-priority, non-negotiable scope — see Section K (Prioritization) below, which is deliberately not the same finding restated twice.

---

## E. Capability ↔ Business Objective Matrix

*Traced to BS-01 V2's six Business Objectives.*

| Capability | BS-01 Objective(s) | Note |
|---|---|---|
| CAP-001 | Objective 1 (deploy automated feedback tied to pivotal moments) | Direct |
| CAP-002 | Objective 1 | Supports deployment/delivery |
| CAP-003 | Objectives 1, 2 (sharpen insight quality) | Direct |
| CAP-004 | Objective 1 | Protects sustainable deployment |
| CAP-005 | Objectives 1, 2 | Supports both deployment and insight accuracy |
| CAP-006 | Objectives 2, 4, 5 (insight precision, product signals, friction visibility) | Direct, strongest multi-objective link |
| CAP-007 | Objective 3 (swift, meaningful follow-up) | Direct |
| CAP-008 (and CAP-008a–c) | **No direct link evidenced** | See below |

**Finding:** none of BS-01's six stated Business Objectives mention governance, compliance, privacy, or consent as a business outcome. CAP-008 is scoped as a required capability (BS-02, explicit in the RFP) but has no traceable business objective behind it in BS-01 — it reads as a constraint the solution must satisfy, not a stated outcome the business is trying to achieve. This is worth a clarification question rather than a forced mapping (see Section 8, Question 1).

---

## F. Capability ↔ Scope Traceability Matrix

| Capability | BS-02 Scope Item | Evidence | Status |
|---|---|---|---|
| CAP-001 | SC-001 Event-Driven Triggers | Slide 2 | Confirmed match |
| CAP-002 | SC-002 Client Contact Strategy | Slide 2 | Confirmed match |
| CAP-003 | SC-003 Survey Engine | Slide 2 | Confirmed match |
| CAP-004 | SC-004 Frequency Controls | Slide 2 | Confirmed match |
| CAP-005 | SC-005 Integration Layer | Slide 2 | Confirmed match |
| CAP-006 | SC-006 Analytics & Reporting | Slide 2 | Confirmed match |
| CAP-007 | SC-007 Alerting & Escalation | Slide 2 | Confirmed match |
| CAP-008 (+ 008a–c) | SC-008 Governance & Compliance | Slide 2 | Confirmed match — BS-02 treated this as one scope item; this document further decomposes it into three sub-capabilities without changing its scope status |

1:1 alignment across all eight — no capability exists without a BS-02 scope counterpart, and no BS-02 scope item is missing a capability.

---

## G. Capability Ownership Register

*Reused directly from BS-03 V2's Ownership Register (Section F) — not re-derived.*

| Capability | Business Owner | Operational Owner | IT Owner | Status |
|---|---|---|---|---|
| CAP-001 | Unknown | Unknown | Unknown | → Clarification (BS-03 F) |
| CAP-002 | Unknown | Unknown | Unknown | → Clarification (BS-03 F) |
| CAP-003 | Unknown | Unknown | Unknown | → Clarification (BS-03 F) |
| CAP-004 | Unknown | Unknown | Unknown | → Clarification (BS-03 F) |
| CAP-005 | Unknown | Unknown | Unknown | → Clarification (BS-03 F) |
| CAP-006 | Unknown | Unknown | Unknown | → Clarification (BS-03 F) |
| CAP-007 | Unknown | **Branch Manager (ROLE-001)** | Unknown | Only capability with confirmed operational ownership |
| CAP-008 (+ 008a–c) | Unknown | Unknown | Unknown | → Clarification (BS-03 GOV-002 — elevated priority, no compliance function named at all) |

---

## H. Capability Dependency Register

*Structural capability-to-capability reliance, evidenced by the explicit ordering in the Slide 3 flow. This is treated as reasonably direct evidence of dependency, not inference beyond the source — flagged explicitly as an interpretive step.*

| Dependent Capability | Depends On | Evidence |
|---|---|---|
| CAP-002 (Client Contact Strategy) | CAP-001 (Event-Driven Triggers) | Outreach cannot begin before a triggering moment is recognized (Slide 3 flow order) |
| CAP-003 (Survey Engine) | CAP-001 | Survey content is selected/sent as a consequence of a trigger firing (Slide 3) |
| CAP-006 (Analytics & Reporting) | CAP-003 | Analytics requires survey responses to exist first (Slide 3: Survey Delivery precedes Insight & Action) |
| CAP-007 (Alerting & Escalation) | CAP-006 | Escalation requires a scored/assessed response to determine "low score" status (Slide 3) |

**Not included, and why:** a plausible dependency of CAP-002 on CAP-008a (Opt-Out Management) — i.e., contact strategy should check opt-out status before sending — is not evidenced directly anywhere in the source. It is logically likely but not stated, so it is not asserted as a confirmed dependency here; it is instead raised in the Gap Register (M) and Clarification Questions.

---

## I. Capability Interaction Register

*Capability-to-actor business interactions, distinct from the sequencing captured in Section H.*

| Capability | Interacts With | Nature of Interaction |
|---|---|---|
| CAP-002 (Client Contact Strategy) | STK-001 (Branch Client) | Delivers outreach to the client |
| CAP-007 (Alerting & Escalation) | ROLE-001 (Branch Manager) | Delivers escalation alert for action |
| CAP-006 (Analytics & Reporting) | ROLE-002 (Banker) | Uses Banker as a segmentation dimension in reporting output |

No other capability-to-actor interaction is directly evidenced.

---

## J. Capability Maturity Register

*Only where evidenced — and one genuinely new finding emerged here.*

| Capability | Maturity | Evidence |
|---|---|---|
| CAP-001 (Event-Driven Triggers) | **New** | Slide 4, explicit: "This survey system differently from the regular ones, depends on intelligence to trigger it according to actions taken in Customer records — this is the catch and heavy lift of this solution." This directly implies "regular" (existing) survey systems already exist, and the event-driven, intelligence-based triggering is the new element. |
| CAP-003 (Survey Engine) | **Enhanced** (Medium evidence) | Same Slide 4 language suggests survey delivery mechanisms may already exist in some "regular" form; the role-specific, configurable, trigger-linked aspects are what's new |
| CAP-002, CAP-004, CAP-005, CAP-006, CAP-007, CAP-008 (+ sub-caps) | Unknown | No direct evidence of maturity status either way |

**This finding materially updates BS-02.** BS-02's CA-03 assumed "no pre-existing feedback/survey tool requires decommissioning," flagged entirely as an unconfirmed assumption with zero direct evidence at the time. Slide 4's "regular ones" phrasing is the first direct textual evidence that a pre-existing survey mechanism likely exists at BankUnited — it doesn't resolve BS-02 CQ-03, but it changes it from a speculative question to one with a specific textual anchor. See Clarification Question 2.

---

## K. Capability Prioritization Register

*Customer-stated prioritization only. Per Golden Rule ("do not assign MoSCoW yourself"), BS-02's Must-default is **not** restated here as if it were customer prioritization — that default was an estimation convenience, not a stated customer priority.*

| Capability | Status |
|---|---|
| CAP-001 through CAP-008 (+ sub-caps) | **Pending Clarification** — no customer-stated prioritization exists anywhere in the source |

---

## L. Capability Risk Register

*Evidenced risks only; no proposed solutions.*

| Risk | Affects | Evidence |
|---|---|---|
| Six of eight capabilities (all except CAP-007) have no evidenced owner of any kind | Ownership, Readiness | BS-03 Ownership Register |
| CAP-008 has no compliance/legal/privacy function named at all | Ownership, Readiness | BS-03 GOV-002 |
| No customer-stated prioritization exists for any capability | Scope, Readiness | Section K |
| Two divergent technical architectures appear in the source for the same capability set | Scope | BS-02 SR-002 |
| CAP-001/CAP-003 maturity is only partially evidenced (New/Enhanced vs. Unknown), and Slide 4 implies an existing "regular" survey system whose relationship to this initiative is undefined | Scope, Dependencies | Section J; BS-02 CQ-03 |
| A plausible dependency between CAP-002 and CAP-008a (opt-out check before outreach) is not directly evidenced, leaving a design gap between two Confirmed capabilities | Dependencies | Section H, M |

---

## M. Capability Gap Register

| Gap Type | Capability(ies) Affected | Becomes Clarification |
|---|---|---|
| Missing ownership | CAP-001–006, CAP-008 (+ sub-caps) | Question 5 |
| Missing prioritization | All | Question 4 |
| Missing dependency confirmation | CAP-002 ↔ CAP-008a | Question 6 |
| Missing scope decision (sub-capability granularity) | CAP-008a/b/c — treated as one scope item in BS-02 but three sub-capabilities here; unclear if customer wants them tracked/prioritized independently | Question 3 |
| Missing business-objective linkage | CAP-008 (+ sub-caps) | Question 1 |

No missing capability *definition* gap is registered — all eight capabilities (and three sub-capabilities) have a clear definition directly from the source.

---

## N. Business Specification Updates

*Only permitted sections touched.*

- **Business Capability Model:** new section, Sections A–M above.
- **Scope Traceability:** Section F formalizes the CAP↔SC mapping BS-02 implied but didn't itself formalize as a capability model.
- **Business Context:** adds the CAP-008/Business-Objective gap (Section E finding) and the CAP-001/003 maturity finding (Section J) to BS-01 §7, without restating BS-01's narrative.
- **Open Questions:** adds Questions 1–6 below, cross-referenced to prior BS-xx origins where applicable.

---

## O. Appendix — NOT PART OF CONTRACTUAL SCOPE

**Candidate Future Capabilities**
- None evidenced. No forward-looking capability beyond the eight scoped here is suggested anywhere in the source.

**Capability Consolidation Ideas**
- CAP-008a/b/c are presented here as three sub-capabilities for prioritization/ownership clarity; if the customer intends Governance & Compliance to be tracked and delivered as a single unit, these three could be recombined into CAP-008 without losing information, since none of the three has independent scope evidence beyond being named in the same sentence.

**AI Observations**
- BS-04 V2 did not register "Data Privacy Controls" or "Record Retention Controls" as standalone canonical terms — it folded both into TERM-009's definition. This document treats them as capability names sourced directly from the RFP's own language (Golden Rule 2), not as newly invented vocabulary, but recommends BS-04 be revisited to add corresponding TERM entries so the vocabulary model and capability model stay in sync. This is a sequencing gap between BS-04 and BS-05, not an error in either individually.
- Slide 4's "regular ones" reference (Section J) is a small phrase that turned out to carry real evidentiary weight for BS-02's CQ-03 — worth a broader re-read of BS-01 through BS-04 for any other similarly easy-to-miss single-sentence evidence before BS-06 (Current State Analysis) proceeds.

**Workshop Topics**
- Confirm the business objective behind Governance & Compliance (Question 1).
- Confirm whether a "regular" pre-existing survey system exists and its relationship to this initiative (Question 2).
- Prioritize CAP-001–008 (Question 4).

---

## 8. Clarification Questions

*Capability questions only, filtered for material delivery impact.*

1. What business objective does Governance & Compliance (CAP-008) serve — regulatory/risk-mitigation obligation, a stated client-trust/adoption outcome, or both? *(No BS-01 objective currently covers it.)*
2. Does BankUnited operate a "regular" survey system today, as Slide 4's phrasing implies? If so, does this initiative supplement, integrate with, or eventually replace it? *(cross-ref: BS-02 CQ-03, new evidence per Section J)*
3. Should Opt-Out Management, Data Privacy Controls, and Record Retention Controls (CAP-008a/b/c) be tracked, owned, and prioritized as three separate sub-capabilities, or as one combined Governance & Compliance capability?
4. What is the customer's own prioritization across CAP-001–008 — is a phased/MVP approach intended? *(cross-ref: BS-02 CQ-04, asked here at the capability level specifically because BS-02's Must-default cannot be reused as a substitute answer)*
5. Who owns each of CAP-001–006 and CAP-008 (Business/Operational/IT)? *(cross-ref: BS-03 Ownership Register, unresolved)*
6. Should Client Contact Strategy (CAP-002) be required to check opt-out status (CAP-008a) before sending any outreach — i.e., is this dependency real but simply undocumented, or not applicable?

---

## 9. Validation

| Validation Item | State | Rationale |
|---|---|---|
| No invented capabilities | Pass | All 8 capabilities (+3 sub-capabilities) trace directly to Slide 2's "In Scope Capabilities" list |
| Capability IDs only for evidenced capabilities | Pass | CAP-008a/b/c assigned IDs because each is individually named in the source text, not because a hierarchy was assumed |
| Capabilities separated from features | Pass | Channels (email/SMS/in-app) and trigger types (teller/servicing/account-opening) explicitly kept as features/parameters, not modeled as capabilities — reasoning stated in Section B |
| Capabilities separated from processes | Pass | The five-stage flow is excluded, per BS-04 V2's existing Process classification |
| Capabilities aligned with BS-02 scope | Pass | Section F, full 1:1 traceability |
| Canonical vocabulary reused from BS-04 | Partial | Achieved for CAP-001–CAP-008/CAP-008a; **not fully achievable** for CAP-008b/c, since BS-04 never registered those as standalone terms — flagged in Appendix as a BS-04 backfill recommendation rather than silently minted here |
| Ownership captured only where evidenced | Pass | Section G reuses BS-03's findings directly rather than re-deriving |
| Dependencies captured only where evidenced | Pass, with a noted interpretive step | Section H's four dependencies rest on the Slide 3 flow's explicit ordering, which is treated as direct evidence of sequence-dependency; this interpretive step is stated openly rather than presented as if it required no judgment |
| Business Specification updated only in permitted sections | Pass | Section N touches only Business Capability Model, Scope Traceability, Business Context, Open Questions |

---

*Prepared per Clarium AISDLC BS-05 methodology. Becomes the authoritative source for Functional Requirements, Feature Catalogue, Business Rules, Use Cases, User Journeys, UI Navigation, API Domains, Data Domains, Test Strategy, Release Planning, Product Roadmap, Team Topology, and future Enterprise Capability Maps / Microservice Boundaries.*

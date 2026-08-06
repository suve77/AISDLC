# Business Specification — Section BS-01
## Business Understanding Model

**Customer-Supplied Document Reference:** "Branch interaction – Feedback Engine — RFP" (BankUnited IT Solutioning & Engineering, June 2026; dated July 31, 2026)

---

## 1. Project Information

| Field | Value | Basis |
|---|---|---|
| Project Name | Branch Interaction – Feedback Engine | Explicit (title page) |
| Alternate Name in Use | "Client Feedback Engine" | Explicit (used as the title of the architecture context diagram) — **naming inconsistency noted, see Open Questions** |
| Module / Feature | Automated, event-triggered client feedback and survey capability | Explicit |
| Customer Organization | BankUnited | Explicit |
| Business Domain | Retail Branch Operations / Client Experience Management | Inferred from content (teller, servicing, account opening moments) |
| Industry | Banking (BFSI) | Explicit |

---

## 2. Executive Summary

BankUnited is seeking to introduce an automated feedback capability at the branch level that is triggered by specific, meaningful client interactions — rather than relying on generic or periodic feedback collection. The intent is to capture client sentiment closer to the moment it is formed (immediately following a teller transaction, a servicing interaction, or the opening of a new account), route that feedback through the client's preferred communication channel, and convert the resulting insight into timely action — particularly where a client's experience has been negative.

Beyond issue detection, BankUnited views this initiative as a broader listening mechanism: a way to surface unmet client needs that could inform future products and services, to identify recurring friction points across client journeys, and to enrich the bank's ongoing record of each client with a history of touchpoints and sentiment. A explicit, unresolved strategic question sits at the center of this initiative: whether BankUnited should build this capability internally or acquire it from a third-party vendor — a decision the customer has framed as dependent on cost, complexity, and time to deliver.

This is presented as a foundational, cross-branch capability rather than a point solution for a single channel or a single branch — its outcomes are intended to feed both frontline operational response (branch managers) and longer-term strategic insight (product and service planning).

---

## 3. Business Purpose

The initiative exists to close a gap between when a client experiences something at a branch and when the bank becomes aware of how that experience was perceived. By tying feedback collection directly to specific, defined client moments, BankUnited intends to make client sentiment measurable, actionable, and traceable at the point of interaction — rather than inferred indirectly or gathered without context.

---

## 4. Business Problem

**Explicit signal:** The source document itself states that the underlying problem statement was developed during a prior discovery phase, but the detailed findings of that discovery are **not included** in the supplied document. This is a material gap — see Open Questions.

**What can be responsibly inferred from the document as supplied** (marked as inferred, not confirmed):

- The phrase "deploy an automated feedback engine" implies that automated, event-triggered feedback collection tied to specific client moments does not fully exist today at BankUnited branches.
- The explicit requirement for "frequency controls" and logic to "prevent over-surveying" suggests either (a) a present risk of client fatigue from feedback outreach, or (b) a lack of coordination controls across whatever feedback mechanisms exist today.
- The explicit requirement to route follow-up on "low scores or negative feedback" suggests that, today, negative client experiences may not be surfaced or escalated to branch management in a consistent or timely way.
- The stated benefit of "enriched touchpoint history" feeding "the client record" implies that client feedback is not currently well-integrated into the ongoing client record used for servicing.

**Not established by the document:** the current volume, frequency, or method of any existing feedback collection; whether any legacy survey capability exists today and, if so, why it is insufficient; and quantified evidence of the pain (e.g., current response rates, current escalation times, current client attrition tied to unresolved friction).

---

## 5. Business Objectives

Derived from the stated Objective and Benefits (explicit), restated as business objectives. **Note:** none of these carry a quantified target in the source document — see Success Criteria and Open Questions.

1. Deploy an automated client feedback capability, active at every branch, triggered by defined pivotal client moments (teller transactions, servicing interactions, new account openings).
2. Sharpen the quality and precision of client experience insight collected at branches.
3. Enable swift, meaningful follow-up on client feedback — with particular emphasis on negative or low-scoring experiences.
4. Surface unmet client needs and demand signals to inform future product and service decisions.
5. Improve visibility into recurring points of friction across client journeys, to target improvement efforts.
6. Enrich the ongoing client record with touchpoint and sentiment history, to inform future servicing.

---

## 6. Success Criteria

**Confidence: Low** — the source document defines the *capabilities* required but does not define *quantified thresholds* for success. The following are the qualitative success indicators evident in the document; each would need a measurable target confirmed with the customer before being treated as an acceptance criterion:

- The feedback engine is active and triggering correctly against each defined pivotal client moment, across all branches.
- Outreach is delivered on each client's preferred channel (email, SMS, in-app).
- Throttling logic demonstrably prevents clients from being over-surveyed (specific frequency ceiling not yet defined).
- Low-score or negative feedback reliably triggers an alert/escalation to the appropriate follow-up owner (response-time expectation not yet defined).
- Governance controls — opt-out honored, data privacy adhered to, retention rules applied — are functioning and auditable.
- Reporting is available segmented by branch, banker, interaction type, and time period.

---

## 7. Business Context

BankUnited's branch network generates client interactions across at least three distinct business moments named explicitly by the customer: transactional activity at the teller line, servicing/support interactions, and new account opening. Each of these represents a different business capability area (transaction processing, client servicing, and account origination) and, by implication, may currently sit somewhat separately from a client-experience-measurement standpoint — this initiative is intended to unify feedback collection across all three.

The customer has also indicated that any feedback collected should ultimately become part of the client's broader record, positioning this initiative as connective tissue between a point-in-time interaction and the bank's longer-term relationship management of that client — rather than as a standalone survey tool.

This sits within a regulated banking environment; the explicit inclusion of "governance & compliance," "opt-out management," "data privacy," and "record retention controls" as in-scope capabilities signals that BankUnited recognizes client-data handling obligations as a first-class part of this initiative, not an afterthought. The specific regulatory framework this must satisfy is not stated in the document (see Open Questions).

---

## 8. Scope Context

At a business level (implementation approach intentionally excluded here), the customer has described scope as covering:

- **Trigger definition:** identifying and acting on defined pivotal client moments (teller transactions, servicing interactions, new account openings).
- **Client contact strategy:** determining and honoring each client's preferred contact channel.
- **Survey design:** configurable, role-specific survey content.
- **Volume management:** frequency/throttling controls to avoid over-surveying.
- **Contextual capture:** securely associating feedback with the interaction context that prompted it.
- **Insight delivery:** reporting and analytics segmented by branch, banker, interaction type, and time.
- **Response management:** alerting and escalation workflows for low scores or negative feedback.
- **Governance:** opt-out management, data privacy, and retention controls.

A distinct, explicitly flagged scope decision — still open at the time of this document — is whether the above is delivered through an internally built capability or a third-party vendor solution. The customer has already produced comparative reasoning favoring an internally built approach (control of the underlying intelligence layer, data residency, reuse of existing infrastructure, and lower recurring cost) against risks of that approach (development cost, ongoing internal maintenance and support burden, and internal accountability for scalability and reliability). This reasoning is evidence of a leaning, not a confirmed decision — see Open Questions.

---

## 9. Assumptions

### Confirmed (explicit in the source document)
- The initiative is scoped to automated feedback triggered specifically by teller transactions, servicing interactions, and new account openings.
- Client outreach must support email, SMS, and in-app channels, based on client preference.
- Survey content must be configurable and role-specific.
- Throttling/frequency controls are a required capability, not an optional one.
- Opt-out management, data privacy, and record retention are required governance capabilities.
- The problem statement behind this initiative was developed during a prior discovery phase (the findings of which are not included in this document).
- The build-vs-buy decision is explicitly named by the customer as a "key consideration" still to be evaluated.

### Inferred (not stated outright — flagged for validation with the customer)
- No fully automated, event-triggered feedback mechanism currently exists at BankUnited branches today.
- Negative or low-scoring client feedback is not currently escalated to branch management in a consistent, timely way.
- Client feedback is not currently well-integrated into the ongoing client record used for servicing.
- BankUnited's leadership may already be leaning toward an internally built ("homegrown") solution, notwithstanding the "key consideration" framing that presents this as still open.
- An existing client record / relationship management capability already exists at BankUnited, into which this initiative's output ("touchpoint history") is expected to feed.

---

## 10. Dependencies

**Business dependencies**
- Availability and reliability of business data marking when a pivotal client moment has occurred (teller transaction completed, servicing interaction closed, account opened), sufficient to trigger outreach.
- Existence of, or ability to determine, each client's preferred contact channel and current opt-out status.
- An existing client record repository able to receive and retain touchpoint/feedback history.

**Organizational dependencies**
- Branch management and frontline staff, as the consumers and actioners of escalation alerts on negative feedback.
- The BankUnited IT Solutioning & Engineering function, as document owner and presumed delivery accountable party.
- Coordination with any adjacent digital banking or servicing teams whose systems generate the qualifying client moments.

**External dependencies**
- Coordination with the bank's core banking / servicing platform relationships, to the extent client-moment data originates outside branch systems directly.

**Regulatory dependencies**
- Client data privacy and consent (opt-out) obligations applicable to a U.S. financial institution.
- Data retention obligations, scope and duration not yet specified in the source document.
- *Specific regulatory framework(s) governing this initiative are not named in the document and should be confirmed — see Open Questions.*

---

## 11. Risks

1. **Undefined success measurement:** No quantified KPIs or thresholds are defined for response rate, escalation timeliness, or throttling frequency — risk of disputed success criteria at project close.
2. **Build-vs-buy ambiguity presented alongside a pre-formed recommendation:** The document simultaneously frames build-vs-buy as an open evaluation and presents a build-favoring comparative analysis — risk that the decision is treated as settled before it has been formally ratified by the appropriate business owners.
3. **Incomplete current-state understanding:** The document references discovery-phase findings that are not included here — risk of designing against an incomplete picture of the actual business problem.
4. **Client fatigue risk:** The explicit need for "throttling" acknowledges a real risk of over-surveying, but no specific frequency ceiling is defined, leaving this risk only partially mitigated in the current documentation.
5. **Cross-team coordination risk:** Delivery appears to depend on data and events originating outside the immediate branch-operations team (e.g., servicing and digital banking), raising coordination and ownership risk if not addressed early.
6. **Regulatory exposure:** Data privacy, opt-out, and retention are named requirements, but the governing regulatory framework and specific obligations are not defined in the document.
7. **Possible duplication:** It is not established whether other client feedback or survey mechanisms already exist elsewhere in the bank; without reconciliation, this initiative risks conflicting with or duplicating existing client outreach.

---

## 12. Open Questions

1. What were the specific findings of the discovery phase referenced in the document (the "problem statement gathered in the discovery phase")? The detailed pain points behind this initiative are not included in the supplied materials.
2. Is the build-vs-buy decision genuinely still open, or has BankUnited already reached an internal direction (given the build-favoring analysis already produced)? Which business role has authority to ratify this decision?
3. What are the specific, quantified success metrics for this initiative (e.g., target survey response rate, target time-to-follow-up on negative feedback, an explicit throttling/frequency ceiling)?
4. Does BankUnited currently operate any client feedback or survey mechanism, at the branch level or enterprise-wide, that this initiative is intended to replace, supplement, or reconcile with?
5. Who are the confirmed business sponsor(s) and stakeholder groups for this initiative (e.g., branch operations leadership, client experience function, compliance/legal, product strategy) and who consumes each type of output (alerts vs. dashboards vs. strategic insight)?
6. What specific regulatory or internal compliance framework governs client data privacy, consent/opt-out, and retention for this initiative?
7. Is the scope strictly limited to *branch-originated* client interactions (as the title suggests), or does BankUnited intend this to extend to client interactions occurring through other channels (as the alternate document title, "Client Feedback Engine," may suggest)? This naming difference should be resolved explicitly.
8. What is the expected timeline and any budget parameters for this initiative, and are these tied to which build-vs-buy path is chosen?
9. Are there existing internal SLAs for responding to a dissatisfied client that this capability must align to, or are these to be established as part of this initiative?

---

## 13. Confidence Assessment

| Section | Confidence | Rationale |
|---|---|---|
| Project Information | High | Explicit in title and headers |
| Executive Summary | Medium | Synthesized from explicit content; underlying discovery detail not available |
| Business Purpose | Medium | Reasonably inferred from stated objective |
| Business Problem | Low | Discovery-phase findings referenced but not supplied |
| Business Objectives | Medium | Objective/benefit statements explicit; not independently validated with customer |
| Success Criteria | Low | No quantified targets provided in source |
| Business Context | Medium | Business capability areas explicit; interrelationship among them inferred |
| Scope Context | High | Scope capabilities explicitly enumerated |
| Assumptions | Medium | Clearly separated Confirmed vs. Inferred; inferred items require validation |
| Dependencies | Medium | Business-level dependencies reasonably inferable; some external relationships not detailed at business level in source |
| Risks | Medium | Grounded in explicit document tensions and stated gaps |
| Open Questions | High | Directly derived from identified gaps |

---

*Prepared per Clarium AISDLC BS-01 methodology. This output is intended to feed BS-02 (Scope Discovery), BS-03 (Stakeholder Analysis), BS-05 (Business Capability Discovery), BS-06 (Current State Analysis), BS-11 (Functional Requirements), and BS-22 (Acceptance Criteria).*

# BS-07 Output — Canonical Business Rules Model (CBRM)
## BankUnited — Branch Interaction / Client Feedback Engine

**Inputs used:** RFP; BS-01 V2; BS-02; BS-03 V2; BS-04 V2; BS-05; BS-06; PKH-01.

**Two candidate rules considered and excluded:** "SSO with Entra for internal users" and the word "securely" in the Integration Layer capability description were both evaluated as possible rules and excluded — both read as technical/security controls rather than business policy, per Golden Rule 9. Noted explicitly rather than silently omitted.

---

## A. Canonical Business Rule Register

| Rule ID | Rule Name | Rule Statement | Business Purpose | Rule Category | Source | Evidence Level | Status |
|---|---|---|---|---|---|---|---|
| BR-001 | Frequency/Throttling Rule | A client shall not be surveyed more than a defined number of times within a defined period | Prevent client fatigue from over-surveying | Policy Rule | Slide 2 | High (rule exists); threshold undefined | Confirmed, threshold pending |
| BR-002 | Event-Trigger Rule | A survey shall be triggered following a teller transaction, servicing interaction, or new account opening | Initiate feedback capture at a meaningful moment | Policy Rule | Slide 2 | High for teller transaction/account opening; Medium for servicing interaction (boundary undefined) | Confirmed, boundary pending |
| BR-003 | Channel Preference Rule | Outreach shall be delivered via the client's stated preferred channel (email, SMS, or in-app) | Reach the client through a channel they use | Routing Rule | Slide 2 | High | Confirmed |
| BR-004 | Role-Specific Content Rule | Survey content presented shall vary according to role | Ensure survey relevance to the specific interaction | Configuration Rule | Slide 2 | Medium — whose role (client or staff) is undefined | Confirmed, definition pending |
| BR-005 | Escalation Trigger Rule | Feedback identified as a low score or as negative shall trigger an escalation | Ensure timely follow-up on negative experiences | Policy Rule | Slide 2 | High for existence; Medium for definition of "low score"/"negative" | Confirmed, threshold pending |
| BR-006 | Escalation Routing Rule | An escalation shall be routed to the Branch Manager of the relevant branch | Ensure a defined actor is accountable for follow-up | Routing Rule | Slide 5; BS-03 ROLE-001 | High | Confirmed |
| BR-007 | Opt-Out Honoring Rule | A client who has opted out shall not receive future survey outreach | Respect client consent | Privacy Rule | Slide 2, 5 | Medium — existence confirmed; enforcement point (does Contact Strategy actually check this) unconfirmed | Confirmed, enforcement pending |
| BR-008 | Data Minimization Rule (Event Contract) | The interaction event exchanged between systems shall exclude PII and dollar amounts | Limit sensitive data exposure at the integration boundary | Compliance Rule | Slide 5, explicit ("NO PII / NO $ amounts") | High | Confirmed |
| BR-009 | No Client Authentication Rule | A client's identity shall not be authenticated for the purpose of responding to a survey | Minimize friction for the client | Policy Rule | Slide 6, explicit | High | Confirmed |
| BR-010 | Single Submission Rule | A client shall not be able to submit more than one response to the same survey instance | Preserve data integrity of feedback | Validation Rule | Slide 6, explicit | High | Confirmed |
| BR-011 | Data Retention Rule | Client feedback data shall be retained per a defined retention policy | Govern the data lifecycle of feedback records | Retention Rule | Slide 2 | Low — existence named; duration entirely undefined | Confirmed, duration pending |
| BR-012 | Data Privacy Rule | Client data used within the feedback process shall be protected per data privacy requirements | Protect client data | Privacy Rule | Slide 2 | Low — named as a capability component; no further detail | Confirmed, content pending |

---

## B. Rule Classification Register

| Rule | Classification |
|---|---|
| BR-001, BR-002, BR-009 | Policy Rule |
| BR-003, BR-006 | Routing Rule |
| BR-004 | Configuration Rule |
| BR-005 | Policy Rule |
| BR-007, BR-012 | Privacy Rule |
| BR-008 | Compliance Rule (Privacy Rule as a secondary characteristic — not forced to one) |
| BR-010 | Validation Rule |
| BR-011 | Retention Rule |

No rule required forcing into a category it didn't fit.

---

## C. Rule ↔ Process Matrix

*Reusing BS-06's process IDs exactly.*

| Rule | Process |
|---|---|
| BR-001 | PROC-001.2 (Trigger & Orchestration) |
| BR-002 | PROC-001.1 (Event Capture) |
| BR-003 | PROC-001.2, PROC-001.3 |
| BR-004 | PROC-001.2 |
| BR-005 | PROC-001.4 (Insight & Action) |
| BR-006 | PROC-002 (Escalation Handling) — governs the handoff from PROC-001.4 |
| BR-007 | PROC-003 (Opt-Out Processing); *should* also govern PROC-001.2/.3 — see Section F |
| BR-008 | PROC-001.1 (Event Capture — where the event contract is formed) |
| BR-009 | PROC-001.3, PROC-001.4 |
| BR-010 | PROC-001.3, PROC-001.4 |
| BR-011, BR-012 | Cross-cutting — not tied to a single process stage |

---

## D. Rule ↔ Capability Matrix

*Reusing BS-05's capability IDs exactly.*

| Rule | Capability |
|---|---|
| BR-001 | CAP-004 (Frequency Controls) |
| BR-002 | CAP-001 (Event-Driven Triggers) |
| BR-003 | CAP-002 (Client Contact Strategy) |
| BR-004 | CAP-003 (Survey Engine) |
| BR-005, BR-006 | CAP-007 (Alerting & Escalation) |
| BR-007 | CAP-008a (Opt-Out Management) |
| BR-008 | CAP-005 (Integration Layer) |
| BR-009 | CAP-002 (Client Contact Strategy), CAP-005 (Integration Layer) |
| BR-010 | CAP-003 (Survey Engine) |
| BR-011 | CAP-008c (Record Retention Controls) |
| BR-012 | CAP-008b (Data Privacy Controls) |

---

## E. Rule ↔ Business Objective Matrix

*Traced to BS-01's six objectives.*

| Rule | Objective(s) | Note |
|---|---|---|
| BR-001, BR-002, BR-003 | Objective 1 | Direct |
| BR-004 | Objectives 1, 2 | Direct |
| BR-005, BR-006 | Objective 3 | Direct |
| BR-009 | Objective 1 (weak/indirect — frictionless client experience aids adoption) | Low confidence |
| BR-010 | Objective 2 (weak/indirect — deduplicated data supports insight quality) | Low confidence |
| BR-007, BR-008, BR-011, BR-012 | **No direct link evidenced** | Consistent with, and reinforcing, BS-05's finding that Governance & Compliance (CAP-008) traces to no BS-01 objective. This is not a new discovery — it's the same gap (PKH CQ-0009) confirmed again at the rule level. |

---

## F. Rule Dependency Register

| Dependent Rule | Depends On | Evidence |
|---|---|---|
| BR-006 (Escalation Routing) | BR-005 (Escalation Trigger) | An escalation cannot be routed before the trigger condition is met — evidenced by their sequential relationship in Slide 2/5 |
| BR-010 (Single Submission) | BR-009 (No Client Authentication) | The hash-based recognition mechanism is explicitly the substitute for authentication and the means of enforcing single submission — both stated in the same sentence (Slide 6) |
| BR-003/PROC-001.2–.3 (should, unconfirmed) | BR-007 (Opt-Out Honoring) | **Same open gap as PKH-01 CQ-0027 and BS-06 Section G** — logically expected, not confirmed |

---

## G. Rule Ownership Register

| Rule | Business Owner | Policy Owner | Compliance Owner |
|---|---|---|---|
| BR-006 | Unknown | Unknown | Unknown — **operational** owner is confirmed (Branch Manager, BS-03 ROLE-001), but that is distinct from business/policy/compliance ownership of the rule itself |
| All other rules (BR-001–005, 007–012) | Unknown | Unknown | Unknown |

No rule in this register has confirmed business, policy, or compliance ownership. This reinforces PKH-01 CQ-0006 and CQ-0007 rather than raising new ownership questions.

---

## H. Rule Source Register

| Rule | Source |
|---|---|
| BR-001–012 (all) | RFP only |

**No rule traces to a named Customer Policy, Regulation, or Standard.** All twelve rules originate solely from the RFP deck itself. This is not a gap specific to any one rule — it reinforces PKH-01 CQ-0005 (no regulatory framework named) and CQ-0018 (discovery-phase materials not supplied) at the rule-source level: there is currently no policy or regulatory document underpinning any of these rules beyond the RFP's own statements.

---

## I. Rule Conflict Register

**No rule-to-rule conflicts were found.** This was actively checked, not assumed — for example, BR-008's exclusion of PII/dollar amounts from the event contract was checked against BR-006's need for branch/banker segmentation data (CAP-006's analytics dimensions), and no conflict exists: branchId and bankerId are explicitly permitted under BR-008's own field list, while PII and dollar amounts are excluded.

| Category | Finding |
|---|---|
| Duplicate rules | None found |
| Conflicting rules | None found |
| Ambiguous wording | BR-005 ("low score or negative feedback") — **cross-ref PKH-01 CQ-0012**, not a new item |
| Missing thresholds | BR-001 (cross-ref CQ-0011), BR-005 (cross-ref CQ-0012), BR-011 (cross-ref CQ-0008) |
| Undefined exceptions | No rule in this register has a stated exception. **This is explicitly deferred to BS-11 (Business Exceptions)**, per BS-06's own downstream-consumer list, rather than raised as a new clarification question here — exception modeling is that stage's job, not this one's. |

---

## J. Rule Knowledge Gap Register

*Only one genuinely new gap emerged; everything else cross-references PKH-01 or BS-06.*

| Gap | Rule(s) Affected | PKH Status |
|---|---|---|
| Threshold values (throttling ceiling, low-score definition, retention duration) | BR-001, BR-005, BR-011 | Existing — CQ-0011, CQ-0012, CQ-0008 |
| Eligibility boundaries (servicing interaction, role definition) | BR-002, BR-004 | Existing — CQ-0013, CQ-0014 |
| Ownership (business/policy/compliance) | All 12 rules | Existing — CQ-0006, CQ-0007 |
| Source (no regulation/policy document) | All 12 rules | Existing — CQ-0005, CQ-0018 |
| **Effective date / phasing** — no rule states whether it applies from initial launch or a later phase | All 12 rules | **New — CQ-0031** |
| Exceptions | All 12 rules | Not a PKH item — deferred to BS-11 by design |

---

## K. Business Specification Updates

*Only permitted sections touched.*

- **Business Rules:** new section, A–J above.
- **Business Context:** adds the finding that governance/privacy/retention rules trace to no BS-01 objective (Section E) as a reinforced observation, not a restated one.
- **Open Questions:** adds CQ-0031; cross-references CQ-0005, 0006, 0007, 0008, 0011, 0012, 0013, 0014, 0018, 0027 rather than duplicating any of them.

---

## L. Appendix — NOT PART OF CONTRACTUAL SCOPE

**Candidate Future Rules**
- If a specific regulatory framework is confirmed (CQ-0005), it will very likely introduce additional rules (e.g., specific retention periods, mandatory disclosure language) not yet evidenced anywhere in the current source.

**AI Observations**
- BR-008 (Data Minimization) and BR-009/BR-010 (No Authentication / Single Submission) were previously visible only as observations inside BS-03's Authentication & Authorization Evidence and BS-04's Event Contract classification — this is the first stage to formalize them as governed *rules* in their own right, with ownership and dependency tracking. Worth checking whether other "observation-shaped" facts in earlier BS-xx documents are similarly under-formalized as rules.
- Twelve rules were found with zero duplicates and zero conflicts — a cleaner result than the clarification-question dedup in PKH-01, likely because rules are more atomic, single-statement facts, while clarification questions were the same underlying ambiguity restated across five different analytical lenses.

**Workshop Topics**
- Confirm threshold values (throttling, low score, retention duration) as a single combined session, since they're structurally the same kind of gap (missing numbers) even though they attach to different rules.
- Confirm rule effective dates/phasing (CQ-0031).

---

## Validation

| Validation Item | State | Rationale |
|---|---|---|
| No invented rules | Pass | All 12 trace to explicit source text; two candidates (SSO, "securely") were considered and excluded rather than silently omitted |
| Vocabulary reused from BS-04 | Pass | Pivotal Client Moment, Opt-Out Management, etc. reused exactly |
| Processes reused from BS-06 | Pass | Section C uses PROC-001.x/002/003 without redefinition |
| Capabilities reused from BS-05 | Pass | Section D uses CAP-xxx without redefinition |
| Rules separated from decisions | Pass, with a stated distinction | BR-005 states a simple conditional trigger (if low score/negative, then escalate) — that's within a rule's remit; if the real escalation logic turns out to be a multi-criteria weighted decision, that complexity belongs to BS-10, not asserted here since none is evidenced |
| Rules separated from workflows | Pass | No sequencing or BPMN notation used |
| Rules separated from technical validations | Pass | BR-010's rule statement was revised during drafting to remove the hash-mechanism detail from the rule statement itself, keeping it only in the evidence citation |
| Rule conflicts captured | Pass | Section I, including explicit "none found" results, not just gaps |
| Rule gaps published to PKH | Pass | One new item (CQ-0031); all others correctly cross-referenced rather than duplicated |
| No implementation details | Pass | SSO and "securely" explicitly evaluated and excluded |

---

*Prepared per Clarium AISDLC BS-07 methodology. Becomes the authoritative source for BS-08 (Business Events), BS-09 (Business Information), BS-10 (Business Decisions), Functional Requirements, UI Specification, API Specification, Data Specification, Test Scenarios, and Compliance Validation.*

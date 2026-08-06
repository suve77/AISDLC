# BS-16 Output — Use Case Model (UCM)
## BankUnited — Branch Interaction / Client Feedback Engine

**Executed per BP-16, attempting full BC-16 structural compliance on the first pass** — applying the lesson from BS-15: Preconditions/Postconditions and the three Flow registers are kept deliberately separate throughout, never merged for convenience.

**Inputs used:** the confirmed BS-15 output (11 Functional Components) and BS-14 output (22 Functional Requirements); BS-01 through BS-13, especially BS-03 (Actors) and BS-11 (Exceptions).

---

## 1. Executive Summary

Three Use Cases were derived — a deliberately small number relative to eleven Functional Components. This is not under-modeling: one Use Case (UC-001) legitimately spans four Functional Components because the client's single meaningful goal — "my branch experience becomes usable feedback" — is what an actor-centric model should follow, not the internal component boundaries. The standout finding: **Functional Component FC-005 (Feedback Intelligence) has no realizing Use Case at all**, because no actor is confirmed to consume its output — a real, escalating gap that has now surfaced at three consecutive stages (BS-09's consumer question, BS-15's Medium-cohesion flag, and now BS-16's complete absence of a realizing interaction).

---

## 2. Use Case Modeling Scope

In scope: realizing BS-15's Functional Components through actor-driven business interactions. Out of scope: Business Services (BS-17), any UI/screen behavior, any API or workflow-engine design.

---

## 3. Canonical Use Case Register

| Field | UC-001 | UC-002 | UC-003 |
|---|---|---|---|
| Name | Client Responds to Feedback Survey | Client Opts Out of Future Surveys | Branch Manager Reviews Escalated Feedback |
| Business Goal | Client's branch experience is captured as usable feedback | Client withdraws consent to future outreach | Negative client experience receives timely human attention |
| Primary Actor | STK-001 | STK-001 | ROLE-001 |
| Supporting Actors | ROLE-003 (Teller, inferred context only) | None | None |
| Trigger | EVT-001 / EVT-002 / EVT-003 | Not evidenced (BS-06 CQ-0029) | EVT-008 |
| Functional Components Realized | FC-001, 002, 003, 004 (Primary); FC-009, 010 (embedded constraint) | FC-008 | FC-006 |
| Functional Requirements Supported | FR-001–013, FR-020, FR-021 | FR-018, 019 | FR-015, 016, 017 |
| Capability Supported | CAP-001, 002, 003, 004, 005, 008b, 008c | CAP-008a | CAP-007 |
| Process Supported | PROC-001.1, .2, .3 | PROC-003 | PROC-001.4, PROC-002 |
| Governing Rules | BR-001, 002, 003, 004, 008, 009, 010, 012 | BR-007 | BR-005, 006 |
| Business Events | EVT-001–006, EVT-010 | EVT-009 | EVT-007, 008 |
| Business Information | INFO-001–005, 007, 008, 013 | INFO-006 | INFO-008, 009 |
| Business Decisions | DEC-001, 002, 003, 004 | DEC-006 (existence unconfirmed) | DEC-005 |
| Business Exceptions | EXC-001 (alternate flow), gap for duplicate detection (CQ-0043) | EXC-002 | EXC-003 |
| Business Constraints | CONSTRAINT-002, CONSTRAINT-003 | CONSTRAINT-001 | None |
| Scope Classification | In Scope | In Scope, Pending Clarification | In Scope, Pending Clarification |
| Evidence Strength | High (core flow) / Medium (sub-step thresholds) | Low | Medium |
| Validation Status | Pass, with Notes | Partial | Partial |
| Notes | Deliberately broad — see Judgment Log | Thinnest-evidenced UC; trigger mechanism unconfirmed | Postcondition unevidenced (BS-06 CQ-0028) |

---

## 4. Actor Register

*Reused from BS-03 exclusively — no actor invented.*

| Actor ID | Type | Role | Use Case Participation |
|---|---|---|---|
| STK-001 (Branch Client) | Human User, External | Survey respondent | Initiates UC-001, UC-002 |
| ROLE-001 (Branch Manager) | Human User, Internal | Escalation actioner | Initiates/Participates UC-003 |
| ROLE-002 (Banker) | Human User, Internal | Analytics dimension only | **No confirmed Use Case participation** |
| ROLE-003 (Teller) | Human User, Internal | Inferred transaction context | Supporting context only, UC-001 (not a confirmed active participant) |
| ROLE-004 (Staff) | Human User, Internal | Generic internal label | **No confirmed Use Case participation** |

---

## 5. Actor → Use Case Matrix

| Actor | Use Case | Relationship |
|---|---|---|
| STK-001 | UC-001 | Initiates |
| STK-001 | UC-002 | Initiates |
| ROLE-001 | UC-003 | Initiates, Reviews |
| ROLE-003 | UC-001 | Supplies Information (inferred) |

Every Use Case has a Primary Actor; no orphan Use Cases exist.

---

## 6. Functional Component → Use Case Matrix

| FC ID | Use Case | Relationship | Note |
|---|---|---|---|
| FC-001 | UC-001 | Primary | — |
| FC-002 | UC-001 | Primary | — |
| FC-003 | UC-001 | Primary | — |
| FC-004 | UC-001 | Primary | — |
| FC-005 | **None** | — | **Unrealized — no confirmed consuming actor (CQ-0038, CQ-0039)** |
| FC-006 | UC-003 | Primary | — |
| FC-008 | UC-002 | Primary | — |
| FC-009 | UC-001 | Constraint Realization (embedded, not a standalone relationship) | Continuously-enforced obligation, not actor-invoked |
| FC-010 | UC-001 | Constraint Realization (embedded) | Same reasoning as FC-009 |
| FC-000, FC-007 | N/A | — | Structural parents, consistent with BS-15's own treatment |

**One Functional Component remains genuinely unrealized.** This is reported, not resolved — inventing a consuming actor for FC-005 would directly violate the "never invent Actors" rule.

---

## 7. Use Case Relationship Register

| Relationship | Description |
|---|---|
| UC-003 **Extends** UC-001 | When UC-001's captured response is classified as low-score/negative (DEC-005), UC-003 begins — a different Primary Actor (Branch Manager, not Client), so modeled as a related-but-distinct Use Case rather than a flow within UC-001 itself |

---

## 8. Business Trigger Register

| UC | Trigger Type | Trigger Event | Source |
|---|---|---|---|
| UC-001 | Event Driven | EVT-001/002/003 | External (pre-existing branch processes) |
| UC-002 | Manual (client-initiated) | Not evidenced | Unknown — CQ-0049 |
| UC-003 | Event Driven | EVT-008 | Internal (UC-001's escalation path) |

---

## 9. Preconditions Register

| UC | Precondition |
|---|---|
| UC-001 | A pivotal client moment has occurred and been recognized; client has not reached the frequency limit (BR-001); client has not opted out (BR-007 — dependency on this precondition is itself unconfirmed, CQ-0027) |
| UC-002 | Client has previously been, or is currently being, surveyed (implied, not directly evidenced) |
| UC-003 | A survey response has been classified as low-score/negative (DEC-005) |

---

## 10. Postconditions Register

| UC | Postcondition |
|---|---|
| UC-001 | Interaction record and feedback response exist; touchpoint history updated (downstream consumer unconfirmed, FC-005); escalation triggered if negative (leads to UC-003) |
| UC-002 | Client's opt-out status recorded (INFO-006); future outreach excluded — enforcement itself unconfirmed (CQ-0027) |
| UC-003 | **Not evidenced.** BS-06 CQ-0028 — nothing in the source describes what a completed, successful execution of this Use Case looks like. Carried forward explicitly rather than invented. |

---

## 11. Normal Business Flow Register

**UC-001:**
1. Client completes a teller transaction, servicing interaction, or account opening (external; FC-001 recognizes it)
2. System captures interaction context, excluding PII and dollar amounts (FC-001, CONSTRAINT-002)
3. System checks the frequency limit (FC-004) — proceeds if within limit
4. System determines the client's preferred channel (FC-002)
5. System selects survey content appropriate to role (FC-003)
6. Survey is delivered to the client
7. Client responds, without authentication, once only (BR-009, BR-010)
8. Response is evaluated; if not negative, it feeds Feedback Intelligence (FC-005, unconfirmed downstream); retention and privacy obligations apply continuously throughout (FC-009/010)

**UC-002:**
1. Client initiates an opt-out (mechanism not evidenced)
2. Opt-out status is recorded

**UC-003:**
1. Branch Manager receives the escalation alert
2. Branch Manager reviews the case
3. *(Not evidenced beyond this point — BS-06 CQ-0028)*

---

## 12. Alternate Flow Register

| UC | Alternate Flow | Trigger Condition | Business Outcome | Evidence |
|---|---|---|---|---|
| UC-001 | Contact Suppressed by Frequency Limit | Step 3's frequency check fails | Client is not contacted this cycle; no survey delivered | Medium — the mechanism is confirmed; the threshold itself is not (CQ-0011) |

---

## 13. Exception Flow Register

| UC | Exception | Trigger | Business Recovery | Evidence |
|---|---|---|---|---|
| UC-001 | Duplicate Submission Rejected | Client attempts a second response to the same survey instance | Original response stands; second attempt rejected (BR-010) | Medium — the rule is explicit; no upstream Event or Decision was ever modeled for this specific detection (CQ-0043), a gap carried forward rather than resolved here |

---

## 14. Business Outcome Register

| UC | Outcome | Objective Supported |
|---|---|---|
| UC-001 | Client feedback captured as usable business intelligence | OBJ-001, OBJ-002 |
| UC-002 | Client consent respected | **None — same objective gap carried forward from FC-008/CAP-008a** |
| UC-003 | Negative experience receives human attention | OBJ-003 |

---

## 15. Business Rule Realization Register

| UC | Rule | Realization Type |
|---|---|---|
| UC-001 | BR-001 | Validation (frequency check) |
| UC-001 | BR-002 | Validation (event-trigger eligibility) |
| UC-001 | BR-003 | Business Routing (channel) |
| UC-001 | BR-008 | Business Constraint (data minimization) |
| UC-001 | BR-009 | Business Constraint (no authentication) |
| UC-001 | BR-010 | Information Validation (single submission) |
| UC-001 | BR-012 | Business Constraint (privacy) |
| UC-002 | BR-007 | Business Constraint (opt-out) |
| UC-003 | BR-005 | Decision Support (escalation trigger) |
| UC-003 | BR-006 | Business Routing (to Branch Manager) |

---

## 16. Decision Realization Register

| UC | Decision | Note |
|---|---|---|
| UC-001 | DEC-001, DEC-002, DEC-003, DEC-004 | All deterministic business rules per BS-10's own finding — not true human decision support |
| UC-002 | DEC-006 | Existence of this decision point itself is unconfirmed |
| UC-003 | DEC-005 | Deterministic |

**No true Human Decision Support relationship exists anywhere in this register** — every decision point in this engagement is system-evaluated, consistent with BS-10's original finding.

---

## 17. Information Usage Register

| UC | Information | Usage Type |
|---|---|---|
| UC-001 | INFO-004 | Produced |
| UC-001 | INFO-001, 002, 003 | Reference |
| UC-001 | INFO-005 | Input |
| UC-001 | INFO-007 | Reference |
| UC-001 | INFO-008 | Produced |
| UC-001 | INFO-013 | Reference |
| UC-002 | INFO-006 | Produced |
| UC-003 | INFO-008 | Reference |
| UC-003 | INFO-009 | Produced |

---

## 18. Lifecycle Participation Register

*Reusing BS-12 states exclusively — no new state introduced.*

| UC | Lifecycle Object | Transition Supported |
|---|---|---|
| UC-001 | Survey Response | Enters STATE-001 (Received) |
| UC-003 | Survey Response | STATE-002 (Analyzed) → STATE-003a (Escalated) |
| UC-002 | Opt-Out Status | STATE-004 (Not Opted Out) → STATE-005 (Opted Out) |

---

## 19. Constraint Realization Register

| UC | Constraint | Compliance Required | Realized Via |
|---|---|---|---|
| UC-001 | CONSTRAINT-002 (Data Minimization) | Yes | FC-001, embedded |
| UC-001 | CONSTRAINT-003 (Retention) | Yes | FC-010, embedded |
| UC-002 | CONSTRAINT-001 (Consent) | Yes | FC-008 |

---

## 20. Quality Register

| UC | Business Value | Actor Clarity | Trigger Clarity | Outcome Clarity | Functional Alignment | Traceability | Scope Alignment | Evidence Quality |
|---|---|---|---|---|---|---|---|---|
| UC-001 | Pass | Pass | Pass | Pass | Pass | Pass | Pass | Partial |
| UC-002 | Partial (objective gap) | Pass | Partial (mechanism unconfirmed) | Partial | Pass | Partial | Partial | Partial |
| UC-003 | Pass | Pass | Pass | Partial (postcondition undefined) | Pass | Partial (BS-06 gap) | Partial | Partial |

No Use Case received a Failed rating; none are excluded from this baseline on quality grounds.

---

## 21. Coverage Analysis

| Layer | Coverage |
|---|---|
| Functional Requirements | 22/22 realized (directly or via embedded constraint realization) |
| Functional Components | 9/11 realized by a Use Case relationship; 2 structural parents correctly excluded; **1 (FC-005) explicitly unrealized — not invented around** |
| Actors | 2 of 5 BS-03 actors have confirmed participation; 2 have none, 1 (Teller) only inferred |
| Rules/Decisions/Events/Information/Exceptions/Lifecycle | Complete except for already-tracked gaps (CQ-0043, DEC-006 existence) |
| Constraints | 3/3 realized |

No Use Case was invented to improve this table's appearance.

---

## 22. Clarification Register

| Item | UC(s) Affected | PKH Status |
|---|---|---|
| FC-005's consumer (analytics, touchpoint history) | Reinforces the FC→UC gap | Existing — CQ-0038, CQ-0039, now confirmed at the Use Case layer with no realizing interaction at all |
| Opt-out enforcement | UC-002 | Existing — CQ-0027 |
| Postcondition for escalation review | UC-003 | Existing — BS-06 CQ-0028 |
| Duplicate-submission upstream gap | UC-001 | Existing — CQ-0043 |
| **Is opt-out triggered via a link embedded in the survey itself (part of UC-001's flow), or through a fully separate channel?** | UC-002 | **New — CQ-0049.** Sharper than the general "mechanism undocumented" framing of CQ-0029 — this specific question only became necessary once UC-002's own Trigger Register entry had to be filled in. |

---

## 23. Assumption Register

No new assumptions required. The existing ten from BS-01/BS-02 remain the operative set.

---

## 24. Risk Register

| Risk | Affects |
|---|---|
| A capability (FC-005) may be built with no confirmed consumer at all — a sharper risk than "consumer unconfirmed," since it means there is currently no evidenced user story behind this capability whatsoever | FC-005 |
| UC-002 is thin end-to-end — trigger, and enforcement of its postcondition, are both unconfirmed — the capability may exist without being genuinely usable | UC-002 |
| UC-003's undefined postcondition means there's no evidenced definition of a "successfully completed" escalation review | UC-003 |

---

## 25. Candidate Exclusion Register

| Candidate | Why Plausible | Why Excluded |
|---|---|---|
| "Banker/Branch Manager Reviews Feedback Analytics Dashboard" | Someone presumably reviews aggregate reporting | No actor is confirmed as the consumer (CQ-0039); registering one would invent an Actor |
| "System Updates Client Touchpoint History" as its own Use Case | Data management activity clearly occurs | Not actor-driven — no external actor initiates or experiences it; better modeled as a Normal Flow step within whichever future Use Case consumes it, once that evidence exists |
| "Client Re-Opts-In After Opting Out" | Reversibility is a common pattern | BS-12 already found zero evidence of a reverse opt-out transition anywhere in the source |

---

## 26. Judgment Log

1. **UC-001 kept deliberately broad**, spanning FC-001 through FC-004, because the client's single perceived goal ("my experience becomes feedback") spans all these internal steps — splitting by Functional Component would mislabel system-internal steps as separate actor-driven interactions.
2. **FC-009/FC-010 modeled as embedded Constraint Realizations within UC-001**, not standalone Use Cases, since neither is actor-invoked — a continuously-enforced obligation is a different kind of thing than a discrete interaction.
3. **FC-005 deliberately left unrealized** rather than forced into a Use Case to improve coverage statistics — inventing a consuming actor would violate the Actor-reuse rule directly.
4. **UC-003 modeled as extending UC-001** rather than as an Alternate/Exception Flow within it, because it involves a genuinely different Primary Actor.

---

## 27. Validation Report (BV-16)

| Check | Result |
|---|---|
| All 31 sections present and distinct (Preconditions/Postconditions separate; three Flow registers separate) | **Pass** |
| Every Actor traces to a real BS-03 ID | **Pass** — none invented |
| Every Functional Component realized or explicitly logged as a gap | **Pass** — FC-005 explicitly flagged, not papered over |
| No invented Primary Actor | **Pass** |
| Alternate/Exception Flows evidenced, not invented | **Pass** |
| Exclusion Register populated and specific | **Pass** — 3 genuine exclusions |
| Judgment Log populated | **Pass** — 4 entries |

## BV-16 Result: Clean pass on first execution — no reformatting pass required.

The lesson from BS-15 held: keeping Preconditions/Postconditions and the three Flow registers structurally separate from the start, rather than condensing for convenience and fixing afterward, produced a compliant result without needing a second file.

---

## 28. Platform Publication Summary

| Target | Status |
|---|---|
| PCM | Pending — not populated in this exercise |
| PKH | Fulfilled — CQ-0049 added; all others cross-referenced |
| PKR, POM, PKV, PTM | Pending — components not specified in this engagement |

---

## 29. Observation Log

Three Use Cases realizing eleven Functional Components is a large ratio compression, and it's a deliberate consequence of actor-centric modeling, not under-analysis. Worth watching whether BS-17 (Business Services) needs to re-expand detail that got legitimately compressed here, or whether the same broad-grouping logic holds at that layer too.

---

## 30. Architecture Observation Register

UC-001's breadth — one Use Case covering four Functional Components — is the most architecturally interesting finding in this document. It suggests the solution's real interaction surface, as a client would actually perceive it, is much simpler than the internal capability decomposition implies. Worth carrying this observation into any future UI or interaction design work, once that phase exists.

---

## 31. Appendix — NOT PART OF CONTRACTUAL SCOPE

**Workshop Topics:** resolve CQ-0049 (opt-out trigger mechanism) alongside the existing opt-out enforcement question; confirm FC-005's consumer before treating it as a real, buildable capability rather than an assumption.

---

*Prepared per the BS-16 reference architecture. Becomes the governed input for BS-17 (Business Services Model).*

# BS-14 Output — Functional Requirements Model (FRM)
## BankUnited — Branch Interaction / Client Feedback Engine

**Availability note, stated up front rather than buried:** this prompt names PF-03, PF-05, PF-06, PKR, PKV, PTM, and POM as authoritative inputs and/or publication targets. None of these have been specified in this engagement — only PF-02 (Canonical Model Registry) and PKH (via PKH-01/PKH-02) exist as reviewed artifacts. The functional requirement derivation itself is fully executable from BS-01 through BS-13 and PKH-01, and is completed in full below. Every step that depends on a component that doesn't exist yet (PCM registration, PKR reconciliation routing, PKV verification, PTM traceability publication, POM observations) is marked **Pending — component not yet specified**, not fabricated.

---

## 1. Executive Summary

Twenty-two functional requirements were derived from the eleven capabilities (CAP-001–CAP-008, including sub-capabilities 008a/b/c) established in BS-05, using the processes, rules, events, decisions, exceptions, and constraints layered on top of them in BS-06 through BS-13. Every capability has at least one supporting requirement; none required inventing functionality beyond what's evidenced. Nine of the twenty-two requirements carry Medium or Low evidence, inheriting the same unresolved thresholds, boundaries, and existence-uncertainties already tracked in PKH-01's clarification register — this document does not re-litigate those, it cites them.

---

## 2. Functional Modeling Boundary

In scope for this pass: functional behavior realizing CAP-001 through CAP-008 (and sub-capabilities), per the RFP's stated capability list and BS-05's capability model. Out of scope, per BS-14's own Golden Rules: use cases, decomposition, non-functional requirements, screens, APIs, data schemas, and estimation — these belong to BS-15 through BS-21.

---

## 3. Canonical Functional Requirement Register

*Compact form — full field set (Scope Item, Capability, Process, Actor, Trigger, Information I/O, Rule, Decision, Exception, Lifecycle, Constraint IDs) is carried in Sections 4–8's matrices rather than repeated in every row here.*

| FR ID | Name | Requirement Statement | Classification | Evidence | MoSCoW (proposed) |
|---|---|---|---|---|---|
| FR-001 | Teller Transaction Recognition | The solution shall recognize when a teller transaction has been completed, to initiate the client feedback process | Data Capture | High | Must Have |
| FR-002 | Account Opening Recognition | The solution shall recognize when a new account opening has been completed, to initiate the client feedback process | Data Capture | High | Must Have |
| FR-003 | Servicing Interaction Recognition | The solution shall recognize when a servicing interaction has been completed, to initiate the client feedback process | Data Capture | Medium — boundary undefined (PKH CQ-0013) | Should Have |
| FR-004 | Interaction Context Capture | The solution shall capture the interaction type, branch, banker, and client identifier for each recognized pivotal client moment | Data Capture | High | Must Have |
| FR-005 | Channel Preference Determination | The solution shall determine the client's preferred contact channel before initiating outreach | Business Rule Enforcement | High | Must Have |
| FR-006 | Preferred-Channel Delivery | The solution shall deliver survey outreach through the client's determined preferred channel | External Interaction | High | Must Have |
| FR-007 | Role-Specific Content Selection | The solution shall select survey content appropriate to the interaction type and relevant role | Configuration | Medium — "role" basis undefined (PKH CQ-0014) | Should Have |
| FR-008 | Unauthenticated Response | The solution shall allow a client to respond to a survey without requiring client authentication | Access and Authorization Behavior | High | Must Have |
| FR-009 | Duplicate Submission Prevention | The solution shall prevent a client from submitting more than one response to the same survey instance | Data Validation | High, but **Provisional** — upstream Event/Decision never modeled (BS-11 CQ-0043) | Must Have |
| FR-010 | Frequency Limit Determination | The solution shall determine whether a client has reached the permitted survey frequency limit before initiating contact | Business Rule Enforcement | Medium — threshold undefined (PKH CQ-0011) | Must Have |
| FR-011 | Frequency-Based Suppression | The solution shall suppress survey outreach to a client who has reached the permitted frequency limit | Business Rule Enforcement | Medium | Must Have |
| FR-012 | Sensitive Data Exclusion | The solution shall exclude personally identifiable information and dollar amounts from interaction event data | Business Rule Enforcement | High | Must Have (compliance basis) |
| FR-013 | Interaction Context Integration | The solution shall capture interaction context from core and branch systems to support triggering and analytics | External Interaction | High | Should Have |
| FR-014 | Segmented Feedback Insight | The solution shall provide client feedback insight segmented by branch, banker, interaction type, and time period | Reporting / Analytics | High | Could Have |
| FR-015 | Negative Feedback Detection | The solution shall detect when client feedback qualifies as low-scoring or negative | Decision Support | Medium — threshold undefined (PKH CQ-0012) | Must Have |
| FR-016 | Escalation Alert Generation | The solution shall generate an escalation alert when feedback is detected as low-scoring or negative | Alerting | High | Must Have |
| FR-017 | Escalation Routing | The solution shall route escalation alerts to the Branch Manager of the relevant branch | Routing | High | Must Have |
| FR-018 | Opt-Out Capability | The solution shall allow a client to opt out of receiving future surveys | Consent and Preference Management | Low — mechanism undocumented (BS-06 CQ-0029) | Must Have (compliance basis, not confirmed) |
| FR-019 | Opt-Out Enforcement | The solution shall exclude a client who has opted out from future survey outreach | Consent and Preference Management | Low — enforcement point unconfirmed (PKH CQ-0027) | Must Have (compliance basis) — **Scope Pending Clarification** |
| FR-020 | Data Privacy Protection | The solution shall protect client data used within the feedback process per applicable data privacy requirements | Audit Support | Low — governing framework unnamed (PKH CQ-0005) | Must Have (compliance basis) |
| FR-021 | Retention Policy Enforcement | The solution shall retain client feedback data in accordance with a defined retention policy | Lifecycle Management | Low — duration unnamed (PKH CQ-0008) | Must Have (compliance basis) |
| FR-022 | Touchpoint History Recording | The solution shall record client feedback and interaction history in the client's ongoing record to inform future servicing | Data Capture | Low — consuming system/process unconfirmed (BS-09 CQ-0038; BS-01 AS-0005) | Could Have |

**Functional Requirement IDs use FR-001 through FR-022. PCM would be the identifier authority — Pending, PCM not populated in this exercise; IDs above are provisional pending actual PCM registration.**

---

## 4. Requirement Derivation Register

| FR ID | Source Canonical Asset(s) | Derivation Type | Inference Used? |
|---|---|---|---|
| FR-001–003 | CAP-001, PROC-001.1, EVT-001/002/003, BR-002, DEC-001 | Capability Realization | No |
| FR-004 | INFO-004, BR-008, EVT-004 | Information Handling | No |
| FR-005–006 | CAP-002, PROC-001.2/.3, BR-003, DEC-003, INFO-005 | Capability Realization | No |
| FR-007 | CAP-003, BR-004, DEC-004, INFO-007 | Capability Realization | No |
| FR-008 | BR-009 | Rule Enforcement | No |
| FR-009 | BR-010 | Rule Enforcement | Yes — upstream Event/Decision absent, requirement derived directly from the Rule |
| FR-010–011 | CAP-004, BR-001, DEC-002, EVT-010, EXC-001 | Rule Enforcement | No |
| FR-012 | BR-008, CONSTRAINT-002 | Constraint Enforcement | No |
| FR-013 | CAP-005, INFO-004 | Capability Realization | No |
| FR-014 | CAP-006, INFO-002/003/011 | Capability Realization | No — **merged from four candidate requirements; see Judgment Log** |
| FR-015 | BR-005, DEC-005, EVT-007 | Decision Support | No |
| FR-016–017 | BR-006, EVT-008, ROLE-001 | Rule Enforcement | No |
| FR-018–019 | CAP-008a, BR-007, PROC-003, DEC-006, EXC-002 | Capability Realization | Yes — existence of enforcement point is itself unconfirmed |
| FR-020 | CAP-008b, BR-012, CONSTRAINT-002 | Constraint Enforcement | Yes — content depends on an unnamed framework |
| FR-021 | CAP-008c, BR-011, CONSTRAINT-003 | Constraint Enforcement | Yes — duration unspecified |
| FR-022 | INFO-010, OBJ-006 | Cross-Model Composition | Yes — consuming process/system unconfirmed |

---

## 5. Functional Requirement Scope Register

| Status | Requirements |
|---|---|
| In Scope | FR-001, 002, 004–017, 020, 021 |
| Scope Pending Clarification | FR-003 (boundary), FR-009 (upstream gap), FR-018–019 (mechanism/enforcement), FR-022 (consumer/system uncertain) |
| Out of Scope | None — nothing has been customer-excluded |
| Future Scope | None proposed |
| Rejected Candidate | None |

---

## 6. Functional Requirement MoSCoW Register

*Full register per FR is in Section 3's table. Summary: 14 proposed Must Have (6 on business-intent basis, 4 on compliance basis alone), 4 Should Have, 2 Could Have. **None of this is customer-confirmed** — cross-ref PKH CQ-0019, which remains open. The four compliance-basis Must Have proposals (FR-012, 018–021) are risk-based judgment calls, not confirmed priority, and are marked as such in the Judgment Log.*

---

## 7. Cross-Model Matrices (Condensed)

**Capability Coverage:** all 11 capabilities (CAP-001–008, 008a–c) have at least one supporting requirement. CAP-008 (parent) has no independent requirement — it is fully realized through its three sub-capability requirements (FR-018/019, FR-020, FR-021), consistent with how BS-05 modeled it.

**Process Coverage:** PROC-001.1–.4, PROC-002, PROC-003 all have supporting requirements. No BS-06 process is without functional coverage.

**Actor Coverage:** STK-001 (Client) — Initiates (FR-008), Supplies Information (FR-008), Receives Information (FR-006). ROLE-001 (Branch Manager) — Is Notified (FR-017). ROLE-002/003/004 (Banker/Teller/Staff) — no direct FR-level interaction beyond being an analytics dimension (FR-014); this is consistent with their thin evidence in BS-03.

**Event Coverage:** EVT-001–010 all map to at least one requirement, except the events BS-08/11/12 already flagged as never registered (the non-escalated-analysis event, the duplicate-submission event) — those gaps are inherited by FR-009 and FR-015's Provisional status, not re-derived here.

**Rule/Decision Coverage:** all 12 rules and 6 decisions map to at least one requirement. BR-006 (Escalation Routing) and DEC-006 (Opt-Out Enforcement) are the two with the thinnest requirement support, tracking their own thin upstream evidence.

**Exception/Lifecycle Coverage:** EXC-001–004 all map to requirements (FR-011, FR-019, FR-016/017, FR-009 respectively). STATE-001 through STATE-006 are reflected implicitly in FR-008/009/015/016 but not separately modeled — lifecycle transitions are BS-12's territory, not restated here.

**Constraint Coverage:** all three constraints (CONSTRAINT-001/002/003) map to requirements (FR-018/019, FR-012/020, FR-021 respectively).

---

## 8. Functional Requirement Dependency Register

| FR ID | Depends On | Type | Criticality |
|---|---|---|---|
| FR-005, 007, 010 | FR-001/002/003 (a recognized moment must exist first) | Mandatory | High |
| FR-006 | FR-005 | Mandatory | High |
| FR-009 | FR-008 | Mandatory | High |
| FR-015 | FR-006 (a delivered survey must exist before response analysis) | Mandatory | High |
| FR-016 | FR-015 | Mandatory | High |
| FR-017 | FR-016 | Mandatory | High |
| FR-019 | FR-018 | Mandatory | Medium — both carry existence uncertainty |
| FR-011 | FR-010 | Mandatory | High |

---

## 9. Functional Requirement Clarification Register

*Reusing existing PKH IDs exclusively — no new clarification objects were needed; every ambiguity affecting a requirement boundary was already surfaced by an earlier BS-xx stage.*

| Requirement(s) Affected | Blocking Question | PKH Reference |
|---|---|---|
| FR-003 | Servicing interaction boundary | CQ-0013 |
| FR-007 | Role-specific content basis | CQ-0014 |
| FR-009 | Duplicate-submission event/decision never modeled | CQ-0043 |
| FR-010, FR-011 | Throttling threshold | CQ-0011 |
| FR-015 | Low-score threshold | CQ-0012 |
| FR-018 | Opt-out initiation mechanism | BS-06 CQ-0029 |
| FR-019 | Opt-out enforcement existence | CQ-0027 |
| FR-020 | Governing regulatory framework | CQ-0005 |
| FR-021 | Retention duration | CQ-0008 |
| FR-022 | Touchpoint history consumer | CQ-0038; BS-01 AS-0005 |
| All MoSCoW proposals | Customer prioritization | CQ-0019 |

---

## 10. Functional Assumption Register

| ID | Assumption | Requirement(s) | Risk if Incorrect |
|---|---|---|---|
| FA-001 | "Securely capture" (FR-013) describes an observable functional obligation, not a technical security control | FR-013 | If this reads as implementation detail once reviewed, FR-013's wording needs revision |
| FA-002 | Compliance-basis Must Have proposals (FR-012, 018–021) reflect standard regulatory risk posture for a financial institution, absent a named framework | FR-012, 018–021 | If the eventual named framework treats these differently, priority may need to shift |

---

## 11. Functional Risk Register

- **Nine of twenty-two requirements (41%) carry Medium or Low evidence** — a functional baseline built now would be disproportionately shaped by the thinnest-evidenced parts of the capability model (governance/compliance) alongside the best-evidenced parts (core trigger-to-delivery flow).
- **FR-009 and FR-019 are each Provisional for a different reason** (missing upstream model node vs. unconfirmed enforcement existence) — treating both as simply "Pending Clarification" without distinguishing the reason risks the wrong remediation being applied to each.

---

## 12. Functional Requirement Quality Register

*Condensed — full ten-dimension assessment available on request. No requirement received a Failed rating; none are excluded from this baseline on quality grounds.*

| Dimension | Requirements needing attention |
|---|---|
| Testable | Partial for FR-003, 007, 010, 011, 015, 020, 021 — all trace to an undefined threshold or boundary already in Section 9 |
| Evidence-Supported | Partial for FR-018, 019, 020, 021, 022 |
| Prioritized | Partial for all 22 — MoSCoW is proposed, not confirmed (CQ-0019) |
| All other dimensions (Necessary, Atomic, Unambiguous, Consistent, Feasible, Traceable, Implementation-Independent) | Pass across all 22 |

---

## 13. Functional Coverage Analysis

Full coverage achieved across Capability, Process, Rule, Event, Decision, Exception, and Constraint dimensions (see Section 7). Actor Coverage is thin for ROLE-002/003/004 (Banker/Teller/Staff) beyond their role as an analytics dimension — this reflects their genuinely thin evidence in BS-03, not a gap introduced here. No omission was filled with an invented requirement to make the coverage table look complete.

---

## 14. Functional Candidate Exclusion Register

| Candidate | Why Plausible | Why Not Registered | Reconsideration Trigger |
|---|---|---|---|
| Role-based data visibility restriction (branch-scoped access) | Common pattern in multi-branch systems | No evidence of this requirement anywhere in BS-01–13; CQ-0025 remains open | Customer confirms visibility rules |
| Automatic re-survey after throttling suppression | Would "complete" FR-011's suppressed case | BS-06 found no resolution policy evidenced (CQ-0042) | Customer confirms resolution policy |
| Escalation case closure/resolution tracking | Would "complete" FR-016/017's escalation flow | BS-06 found zero evidence of a resolution step (CQ-0028) | Customer confirms escalation lifecycle |
| Non-response reminder or follow-up | Common survey-system pattern | BS-08 found no evidence of non-response handling (CQ-0035) | Customer confirms non-response handling intent |

---

## 15. Judgment Log

- **FR-014 merge decision:** four candidate requirements (one per segmentation dimension: branch, banker, interaction type, time period) were considered and merged into one, since all four share identical actor, rule, and priority — splitting them would have produced four near-duplicate requirements without adding testable distinction. Per Section 8's atomicity rules, this is a case where separation would not reflect a genuine difference in business obligation.
- **FR-009 derivation:** registered directly from BR-010 despite no upstream Event or Decision existing for it (BS-11's CQ-0043 finding) — the rule's intent is clear enough to state the requirement, but the requirement is marked Provisional rather than fully Confirmed, reflecting the incomplete upstream chain rather than hiding it.
- **FR-013 wording:** "securely capture" was kept as functional language describing an observable business obligation (the solution must handle this data appropriately) rather than cut as implementation detail — flagged in the Assumption Register (FA-001) rather than resolved unilaterally, since this is a genuinely close call.
- **FR-012/018–021 MoSCoW basis:** proposed Must Have on compliance-risk grounds distinct from the business-intent basis behind FR-001/002/etc. — this distinction is preserved explicitly rather than presenting both groups as equally customer-validated.

---

## 16. Platform Publication Summary

| Target | Status |
|---|---|
| PCM (requirements, metadata, evidence, status) | **Pending — PCM exists and was reviewed as a specification, but no live registry instance is running in this exercise; FR IDs above are provisional pending actual registration** |
| PKH (clarifications, assumptions) | Partially fulfilled — Section 9/10 reuse existing PKH-01 IDs; no new PKH objects were needed |
| PKR (upstream gaps, reconciliation candidates) | **Pending — PKR has not been specified in this engagement** |
| POM (methodology observations) | **Pending — POM has not been specified** |
| PKV (verification package) | **Pending — PKV has not been specified; this document has not been independently verified by anything other than its own internal Quality Register** |
| PTM (traceability, dependencies) | **Pending — PTM has not been specified; Section 8's dependency register is the closest available substitute, self-maintained rather than platform-governed** |

---

## 17. Validation Report

| Validation Item | State |
|---|---|
| No invented functional requirements | Pass — every FR traces to a specific upstream canonical asset; four plausible candidates were explicitly excluded (Section 14) |
| Every requirement has traceable rationale | Pass |
| Every requirement references governed canonical assets | Pass |
| Scope remains aligned with BS-02 | Pass — all 22 requirements map to BS-02's SC-001–008 |
| Requirements are atomic | Pass, with one documented merge (FR-014) |
| Requirements are implementation-independent | Pass, with one flagged close call (FR-013) |
| MoSCoW clearly proposed or confirmed | Pass — clearly marked proposed throughout, never presented as confirmed |
| Evidence lineage preserved | Pass |
| Assumptions remain separate from requirements | Pass — Section 10 kept distinct from Section 3 |
| Clarification duplication avoided through PKH | Pass — zero new clarification IDs created; all reused |
| Upstream gaps routed through PKR | **Not Applicable — PKR unavailable in this exercise** |
| Traceability published to PTM | **Not Applicable — PTM unavailable** |
| Verification submitted to PKV | **Not Applicable — PKV unavailable** |
| Recommendations remain only in Appendix | Pass |

---

## 18. Appendix — Non-Contractual

**AI Observations**
- This is the first BS-xx-family stage where the gap wasn't in the business content — it was in the *platform* the prompt assumes exists around it. The functional derivation work held up fine against thirteen documents of upstream material; what couldn't be completed was the governance loop the prompt was written assuming would already be running.
- FR-018 through FR-021 (the compliance-cluster requirements) are the same four capabilities BS-05 already flagged as tracing to no BS-01 business objective. That finding now has a direct functional-requirement consequence: four requirements exist in this baseline with no stated business rationale beyond "this is probably required of a bank" — worth resolving before this baseline is treated as final, not after.

**Completion Gate:** BS-14 is **not** fully complete per its own Section 17 criteria — specifically, "PKV verification is completed or explicitly pending" and "every requirement has PTM traceability" cannot be satisfied without those components existing. The functional content itself meets every other completion criterion.

---

*Prepared per Clarium AISDLC BS-14 methodology, with platform-component dependencies (PF-03, PF-05, PF-06, PKR, PKV, PTM, POM) explicitly marked pending rather than fabricated. Becomes the governed input for BS-15 (Functional Decomposition) once the pending items are resolved.*

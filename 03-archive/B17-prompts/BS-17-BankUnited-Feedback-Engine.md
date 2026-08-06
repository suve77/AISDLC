# BS-17 Output — Business Services Model (BSM)
## BankUnited — Branch Interaction / Client Feedback Engine

**Executed per BP-17**, correctly combining Rule & Decision Realization into one section (per BS-17's own structure) while keeping Consumer, Outcome, Boundary, Dependency, and Interaction as five separate sections (also per BS-17's own structure).

**Inputs used:** the confirmed BS-16 output (3 Use Cases) and BS-15 output (11 Functional Components); BS-01 through BS-14.

---

## 1. Executive Summary

Two Business Services were derived from three Use Cases. **FC-005 (Feedback Intelligence) remains unrealized for the fourth consecutive stage** — no Business Service exists for it, for the same reason no Use Case did: no confirmed consumer. One genuine cohesion tension surfaced: bundling client feedback capture and opt-out management into one service is held together primarily by a shared consumer, not a shared business outcome — rated Medium, not High, and logged as such rather than smoothed over.

---

## 2. Business Service Modeling Scope

In scope: grouping BS-16's three Use Cases into business-facing services. Out of scope: APIs, software services, integration architecture — all reserved for Solution Architecture.

---

## 3. Canonical Business Service Register

| Field | BSVC-001 | BSVC-002 |
|---|---|---|
| Name | Client Feedback Engagement Service | Client Experience Escalation Service |
| Business Purpose | Enable clients to provide feedback and manage consent to be surveyed | Ensure negative experiences receive timely human attention |
| Business Outcome | Client experience insight captured; preferences respected | Escalated cases reach the Branch Manager promptly |
| Service Description | The full client-facing relationship with the feedback mechanism — providing feedback and controlling participation | The operational response triggered when feedback qualifies as negative |
| Parent Business Service | None (root-level) | None (root-level) |
| Functional Components Realized | FC-001, 002, 003, 004, 008 (Primary); FC-009, 010 (embedded constraint) | FC-006 |
| Functional Requirements Supported | FR-001–013, 018, 019, 020, 021 | FR-015, 016, 017 |
| Use Cases Realized | UC-001, UC-002 | UC-003 |
| Capability Supported | CAP-001, 002, 003, 004, 005, 008a, 008b, 008c | CAP-007 |
| Process Supported | PROC-001.1, .2, .3, PROC-003 | PROC-001.4, PROC-002 |
| Primary Consumers | STK-001 (Customer type) | ROLE-001 (Internal Business User type) |
| Supporting Consumers | None confirmed | None |
| Inputs | External interaction events | INFO-008 (from BSVC-001) |
| Outputs | INFO-004, INFO-008, INFO-006 | INFO-009 |
| Governing Rules | BR-001, 002, 003, 004, 007, 008, 009, 010, 012 | BR-005, 006 |
| Decisions Supported | DEC-001, 002, 003, 004, 006 | DEC-005 |
| Events Supported | EVT-001–006, 009, 010 | EVT-007, 008 |
| Exceptions Managed | EXC-001, 002; gap for duplicate detection (CQ-0043) | EXC-003 |
| Constraints | CONSTRAINT-001, 002, 003 | None |
| Service Boundary | Excludes escalation response; excludes analytics/history consumption (FC-005, unrealized) | Excludes feedback capture itself; excludes case resolution (unevidenced) |
| Evidence Strength | High (core) / Low (opt-out specifics) | Medium |
| Validation Status | Pass, with Notes | Partial |
| Notes | Broadest, most-evidenced service; carries forward all UC-001/UC-002 gaps | Fully dependent on BSVC-001's output |

---

## 4. Business Service Hierarchy

Flat, two-service structure — no Business Domain layer or parent-child hierarchy is evidenced anywhere in the source. Both services sit at the same level.

---

## 5. Functional Component → Business Service Matrix

| FC ID | BSVC | Relationship |
|---|---|---|
| FC-001, 002, 003, 004, 008 | BSVC-001 | Primary |
| FC-009, 010 | BSVC-001 | Constraint Realization (embedded, consistent with BS-16) |
| FC-006 | BSVC-002 | Primary |
| **FC-005** | **None** | **Unrealized — fourth consecutive stage; no confirmed consumer (CQ-0038, CQ-0039)** |
| FC-000, FC-007 | N/A | Structural parents, consistent treatment |

---

## 6. Use Case → Business Service Matrix

| UC ID | BSVC | Business Value |
|---|---|---|
| UC-001 | BSVC-001 | Direct realization of the service's core purpose |
| UC-002 | BSVC-001 | Direct realization |
| UC-003 | BSVC-002 | Direct realization |

All three Use Cases assigned; no orphans.

---

## 7. Business Service Consumer Register

| BSVC | Consumer | Consumer Type | Primary/Secondary |
|---|---|---|---|
| BSVC-001 | STK-001 (Branch Client) | Customer | Primary |
| BSVC-002 | ROLE-001 (Branch Manager) | Internal Business User | Primary |

---

## 8. Business Service Outcome Register

| BSVC | Outcome | Objective Supported |
|---|---|---|
| BSVC-001 | Client feedback captured; consent respected | OBJ-001, 002 (feedback half); **None (opt-out half — same objective gap carried since BS-05)** |
| BSVC-002 | Negative experience receives human attention | OBJ-003 |

---

## 9. Business Service Boundary Register

| BSVC | Included | Excluded | Adjacent Service | Boundary Risk |
|---|---|---|---|---|
| BSVC-001 | Feedback capture, channel/frequency governance, opt-out | Escalation response, analytics/history consumption | BSVC-002 (dependency, not overlap) | None beyond the FC-005 gap, which sits outside both services entirely |
| BSVC-002 | Detection, alert, routing | Feedback capture itself, case resolution | BSVC-001 | Case-resolution boundary forced by absence of evidence, not a design choice |

**FC-005 does not fit within either service's boundary** — it isn't a boundary dispute between BSVC-001 and BSVC-002, it's a capability with no service home at all yet.

---

## 10. Business Service Dependency Register

| Source | Target | Type | Mandatory? |
|---|---|---|---|
| BSVC-002 | BSVC-001 | Business Information (needs a negative-feedback response to exist first) | Mandatory |

One dependency, one direction, no cycle.

---

## 11. Business Service Interaction Register

BSVC-001 provides negative-feedback cases to BSVC-002 for escalation response. Stated at business level only — no technical invocation described.

---

## 12. Business Information Exchange Register

| BSVC | Information | Usage Type |
|---|---|---|
| BSVC-001 | INFO-004, INFO-008, INFO-006 | Output |
| BSVC-001 | INFO-005, INFO-007, INFO-013 | Reference |
| BSVC-002 | INFO-008 | Input (from BSVC-001) |
| BSVC-002 | INFO-009 | Output |

---

## 13. Business Rule & Decision Realization Register

*One combined register, per BS-17's own structure.*

| BSVC | Rule(s) | Decision(s) | Realization Type |
|---|---|---|---|
| BSVC-001 | BR-001, 002, 003, 004, 007, 008, 009, 010, 012 | DEC-001, 002, 003, 004, 006 (all deterministic, per BS-10) | Enforcement + Decision Support |
| BSVC-002 | BR-005, 006 | DEC-005 (deterministic) | Enforcement + Decision Support |

No true human-judgment decision exists anywhere in this register, consistent with every prior stage's finding.

---

## 14. Business Exception Handling Register

| BSVC | Exception | Detection | Handling | Recovery |
|---|---|---|---|---|
| BSVC-001 | EXC-001 (Throttling) | Frequency check | Suppress contact | Client surveyed next eligible cycle (unconfirmed, CQ-0042) |
| BSVC-001 | EXC-002 (Opt-Out) | Opt-out status check | Exclude from outreach | N/A (permanent exclusion) |
| BSVC-001 | *Gap* (Duplicate submission) | Unclear — no Event/Decision ever modeled (CQ-0043) | Reject per BR-010 | N/A |
| BSVC-002 | EXC-003 (Negative Feedback) | Classification via DEC-005 | Escalate to Branch Manager | **Not evidenced beyond escalation itself** (BS-06 CQ-0028) |

---

## 15. Business Constraint Realization Register

| BSVC | Constraint | Compliance Required |
|---|---|---|
| BSVC-001 | CONSTRAINT-001 (Consent), CONSTRAINT-002 (Minimization), CONSTRAINT-003 (Retention) | Yes, all three |
| BSVC-002 | None | — |

---

## 16. Business Service Quality Register

| BSVC | Business Value | Service Cohesion | Boundary Clarity | Consumer Clarity | Functional Alignment | Traceability | Business Outcome | Evidence Quality |
|---|---|---|---|---|---|---|---|---|
| BSVC-001 | Pass | **Medium** | Pass | Pass | Pass | Partial | Partial (opt-out objective gap) | Partial |
| BSVC-002 | Pass | High | Pass | Pass | Pass | Partial (BS-06 gap) | Partial (postcondition undefined) | Partial |

Neither service failed quality assessment; neither is excluded from this baseline on quality grounds.

---

## 17. Business Service Coverage Analysis

| Layer | Coverage |
|---|---|
| Use Cases | 3/3 realized |
| Functional Components | 9/11 realized; **FC-005 explicitly unrealized** |
| Consumers | 2 distinct types (Customer, Internal Business User) |
| Rules/Decisions/Events/Information/Exceptions/Constraints | Complete except already-tracked gaps |

No service was invented to close the FC-005 gap.

---

## 18. Clarification Register

| Item | BSVC(s) Affected | PKH Status |
|---|---|---|
| FC-005's consumer | Neither service realizes it | Existing — CQ-0038, CQ-0039, now confirmed absent at the Business Service layer too |
| Opt-out enforcement, postcondition, duplicate detection | BSVC-001 | Existing — CQ-0027, CQ-0043 |
| Escalation resolution | BSVC-002 | Existing — BS-06 CQ-0028 |
| **Should Client Feedback Capture and Consent/Opt-Out Management be governed as one business service with one accountable owner, or as two separate services with distinct ownership?** | BSVC-001 | **New — CQ-0050.** This is a governance/ownership question that only becomes askable once "service" exists as a concept — BS-03's ownership gaps (CQ-0006/0007) never had a service boundary to ask this against before now. |

---

## 19. Assumption Register

No new assumptions required.

---

## 20. Risk Register

| Risk | Affects |
|---|---|
| BSVC-001's Medium cohesion — if feedback capture and opt-out management end up under different accountable owners (per CQ-0050), this service may need to split before Solution Architecture begins | BSVC-001 |
| FC-005 unrealized across four consecutive stages — risk that this capability gets built with no confirmed business purpose behind it at all, unless resolved before BS-18 formally records it as an orphaned artifact | FC-005 |
| BSVC-002 is entirely dependent on BSVC-001 with an unevidenced postcondition — the service can be said to notify, but not to resolve anything | BSVC-002 |

---

## 21. Candidate Exclusion Register

| Candidate | Why Plausible | Disposition |
|---|---|---|
| "Feedback Intelligence Service" (for FC-005) | A reporting/history capability plausibly deserves its own service | **Not excluded outright — deferred.** No Use Case or consumer exists yet to realize it. This is a genuine "pending future evidence" case, distinct from a rejected candidate. |
| Splitting BSVC-001 into separate Feedback Capture and Consent Management services | Different sub-purposes, per the Medium cohesion finding | Not split, for now — logged as a live, unresolved tension rather than a settled call |
| "Data Governance Service" (for FC-009/010) | Both are distinct compliance concerns | Excluded — neither has actor-driven realization; remain embedded constraints within BSVC-001, consistent with BS-16 |

---

## 22. Functional Service Judgment Log

1. **BSVC-001 bundles UC-001 and UC-002 under a shared primary consumer**, not a shared business outcome — Medium cohesion, explicitly rated and logged, mirroring the FC-005 treatment pattern established at BS-15.
2. **FC-005 left with no Business Service**, for the fourth consecutive stage, rather than inventing one to force coverage.
3. **FC-009/010 remain embedded Constraint Realizations within BSVC-001**, not their own service — continuity with BS-16's treatment, not a fresh decision.
4. **BSVC-002's dependency on BSVC-001 modeled strictly as Business Information type**, not asserted as any richer governance relationship the evidence doesn't support.

---

## 23. Validation Report (BV-17)

| Check | Result |
|---|---|
| All 27 sections present, correctly grouped (5 distinct + 1 combined, per BS-17's own structure) | **Pass** |
| Every Business Service traces to real BS-16 Use Cases | **Pass** |
| Every realized Functional Component traceable through to a service | **Pass** |
| FC-005 still explicitly logged as unrealized, not silently dropped | **Pass** |
| Cohesion ratings below High have a stated reason | **Pass** — BSVC-001's Medium rating explained in three places |
| Exclusion Register distinguishes rejected from deferred | **Pass** — FC-005's service explicitly marked deferred, not rejected |

## BV-17 Result: Clean pass on first execution.

---

## 24. Platform Publication Summary

| Target | Status |
|---|---|
| PCM | Pending |
| PKH | Fulfilled — CQ-0050 added |
| PKR, POM, PKV, PTM | Pending — components not specified in this engagement |

---

## 25. Observation Log

The compression ratio continues consistently: 2 services, 3 Use Cases, 11 Functional Components. This reflects a genuinely small, simple solution shape for this engagement, not progressive under-analysis — worth confirming this pattern holds or breaks once BS-18's full traceability view forces a check across all layers simultaneously.

---

## 26. Architecture Observation Register

The two-service structure has exactly one dependency, in one direction, with no cycle — a clean shape for whatever Solution Architecture eventually follows. If FC-005 is ever realized, it will most likely introduce a third service with no dependency back into either existing one, based on its current information flow (it consumes from BSVC-001 but nothing currently consumes from it).

---

## 27. Appendix — NOT PART OF CONTRACTUAL SCOPE

**Candidate Future Service:** "Feedback Intelligence Service" — realizing FC-005, once a consuming actor is confirmed.

**Workshop Topics:** resolve CQ-0050 (service-level ownership of feedback vs. consent) alongside the existing capability-level ownership questions; confirm FC-005's consumer before BS-18's traceability view has to formally record it as unrealized across the entire Functional Architecture.

---

*Prepared per the BS-17 reference architecture. Becomes the governed input for BS-18 (Functional Traceability Matrix).*

# BS-15 Output — Functional Decomposition Model (FDM)
## BankUnited — Branch Interaction / Client Feedback Engine

**Executed per the locked reference architecture pattern** (12-step sequence, condensation clause, evidence non-increase rule, independent status dimensions). **BC-15 field differences from BC-14** are noted inline rather than as a separate document, since the structural skeleton is already locked — only the Functional Component-specific fields (Parent, Level, Cohesion, Coupling, Reuse Candidate) are new relative to BC-14.

**Inputs used:** the confirmed, fully-compliant BS-14 output (22 requirements, FR-001–FR-022); BS-01 through BS-13; PKH-01.

---

## 1. Executive Summary

Ten Functional Components (plus one structural Root) were derived from BS-14's 22 requirements. Every requirement was assigned to exactly one primary component; zero orphans. Two deliberate judgment calls shaped this decomposition: merging FR-014 and FR-022 into one "Feedback Intelligence" component despite serving different audiences, and giving Governance & Compliance's three sub-components independent canonical IDs rather than lettered suffixes — a direct correction of the identifier-opacity issue found in earlier platform review.

---

## 2. Functional Decomposition Scope

In scope: organizing BS-14's 22 approved requirements into cohesive logical groupings. Out of scope: Use Cases (BS-16), Business Services (BS-17), and any technical architecture.

---

## 3. Canonical Functional Component Register

| FC ID | Name | Parent | Level | Responsibility | Objective(s) | Capability | Contained FRs | Cohesion | Coupling | Reuse Candidate | Evidence | Validation |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| FC-000 | Client Feedback Engine (Root) | — | Root | Overall capture, processing, and actioning of client feedback | OBJ-001–006 | CAP-001–008 | None (realized via children) | N/A | N/A | No | High | Pass |
| FC-001 | Interaction Recognition & Capture | FC-000 | L1 | Recognize a pivotal moment and capture accurate, minimized context | OBJ-001, 002 | CAP-001, 005 | FR-001, 002, 003, 004, 012, 013 | High | Low | Yes | High/Medium* | Pass |
| FC-002 | Client Contact Management | FC-000 | L1 | Determine and execute outreach via preferred channel | OBJ-001 | CAP-002 | FR-005, 006 | High | Medium | Yes | High | Pass |
| FC-003 | Survey Engine | FC-000 | L1 | Present content and capture a valid, non-duplicated response | OBJ-002 | CAP-003 | FR-007, 008, 009 | High | Low | Yes | Medium/High* | Pass, with Note |
| FC-004 | Frequency Governance | FC-000 | L1 | Protect clients from excessive outreach | OBJ-001 | CAP-004 | FR-010, 011 | High | Medium | Yes | Medium | Pass, with Note |
| FC-005 | Feedback Intelligence | FC-000 | L1 | Convert feedback into aggregate insight and individual client history | OBJ-002, 004, 005, 006 | CAP-006 | FR-014, 022 | **Medium** | Low | Partial | High/Low* | Partial |
| FC-006 | Escalation Management | FC-000 | L1 | Detect negative feedback and ensure timely human action | OBJ-003 | CAP-007 | FR-015, 016, 017 | High | Low | Yes | Medium | Pass, with Note |
| FC-007 | Governance & Compliance | FC-000 | L1 | Ensure consent, privacy, and retention obligations are met | **None** | CAP-008 | None (realized via children) | N/A | N/A | No | High | Pass |
| FC-008 | Consent Management | FC-007 | L2 | Allow and enforce client opt-out | None | CAP-008a | FR-018, 019 | High | Low† | Yes | Low | Partial |
| FC-009 | Data Privacy Protection | FC-007 | L2 | Protect client data per applicable requirements | None | CAP-008b | FR-020 | High | Low | Yes | Low | Partial |
| FC-010 | Data Retention Management | FC-007 | L2 | Retain feedback data per defined policy | None | CAP-008c | FR-021 | High | Low | Yes | Low | Partial |

*Mixed evidence within the component — see Section 6 for the specific breakdown. †Coupling rating reflects evidenced dependencies only; an unconfirmed dependency on FC-002 (CQ-0027) is not counted toward this rating, consistent with treating unconfirmed relationships as absent rather than assumed.

**Deliberate identifier choice:** FC-008/009/010 received independent sequential IDs rather than lettered suffixes (FC-007a/b/c). Hierarchy is expressed through the Parent field, not the ID string — a direct application of the identifier-opacity finding from the PF-02 review series to new work rather than repeating the CAP-008a/b/c pattern.

---

## 4. Functional Hierarchy

```
FC-000 (Root)
├── FC-001 Interaction Recognition & Capture
├── FC-002 Client Contact Management
├── FC-003 Survey Engine
├── FC-004 Frequency Governance
├── FC-005 Feedback Intelligence
├── FC-006 Escalation Management
└── FC-007 Governance & Compliance
    ├── FC-008 Consent Management
    ├── FC-009 Data Privacy Protection
    └── FC-010 Data Retention Management
```

Validated: one root · no circular references · no orphan components · parent-child consistency confirmed.

---

## 5. Functional Requirement → Component Matrix

| FR ID | FC ID | Relationship |
|---|---|---|
| FR-001–004, 012, 013 | FC-001 | Primary |
| FR-005, 006 | FC-002 | Primary |
| FR-007, 008, 009 | FC-003 | Primary |
| FR-010, 011 | FC-004 | Primary |
| FR-014, 022 | FC-005 | Primary |
| FR-015, 016, 017 | FC-006 | Primary |
| FR-018, 019 | FC-008 | Primary |
| FR-020 | FC-009 | Primary |
| FR-021 | FC-010 | Primary |

All 22 requirements mapped, zero orphans, zero duplicate ownership.

---

## 6. Functional Responsibility Register

| FC ID | Business Outcome | Triggering Event | Decisions Supported | Rules Supported | Exceptions Managed | Lifecycle Participation |
|---|---|---|---|---|---|---|
| FC-001 | Accurate, minimized interaction record exists | EVT-001, 002, 003 | DEC-001 | BR-002, BR-008 | — | — |
| FC-002 | Client reached via correct channel | EVT-004 (post) | DEC-003 | BR-003 | — | — |
| FC-003 | Valid, unique response captured | EVT-004 (post) | DEC-004 | BR-004, BR-009, BR-010 | EXC-004 (gap, FR-009) | STATE-001 |
| FC-004 | Client protected from over-contact | EVT-004 (post) | DEC-002 | BR-001 | EXC-001 | — |
| FC-005 | Feedback converted to usable intelligence | — | — | — | — | — |
| FC-006 | Negative feedback reaches a human promptly | EVT-007 | DEC-005 | BR-005, BR-006 | EXC-003 | STATE-002, 003a, 003b, 006 |
| FC-008 | Client consent respected | EVT-009 | DEC-006 | BR-007 | EXC-002 | STATE-004, 005 |
| FC-009 | Client data protected | — | — | BR-012 | — | — |
| FC-010 | Feedback data lifecycle governed | — | — (gap, CQ-0047) | BR-011 | — | — |

---

## 7. Functional Boundary Register

| FC ID | Excludes | Boundary Rationale |
|---|---|---|
| FC-001 | The underlying teller/servicing/account-opening business processes themselves | Confirmed external per BS-06's process-boundary finding — this component reacts to those processes, doesn't own them |
| FC-002 | Throttling decisions, content selection | Distinct responsibility (how vs. whether vs. what) |
| FC-003 | Escalation handling, analytics | Only survey mechanics, not what happens to the response afterward |
| FC-004 | Channel/content decisions | Only the frequency gate |
| FC-005 | Escalation action | Insight generation only, not urgent response |
| FC-006 | Case resolution/closure | Nothing evidences what happens after the alert (BS-06 CQ-0028) — boundary set at the alert, not extended past evidence |
| FC-008/009/010 | Each other's specific concern | Consent, data protection, and retention lifecycle are three distinct obligations, preserved at the granularity BS-05 already established |

**Shared responsibility, not a conflict:** FC-005 and FC-006 both consume INFO-008 (Survey Response) — this is intentional parallel consumption for different purposes (aggregate insight vs. urgent individual action), not a boundary overlap requiring resolution.

---

## 8. Functional Dependency Register

| Source | Target | Type | Mandatory? |
|---|---|---|---|
| FC-002 | FC-001 | Functional (needs interaction record) | Mandatory |
| FC-003 | FC-001, FC-002 | Functional | Mandatory |
| FC-004 | FC-001 | Functional | Mandatory |
| FC-005 | FC-001, FC-003 | Information | Mandatory |
| FC-006 | FC-003 | Information | Mandatory |
| FC-002 | FC-004 | Functional (sequencing — throttling should gate contact) | **Conditional, not confirmed as built** |
| FC-008 | FC-002 | Functional (opt-out should gate contact) | **Conditional, not confirmed as built — cross-ref CQ-0027** |

---

## 9. Functional Interaction Register

- FC-001 provides interaction context to FC-002, FC-003, and FC-004 for downstream decisioning.
- FC-003 provides response data to FC-005 (insight) and FC-006 (escalation) in parallel.
- FC-006 notifies ROLE-001 (Branch Manager) of escalated cases.
- FC-008's opt-out status should, but is not confirmed to, inform FC-002's contact decision.

All interactions stated in business language only — no technical invocation described.

---

## 10–11. Cohesion and Coupling Assessment (Summary)

**High cohesion:** FC-001, 002, 003, 004, 006, 008, 009, 010 — each addresses one clear responsibility with FRs sharing outcome, rule family, and actor context.

**Medium cohesion, explicitly logged:** FC-005 — merges bank-facing analytics with client-facing touchpoint history under one "turn feedback into intelligence" responsibility. This is the one component in this register where reasonable people could split rather than merge; see Judgment Log.

**Coupling:** mostly Low to Medium. The two highest-coupling risks are both *unconfirmed* dependencies (FC-002↔FC-004, FC-002↔FC-008) rather than confirmed tight coupling — meaning the real coupling risk here is uncertainty about whether a dependency exists at all, not excessive coupling between confirmed components.

---

## 12. Cross-Model Mapping Register

Every component traces back through BS-05 (Capability), BS-06 (Process), BS-07 (Rule), BS-08 (Event), BS-09 (Information), BS-10 (Decision), BS-11 (Exception), BS-12 (Lifecycle), BS-13 (Constraint), and BS-14 (Requirement) — see Sections 3 and 6 above for the full per-component citations. No component exists without this lineage.

---

## 13. Functional Coverage Analysis

| Layer | Coverage |
|---|---|
| Functional Requirements | 22/22 (100%) |
| Capabilities | 11/11 |
| Processes | All BS-06 processes touched |
| Rules | 12/12 |
| Events | 10/10 |
| Information | 12/13 (INFO-012, regulatory reference, not yet consumed by any component — reflects that no framework has been named, CQ-0005) |
| Decisions | 6/6 |
| Exceptions | 4/4 |
| Lifecycle States | 7/7 |
| Constraints | 3/3 |

No component was invented to improve this table. The one incomplete row (Information) reflects a real, already-tracked gap, not an omission introduced here.

---

## 14. Clarification Register

*One genuinely new item; all others cross-reference existing PKH entries.*

| Item | FC(s) Affected | PKH Status |
|---|---|---|
| Servicing-interaction boundary | FC-001 | Existing — CQ-0013 |
| Role-specific content basis | FC-003 | Existing — CQ-0014 |
| Duplicate-submission upstream gap | FC-003 | Existing — CQ-0043 |
| Throttling threshold | FC-004 | Existing — CQ-0011 |
| Consumer of analytics/touchpoint history | FC-005 | Existing — CQ-0039, CQ-0038 |
| Negative-feedback threshold | FC-006 | Existing — CQ-0012 |
| Opt-out mechanism/enforcement | FC-008 | Existing — BS-06 CQ-0029, CQ-0027 |
| Regulatory framework | FC-009 | Existing — CQ-0005 |
| Retention duration/decision | FC-010 | Existing — CQ-0008, CQ-0047 |
| **Does an opted-out client's historical interactions still count toward the frequency-limit calculation, or are they excluded entirely once opted out?** | FC-004, FC-008 | **New — CQ-0048.** This surfaced only from examining the interaction between two components together; neither BS-07 (throttling) nor BS-07 (opt-out) individually had reason to ask it. |

---

## 15. Assumption Register

No new assumptions were required to complete this decomposition. All ten assumptions from BS-01/BS-02 remain the operative set; none needed revision at the component level.

---

## 16. Risk Register

| Risk | Affects |
|---|---|
| FC-005's Medium cohesion rating — if analytics and touchpoint-history consumers turn out to be genuinely different stakeholder groups, this component may need to split before BS-16 realizes it into Use Cases | FC-005 |
| FC-002/FC-004 and FC-002/FC-008 sequencing dependencies are logically expected but not confirmed as built — if BS-16 models Use Cases assuming either dependency exists when it doesn't, the resulting interaction model will misrepresent actual behavior | FC-002, FC-004, FC-008 |
| FC-007 continues to carry no business-objective linkage — now a component-level finding, not just a capability-level one | FC-007, 008, 009, 010 |

---

## 17. Candidate Exclusion Register

| Candidate | Why Plausible | Why Excluded |
|---|---|---|
| "Notification Management" as its own component | Alerting could be seen as a distinct cross-cutting concern | Only one notification type is evidenced (the escalation alert); splitting it from Escalation Management would fragment one cohesive responsibility for no informational gain. Reconsider if a second, distinct notification type is evidenced. |
| Splitting Feedback Intelligence into two components (Analytics, Touchpoint History) | Different consumer audiences | Kept merged per the Medium-cohesion judgment call below — logged as a live tension, not resolved definitively |
| Merging Consent/Privacy/Retention into one "Data Governance" component | Would simplify the hierarchy | Would lose the distinct-concern granularity BS-05 already established without a compelling cohesion justification |

---

## 18. Judgment Log

1. **FC-000 (Root)** was added solely to satisfy BS-15's one-root hierarchy validation rule — it carries no independent business content. Administrative, not analytical, judgment.
2. **FR-014 and FR-022 merged into FC-005** — treating aggregate analytics and individual touchpoint history as two facets of one "feedback becomes usable intelligence" responsibility. This is a Medium-, not High-, confidence cohesion call, and is logged as the component most likely to need revisiting.
3. **FC-007/008/009/010 given independent IDs rather than lettered suffixes** — a deliberate methodological correction applying the identifier-opacity finding from the PF-02 reviews, not something BS-15's text required either way.
4. **FC-006's boundary explicitly stops at the alert**, excluding case resolution, because nothing evidences what happens afterward — a boundary decision forced by the evidence, not a gap in this analysis.
5. **FC-002↔FC-004 and FC-002↔FC-008 dependencies logged as Conditional, not Mandatory-confirmed** — consistent with treating unconfirmed relationships as genuinely unconfirmed rather than assumed, the same caution applied to this exact relationship at every earlier stage.

---

## 19. Validation Report (BV-15)

| Check | Result |
|---|---|
| Every FR assigned to a primary component | Pass — 22/22 |
| No orphan FRs | Pass |
| No component without business purpose | Pass (FC-000/FC-007 justified explicitly as structural, not invented business content) |
| Parent-child hierarchy valid | Pass |
| No circular decomposition | Pass |
| Cohesion acceptable | Pass, with one Medium explicitly flagged (FC-005) rather than hidden |
| Coupling justified | Pass — both elevated-risk couplings are correctly Conditional, not asserted as confirmed |
| Traceability complete | Pass |
| Exclusion register populated | Pass — 3 genuine exclusions |
| Judgment log populated | Pass — 5 entries |
| Clarifications correctly cross-referenced, one genuinely new | Pass |

**Overall: Pass**, with two explicit findings held open rather than smoothed over (FC-005's cohesion, the two Conditional dependencies) — a clean validation result is not the same claim as a fully resolved one, and this report doesn't conflate them.

---

## 20. Platform Publication Summary

| Target | Status |
|---|---|
| PCM | Pending — not populated in this exercise |
| PKH | Fulfilled — CQ-0048 added, all others cross-referenced |
| PKR | Pending — component not specified in this engagement |
| POM | Pending — component not specified |
| PKV | Pending — component not specified |
| PTM | Pending — component not specified |

---

## 21. Observation Log

This is the first stage requiring a structural Root component purely to satisfy a hierarchy-validation rule rather than to carry business content. Worth watching whether BS-16 through BS-21 need an analogous placeholder, or whether this was specific to BS-15's tree-shaped hierarchy model and won't recur in later stages that don't have the same "one root" requirement.

---

## 22. Architecture Observation Register

FC-001 and FC-003 are the cleanest components in this register — High cohesion, Low coupling, good reuse candidates. FC-005 is the one most likely to need re-decomposition once BS-16 or BS-17 exercises it against real, distinct consumer groups — worth flagging now, before that happens, rather than after.

---

## 23. Appendix — NOT PART OF CONTRACTUAL SCOPE

**AI Observations:** CQ-0048 (opt-out vs. throttling interaction) is a genuine example of the value of component-level decomposition — it's a question neither the Rule stage (BS-07) nor the Decision stage (BS-10) had structural reason to ask in isolation, and it only became visible by placing two components' dependencies side by side.

**Suggested Workshop Topics:** resolve CQ-0048 alongside the existing opt-out enforcement question (CQ-0027), since both concern the same underlying consent-checking behavior.

---

*Prepared per the locked BS-14/BP-14 reference architecture pattern, adapted for Functional Components. Becomes the governed input for BS-16 (Use Case Model).*

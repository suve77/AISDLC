# BS-20 Output — Architecture Resolution & Decision Model (ARDM)
## BankUnited — Branch Interaction / Client Feedback Engine

**Executed per BP-20.** This document consolidates every open item across BS-01 through BS-19 and PKH-01/02. Nothing here is resolved — this is the governance gate that makes the full scope of what remains open visible in one place, ending with a Freeze recommendation.

---

## 1. Executive Summary

Across the entire engagement: **50 clarification items, 10 assumptions, 7 customer decisions, and 23 deduplicated risks remain open. Zero have any customer response.** Six items carry Critical priority, including the build-vs-buy delivery model itself, the scope boundary, and two findings that only became visible at the Functional Architecture layer: three of six original business objectives have no realized capability behind them (BS-18), and fourteen of fifteen operational quality categories have zero evidenced expectation (BS-19). **The recommendation in Section 18 is Freeze Deferred** — the outstanding items are foundational, not peripheral, and a governing authority should ratify or override that recommendation with full visibility into why.

---

## 2. Architecture Resolution Scope

Consolidates: PKH-01/PKH-02 (BS-01–13's open items) and every Clarification/Assumption/Risk/Judgment register produced in BS-14 through BS-19. Does not resolve anything; does not modify any upstream artifact.

---

## 3. Architecture Resolution Register (Index)

| Category | Count | Status |
|---|---|---|
| Clarifications | 50 | All Open |
| Assumptions | 10 | All Open/Unconfirmed |
| Customer Decisions | 7 | All Open |
| Risks (deduplicated) | 23 | All Open |
| Validation Findings | 2 | Both corrected in-place (BS-18 citation gaps), not customer-facing issues |
| Reconciliation Candidates | 0 | PKR not specified in this engagement; nothing formally routed |
| Governance Issues | 3 | Carried from PKH-01 (CKB gap, BS-04 vocabulary gap, internal ownership gap) |

**Detailed registers by category follow in Sections 4–10.**

---

## 4. Assumption Register

| ID | Statement | Status |
|---|---|---|
| AS-0001–0005 | (BS-01 inferred assumptions: no automated mechanism exists / escalation not currently consistent / feedback not integrated into client record / leadership leaning toward build / client record system exists) | All Open |
| AS-0006 | All 8 capabilities equal priority for estimation | Open — directly tied to DR-0004 |
| AS-0007 | Scope is branch-only | Open — directly tied to DR-0002 |
| AS-0008 | No pre-existing survey system requires migration | **Open, confidence decreased** — BS-05's "regular ones" finding cuts against this |
| AS-0009 | Standard U.S. financial-privacy posture assumed absent a named framework | Open — tied to CQ-0005 |
| AS-0010 | Baseline estimate reflects build path only | Open — tied to DR-0001 |

No assumption has been confirmed, rejected, or formally accepted anywhere in this engagement.

---

## 5. Risk Register (Deduplicated)

*Consolidating ~34 raw risk mentions across PKH-01 and BS-14 through BS-19 into 23 distinct items — the same dedup discipline PKH-01 applied to BS-01–13, now applied one phase later.*

**Newly consolidated in this pass (6):**

| ID | Description | Consolidates | Priority |
|---|---|---|---|
| RK-0021 | CAP-006 (Analytics & Reporting) has never connected to a confirmed consumer or objective across six consecutive stages (BS-05 through BS-18) — three of six original business objectives (OBJ-004, 005, 006) currently have zero realized capability behind them | RK-0019, and the FC-005 mentions at BS-15, 16, 17, 18 | **Critical** |
| RK-0022 | Fourteen of fifteen canonical NFR categories have zero evidenced quality expectation — Solution Architecture would have almost no operational guardrails | New at BS-19 | **Critical** |
| RK-0023 | The Opt-Out/Consent capability has unconfirmed existence at every layer — trigger mechanism, enforcement point, and the decision itself — meaning it may not be genuinely operable even though it's confirmed in scope | CQ-0027, CQ-0029, CQ-0049, DEC-006's existence question | High |
| RK-0024 | Two citation gaps (EXC-004, STATE-003b) existed undetected across two stages before a dedicated cross-check found them | New at BS-18 | Medium (methodology, not business risk) |
| RK-0025 | Two logically-expected sequencing dependencies (Contact Strategy↔Opt-Out; Frequency Governance↔Contact) remain unconfirmed since BS-05 | RK-0018, extended at BS-15 | High |
| RK-0026 | Escalation case resolution has been flagged as unevidenced at every stage from BS-06 through BS-18 (6 consecutive stages) without resolution | RK-0013, persistence noted at BS-18 | High |

**Carried forward unchanged (17):** RK-0001–0012, RK-0014–0017, RK-0020 — full detail in PKH-01, referenced not restated here.

---

## 6. Dependency Register

| Dependency | Status |
|---|---|
| CQ-0003 depends on CQ-0002 (Client/Customer resolution depends on scope boundary) | Open |
| DR-0004 (MoSCoW) informed by DR-0001 (build vs. buy) | Open |
| RK-0025's two sequencing dependencies | Open, unconfirmed as built |

---

## 7. Clarification Register

All 50 items (CQ-0001 through CQ-0050) remain open with zero customer response, per PKH-02. Full detail resides in PKH-01 and each originating BS-xx stage; this register confirms none have changed status.

---

## 8. Customer Decision Register

*Decisions outside analyst authority — the AI proposes context and options, never resolves these itself.*

| ID | Decision | Options | Recommendation (informational only) | Status |
|---|---|---|---|---|
| DR-0001 | Build internally, or acquire/adapt a third-party solution | Build / Buy / Hybrid | Not made — RFP leans build without customer ratification | Open |
| DR-0002 | Scope boundary — branch-only, or the broader "Client Feedback Engine" scope | Branch-only / Enterprise-wide | Not made | Open |
| DR-0003 | Governance & Compliance tracked as one capability or three (Consent/Privacy/Retention) | One / Three | Not made — BS-15/17 modeled as three sub-components pending this decision | Open |
| DR-0004 | MoSCoW prioritization across all in-scope capabilities | Full scope / Phased | Not made — BS-02's all-Must was an estimation convenience, not a customer answer | Open |
| DR-0005 | "Client" or "Customer" as the single canonical term | Client / Customer / Both, distinctly | Not made | Open |
| **DR-0006** | **Should FC-005 (Feedback Intelligence) be built in this release at all, given no confirmed consumer exists, or deferred to a future phase?** | Build now / Defer | **New — the direct customer-facing question BS-18's finding demands** | Open |
| **DR-0007** | **Should Solution Architecture proceed using assumed/default operational targets, or must performance/availability/security/compliance expectations be customer-confirmed first?** | Proceed with defaults / Confirm first | **New — arising directly from BS-19's finding** | Open |

---

## 9. Validation Findings Register

| Finding | Source | Status |
|---|---|---|
| EXC-004 citation gap | BS-18 | Corrected in-place; not customer-facing |
| STATE-003b citation gap | BS-18 | Corrected in-place; underlying chain (FC-005) still broken |

---

## 10. Reconciliation Register

No entries — PKR has not been specified in this engagement (per the ongoing PF-03–06/PKH-PKR-PKV-PTM-POM naming ambiguity first flagged during platform review).

---

## 11. Resolution Ownership Register

No item in this entire register — across all 50 clarifications, 10 assumptions, 7 decisions, and 23 risks — has a confirmed named or role-level owner. This is itself the most pervasive single finding across the whole engagement: not one open item currently has anyone accountable for closing it.

---

## 12. Resolution Lifecycle Register

Every item in this document sits at **Registered** — the second of eight lifecycle stages (Identified → **Registered** → Assigned → Under Investigation → Customer Review → Resolved → Validated → Closed). None has progressed further, because no actual governance engagement (workshop, customer response, formal ownership assignment) has occurred yet in this engagement.

---

## 13. Resolution Traceability Register

Every item above traces to its originating BS-xx stage and canonical artifact IDs — see Sections 4–10 for the specific references; not repeated in full here to avoid duplicating content this document has already cited.

---

## 14. Resolution Dependency Register

See Section 6. No new dependencies beyond those already stated.

---

## 15. Resolution Readiness Register

| Category | Readiness |
|---|---|
| Clarifications | Pending — customer participation required for all 50 |
| Assumptions | Pending |
| Customer Decisions | **Blocked** — none can proceed without customer engagement, and several (DR-0001, DR-0002) block substantial downstream work |
| Risks | Pending — most require the same customer decisions to close |

---

## 16. Resolution Quality Register

| Quality Attribute | Assessment |
|---|---|
| Evidence Quality | Pass — every item traces to a specific source |
| Traceability | Pass |
| Business Impact Defined | Pass |
| Ownership Defined | **Failed — see Section 11** |
| Resolution Path Defined | Partial — options are framed; no path is chosen |
| Governance Complete | **Failed — no governance engagement has occurred** |

---

## 17. Architecture Readiness Assessment

| Dimension | Assessment |
|---|---|
| Clarifications | Partial — fully cataloged, zero resolved |
| Assumptions | Partial |
| Risks | Partial |
| Dependencies | Partial |
| Validation Findings | Complete — both found and corrected |
| Customer Decisions | **Pending** — 7 of 7 open, 2 newly identified this stage |
| Reconciliation | Not Applicable — component unavailable |
| Governance | **Pending** |

**Overall Readiness: Not Ready.**

---

## 18. Architecture Freeze Decision Register

| Field | Value |
|---|---|
| **Freeze Recommendation** | **Freeze Deferred** |
| Recommendation Date | This execution |
| Reviewing Authority | Not yet assigned — governing authority to be designated |
| Outstanding Critical Items | DR-0001 (build vs. buy), DR-0002 (scope boundary), CQ-0018 (discovery findings), CQ-0005 (regulatory framework), RK-0021 (3 of 6 objectives unrealized), RK-0022 (14/15 NFR categories missing) — **6 Critical items** |
| Outstanding High Items | DR-0003, 0004, 0005, 0006, 0007; RK-0023, 0025, 0026; and the majority of the 50 open clarifications |
| Accepted Risks | None — no risk has been formally accepted by any governing authority yet |
| Accepted Assumptions | None |
| Deferred Items | None formally deferred — FC-005's realization is a *candidate* for deferral pending DR-0006, not yet actually deferred |
| Customer Decisions Outstanding | 7 of 7 |
| **Recommendation Rationale** | Six Critical-priority items remain unresolved, and they are not peripheral details — DR-0001 determines the delivery model itself, DR-0002 determines the actual scope boundary, and RK-0021/RK-0022 mean roughly half the original business case and nearly all operational quality expectations currently have no realized or evidenced backing. Recommending anything short of Freeze Deferred would present this Functional Architecture as more settled than the evidence supports. This is a recommendation, not a final decision — the governing authority may ratify, override, or accept specific risks explicitly to move toward a conditional freeze. |

---

## 19. Clarification Consolidation Register

Fifty items, organized by the same four workshop tracks PKH-01 originally established (Business/Scope/Commercial; Organizational Responsibility & Access; Governance/Compliance/Data; Business Rules & Definitions), now with a fifth track added for items specific to the Functional Architecture phase (FC-005 realization, NFR gaps, citation corrections).

---

## 20. Assumption Validation Register

All 10 assumptions remain in their original state: **0 Confirmed, 0 Rejected, 0 Accepted, 0 Deferred.** AS-0008 is flagged with decreased confidence (per BS-05's finding) but has not been formally reclassified, since that reclassification itself would require customer input this engagement doesn't have.

---

## 21. Resolution Risk Assessment

| Item | Residual Risk if Left Unresolved |
|---|---|
| DR-0001 (build vs. buy) | Any estimate or design work proceeds on an unratified assumption |
| RK-0021 (FC-005/objectives) | A capability could be built end-to-end with no one ever confirming why |
| RK-0022 (NFR gap) | Solution Architecture would have to invent its own operational targets, reintroducing exactly the "unevidenced industry assumption" risk this whole methodology has resisted at every other stage |

---

## 22. Candidate Resolution Register

| Item | Candidate Resolution | Customer Decision Required? |
|---|---|---|
| DR-0006 (FC-005) | Defer to a future phase pending confirmed consumer, OR commission a short discovery pass specifically to identify the consumer before continuing | Yes |
| DR-0007 (NFRs) | Hold a short workshop naming even provisional performance/availability/security targets, OR explicitly accept proceeding without them as a known risk | Yes |

Options are proposed; no choice is made here.

---

## 23. Architecture Governance Judgment Log

1. **The Risk Register consolidation (Section 5) is the single most consequential judgment call in this document** — collapsing six stages of escalating FC-005 mentions into one item (RK-0021) required deciding that these were one evolving finding, not six distinct risks. This is logged explicitly because a different, equally reasonable analyst could have kept them separate to preserve the escalation history more granularly.
2. **DR-0006 and DR-0007 were added as new Customer Decisions** rather than folded into existing risk items, because both cross a threshold from "here is an open question" to "here is a decision only the customer can make" — a distinction worth holding deliberately rather than blurring.
3. **Every lifecycle stage was set to "Registered," not advanced further**, even where an item feels well-understood after five or six stages of analysis — understanding an issue thoroughly is not the same as it having been through actual governance, and this document does not conflate the two.

---

## 24. Validation Report (BV-20)

| Check | Result |
|---|---|
| All 27 sections present | **Pass** |
| No item marked Resolved/Validated/Closed without real governance evidence | **Pass** — every item sits at Registered |
| Deduplication genuine, traceable to named sources | **Pass** — Section 5's six consolidated items each cite their raw sources |
| Freeze recommendation cites specific Critical items | **Pass** — six named, not a vague impression |
| No customer decision made by the AI | **Pass** — Section 8 and 22 propose options only |

## BV-20 Result: Clean pass. The recommendation itself (Freeze Deferred) is the substantive finding, not a procedural one.

---

## 25. Platform Publication Summary

| Target | Status |
|---|---|
| PCM, PKR, POM, PKV, PTM | Pending — none specified |
| PKH | Fulfilled — full register consolidated, 2 new Customer Decisions added |

---

## 26. Observation Log

This is the first stage where "thorough analysis" and "governance readiness" visibly diverge — six stages of increasingly sharp findings about FC-005 did not, on their own, move that item any closer to resolution, because resolution requires a customer, not more analysis. Worth remembering this distinction explicitly if future stages ever feel tempted to treat depth of understanding as a substitute for actual decision-making.

---

## 27. Appendix — NOT PART OF CONTRACTUAL SCOPE

**For the governing authority's actual decision, not this document's:** Freeze Deferred is the evidence-based recommendation. A reasonable governing authority could instead choose Freeze Approved with Conditions by formally accepting specific risks (e.g., proceeding on the build assumption while treating DR-0001 as a fast-follow decision) — that would be a legitimate, different call, but it should be made explicitly, not arrived at by default.

---

*Prepared per the BS-20 reference architecture. Becomes the input for BS-21 (Living Master Functional Specification) — which, per its own governing rule, will consolidate whatever this document's disposition ends up being, without reinterpreting it.*

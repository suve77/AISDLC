# BS-10 Output — Canonical Business Decision Model (CBDM)
## BankUnited — Branch Interaction / Client Feedback Engine

**Inputs used:** RFP; BS-01 V2; BS-02; BS-03 V2; BS-04 V2; BS-05; BS-06; BS-07; BS-08; BS-09; PKH-01.

**Two candidates considered and excluded as "not decisions":**
- **Escalation Routing (BR-006)** — routing an escalation to the Branch Manager involves no evidenced choice among alternative recipients; only one destination is ever named. This is a deterministic rule application, not a decision point.
- **Analytics Segmentation (CAP-006)** — applying the branch/banker/interaction-type/time dimensions to reporting is a fixed, uniform application, not a branching choice.

Both are genuine rule/capability applications already covered in BS-06/07; registering them again as "decisions" would be padding, not extraction.

---

## A. Canonical Business Decision Register

| Decision ID | Decision Name | Business Purpose | Trigger Event | Governing Rule(s) | Information Evaluated | Business Outcome | Business Owner | Evidence Source | Evidence Level | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| DEC-001 | Interaction Eligibility Decision | Determine whether an occurring event qualifies as a defined pivotal client moment | EVT-001, EVT-002, EVT-003 | BR-002 | INFO-004 | Recognized (proceeds to EVT-004) or Not Recognized | Unknown | Slide 2, 3 | High for teller transaction/account opening; Medium for servicing interaction | Confirmed to occur; servicing-interaction boundary pending (cross-ref CQ-0013) |
| DEC-002 | Contact Eligibility Decision (Throttling) | Determine whether the client may be contacted now or must be suppressed | EVT-004 | BR-001 | INFO-013, plus **an unregistered client contact-history information object — see gap note** | Proceed to contact, or suppress (EVT-010) | Unknown | Slide 2 | Medium | Confirmed to occur; threshold and a required information input both pending |
| DEC-003 | Channel Selection Decision | Determine which channel to use for outreach | EVT-004 (post-eligibility) | BR-003 | INFO-005 | Channel selected (email/SMS/in-app) | Unknown | Slide 2 | High | Confirmed |
| DEC-004 | Survey Template Selection Decision | Determine which survey content to present | EVT-004 | BR-004 | INFO-007 | Template selected | Unknown | Slide 2 | Medium — basis for "role" undefined | Confirmed to occur; criteria pending (cross-ref CQ-0014) |
| DEC-005 | Escalation Decision | Determine whether feedback qualifies as low-score/negative | EVT-006 | BR-005 | INFO-008 | Escalate (→ EVT-007/008) or no escalation | Unknown | Slide 2 | Medium — threshold undefined | Confirmed to occur; threshold pending (cross-ref CQ-0012) |
| DEC-006 | Opt-Out Enforcement Decision | Determine whether a client should be excluded from contact due to opt-out status | EVT-004 (hypothesized) | BR-007 | INFO-006 | Proceed, or suppress entirely | Unknown | Not directly evidenced — inferred from BR-007's existence | Low | **Existence of this decision point is unconfirmed** — cross-ref CQ-0027 |

---

## B. Decision Classification Register

| Decision | Classification |
|---|---|
| DEC-001, DEC-002 | Eligibility |
| DEC-003 | Routing |
| DEC-004 | Configuration |
| DEC-005 | Routing (its outcome feeds what BS-11 will treat as an exception path — noted, not modeled here) |
| DEC-006 | Compliance |

---

## C. Decision ↔ Rule Matrix

| Decision | Rule |
|---|---|
| DEC-001 | BR-002 |
| DEC-002 | BR-001 |
| DEC-003 | BR-003 |
| DEC-004 | BR-004 |
| DEC-005 | BR-005 |
| DEC-006 | BR-007 |

---

## D. Decision ↔ Process Matrix

| Decision | Process |
|---|---|
| DEC-001 | PROC-001.1 |
| DEC-002, DEC-003, DEC-004 | PROC-001.2 |
| DEC-005 | PROC-001.4 |
| DEC-006 | **Should be** PROC-001.2 — not confirmed, cross-ref CQ-0027 |

---

## E. Decision ↔ Event Matrix

| Decision | Event Relationship |
|---|---|
| DEC-001 | Triggered by EVT-001/002/003; produces EVT-004 if Recognized |
| DEC-002 | Triggered by EVT-004; produces EVT-010 if suppressed |
| DEC-003, DEC-004 | Triggered by EVT-004; feed into EVT-005 |
| DEC-005 | Triggered by EVT-006; produces EVT-007/EVT-008 if escalated |
| DEC-006 | Would be triggered by EVT-004 if confirmed to exist; no evidenced resulting event |

---

## F. Decision ↔ Information Matrix

| Decision | Information Evaluated |
|---|---|
| DEC-001 | INFO-004 |
| DEC-002 | INFO-013, plus the unregistered contact-history object (see Section J) |
| DEC-003 | INFO-005 |
| DEC-004 | INFO-007 |
| DEC-005 | INFO-008 |
| DEC-006 | INFO-006 |

---

## G. Decision ↔ Capability Matrix

| Decision | Capability |
|---|---|
| DEC-001 | CAP-001 |
| DEC-002 | CAP-004 |
| DEC-003 | CAP-002 |
| DEC-004 | CAP-003 |
| DEC-005 | CAP-007 |
| DEC-006 | CAP-008a |

---

## H. Decision Ownership Register

| Decision | Business Owner | Operational Owner | Policy Owner |
|---|---|---|---|
| DEC-001–006 (all) | Unknown | Unknown | Unknown |

No decision in this register has confirmed ownership at any level. This reinforces PKH-01 CQ-0006/CQ-0007 rather than raising a new ownership question — every decision point in this system currently lacks an accountable owner, not just the capabilities and rules that feed it.

---

## I. Decision Dependency Register

| Dependent Decision | Depends On | Evidence |
|---|---|---|
| DEC-002, DEC-003, DEC-004 | DEC-001 resulting in "Recognized" | A contact/channel/template decision cannot meaningfully evaluate an interaction that was never recognized as a pivotal moment |
| DEC-005 | The chain DEC-001 → DEC-002 → DEC-003/004 completing successfully (i.e., EVT-006 occurring) | Feedback can't be evaluated before it exists |
| DEC-006 (if it exists) | Would need to precede DEC-003 | Logically, opt-out suppression should happen before channel selection — **not asserted as an evidenced dependency, only a hypothesis contingent on DEC-006's existence being confirmed** |

---

## J. Decision Knowledge Gap Register

*One genuinely new gap — and it's a gap in an upstream stage's model, not just this one.*

| Gap | Decision(s) Affected | PKH Status |
|---|---|---|
| Servicing interaction boundary | DEC-001 | Existing — CQ-0013 |
| Throttling threshold | DEC-002 | Existing — CQ-0011 |
| Role definition (client vs. staff) | DEC-004 | Existing — CQ-0014 |
| Low-score threshold | DEC-005 | Existing — CQ-0012 |
| Opt-out enforcement existence | DEC-006 | Existing — CQ-0027 |
| Decision ownership | All | Existing — CQ-0006, CQ-0007 |
| **BS-09 never registered a "Client Contact History" information object, yet the Throttling decision (DEC-002) cannot function without one** | DEC-002 | **New — CQ-0041.** This is a gap in BS-09's model, surfaced only because BS-10 needed to name every input a decision actually requires. Worth a light BS-09 addendum, not just a new question. |

---

## K. Business Specification Updates

*Only permitted sections touched.*

- **Business Decisions:** new section, A–J above.
- **Business Context:** notes that zero of six decisions have any confirmed ownership at any level — a stronger and more specific version of the general ownership gap already tracked.
- **Open Questions:** adds CQ-0041; cross-references CQ-0006, 0007, 0011, 0012, 0013, 0014, 0027 rather than duplicating any of them.

---

## L. Appendix — NOT PART OF CONTRACTUAL SCOPE

**AI Observations**
- Only one new gap surfaced this stage, versus four in BS-08 and five in BS-09. That's likely because decisions largely inherit their gaps from the rules and information they depend on, rather than introducing new gap surface of their own — worth watching whether this trend continues into BS-11/12, or whether it was specific to how thoroughly rules and information had already been mined.
- DEC-002's missing information input (client contact history) is the second time a downstream BS-xx stage has found a gap in an upstream one rather than in the RFP directly (the first being BS-08 finding BS-03's missing account-opening actor). This is worth treating as a recurring, expected behavior of the pipeline — later stages are structurally positioned to notice what earlier stages missed, precisely because they need more specific inputs than the earlier stage had reason to fully enumerate.

**Candidate Future Decisions**
- If Opt-Out Enforcement (DEC-006) is confirmed to exist as a real decision point, its exact position in the sequence (before or after Channel Selection) would need to be confirmed as part of that same conversation.

**Suggested Workshop Topics**
- Confirm what "client contact history" should track for throttling purposes (CQ-0041) — this is really a Business Information Model gap, and resolving it will likely require a BS-09 addendum alongside the decision-level answer.

---

## Validation

| Validation Item | State | Rationale |
|---|---|---|
| No invented business decisions | Pass | All 6 trace to evidence; 2 candidates (escalation routing, analytics segmentation) were explicitly considered and excluded as deterministic rule/capability applications rather than genuine choice points |
| Rules reused from BS-07 | Pass | Section C references BR-xxx without redefinition |
| Events reused from BS-08 | Pass | Section E references EVT-xxx without redefinition |
| Information reused from BS-09 | Pass, with a noted gap | Section F references INFO-xxx; DEC-002 exposed that one required input was never registered in BS-09 at all |
| Processes reused from BS-06 | Pass | Section D references PROC-xxx without redefinition |
| No decision tables | Pass | Purpose/trigger/rule/information/outcome captured in register form, not a conditions grid |
| No DMN | Pass | No DMN notation |
| No algorithms | Pass | Rules are referenced by ID; their threshold logic is not restated or invented here |
| No implementation logic | Pass | No technical detail introduced |
| Knowledge gaps published to PKH | Pass | One new item (CQ-0041); all others correctly cross-referenced |

---

*Prepared per Clarium AISDLC BS-10 methodology. Becomes the authoritative source for BS-11 (Business Exceptions), BS-12 (Business Object Lifecycle), Functional Specifications, Automation Specifications, UI Specifications, API Specifications, and Test Scenarios.*

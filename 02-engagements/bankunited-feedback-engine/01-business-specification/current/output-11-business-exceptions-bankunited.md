# BS-11 Output — Canonical Business Exception Model (CBXM)
## BankUnited — Branch Interaction / Client Feedback Engine

**Inputs used:** RFP; BS-01 V2; BS-02; BS-03 V2; BS-04 V2; BS-05; BS-06; BS-07; BS-08; BS-09; BS-10; PKH-01.

**Four candidates considered and excluded — the largest exclusion set of any stage so far:**
- **Servicing Interaction Non-Qualification** — when DEC-001 determines an event doesn't qualify as a pivotal moment, nothing is ever interrupted; the event simply never enters the process. An exception requires an established flow to deviate from; this is a boundary condition, already covered by BS-06's Process Boundary Register, not a new exception.
- **Escalation Non-Closure** — the fact that PROC-002 has no evidenced resolution step (BS-06 CQ-0028) is an existing process-completeness gap, not a business exception. Modeling "what happens when an escalation is never resolved" here would be inventing content around an acknowledged absence of evidence.
- **Client Identity Hash Collision** — a plausible data-integrity edge case with zero textual support anywhere in the source. Including it would be pure invention dressed as thoroughness.
- **Client Non-Response** — BS-08 already correctly declined to register a non-response event (CQ-0035) rather than invent one. Re-litigating it here as an "exception" would undo that discipline, not extend it.

---

## A. Canonical Business Exception Register

| Exception ID | Exception Name | Business Meaning | Trigger Event | Related Decision | Governing Rule(s) | Business Outcome | Business Owner | Evidence Source | Evidence Level | Status |
|---|---|---|---|---|---|---|---|---|---|---|
| EXC-001 | Throttling Suppression Exception | A client who has reached the frequency ceiling is not contacted this cycle, despite a pivotal client moment having occurred | EVT-010 | DEC-002 | BR-001 | Suppress | Unknown | Slide 2 | Medium | Confirmed to occur; resolution policy undefined (see gap) |
| EXC-002 | Opt-Out Suppression Exception | A client who has opted out is excluded from outreach | EVT-009 | DEC-006 | BR-007 | Suppress | Unknown | Slide 2, 5 | Low — inherits DEC-006's existence-uncertainty | Confirmed as intended policy; **enforcement existence unconfirmed** (cross-ref CQ-0027) |
| EXC-003 | Escalation Trigger Exception (Negative Feedback Path) | Feedback identified as low-scoring or negative diverts to a human follow-up path instead of the standard analytics-only path | EVT-007 | DEC-005 | BR-005, BR-006 | Escalate | Unknown (Operational: Branch Manager, BS-03 ROLE-001) | Slide 2, 5 | Medium | Confirmed to occur; threshold and resolution both pending |
| EXC-004 | Duplicate Submission Rejection Exception | A second submission attempt for an already-answered survey instance is rejected | **Not registered in BS-08** | **Not registered in BS-10** | BR-010 | Reject | Unknown | Slide 6, explicit | Medium — the rule and outcome are clear; the upstream event and decision that should carry this were never created | Confirmed as intended policy; **upstream model gap identified, not an evidence gap in this stage** (see Section K) |

---

## B. Business Exception Classification Register

| Exception | Classification |
|---|---|
| EXC-001 | Policy Exception |
| EXC-002 | Customer Preference Exception |
| EXC-003 | Operational Exception |
| EXC-004 | Validation Exception |

---

## C. Exception ↔ Rule Matrix

| Exception | Rule(s) |
|---|---|
| EXC-001 | BR-001 |
| EXC-002 | BR-007 |
| EXC-003 | BR-005, BR-006 |
| EXC-004 | BR-010 |

---

## D. Exception ↔ Decision Matrix

| Exception | Decision |
|---|---|
| EXC-001 | DEC-002 |
| EXC-002 | DEC-006 |
| EXC-003 | DEC-005 |
| EXC-004 | **None — BS-10 never registered a decision for duplicate-submission detection, despite it fitting the same pattern (evaluate information against a rule, produce one of two outcomes) as DEC-001–006** |

---

## E. Exception ↔ Process Matrix

| Exception | Process |
|---|---|
| EXC-001 | PROC-001.2 |
| EXC-002 | PROC-001.2 (hypothesized), PROC-003 |
| EXC-003 | PROC-001.4 → PROC-002 |
| EXC-004 | PROC-001.3/.4 (wherever the response is received) |

---

## F. Exception ↔ Event Matrix

| Exception | Event |
|---|---|
| EXC-001 | EVT-010 |
| EXC-002 | EVT-009 |
| EXC-003 | EVT-007, EVT-008 |
| EXC-004 | **None registered** — would logically follow EVT-006 |

---

## G. Exception ↔ Information Matrix

| Exception | Information |
|---|---|
| EXC-001 | INFO-013, plus the contact-history object BS-10 flagged as missing from BS-09 (CQ-0041) |
| EXC-002 | INFO-006 |
| EXC-003 | INFO-008 |
| EXC-004 | INFO-008 (evaluated for uniqueness) |

---

## H. Business Exception Handling Register

| Exception | Business Outcome |
|---|---|
| EXC-001 | Suppress |
| EXC-002 | Suppress |
| EXC-003 | Escalate |
| EXC-004 | Reject |

---

## I. Exception Ownership Register

| Exception | Business Owner | Operational Owner | Compliance Owner |
|---|---|---|---|
| EXC-003 | Unknown | **Branch Manager** (BS-03 ROLE-001) | Unknown |
| EXC-001, EXC-002, EXC-004 | Unknown | Unknown | Unknown |

Reinforces PKH-01 CQ-0006/CQ-0007 rather than raising a new ownership question.

---

## J. Exception Dependency Register

| Exception | Depends On | Evidence |
|---|---|---|
| EXC-003 | The interaction not having been suppressed by EXC-001 or EXC-002 first | A survey must actually be delivered and answered before its feedback can be evaluated for escalation |
| EXC-002 (hypothesized precedence over EXC-001) | — | Logically, opt-out suppression should be checked before throttling evaluation, since an opted-out client shouldn't need a throttling check at all — **not asserted as evidenced, only a hypothesis contingent on EXC-002/DEC-006's existence being confirmed** |

---

## K. Exception Knowledge Gap Register

| Gap | Exception(s) Affected | PKH Status |
|---|---|---|
| Opt-out enforcement existence | EXC-002 | Existing — CQ-0027 |
| Low-score threshold, escalation resolution | EXC-003 | Existing — CQ-0012, BS-06 CQ-0028 |
| Ownership | All | Existing — CQ-0006, CQ-0007 |
| **What is the resolution policy for a throttling-suppressed contact — is the client surveyed at the next opportunity, or is that pivotal moment simply never followed up on?** | EXC-001 | **New — CQ-0042** |
| **BS-08 never registered a "Duplicate Submission Attempted" event, and BS-10 never registered a corresponding decision, despite both being clearly implied by BR-010** | EXC-004 | **New — CQ-0043.** This is logged as a single combined item since resolving the underlying business intent will likely close both upstream gaps together. |

---

## L. Business Specification Updates

*Only permitted sections touched.*

- **Business Exceptions:** new section, A–K above.
- **Business Context:** notes that this is the third consecutive stage to surface a gap in an upstream model rather than only in the source itself (BS-10 found a gap in BS-09; this stage found one spanning BS-08 and BS-10 together).
- **Open Questions:** adds CQ-0042, CQ-0043; cross-references CQ-0006, 0007, 0012, 0027, and BS-06 CQ-0028 rather than duplicating any of them.

---

## M. Appendix — NOT PART OF CONTRACTUAL SCOPE

**AI Observations**
- This stage excluded as many candidates (4) as it registered (4) — the highest exclusion rate of any BS-xx stage in this run. Business Exception Models are structurally prone to over-generation, since "what could go wrong" is an easy question to answer with speculation; holding a 1:1 exclude-to-include ratio here is a reasonable signal the discipline held, though it's a signal, not a proof.
- EXC-004 is a genuinely new kind of finding: not a missing threshold or a missing owner, but a missing *node* in the upstream models entirely — BS-08 and BS-10 both had a natural place for duplicate-submission handling and neither created one. Worth a deliberate pass over BS-08 and BS-10 once CQ-0043 is answered, rather than patching this single exception in isolation.

**Candidate Future Exceptions**
- None beyond what's registered — the four exclusions above were evaluated and rejected, not deferred.

**Suggested Workshop Topics**
- Confirm the resolution policy for throttling-suppressed contacts (CQ-0042).
- Confirm intended duplicate-submission handling, which will likely require updating BS-08 and BS-10 alongside this document (CQ-0043).

---

## Validation

| Validation Item | State | Rationale |
|---|---|---|
| No invented business exceptions | Pass | 4 registered, all evidenced; 4 candidates explicitly considered and excluded with stated reasoning |
| Rules reused from BS-07 | Pass | Section C references BR-xxx without redefinition |
| Events reused from BS-08 | Pass, with a flagged gap | Section F references EVT-xxx; EXC-004 correctly left its Event citation empty rather than inventing an ID to fill it |
| Information reused from BS-09 | Pass | Section G references INFO-xxx without redefinition |
| Decisions reused from BS-10 | Pass, with a flagged gap | Section D references DEC-xxx; EXC-004 correctly left its Decision citation empty rather than inventing an ID to fill it |
| Processes reused from BS-06 | Pass | Section E references PROC-xxx without redefinition |
| No technical failures | Pass | Hash-collision and similar technical edge cases were explicitly excluded |
| No API or HTTP errors | Pass | None introduced |
| No implementation logic | Pass | No technical detail introduced |
| Knowledge gaps published to PKH | Pass | Two new items (CQ-0042, CQ-0043); all others correctly cross-referenced |

---

*Prepared per Clarium AISDLC BS-11 methodology. Becomes the authoritative source for BS-12 (Business Object Lifecycle), Functional Specifications, UI Behaviour Specifications, API Behaviour Specifications, Operational Procedures, and Test Scenarios.*

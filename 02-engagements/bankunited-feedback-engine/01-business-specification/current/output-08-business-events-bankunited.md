# BS-08 Output — Canonical Business Event Model (CBEM)
## BankUnited — Branch Interaction / Client Feedback Engine

**Inputs used:** RFP; BS-01 V2; BS-02; BS-03 V2; BS-04 V2; BS-05; BS-06; BS-07; PKH-01.

**One candidate event considered and excluded:** "Escalation Resolved/Closed" was evaluated and not registered — BS-06 already established that no resolution or closure step is evidenced anywhere in the source for PROC-002 (cross-ref BS-06 CQ-0028). Registering an event for something with zero evidence it occurs in any defined way would be inventing it, not extracting it.

**One deliberate restraint:** "Contact Decision Made" (the output of Trigger & Orchestration selecting a channel and template) was considered and not registered as a separate event, since it has no evidenced distinct business reaction beyond feeding directly into the next process step — registering it would be atomizing a process step into an event for the sake of completeness, not because it's significant in its own right.

---

## A. Canonical Business Event Register

| Event ID | Event Name | Business Meaning | Event Type | Business Trigger | Business Outcome | Source | Evidence Level | Status |
|---|---|---|---|---|---|---|---|---|
| EVT-001 | Teller Transaction Completed | A client completes a transaction at the teller line | External | *(none — this is itself the originating trigger)* | Initiates PROC-001.1 (Event Capture) | Slide 2, 3 | High | Confirmed |
| EVT-002 | Servicing Interaction Completed | A client completes a servicing interaction | External | *(none — originating trigger)* | Initiates PROC-001.1 | Slide 2, 3 | Medium — boundary of what qualifies is undefined (cross-ref PKH CQ-0013) | Confirmed to exist; boundary pending |
| EVT-003 | New Account Opening Completed | A client completes opening a new account | External | *(none — originating trigger)* | Initiates PROC-001.1 | Slide 2, 3 | High | Confirmed |
| EVT-004 | Interaction Event Captured | One of EVT-001/002/003 has been recognized and published in the defined event format | Internal | EVT-001, EVT-002, or EVT-003 | Enables PROC-001.2 to begin | Slide 3, 5 (event contract) | High | Confirmed |
| EVT-005 | Survey Delivered | A survey has been sent to the client on their preferred channel | Internal | EVT-004, having passed through PROC-001.2 | Client is now able to respond | Slide 3 | High | Confirmed |
| EVT-006 | Client Responded to Survey | The client has submitted a response | External | EVT-005 | Enables PROC-001.4 (Insight & Action) | Slide 5 ("response flows back") | High | Confirmed |
| EVT-007 | Low Score / Negative Feedback Detected | Analysis of the response has identified it as low-scoring or negative | Internal | EVT-006, analyzed per BR-005 | Enables PROC-002 | Slide 2 | Medium — detection occurs; the threshold defining "low score" is undefined (cross-ref CQ-0012) | Confirmed to occur; criteria pending |
| EVT-008 | Escalation Alert Generated | An alert has been created and routed for follow-up | Internal | EVT-007 | Branch Manager is notified | Slide 5 | High | Confirmed |
| EVT-009 | Client Opts Out | A client requests to stop receiving surveys | External | Not evidenced — mechanism unknown | Client excluded from future outreach | Slide 2, 5 (capability named) | Low — existence implied by the Opt-Out Management capability; the event's actual trigger mechanism is undocumented | Confirmed to exist; mechanism undocumented |
| EVT-010 | Contact Suppressed by Frequency Limit | A contact attempt is withheld because the client has reached the throttling ceiling | Internal | EVT-004, evaluated against BR-001 | Client is not contacted this time | Slide 2 (capability named) | Low — the general mechanism is stated; no specific event name or threshold is given | Confirmed to exist; threshold pending |

---

## B. Business Event Classification Register

| Event | Classification |
|---|---|
| EVT-001, EVT-002, EVT-003 | External Event |
| EVT-004, EVT-005, EVT-007, EVT-010 | Internal Event |
| EVT-006 | External Event, Manual Event (client's deliberate action) |
| EVT-008 | Internal Event |
| EVT-009 | External Event, Manual Event |

No Scheduled, Regulatory, or Time-based event is evidenced anywhere in the source — see Section H and the new gap this raises.

---

## C. Event ↔ Process Matrix

*Reusing BS-06's process IDs exactly — no process is redefined here.*

| Event | Process Relationship |
|---|---|
| EVT-001, EVT-002, EVT-003 | Consumed by PROC-001.1 (originate outside any BS-06-registered process — external to this initiative, per BS-06's own boundary finding) |
| EVT-004 | Emitted by PROC-001.1; consumed by PROC-001.2 |
| EVT-005 | Emitted by PROC-001.3; awaited by PROC-001.4 |
| EVT-006 | Consumed by PROC-001.4 |
| EVT-007, EVT-008 | Emitted by PROC-001.4; consumed by PROC-002 |
| EVT-009 | Consumed by PROC-003 |
| EVT-010 | Occurs within PROC-001.2 |

---

## D. Event ↔ Capability Matrix

*Reusing BS-05's capability IDs exactly.*

| Event | Capability |
|---|---|
| EVT-001, EVT-002, EVT-003, EVT-004 | CAP-001 (Event-Driven Triggers), CAP-005 (Integration Layer) |
| EVT-005 | CAP-003 (Survey Engine), CAP-002 (Client Contact Strategy) |
| EVT-006 | CAP-003 |
| EVT-007 | CAP-006 (Analytics & Reporting), CAP-007 (Alerting & Escalation) |
| EVT-008 | CAP-007 |
| EVT-009 | CAP-008a (Opt-Out Management) |
| EVT-010 | CAP-004 (Frequency Controls) |

---

## E. Event ↔ Rule Matrix

*Referencing BS-07's rule IDs — rule content is not restated.*

| Event | Applicable Rule(s) |
|---|---|
| EVT-001, EVT-002, EVT-003 | BR-002 (Event-Trigger Rule) |
| EVT-004 | BR-008 (Data Minimization Rule) |
| EVT-005 | BR-003 (Channel Preference), BR-009 (No Client Authentication), BR-010 (Single Submission) |
| EVT-006 | BR-010 (Single Submission) |
| EVT-007 | BR-005 (Escalation Trigger Rule) |
| EVT-008 | BR-006 (Escalation Routing Rule) |
| EVT-009 | BR-007 (Opt-Out Honoring Rule) |
| EVT-010 | BR-001 (Frequency/Throttling Rule) |

---

## F. Event ↔ Actor Matrix

*Reusing BS-03's actor/role IDs.*

| Event | Emitting/Receiving Actor |
|---|---|
| EVT-001 | Associated human context: ROLE-003 (Teller, inferred) — no confirmed emitting actor beyond the external process itself |
| EVT-002 | **No associated actor identified** — same servicing-interaction ambiguity as CQ-0013 |
| EVT-003 | **No associated actor identified in BS-03 at all** — new gap, see Section J |
| EVT-004 | System-internal; no human actor |
| EVT-005 | Receiving actor: STK-001 (Branch Client) |
| EVT-006 | Emitting actor: STK-001 |
| EVT-007 | System-internal; no human actor |
| EVT-008 | Receiving actor: ROLE-001 (Branch Manager) |
| EVT-009 | Emitting actor: STK-001 |
| EVT-010 | System-internal; no human actor |

---

## G. Business Event Dependency Register

*Evidenced business dependencies only — this is not a workflow sequence diagram.*

| Event | Depends On |
|---|---|
| EVT-004 | One of EVT-001, EVT-002, or EVT-003 |
| EVT-005 | EVT-004 (having passed through PROC-001.2) |
| EVT-006 | EVT-005 |
| EVT-007 | EVT-006 |
| EVT-008 | EVT-007 |
| EVT-010 | EVT-004 |

---

## H. Business Event Timing Register

| Event | Timing |
|---|---|
| EVT-004 → EVT-005 chain | **Medium confidence: Immediate / near-real-time** — inferred from the "event-driven" framing used throughout the source (as opposed to "batch" or "scheduled" language); no specific latency figure is stated |
| All other events | **Not evidenced** |

**New gap:** the source never states whether Analytics & Reporting (CAP-006) itself operates on a schedule (e.g., daily refresh) or is continuously event-driven. This is distinct from the already-tracked question of *what metrics* reporting should show (CQ-0011) — this is about *when* reporting runs. See Section J.

---

## I. Business Event Ownership Register

| Event | Business Owner | Operational Owner | Compliance Owner |
|---|---|---|---|
| EVT-008 (Escalation Alert) | Unknown | **Branch Manager** (as confirmed consumer, BS-03 ROLE-001) — this reflects who acts on the event, not necessarily who owns its definition | Unknown |
| All other events | Unknown | Unknown | Unknown |

Reinforces PKH-01 CQ-0006/CQ-0007 rather than raising new ownership questions.

---

## J. Event Knowledge Gap Register

| Gap | Event(s) Affected | PKH Status |
|---|---|---|
| Servicing interaction boundary | EVT-002 | Existing — CQ-0013 |
| Low-score threshold | EVT-007 | Existing — CQ-0012 |
| Opt-out event mechanism | EVT-009 | Existing — cross-ref BS-06 CQ-0029 |
| Throttling threshold | EVT-010 | Existing — CQ-0011 |
| Event/rule ownership | All | Existing — CQ-0006, CQ-0007 |
| **No actor is identified for New Account Opening (EVT-003)** — BS-03's Role Catalogue never registered a role for this interaction type | EVT-003 | **New — CQ-0033** |
| **Is Analytics & Reporting event-driven (real-time) or scheduled (batch/periodic)?** | Timing, Section H | **New — CQ-0032** |
| **Is a defined latency/batching window acceptable for survey delivery, or must it be immediate?** | EVT-004 → EVT-005 | **New — CQ-0034** |
| **Is client non-response itself a distinct, timed-out business event, or does the process wait indefinitely?** | EVT-006 (absence case) | **New — CQ-0035** |

---

## K. Business Specification Updates

*Only permitted sections touched.*

- **Business Events:** new section, A–J above.
- **Business Context:** notes that no Scheduled/Regulatory/Time-based event was found anywhere in the source (Section B), reinforcing the broader pattern that this RFP describes an event-driven system with almost no stated operational cadence.
- **Open Questions:** adds CQ-0032, CQ-0033, CQ-0034, CQ-0035; cross-references CQ-0006, 0007, 0011, 0012, 0013, and BS-06 CQ-0028/0029 rather than duplicating any of them.

---

## L. Appendix — NOT PART OF CONTRACTUAL SCOPE

**AI Observations**
- Excluding "Escalation Resolved" and "Contact Decision Made" (see the notes at the top of this document) were both deliberate restraint calls, not oversights — worth reviewing both if a customer workshop reveals evidence either should actually be modeled.
- Four new gaps surfaced in this pass (CQ-0032–0035), all clustered around *timing and completeness of the actor model* — a category that hadn't been explicitly probed by BS-06 or BS-07, which focused more on trigger conditions and ownership respectively. This suggests each new BS-xx lens continues to find a genuinely different slice of gap, not just re-surfacing the same six blocking items in new language.

**Candidate Future Events**
- If non-response timeout (CQ-0035) is confirmed to be a real, defined event, it would need its own Event ID and would likely feed a new dependency into PROC-001.4.

**Suggested Workshop Topics**
- Confirm the actor responsible for account-opening interactions (CQ-0033).
- Confirm reporting cadence — real-time vs. scheduled (CQ-0032).

---

## Validation

| Validation Item | State | Rationale |
|---|---|---|
| No invented business events | Pass | All 10 trace to evidence; "Escalation Resolved" was explicitly considered and excluded for lack of any evidence |
| Vocabulary reused from BS-04 | Pass | Event names align to TERM-001/012/013 etc. without redefinition |
| Actors reused from BS-03 | Pass | STK-001, ROLE-001, ROLE-003 referenced; EVT-003's missing actor is flagged as a gap, not filled in |
| Capabilities reused from BS-05 | Pass | Section D uses CAP-xxx without redefinition |
| Processes reused from BS-06 | Pass | Section C uses PROC-xxx as emitter/consumer references only |
| Rules reused from BS-07 | Pass | Section E references BR-xxx without restating rule content |
| No workflows | Pass | Section G is a dependency list, not a sequence diagram — no ordering notation beyond "depends on" |
| No decisions | Pass, with a stated distinction | EVT-007 names that a detection occurs without defining the detection criteria (BR-005's threshold, itself pending) |
| No state transitions | Pass, with a stated distinction | Events are registered as discrete occurrences, not assembled into a named state model (e.g., no "Survey.Status" enumeration) — that remains BS-12's job |
| No implementation details | Pass | No technology or vendor names |
| Knowledge gaps published to PKH | Pass | Four new items; five gaps correctly cross-referenced rather than duplicated |

---

*Prepared per Clarium AISDLC BS-08 methodology. Becomes the authoritative source for BS-09 (Business Information), BS-10 (Business Decisions), BS-11 (Business Exceptions), BS-12 (Business Object Lifecycle), Functional Requirements, Event-driven Functional Analysis, Notification Requirements, and Test Scenarios.*

# BS-09 Output — Canonical Business Information Model (CBIM)
## BankUnited — Branch Interaction / Client Feedback Engine

**Inputs used:** RFP; BS-01 V2; BS-02; BS-03 V2; BS-04 V2; BS-05; BS-06; BS-07; BS-08; PKH-01.

**One discipline point stated up front:** the temptation in this stage is to round out every information object with generic quality expectations ("client information must be accurate and complete") that sound like standard BA boilerplate but aren't actually evidenced anywhere in the source. Section J states plainly where no such expectation exists, rather than filling the register with plausible-sounding defaults.

---

## A. Canonical Business Information Register

| Info ID | Information Name | Business Meaning | Business Purpose | Business Owner | Evidence Source | Evidence Level | Status |
|---|---|---|---|---|---|---|---|
| INFO-001 | Client Information | The pseudonymous identifier for the client involved in an interaction | Recognizes the client without full authentication (BR-009) | Unknown | Slide 5, 6 | High | Confirmed — explicitly minimal by design, not a full identity record |
| INFO-002 | Branch Information | Identifies which branch an interaction occurred at | Enables branch-level segmentation | Unknown | Slide 2, 5 | High | Confirmed |
| INFO-003 | Banker Information | Identifies which banker is associated with an interaction | Enables banker-level segmentation | Unknown | Slide 2, 5 | High | Confirmed |
| INFO-004 | Interaction Information | The captured record of a pivotal client moment (type, branch, banker, client, time) | Grounds the entire downstream process in accurate interaction context | Unknown | Slide 5 (event contract fields) | High | Confirmed |
| INFO-005 | Client Contact Preference Information | The client's stated preferred outreach channel | Enables Client Contact Strategy (BR-003) | Unknown | Slide 2 | Medium — the preference's existence is clear; **its source is not** (see gap) | Confirmed to exist; producer unknown |
| INFO-006 | Opt-Out Status Information | Whether a client has withdrawn consent to be surveyed | Enables Opt-Out Honoring (BR-007) | Unknown | Slide 2, 5 | Medium — existence confirmed; capture mechanism undocumented (cross-ref BS-06 CQ-0029) | Confirmed to exist |
| INFO-007 | Survey Template Information | The configurable, role-specific survey content | Enables Survey Engine (CAP-003) | Unknown | Slide 2 | Medium — existence and configurability confirmed; authorship unknown (see gap) | Confirmed to exist |
| INFO-008 | Survey Response / Feedback Information | The client's answer to a survey, including score/sentiment | Basis for insight and escalation | Unknown | Slide 2, 3, 5 | High | Confirmed |
| INFO-009 | Escalation Case Information | The record created when feedback is low-scoring or negative | Drives Branch Manager follow-up | **Branch Manager** (operational, BS-03 ROLE-001) | Slide 2, 5 | Medium — creation is evidenced; lifecycle beyond creation is not (cross-ref BS-06 CQ-0028) | Confirmed to exist; incomplete lifecycle |
| INFO-010 | Touchpoint History / Client Record Information | The accumulated feedback and interaction history for a client | Informs future servicing needs | Unknown | Slide 2 ("enriched touchpoint history") | Medium — the intent is stated; the consuming process/actor is not (see gap) | Confirmed to exist; consumer unknown |
| INFO-011 | Analytics/Reporting Output Information | Aggregated insight by branch, banker, interaction type, and time period | Surfaces patterns and demand signals | Unknown | Slide 2 | High for existence; **Low for who actually consumes it** (see gap) | Confirmed to exist; consumer unclear |
| INFO-012 | Regulatory/Compliance Reference Information | Whatever regulatory framework governs privacy, opt-out, and retention | Grounds CAP-008's governance behavior | Unknown | Not named anywhere — cross-ref CQ-0005 | Low | Confirmed to be required; content entirely unknown |
| INFO-013 | Throttling/Frequency Configuration Information | The numeric ceiling and period governing survey frequency | Enables Frequency Controls (BR-001) | Unknown | Slide 2 | Low — existence confirmed; value and origin unknown | Confirmed to exist; value unknown |

---

## B. Business Information Classification Register

| Info | Classification |
|---|---|
| INFO-001 | Master Information (explicitly minimal/pseudonymous, not a full profile) |
| INFO-002, INFO-003 | Reference Information |
| INFO-004, INFO-008, INFO-009 | Transaction Information |
| INFO-005 | Master Information |
| INFO-006 | Regulatory Information (primary), Master Information (secondary characteristic — persistent client attribute) |
| INFO-007, INFO-013 | Configuration Information |
| INFO-010, INFO-011 | Derived Information |
| INFO-012 | Regulatory Information |

No classification was forced where the evidence didn't clearly support one designation over another (INFO-006 and INFO-010 both carry a secondary characteristic rather than an artificially singular tag).

---

## C. Information ↔ Process Matrix

*Reusing BS-06's process IDs exactly.*

| Info | Process(es) |
|---|---|
| INFO-001 | PROC-001.1–.4 (used throughout) |
| INFO-002, INFO-003 | PROC-001.1, PROC-001.4 |
| INFO-004 | PROC-001.1, PROC-001.2, PROC-001.4 |
| INFO-005 | PROC-001.2, PROC-001.3 |
| INFO-006 | PROC-003; **should** also govern PROC-001.2 — same unconfirmed dependency as PKH CQ-0027 |
| INFO-007 | PROC-001.2, PROC-001.3 |
| INFO-008 | PROC-001.3, PROC-001.4, PROC-002 |
| INFO-009 | PROC-001.4, PROC-002 |
| INFO-010, INFO-011 | Produced by PROC-001.4; consuming process not evidenced |
| INFO-012 | Cross-cutting — governs CAP-008 generally, not tied to one process stage |
| INFO-013 | PROC-001.2 |

---

## D. Information ↔ Capability Matrix

*Reusing BS-05's capability IDs exactly.*

| Info | Capability |
|---|---|
| INFO-001, INFO-004 | CAP-001 (Event-Driven Triggers), CAP-005 (Integration Layer) |
| INFO-002, INFO-003 | CAP-005, CAP-006 (Analytics & Reporting) |
| INFO-005 | CAP-002 (Client Contact Strategy) |
| INFO-006 | CAP-008a (Opt-Out Management) |
| INFO-007 | CAP-003 (Survey Engine) |
| INFO-008 | CAP-003, CAP-006, CAP-007 |
| INFO-009 | CAP-007 (Alerting & Escalation) |
| INFO-010 | CAP-006 — though note this partially points outside CAP-001–008's boundary, since "the client record" itself may be an external, pre-existing system (BS-01 AS-0005, still unconfirmed) |
| INFO-011 | CAP-006 |
| INFO-012 | CAP-008, CAP-008b (Data Privacy Controls) |
| INFO-013 | CAP-004 (Frequency Controls) |

---

## E. Information ↔ Rule Matrix

*Referencing BS-07's rule IDs — rule content is not restated.*

| Info | Rule(s) |
|---|---|
| INFO-001 | BR-009 (No Client Authentication) |
| INFO-004 | BR-008 (Data Minimization) |
| INFO-005 | BR-003 (Channel Preference) |
| INFO-006 | BR-007 (Opt-Out Honoring) |
| INFO-007 | BR-004 (Role-Specific Content) |
| INFO-008 | BR-010 (Single Submission), BR-005 (Escalation Trigger) |
| INFO-009 | BR-006 (Escalation Routing) |
| INFO-012 | BR-011 (Retention), BR-012 (Privacy) |
| INFO-013 | BR-001 (Frequency/Throttling) |

---

## F. Information ↔ Event Matrix

*Referencing BS-08's event IDs.*

| Info | Event(s) |
|---|---|
| INFO-004 | Produced by EVT-004 (Interaction Event Captured) |
| INFO-006 | Produced by EVT-009 (Client Opts Out) |
| INFO-008 | Produced by EVT-006 (Client Responded); consumed in producing EVT-007 (Low Score Detected) |
| INFO-009 | Produced by EVT-008 (Escalation Alert Generated) |
| INFO-013 | Consumed by EVT-010 (Contact Suppressed by Frequency Limit) |

---

## G. Information Producer Register

| Info | Producer |
|---|---|
| INFO-001, INFO-002, INFO-003 | **External** — client, branch, and banker master data originate outside this initiative's scope, consistent with BS-06's process-boundary finding |
| INFO-004 | PROC-001.1 (this initiative's own process) |
| INFO-005 | **Not evidenced** — captured directly by this system, or sourced from an existing CRM profile? New gap |
| INFO-006 | PROC-003 |
| INFO-007 | **Not evidenced** — who authors/configures survey templates? Distinct from who approves changes to them (PKH CQ-0023) |
| INFO-008 | The client, via PROC-001.3/EVT-006 |
| INFO-009 | PROC-001.4 |
| INFO-010 | PROC-001.4 (aggregation), feeding an external "client record" system whose existence is itself unconfirmed (BS-01 AS-0005) |
| INFO-011 | PROC-001.4 / CAP-006 |
| INFO-012 | **External** — no named regulatory source |
| INFO-013 | **Not evidenced** — who originates the throttling ceiling value? |

---

## H. Information Consumer Register

| Info | Consumer |
|---|---|
| INFO-001 | PROC-001.1–.4 broadly |
| INFO-002, INFO-003 | CAP-006 (Analytics & Reporting) |
| INFO-004 | PROC-001.2, PROC-001.4 |
| INFO-005 | PROC-001.2, PROC-001.3 |
| INFO-006 | PROC-003; **should** be PROC-001.2 — unconfirmed, cross-ref CQ-0027 |
| INFO-007 | PROC-001.2, PROC-001.3 |
| INFO-008 | PROC-001.4, PROC-002 |
| INFO-009 | ROLE-001 (Branch Manager), PROC-002 |
| INFO-010 | **Not evidenced** — no process or role is named as the actual consumer of accumulated touchpoint history |
| INFO-011 | **Not clearly evidenced beyond the escalation-specific case already covered by INFO-009** — who reviews general Analytics & Reporting output is a distinct, more specific gap than PKH CQ-0016 |
| INFO-012 | CAP-008 broadly |
| INFO-013 | PROC-001.2 |

---

## I. Business Ownership Register

*Reused directly from BS-03/BS-05/BS-07's ownership findings.*

| Info | Business Owner | Operational Owner | Compliance Owner |
|---|---|---|---|
| INFO-009 (Escalation Case) | Unknown | **Branch Manager** (BS-03 ROLE-001) | Unknown |
| All other information objects | Unknown | Unknown | Unknown |

Reinforces PKH-01 CQ-0006/CQ-0007 rather than raising new ownership questions.

---

## J. Business Information Quality Register

*Only where directly evidenced — nothing here is generic BA boilerplate.*

| Info | Quality Expectation | Evidence |
|---|---|---|
| INFO-008 | **Uniqueness** — a client shall not submit more than one response per survey instance | BR-010 (Single Submission Rule) |
| INFO-004 | **Timeliness** — Medium confidence, near-real-time capture, inferred from the "event-driven" framing (cross-ref BS-08 Section H) | Slide 3 |
| All other information objects | **No quality expectation evidenced** — accuracy, completeness, and consistency requirements are not stated anywhere in the source for any information object, including client, branch, or banker information | — |

---

## K. Information Dependency Register

*Business dependencies only — not a data model. No cardinality, keys, or schema notation is used.*

| Info | Depends On | Evidence |
|---|---|---|
| INFO-004 | INFO-001, INFO-002, INFO-003 | An interaction record's meaning relies on knowing which client, branch, and banker it concerns |
| INFO-008 | INFO-007 | A response is only meaningful relative to the survey it answers |
| INFO-009 | INFO-008 | An escalation case is created from a qualifying response |
| INFO-010 | INFO-004, INFO-008 | Touchpoint history aggregates interaction and feedback information over time |
| INFO-011 | INFO-004, INFO-008 | Analytics output is derived from underlying interaction and feedback information |

---

## L. Business Information Knowledge Gap Register

*Five new items; the rest cross-reference existing PKH entries.*

| Gap | Info Affected | PKH Status |
|---|---|---|
| Ownership (business/operational/compliance) | All | Existing — CQ-0006, CQ-0007 |
| Opt-out enforcement dependency | INFO-006 | Existing — CQ-0027 |
| Regulatory/retention content | INFO-012 | Existing — CQ-0005, CQ-0008 |
| Escalation case lifecycle incompleteness | INFO-009 | Existing — BS-06 CQ-0028 |
| **Who/what produces Client Contact Preference Information — captured directly, or sourced from an existing CRM?** | INFO-005 | **New — CQ-0036** |
| **Who authors/configures Survey Template content, as distinct from who approves changes to it?** | INFO-007 | **New — CQ-0037** |
| **Who/what actually consumes Touchpoint History once produced?** | INFO-010 | **New — CQ-0038** |
| **Who/what consumes Analytics & Reporting output beyond the escalation-specific Branch Manager case?** | INFO-011 | **New — CQ-0039** |
| **Who originates the throttling ceiling value, as distinct from who approves changes to it?** | INFO-013 | **New — CQ-0040** |

---

## M. Business Specification Updates

*Only permitted sections touched.*

- **Business Information:** new section, A–L above.
- **Business Context:** notes that three information objects (INFO-005, INFO-007, INFO-013) have confirmed existence but entirely unknown producers — a pattern distinct from ownership gaps, since these ask "who creates this" rather than "who is accountable for it."
- **Open Questions:** adds CQ-0036–0040; cross-references CQ-0005, 0006, 0007, 0008, 0016, 0027, and BS-06 CQ-0028 rather than duplicating any of them.

---

## N. Appendix — NOT PART OF CONTRACTUAL SCOPE

**AI Observations**
- The producer/consumer registers (G, H) surfaced a distinct gap pattern from prior stages: not "who owns this" but "who originates this in the first place" — survey templates, contact preferences, and the throttling ceiling all exist as concepts but have no evidenced author. This is a narrower, more actionable question than general ownership, and worth keeping distinct from CQ-0006/0007 in any future workshop rather than folding it back in.
- INFO-010 and INFO-011 both have confirmed producers but no confirmed consumers — an unusual pattern (most gaps so far have been the reverse: unclear who creates something whose consumer is obvious). Worth flagging to whoever eventually resolves these, since "we know who makes it but not who uses it" is a different kind of business risk than the usual ownership gap.

**Candidate Future Information Objects**
- None evidenced beyond the thirteen registered here.

**Suggested Workshop Topics**
- Confirm the source of Client Contact Preference and Opt-Out Status information — are these captured fresh by this initiative, or pulled from an existing system of record?
- Confirm who reviews Analytics & Reporting output in practice.

---

## Validation

| Validation Item | State | Rationale |
|---|---|---|
| No invented information | Pass | All 13 trace to evidence; the temptation to add generic quality expectations was explicitly resisted (Section J) |
| Vocabulary reused from BS-04 | Pass | Client, Branch, Banker, Touchpoint History reuse BS-04 terms/entities without redefinition |
| Processes reused from BS-06 | Pass | Section C uses PROC-xxx as reference only |
| Rules reused from BS-07 | Pass | Section E references BR-xxx without restating content |
| Events reused from BS-08 | Pass | Section F references EVT-xxx without redefinition |
| No ER models | Pass, with a stated distinction | Section K describes business dependencies in prose ("relies on knowing"), not schema relationships — no cardinality, keys, or ER notation, consistent with the same distinction drawn in BS-04 |
| No database design | Pass | No storage, indexing, or schema content |
| No APIs | Pass | No endpoints or payload structures defined |
| No payload definitions | Pass, with a stated distinction | INFO-004's field list (interactionType, branchId, etc.) restates BS-04/BS-05's own prior citation of business meaning, not a technical schema — no data types, lengths, or structure given |
| No CRUD | Pass | Producer/consumer relationships are described in business terms, not create/read/update/delete operations |
| Knowledge gaps published to PKH | Pass | Five new items (CQ-0036–0040); remaining gaps correctly cross-referenced rather than duplicated |

---

*Prepared per Clarium AISDLC BS-09 methodology. Becomes the authoritative source for BS-10 (Business Decisions), BS-11 (Business Exceptions), BS-12 (Business Object Lifecycle), Functional Specifications, Logical/Physical Data Models, API Specifications, Integration Specifications, and Reporting Specifications.*

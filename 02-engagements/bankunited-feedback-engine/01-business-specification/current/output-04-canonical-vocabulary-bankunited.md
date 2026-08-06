# BS-04 V2 Output — Canonical Business Vocabulary & Business Semantic Model (CVBSM)
## BankUnited — Branch Interaction / Client Feedback Engine

**Inputs used:** RFP; BS-01 V2; BS-02; BS-03 V2; BS-04 V1 (superseded by this output — see correction notes).
**Process note on "CKB clarification IDs":** the prompt instructs reuse of "existing CKB clarification IDs where available." No artifact named CKB (Clarification Knowledge Base or similar) has been established anywhere in this AISDLC run to date — BS-02 used its own CQ-xx numbering and BS-03 used unlabeled numbered questions plus GOV-xx observations. In the absence of a defined CKB registry, this document cross-references those existing IDs directly (e.g., "BS-02 CQ-08") rather than inventing a CKB numbering scheme that doesn't exist yet. This gap is raised as a process question at the end of this document, not silently worked around.

---

## A. Canonical Business Vocabulary

| Term ID | Canonical Term | Definition | Source | Evidence Level | Status |
|---|---|---|---|---|---|
| TERM-001 | Pivotal Client Moment | A defined trigger event — teller transaction, servicing interaction, or new account opening — that initiates feedback outreach | Slide 2 | High | Confirmed |
| TERM-002 | Client Contact Strategy | The logic for determining and using a client's preferred outreach channel | Slide 2 | High | Confirmed |
| TERM-003 | Survey Engine | The capability that generates configurable, role-specific survey content | Slide 2 | High | Confirmed |
| TERM-004 | Frequency Controls | Rule limiting how often a client is surveyed ("throttling") | Slide 2 | High | Confirmed |
| TERM-005 | Throttling | Mechanism-level synonym for Frequency Controls (TERM-004) | Slide 2, 5 | High | Confirmed — synonym resolved, see Section C |
| TERM-006 | Integration Layer | The capability that securely captures interaction context from core/branch systems | Slide 2 | High | Confirmed |
| TERM-007 | Analytics & Reporting | Insight delivery segmented by branch, banker, interaction type, and time period | Slide 2 | High | Confirmed |
| TERM-008 | Alerting & Escalation | The capability that triggers follow-up on low scores or negative feedback | Slide 2 | High | Confirmed |
| TERM-009 | Governance & Compliance | Opt-out management, data privacy, and record retention controls, collectively | Slide 2 | High | Confirmed |
| TERM-010 | Opt-Out Management | The governance capability allowing a client to withdraw consent from being surveyed | Slide 2, 5 | High | Confirmed — synonym resolved, see Section C |
| TERM-011 | Touchpoint History | The retained record of client feedback and interaction context | Slide 2 | High | Confirmed |
| TERM-012 | Insight & Action | The analytics, reporting, and alerting stage of the end-to-end feedback flow | Slide 3 | High | Confirmed |
| TERM-013 | Client Interaction | The flow stage representing the pivotal moment itself | Slide 3 | High | Confirmed |
| TERM-014 | Event Capture | The flow stage where interaction data is published for downstream processing | Slide 3 | Medium | Confirmed |
| TERM-015 | Trigger & Orchestration | The flow stage applying throttling, channel preference, and template selection | Slide 3 | High | Confirmed |
| TERM-016 | Survey Delivery | The flow stage delivering the survey on the client's preferred channel | Slide 3 | High | Confirmed |
| TERM-017 | Feedback Engine | The overall initiative producing client experience insight from pivotal client moments | Slide 1 | High | Confirmed |
| TERM-018 | Client / Customer | The individual who has a pivotal client moment and may respond to a survey | Slides 1, 2, 4, 5, 6 | Medium | **Terminology Pending** — insufficient evidence to confirm these are the same concept; see Section C, K |
| TERM-019 | Branch | The location where a pivotal client moment occurs | Slides 2, 3, 5 | High | Confirmed |
| TERM-020 | Banker | Role used as a segmentation dimension in Analytics & Reporting | Slide 2, 5 | High | Confirmed as a term; structural detail owned by BS-03 |
| TERM-021 | Escalation | Follow-up workflow triggered by low scores or negative feedback | Slide 2 | High | Confirmed |
| TERM-022 | Servicing Interaction | One of three defined pivotal client moment types | Slide 2 | Medium | **Ambiguous** — term is confirmed to exist, but its boundary (any contact vs. resolved contact) is undefined |
| TERM-023 | Discovery Phase | The prior engagement stage referenced as the source of this initiative's problem statement | Slide 2 (footnote) | Medium | Confirmed to have occurred; content not supplied |
| TERM-024 | Low Score / Negative Feedback | The condition(s) that trigger Escalation | Slide 2 | Medium | **Terminology Pending** — unclear whether this is one condition or two distinct trigger types; see Section K |

---

## B. Business Glossary

*Plain-language definitions. Role-level terms retain BS-03 as their structural source of truth.*

- **Pivotal Client Moment** — a defined event that starts the feedback process.
- **Feedback Engine** — the overall capability being built.
- **Survey Engine** — generates and sends survey content.
- **Frequency Controls / Throttling** — prevents a client from being surveyed too often.
- **Client Contact Strategy** — decides which channel to use for a given client.
- **Governance & Compliance** — umbrella term for opt-out, privacy, and retention controls.
- **Touchpoint History** — the accumulated record of a client's feedback and interactions.
- **Insight & Action** — the stage where feedback becomes analytics, alerts, and follow-up.
- **Escalation** — routes negative feedback to a human for action.
- **Branch Manager, Banker, Teller, Staff** — see BS-03 V2 Role Catalogue for structural detail.

---

## C. Synonym Register

| Source Term | Candidate Canonical Term | Resolution Status | Clarification Required |
|---|---|---|---|
| Throttling | Frequency Controls (TERM-004) | Resolved | No |
| Opt-Out Registry | Opt-Out Management (TERM-010) | Resolved — diagram term names a data store implementing the business capability | No |
| Customer | Client (TERM-018) | **Not resolved** | Yes — Section K, Clarification Question #1 |
| Branch Interaction | Client Interaction / Pivotal Client Moment | **Not resolved** | Yes — Section K, Clarification Question #3 |

No forced resolution is applied to the last two rows, per Golden Rule 5.

---

## D. Acronym Register

| Acronym | Expansion | Classification | Evidence Level |
|---|---|---|---|
| RFP | Request for Proposal | Industry Standard | High — acronym appears explicitly; expansion is standard industry usage, not spelled out in-document |
| PII | Personally Identifiable Information | Industry Standard | High — acronym appears explicitly ("NO PII"); expansion is standard regulatory/industry usage |
| BKU | BankUnited | Inferred | Medium — not spelled out; inferred from document context (matches customer name, "BKU AWS" labeling) |
| BAU | Business As Usual | Industry Standard | Medium — not spelled out; standard business acronym |

SSO is excluded as a technology term, per Golden Rule 6/8.

---

## E. Regulatory Terminology Register

**No named regulatory terminology is evidenced.** Only generic governance language ("data privacy," "opt-out management," "record retention controls") appears — no specific regulatory framework (e.g., GLBA, CCPA) is named. Consistent with the gap already flagged in BS-02 (CQ-05) and BS-03 (GOV-002); restated here at the vocabulary level because "data privacy" and "compliance" cannot be given precise canonical definitions without knowing which regime they refer to.

---

## F. Canonical Concept Catalog

*New in V2 — classifies every concept so that later registers (Entity, Relationship, Data Dictionary) don't have to carry that judgment implicitly.*

| Concept | Classification | Rationale |
|---|---|---|
| Client / Customer | Actor | The person the process happens to (TERM-018) |
| Branch Manager, Banker, Teller, Staff | Actor | Internal roles (BS-03) |
| IT Solutioning & Engineering, Digital Banking Team | Actor (organizational) | Named functions/teams (BS-03) |
| Branch | Business Entity | Persistent location construct (TERM-019) |
| Client Record / Touchpoint History | Business Entity | Persistent accumulating record (TERM-011) |
| Interaction Record | Business Entity | The stored record of a pivotal moment once it has occurred (attributes: type, branch, banker, timestamp per the Event Contract fields) |
| Survey (instance) | Business Document | A specific survey sent to a specific client |
| Feedback / Response (instance) | Business Document | A specific client's answer to a specific survey |
| Pivotal Client Moment (occurrence) | Business Event | The teller transaction / servicing interaction / account opening as it happens |
| Escalation Triggered | Business Event | The moment a low score or negative feedback is recorded |
| Discovery Phase | Business Event | The prior engagement stage (its output, if it exists, would be a Business Document not currently in the corpus) |
| Escalation (workflow) | Business Process | The follow-up handling triggered by TERM-021 |
| Client Interaction, Event Capture, Trigger & Orchestration, Survey Delivery, Insight & Action | Business Process | The five flow stages (Slide 3) |
| Survey Engine, Client Contact Strategy, Integration Layer, Analytics & Reporting, Alerting & Escalation, Governance & Compliance, Opt-Out Management | Business Capability | The eight capability areas (Slide 2 / BS-02 SC-001–SC-008) |
| Frequency Controls / Throttling | Business Rule | Governs maximum contact frequency, operating within Trigger & Orchestration |
| Low Score / Negative Feedback | Business Metric | The measured/qualitative signal that a Business Rule (not yet defined — see BS-02 CQ-10/BS-03 GOV pending) uses to trigger Escalation |
| RFP | Business Document | The source document itself |
| Event Contract | Business Document | The defined, business-governed data-exchange boundary explicitly excluding PII and dollar amounts (Slide 5) — resolved here as a Document rather than forced into the Entity Register, addressing the ER-adjacency concern raised in BS-04 V1 |

---

## G. Business Entity Register

*Business entities only, per the Concept Catalog classification above — narrower than BS-04 V1's register, which mixed entities with actors and documents.*

| Entity ID | Name | Business Meaning | Source | Evidence Level |
|---|---|---|---|---|
| ENT-001 | Branch | The location where a pivotal client moment occurs | Slide 2, 5 | High |
| ENT-002 | Client Record (Touchpoint History) | The ongoing record accumulating a client's feedback and interaction history | Slide 2 | Medium — referenced but not detailed; unclear whether new or pre-existing (BS-01 Inferred Assumptions) |
| ENT-003 | Interaction Record | The stored record of a pivotal moment once it has occurred | Slide 5 (interactionType, branchId, bankerId, timestamp fields) | High |

Client/Customer, Banker, Survey, Feedback/Response, and Escalation are intentionally not repeated here — each is classified elsewhere in the Concept Catalog (Actor, Document, Process, or Event) rather than as a Business Entity, per this register's narrower scope.

---

## H. Business Semantic Relationship Register

*Evidenced relationships only, in business language — no cardinality, keys, data types, or ER notation.*

| Relationship | Evidence |
|---|---|
| A Client has Pivotal Client Moments | Implicit throughout; clientIdHash on the Event Contract (Slide 5) |
| A Pivotal Client Moment occurs at a Branch | branchId on the Event Contract |
| A Pivotal Client Moment is associated with a Banker | bankerId on the Event Contract |
| A Pivotal Client Moment triggers a Survey | "Event-Driven Triggers" capability (Slide 2) |
| A Survey produces a Feedback/Response | "Survey Delivery" → response flow (Slide 3, 5) |
| A Feedback/Response, when it carries a Low Score or Negative Feedback signal, triggers an Escalation | "Alerting & Escalation" capability (Slide 2) |
| An Escalation is routed to the Branch Manager Actor | BS-03 V2 (ROLE-001); referenced, not redefined |
| A Feedback/Response feeds the Client Record (Touchpoint History) | "Enriched Touchpoint History" benefit (Slide 2) |
| Insight & Action (Process) encompasses Analytics & Reporting and Alerting & Escalation (Capabilities) | Whole/part relationship between Slide 3's flow and Slide 2's capability list |

---

## I. Business Data Dictionary

| Business Name | Definition | Purpose | Business Owner (if evidenced) |
|---|---|---|---|
| Branch | Location of a pivotal client moment | Segmentation dimension for reporting | Not established |
| Client Record / Touchpoint History | Accumulated feedback and interaction history | Informs future servicing | Not established |
| Interaction Record | Stored record of a pivotal moment | Basis for triggering, analytics, and context | Not established |
| Survey | The outreach instrument | Solicits client feedback | TERM-003 capability; business owner not established |
| Feedback / Response | The client's answer | Basis for insight and escalation | Not established |
| Escalation | Follow-up case on negative feedback | Drives timely action | **Branch Manager** (BS-03, ROLE-001) |

---

## J. Semantic Traceability Register

| Canonical Term | Business Specification | Business Rules | Capabilities | Use Cases | UI | API | Reports | Test Cases |
|---|---|---|---|---|---|---|---|---|
| TERM-001 (Pivotal Client Moment) | ✓ this doc, BS-01–03 | Not yet generated | BS-02 SC-001 | Not yet generated | Not yet generated | Not yet generated | Not yet generated | Not yet generated |
| TERM-002 (Client Contact Strategy) | ✓ | Not yet generated | BS-02 SC-002 | Not yet generated | Not yet generated | Not yet generated | Not yet generated | Not yet generated |
| TERM-003 (Survey Engine) | ✓ | Not yet generated | BS-02 SC-003 | Not yet generated | Not yet generated | Not yet generated | Not yet generated | Not yet generated |
| TERM-004 (Frequency Controls) | ✓ | Not yet generated | BS-02 SC-004 | Not yet generated | Not yet generated | Not yet generated | Not yet generated | Not yet generated |
| TERM-006 (Integration Layer) | ✓ | Not yet generated | BS-02 SC-005 | Not yet generated | Not yet generated | Not yet generated | Not yet generated | Not yet generated |
| TERM-007 (Analytics & Reporting) | ✓ | Not yet generated | BS-02 SC-006 | Not yet generated | Not yet generated | Not yet generated | Not yet generated | Not yet generated |
| TERM-008 (Alerting & Escalation) | ✓ | Not yet generated | BS-02 SC-007 | Not yet generated | Not yet generated | Not yet generated | Not yet generated | Not yet generated |
| TERM-009 (Governance & Compliance) | ✓ | Not yet generated | BS-02 SC-008 | Not yet generated | Not yet generated | Not yet generated | Not yet generated | Not yet generated |
| All other terms (TERM-011–024) | ✓ this doc, BS-01–03 | Not yet generated | Not yet generated — no BS-02 scope item corresponds directly | Not yet generated | Not yet generated | Not yet generated | Not yet generated | Not yet generated |

**Note on the Capabilities column:** eight terms map directly to BS-02's existing Scope Baseline Register (SC-001–SC-008), so that column is populated now rather than deferred — BS-02's register is a real, existing artifact even though the *formal* Business Capability Model (a separate downstream BS-05 deliverable) has not yet been produced. The remaining columns are genuinely not yet generated and are marked as such rather than fabricated.

---

## K. Terminology Conflict Register

| Conflicting/Ambiguous Terms | Candidate Canonical Term | Clarification Required |
|---|---|---|
| Client vs. Customer | Client — used in the document title and the majority of body text; offered as a *lean*, not a confirmed choice, since "Customer" may denote a genuinely broader population | Yes — Question #1 (cross-ref: this is a vocabulary-level instance of an ambiguity not previously raised in BS-01–03) |
| Branch Interaction vs. Client Interaction / Client Feedback Engine | Client Interaction — used more broadly across body text and diagrams; offered as a lean only | Yes — Question #3 (cross-ref: BS-01 §12 naming conflict, BS-02 CQ-02, BS-03 Question #10) |
| Low Score vs. Negative Feedback | None — no basis exists even for a lean; could be one condition or two | Yes — Question #2 (cross-ref: BS-02 CQ-10) |
| Servicing Interaction (boundary) | Not applicable — single-term ambiguity, not a synonym pair | Yes — Question #4 (cross-ref: BS-02 CQ-08) |
| Role-Specific (survey templates) | Not applicable — single-term ambiguity | Yes — Question #5 (cross-ref: BS-02 CQ-09) |

---

## L. Business Specification Update

*Only permitted sections touched.*

- **Business Vocabulary:** Section A supersedes BS-04 V1 in full.
- **Glossary:** Section B supersedes BS-01 §11, BS-03's Glossary addition, and BS-04 V1 Section B.
- **Business Context:** adds the Client/Customer and Branch/Client Interaction terminology notes to BS-01 §7, without restating BS-01's narrative.
- **Open Questions:** adds Questions #1–#5 below, cross-referenced to their origins in BS-01/02/03 where they recur, per the "reuse existing clarification IDs" instruction (applied via direct cross-reference in the absence of an established CKB scheme).

---

## M. Appendix — NOT PART OF CONTRACTUAL SCOPE

**Candidate Future Terms**
- If scope is confirmed broader than branch-only, terms like "Digital Interaction" or "Contact Center Interaction" may need to be added as siblings to TERM-001.

**Semantic Observations**
- The Concept Catalog (Section F) shows that four of the eight BS-02 scope capabilities (Frequency Controls, and implicitly the escalation threshold within Alerting & Escalation) contain embedded Business Rules that are not yet formally defined — this is a preview of work BS-05/BS-11 will need to do, not a gap in this document.
- Classifying "Event Contract" as a Business Document (rather than forcing it into the Entity Register) resolves the ER-model-adjacency concern raised in BS-04 V1 — the Concept Catalog gives borderline concepts a legitimate home without stretching the Entity Register's definition.

**AI Suggestions**
- A single terminology-alignment pass (Client vs. Customer, Branch vs. Client Interaction) early in the engagement would resolve two recurring ambiguities that surface across nearly every BS-xx stage produced so far.

**Workshop Topics**
- Resolve Client vs. Customer terminology.
- Resolve Branch Interaction vs. Client Interaction / Client Feedback Engine naming.
- Define Low Score vs. Negative Feedback as one condition or two.

---

## 6. Clarification Questions

*Semantic questions only, cross-referenced to prior IDs where the same question already exists elsewhere in the Business Specification.*

1. Should "Client" or "Customer" be the single canonical term across all downstream specifications, or do they intentionally refer to different populations?
2. Is "Low Score" a distinct, separately-defined triggering condition from "Negative Feedback," or two descriptions of the same condition? *(cross-ref: BS-02 CQ-10)*
3. Is "Branch Interaction" the intended scope boundary, with "Client Interaction" simply loose phrasing for the same thing — or does "Client Feedback Engine" signal broader intended scope? *(cross-ref: BS-01 naming conflict, BS-02 CQ-02, BS-03 Question #10)*
4. Does "Servicing Interaction" include any client contact, or only a resolved/closed one? *(cross-ref: BS-02 CQ-08)*
5. Does "role-specific" survey content mean the client's role or the staff member's role? *(cross-ref: BS-02 CQ-09)*

**Process question (not a semantic clarification):** the prompt references "existing CKB clarification IDs" — no such registry has been established in this AISDLC run. Should one be created (a single master clarification-question index spanning BS-01 onward), or is direct cross-referencing between BS-xx documents, as used above, the intended approach?

---

## 7. Validation

| Validation Item | State | Rationale |
|---|---|---|
| No invented terminology | Pass | Every Term ID traces to explicit source text; BKU/BAU expansions marked Medium and classified Inferred/Industry Standard rather than Explicit |
| Canonical IDs only for evidenced concepts | Pass | No ID assigned without direct textual/diagram evidence |
| Terminology Pending used where evidence insufficient | Pass | Applied to TERM-018 (Client/Customer) and TERM-024 (Low Score/Negative Feedback) rather than a forced canonical choice |
| One evidence scale used consistently | Pass | "Evidence Level" (High/Medium/Low) used throughout; no "Confidence" or "Evidence Score" terminology remains, correcting BS-04 V1 |
| Business Semantic Model separated from data modeling | Pass | No cardinality, keys, data types, or ER notation used; the Concept Catalog (F) reduces the entity/relationship registers' resemblance to a data model, versus V1 |
| Acronym classifications applied | Pass | Explicit/Industry Standard/Inferred applied to all four entries |
| Semantic Traceability intentionally deferred where downstream artifacts do not yet exist | Pass | Capabilities column populated where BS-02 already provides a real cross-reference (SC-001–SC-008); all other columns explicitly marked pending, not fabricated |
| Business Specification updated only in permitted sections | Pass | Section L touches only Business Vocabulary, Glossary, Business Context, Open Questions |

---

*Prepared per Clarium AISDLC BS-04 V2 methodology. Supersedes BS-04 V1. Establishes the canonical semantic source for Business Rules, Business Capability Model, Use Cases, UI Labels, API Naming, Logical Data Model, Data Dictionary, Reports, Test Cases, Documentation, Knowledge Graph, and Ontology.*

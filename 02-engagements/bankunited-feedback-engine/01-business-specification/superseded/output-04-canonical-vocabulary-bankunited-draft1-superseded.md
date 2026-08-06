# BS-04 Output — Canonical Business Vocabulary & Domain Model (CBVDM)
## BankUnited — Branch Interaction / Client Feedback Engine

**Inputs used:** RFP; BS-01 V2; BS-02; BS-03 V2.
**Supersedes:** the informal glossaries embedded in BS-01 §11 and BS-03 V2's Glossary addition — this document is now the canonical vocabulary source. It does not redefine role structure, ownership, or responsibilities already established in BS-03; it defines only the *terms*.

---

## A. Canonical Business Vocabulary

| Term ID | Canonical Term | Definition | Source | Evidence | Status | Confidence |
|---|---|---|---|---|---|---|
| TERM-001 | Pivotal Client Moment | A defined trigger event — teller transaction, servicing interaction, or new account opening — that initiates feedback outreach | Slide 2 | Explicit | Confirmed | High |
| TERM-002 | Client Contact Strategy | The logic for determining and using a client's preferred outreach channel (email, SMS, in-app) | Slide 2 | Explicit | Confirmed | High |
| TERM-003 | Survey Engine | The capability that generates configurable, role-specific survey content | Slide 2 | Explicit | Confirmed | High |
| TERM-004 | Frequency Controls | Throttling logic that limits how often a client is surveyed | Slide 2 | Explicit | Confirmed | High |
| TERM-005 | Throttling | Synonym/mechanism-level term for Frequency Controls (TERM-004) | Slide 2, Slide 5 | Explicit | Confirmed — see Synonym Register | High |
| TERM-006 | Integration Layer | The capability that securely captures interaction context from core/branch systems | Slide 2 | Explicit | Confirmed | High |
| TERM-007 | Analytics & Reporting | Insight delivery segmented by branch, banker, interaction type, and time period | Slide 2 | Explicit | Confirmed | High |
| TERM-008 | Alerting & Escalation | The capability that triggers follow-up on low scores or negative feedback | Slide 2 | Explicit | Confirmed | High |
| TERM-009 | Governance & Compliance | Opt-out management, data privacy, and record retention controls, collectively | Slide 2 | Explicit | Confirmed | High |
| TERM-010 | Opt-Out Management | The governance capability allowing a client to withdraw consent from being surveyed | Slide 2, Slide 5 (as "Opt-Out Registry") | Explicit | Confirmed — see Synonym Register | High |
| TERM-011 | Touchpoint History | The retained record of client feedback and interaction context, stored against the client record | Slide 2 | Explicit | Confirmed | High |
| TERM-012 | Insight & Action | The analytics, reporting, and alerting stage of the end-to-end feedback flow | Slide 3 | Explicit | Confirmed | High — see Business Concept Relationship Register for how this relates to TERM-007/TERM-008 |
| TERM-013 | Client Interaction | The stage in the feedback flow representing the pivotal moment itself (teller transaction, servicing interaction, account opening) | Slide 3 | Explicit | Confirmed | High |
| TERM-014 | Event Capture | The stage where interaction data is published for downstream processing | Slide 3 | Explicit | Confirmed | Medium — business meaning is clear; underlying mechanism is implementation and excluded here |
| TERM-015 | Trigger & Orchestration | The stage that applies throttling, channel preference, and template selection logic | Slide 3 | Explicit | Confirmed | High |
| TERM-016 | Survey Delivery | The stage where the survey is sent to the client on their preferred channel | Slide 3 | Explicit | Confirmed | High |
| TERM-017 | Feedback Engine | The overall initiative/capability that produces client experience insight from pivotal client moments | Slide 1 title | Explicit | Confirmed | High |
| TERM-018 | Client / Customer | The individual who has a pivotal client moment and may respond to a survey | Slides 1, 2, 4, 5, 6 | Explicit, **used inconsistently** | Ambiguous — see Terminology Conflict Register | Medium |
| TERM-019 | Branch | The physical/organizational location where a pivotal client moment occurs | Slides 2, 3, 5 (branchId) | Explicit | Confirmed | High |
| TERM-020 | Banker | The staff role used as a segmentation dimension in Analytics & Reporting | Slide 2 (bankerId) | Explicit | Confirmed as a term; role detail owned by BS-03 | High |
| TERM-021 | Escalation | The follow-up workflow triggered by low scores or negative feedback | Slide 2 | Explicit | Confirmed | High |
| TERM-022 | Servicing Interaction | One of the three defined pivotal client moment types | Slide 2 | Explicit | Confirmed as a term, **boundary of what qualifies is undefined** | Medium |
| TERM-023 | Discovery Phase | The prior engagement stage referenced as the source of this initiative's problem statement | Slide 2 (footnote) | Explicit | Confirmed to have occurred; content not supplied | Medium |

---

## B. Business Glossary

*Consolidated, plain-language restatement of Section A for reference use. Role-level terms (Branch Manager, Teller, Staff) retain BS-03 as their structural source of truth; entries here define the term only.*

- **Pivotal Client Moment** — a defined event that starts the feedback process.
- **Feedback Engine** — the overall capability being built.
- **Survey Engine** — the part of the capability that generates and sends survey content.
- **Frequency Controls / Throttling** — the rule set preventing a client from being surveyed too often.
- **Client Contact Strategy** — how the system decides which channel to use for a given client.
- **Governance & Compliance** — the umbrella term for opt-out, privacy, and retention controls.
- **Touchpoint History** — the accumulated record of a client's feedback and interactions over time.
- **Insight & Action** — the stage where feedback becomes analytics, alerts, and follow-up.
- **Escalation** — the workflow that routes negative feedback to a human for action.
- **Branch Manager, Banker, Teller, Staff** — see BS-03 V2 Role Catalogue for structural detail; these terms carry the plain meanings established there.

---

## C. Synonym Register

| Source Term | Canonical Term | Evidence | Status |
|---|---|---|---|
| Throttling | Frequency Controls (TERM-004) | Both used for the same mechanism (Slides 2, 5) | Resolved — mechanism-level synonym, no conflict |
| Opt-Out Registry | Opt-Out Management (TERM-010) | Slide 2 uses "Opt-out management"; Slide 5's architecture diagram uses "Opt-Out Registry" for the same governance concept | Resolved — the diagram term names a data store implementing the business capability; business-level term stands |
| Customer | Client (TERM-018) | Both refer to the same person across different slides | **Not resolved** — see Terminology Conflict Register; a canonical term is not confidently nominated here because the two terms may carry a genuine, unconfirmed distinction rather than being careless variation |
| Branch Interaction | Client Interaction / Pivotal Client Moment (TERM-001, TERM-013) | Document title uses "Branch interaction"; body and diagrams use "Client Interaction" | **Not resolved** — carried from BS-01/02/03's scope-boundary ambiguity; a vocabulary-level instance of the same underlying open question |

---

## D. Acronym Register

| Acronym | Expansion | Business Meaning | Evidence |
|---|---|---|---|
| RFP | Request for Proposal | The document type itself | Slide 1, explicit |
| PII | Personally Identifiable Information | Data category explicitly excluded from the event contract passed between systems | Slide 5 ("NO PII / NO $ amounts"), explicit |
| BKU | BankUnited | The customer organization, used as a shorthand in the Build Approach and architecture slides | Slides 4, 6 — inferred from context (matches document header and diagram labeling "BKU AWS"), not spelled out directly; Medium confidence |
| BAU | Business As Usual | Used to describe ongoing operational/scalability responsibility falling to the bank's own IT team | Slide 4 — standard business acronym, not spelled out in-document; Medium confidence |

**Note:** SSO (Single Sign-On) appears in the source but is excluded here as a technology/security term rather than a business concept, per Golden Rule 6.

---

## E. Regulatory Terminology Register

**No named regulatory terminology is evidenced.** The source uses only generic governance language — "data privacy," "opt-out management," "record retention controls," "Governance & Compliance" — without naming a specific regulatory framework (e.g., GLBA, CCPA, a state privacy law). This is consistent with the gap already flagged in BS-02 (CQ-05) and BS-03 (GOV-002); it is not a new finding, but its absence is worth confirming at the vocabulary level too, since "data privacy" and "compliance" cannot be given precise canonical definitions without knowing which regime they refer to.

---

## F. Business Entity Register

| Entity ID | Name | Description | Source | Evidence Score |
|---|---|---|---|---|
| ENT-001 | Client / Customer | The individual involved in a pivotal client moment | Slides throughout | High (existence); naming ambiguity noted separately |
| ENT-002 | Branch | The location where a pivotal client moment occurs | Slide 2, 5 (branchId) | High |
| ENT-003 | Banker | Staff role associated with an interaction, used for analytics segmentation | Slide 2, 5 (bankerId) | Medium — entity role vs. organizational role (BS-03) overlap noted |
| ENT-004 | Interaction (Pivotal Client Moment) | The teller transaction, servicing interaction, or account-opening event that triggers the process | Slide 2, 3, 5 (interactionType) | High |
| ENT-005 | Survey | The instrument delivered to the client to solicit feedback | Slide 2, 3 | High |
| ENT-006 | Feedback / Response | The client's answer to a survey, including its score/sentiment | Slide 2, 3, 5 | High |
| ENT-007 | Escalation | The follow-up case created when feedback is low-scoring or negative | Slide 2 | Medium — existence is clear; no further structural detail is evidenced |
| ENT-008 | Client Record (Touchpoint History) | The ongoing record that accumulates a client's feedback and interaction history | Slide 2 ("feed insights into the client record") | Medium — referenced but not detailed; unclear whether this is a new or pre-existing entity (see BS-01 Inferred Assumptions) |

No entity below this level of detail (e.g., specific fields or keys) is registered here — that is Data Specification scope, not this stage's, per Golden Rule 7.

---

## G. Business Concept Relationship Register

*Evidenced relationships only — described in business language, not as a schema.*

| Relationship | Evidence |
|---|---|
| Client (ENT-001) has Interactions (ENT-004) | Implicit throughout; explicit via clientIdHash on the event contract (Slide 5) |
| Interaction (ENT-004) occurs at a Branch (ENT-002) | branchId on the event contract (Slide 5) |
| Interaction (ENT-004) is associated with a Banker (ENT-003) | bankerId on the event contract (Slide 5) |
| Interaction (ENT-004) triggers a Survey (ENT-005) | "Event-Driven Triggers" capability (Slide 2) |
| Survey (ENT-005) produces Feedback/Response (ENT-006) | "Survey Delivery" → response flow (Slide 3, 5) |
| Feedback/Response (ENT-006), when low-scoring or negative, triggers an Escalation (ENT-007) | "Alerting & Escalation" capability (Slide 2) |
| Escalation (ENT-007) is routed to the Branch Manager role | Established in BS-03 V2 (ROLE-001); referenced here, not redefined |
| Feedback/Response (ENT-006) feeds the Client Record / Touchpoint History (ENT-008) | "Enriched Touchpoint History" benefit (Slide 2) |
| Insight & Action (TERM-012) encompasses both Analytics & Reporting (TERM-007) and Alerting & Escalation (TERM-008) | Slide 3's five-stage flow groups both under one downstream stage; Slide 2 lists them as separate capabilities — a whole/part relationship, not a conflict |

---

## H. Business Data Dictionary

*Business meaning only — no schema, keys, or data types.*

| Business Name | Definition | Purpose | Owner (if known) |
|---|---|---|---|
| Client / Customer | The person a pivotal client moment happens to | Subject of the entire feedback process | Not established — see BS-03 Ownership Register |
| Branch | Location of a pivotal client moment | Segmentation dimension for reporting | Not established |
| Banker | Staff associated with an interaction | Segmentation dimension for reporting | Not established |
| Interaction / Pivotal Client Moment | The triggering event | Determines when outreach happens | Not established |
| Survey | The outreach instrument | Solicits client feedback | TERM-003 capability; business owner not established |
| Feedback / Response | The client's answer | Basis for insight and escalation | Not established |
| Escalation | Follow-up case on negative feedback | Drives timely action | **Branch Manager** (BS-03, ROLE-001 — the one capability with a confirmed operational owner) |
| Client Record / Touchpoint History | Accumulated feedback and interaction history | Informs future servicing | Not established |

---

## I. Semantic Traceability Register

| Canonical Term | Business Specification | Business Rules | Use Cases | UI | API | Reports | Test Cases |
|---|---|---|---|---|---|---|---|
| TERM-001–TERM-023 (all) | ✓ this document, BS-01–BS-03 | Not yet generated | Not yet generated | Not yet generated | Not yet generated | Not yet generated | Not yet generated |

**Note:** this register is intentionally sparse. Business Rules, Use Cases, UI, API, Reports, and Test Cases are downstream AISDLC stages that have not yet been executed for this engagement. Populating those columns now would mean inventing artifacts that don't exist — this register will fill in as each downstream stage runs, not before.

---

## J. Terminology Conflict Register

| Conflicting Terms | Ambiguous Terms | Duplicate Meanings | Clarification Required |
|---|---|---|---|
| Client vs. Customer | Both, used interchangeably in most places but possibly distinguishing "any bank customer" (Customer) from "someone with a branch interaction" (Client) | Possibly none — may be a genuine, unconfirmed distinction rather than a true duplicate | Yes — see Clarification Questions #1 |
| Branch Interaction vs. Client Interaction / Client Feedback Engine | The document title vs. its own architecture-diagram title and body language | Unclear whether scope is branch-only or broader | Yes — carried from BS-01/02/03; restated here as the vocabulary-level instance |
| Low Score vs. Negative Feedback | Used together ("low scores or negative feedback") without clarifying whether these are one condition or two | Possibly two distinct trigger types (a numeric threshold and a qualitative sentiment signal) treated as one | Yes — see Clarification Questions #2 |
| Servicing Interaction | Boundary of what counts (any contact vs. only resolved ones) is undefined | N/A | Yes — carried from BS-02 CQ-08 |
| Role-Specific (survey templates) | Unclear whether "role" refers to the client's role or the staff member's role | N/A | Yes — carried from BS-02 CQ-09 |

---

## K. Business Specification Update

*Only the permitted sections are touched.*

- **Business Vocabulary:** new section, per A above — this document is now the canonical source, superseding the informal glossaries in BS-01 and BS-03.
- **Glossary:** Section B supersedes BS-01 §11 and BS-03's Glossary addition.
- **Business Context:** adds the Client/Customer and Branch Interaction/Client Interaction terminology ambiguities as a formal note, reinforcing (not duplicating) BS-01 §7's business-context narrative.
- **Open Questions:** adds the five items in Section J as vocabulary-level clarification questions, cross-referenced to their BS-02/BS-03 origins where they recur.

---

## L. Appendix — NOT PART OF CONTRACTUAL SCOPE

**Candidate Future Terms**
- If BankUnited confirms a broader (non-branch) scope for this initiative, terms like "Digital Interaction" or "Contact Center Interaction" may need to be added as siblings to Pivotal Client Moment (TERM-001) in a later revision.

**AI Observations**
- The Business Entity Register (F), Concept Relationship Register (G), and Data Dictionary (H) together approach the substance of a conceptual data model, even though none use ER notation, keys, or cardinality. This is a deliberate reading of Golden Rule 7 (business concepts, not database/ER design) — worth a second look if a stricter interpretation is intended for future runs of this prompt.
- Sections A and F use two different scoring vocabularies ("Confidence" vs. "Evidence Score") for what appears to be the same underlying judgment. Worth reconciling into one scale in a future version of this prompt.

**Semantic Improvements**
- A single terminology-alignment pass (Client vs. Customer, Branch vs. Client Interaction) early in the engagement would remove two recurring ambiguities that currently surface across BS-01, BS-02, BS-03, and this document.

**Workshop Topics**
- Resolve Client vs. Customer terminology.
- Resolve Branch Interaction vs. Client Interaction / Client Feedback Engine naming.
- Define "low score" vs. "negative feedback" as one condition or two.

---

## Clarification Questions

*Semantic questions only, filtered for downstream consistency impact.*

1. Should "Client" or "Customer" be the single canonical term across all downstream specifications, or do they intentionally refer to different populations (e.g., any BankUnited customer vs. someone who has had a branch interaction)?
2. Is "low score" a distinct, separately-defined triggering condition from "negative feedback" (e.g., a numeric threshold vs. a qualitative sentiment signal), or are they two descriptions of the same condition?
3. Is "Branch Interaction" the intended scope boundary, with "Client Interaction" simply loose phrasing for the same thing — or does "Client Feedback Engine" (used in the architecture diagram title) signal a broader intended scope?
4. Does "Servicing Interaction" include any client contact, or only a resolved/closed one? (Vocabulary-level restatement of BS-02 CQ-08, since it affects the canonical definition of ENT-004's sub-types.)
5. Does "role-specific" survey content mean the client's role or the staff member's role? (Vocabulary-level restatement of BS-02 CQ-09, since it affects how TERM-003 is canonically defined.)

---

## Validation

- No invented terminology — every Term ID in Section A traces to explicit source text; BKU and BAU expansions are flagged Medium confidence since they are contextual/standard expansions, not spelled out verbatim.
- Canonical IDs only for evidenced concepts — no ID was assigned to any concept without direct textual or diagram evidence.
- One canonical term per concept — achieved for Frequency Controls/Throttling and Opt-Out Management/Opt-Out Registry; **not achieved** for Client/Customer and Branch Interaction/Client Interaction, where a canonical choice is deliberately withheld pending clarification rather than picked arbitrarily.
- Synonyms mapped — Section C.
- No implementation details — SSO, and all vendor/product names appearing in Slides 5–7 (e.g., the integration and delivery mechanisms), are excluded throughout.
- Traceability established — Section I, to the extent downstream artifacts currently exist; remaining columns are explicitly marked pending rather than fabricated.

---

*Prepared per Clarium AISDLC BS-04 methodology. Establishes the semantic foundation for Business Rules, Business Capability Model, Use Cases, UI Labels, API Naming, Data Dictionary, Reports, Test Cases, Documentation, and any future Knowledge Graph/Ontology work.*

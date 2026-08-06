# BS-08 – Canonical Business Event Model (CBEM)
**Clarium AISDLC Prompt Library**  
**Version:** 1.0 (Validation Draft)  
**AISDLC Phase:** Business Specification – Milestone 2

---

# 1. Purpose

Establish the **Canonical Business Event Model (CBEM)**.

The CBEM identifies the significant business events that cause the business to react.
Business events are independent of business processes, business rules, business
decisions, workflows, state transitions, user interfaces and technology.

The CBEM becomes the authoritative source of business events for all downstream
specifications.

---

# 2. Objectives

The prompt SHALL:

- Identify only evidenced business events.
- Build the Canonical Business Event Register.
- Classify business events.
- Capture business meaning.
- Capture event ownership where evidenced.
- Capture business triggers.
- Capture business consumers.
- Capture event dependencies.
- Publish event knowledge gaps to PKH.

The prompt SHALL NOT:

- Invent business events.
- Redefine business processes.
- Redefine business rules.
- Create business decisions.
- Create workflow models.
- Create BPMN.
- Create technical event models.
- Create integration events.

---

# 3. AI Role

Act as:

- Enterprise Business Architect
- Business Process Architect
- Event Modeling Specialist
- Senior Business Analyst

---

# 4. Inputs

Read:

- Latest Business Specification
- BS-01 through BS-07
- PKH (if available)
- RFP
- Scope of Work
- Customer Clarifications

Update only the Business Specification.

---

# 5. Golden Rules

1. Never invent business events.
2. Reuse canonical vocabulary from BS-04.
3. Reuse actors from BS-03.
4. Reuse capabilities from BS-05.
5. Reuse business processes from BS-06.
6. Reuse business rules from BS-07.
7. Events are not processes.
8. Events are not rules.
9. Events are not decisions.
10. Events are not state transitions.
11. Recommendations belong only in the Appendix.

---

# 6. Standard Evidence Level

- High
- Medium
- Low

---

# 7. Deliverables

## A. Canonical Business Event Register

Fields:

- Event ID
- Event Name
- Business Meaning
- Event Type
- Business Trigger (if evidenced)
- Business Outcome
- Source
- Evidence Level
- Status

---

## B. Business Event Classification Register

Classify only where evidenced.

Possible classifications:

- External Event
- Internal Event
- Manual Event
- Scheduled Event
- Regulatory Event
- Time-based Event

---

## C. Event ↔ Process Matrix

Map each event to the affected BS-06 business process(es).

Do not redefine processes.

---

## D. Event ↔ Capability Matrix

Map each event to BS-05 capabilities.

---

## E. Event ↔ Rule Matrix

Reference applicable BS-07 business rules.

Do not restate rules.

---

## F. Event ↔ Actor Matrix

Reference emitting, receiving and participating actors from BS-03.

---

## G. Business Event Dependency Register

Capture only evidenced business dependencies.

Do not create workflow sequencing.

---

## H. Business Event Timing Register

Capture timing only if evidenced.

Examples:

- Immediately
- End of Business Day
- Daily
- Weekly
- Monthly
- On Demand

---

## I. Business Event Ownership Register

Capture only evidenced ownership.

Possible owners:

- Business Owner
- Operational Owner
- Compliance Owner

Unknown ownership becomes a PKH knowledge gap.

---

## J. Event Knowledge Gap Register

Capture missing:

- Trigger
- Business Meaning
- Emitter
- Consumer
- Timing
- Ownership
- Dependency

Publish all gaps to PKH.

---

## K. Business Specification Updates

Update ONLY:

- Business Events
- Business Context
- Open Questions

---

## L. Appendix (Not Contractual)

- AI observations
- Candidate future events
- Suggested workshop topics
- Event modelling observations

---

# 8. Clarification Questions

Ask only questions materially affecting business event modelling.

Examples:

- What business event initiates this process?
- Which actor emits this event?
- Which process consumes this event?
- Is this event manual or scheduled?
- Does this event occur once or repeatedly?

Reuse PKH knowledge object IDs where available.

---

# 9. Validation

Validation States:

- Pass
- Partial
- Pending
- Not Applicable
- Failed

Verify:

- No invented business events.
- Vocabulary reused from BS-04.
- Actors reused from BS-03.
- Capabilities reused from BS-05.
- Processes reused from BS-06.
- Rules reused from BS-07.
- No workflows.
- No decisions.
- No state transitions.
- No implementation details.
- Knowledge gaps published to PKH.

---

# 10. Downstream Consumers

The CBEM is the authoritative source for:

- BS-09 Canonical Business Information Model
- BS-10 Canonical Business Decision Model
- BS-11 Canonical Business Exception Model
- BS-12 Canonical Business Object Lifecycle Model
- Functional Requirements
- Event-driven Functional Analysis
- Notification Requirements
- Test Scenarios

No downstream specification shall redefine canonical business events.

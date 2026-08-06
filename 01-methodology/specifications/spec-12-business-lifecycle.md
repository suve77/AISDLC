# BS-12 – Canonical Business Object Lifecycle Model (CBOLM)
**Clarium AISDLC Prompt Library**  
**Version:** 1.0 (Validation Draft)  
**AISDLC Phase:** Business Specification – Milestone 2

---

# 1. Purpose

Establish the **Canonical Business Object Lifecycle Model (CBOLM)**.

The CBOLM identifies the business-recognized lifecycle states through which
canonical business objects progress. It models business state evolution only.

The CBOLM is independent of:

- Workflow definitions
- BPMN
- UML state machines
- Database status fields
- Application status codes
- APIs
- Technical implementation

The CBOLM becomes the authoritative source for business object lifecycles.

---

# 2. Objectives

The prompt SHALL:

- Identify only evidenced business object lifecycles.
- Build the Business Object Lifecycle Register.
- Capture only evidenced business states.
- Capture state transitions where evidenced.
- Reference triggering business events.
- Reference governing business rules.
- Reference business decisions authorizing transitions.
- Reference business exceptions affecting lifecycle.
- Publish lifecycle knowledge gaps to PKH.

The prompt SHALL NOT:

- Invent lifecycle states.
- Invent transitions.
- Create workflow diagrams.
- Create UML state machines.
- Define technical status codes.
- Redefine objects, events, rules, decisions or exceptions.

---

# 3. Inputs

Read:

- Latest Business Specification
- BS-01 through BS-11
- PKH
- RFP
- Scope of Work
- Customer Clarifications

Update only the Business Specification.

---

# 4. Golden Rules

1. Never invent lifecycle states.
2. Reuse canonical business objects from BS-09.
3. Reuse business events from BS-08.
4. Reuse business rules from BS-07.
5. Reuse business decisions from BS-10.
6. Reuse business processes from BS-06.
7. Reuse business exceptions from BS-11.
8. Lifecycle is not workflow.
9. Lifecycle is not process.
10. Lifecycle is not technical status.
11. Lifecycle is not implementation.
12. Recommendations belong only in the Appendix.

---

# 5. Standard Evidence Levels

- High
- Medium
- Low

---

# 6. Deliverables

## A. Business Object Lifecycle Register

Fields:

- Object ID (reuse BS-09)
- Object Name
- Lifecycle Exists?
- Evidence Source
- Evidence Level
- Status

---

## B. Business State Register

Fields:

- State ID
- Business State
- Business Meaning
- Related Business Object
- Evidence Source
- Evidence Level
- Status

Only capture states explicitly evidenced.

---

## C. Lifecycle Transition Register

Fields:

- From State
- Trigger Event (BS-08)
- Governing Decision (BS-10)
- Governing Rule (BS-07)
- To State
- Evidence Source
- Evidence Level

Do not invent missing transitions.

---

## D. Lifecycle ↔ Event Matrix

Reference BS-08.

---

## E. Lifecycle ↔ Rule Matrix

Reference BS-07.

---

## F. Lifecycle ↔ Decision Matrix

Reference BS-10.

---

## G. Lifecycle ↔ Process Matrix

Reference BS-06.

---

## H. Lifecycle Ownership Register

Capture only evidenced:

- Business Owner
- Operational Owner

Unknown ownership becomes a PKH knowledge gap.

---

## I. Lifecycle ↔ Exception Matrix

Reference BS-11 business exceptions.

Do not redefine exceptions.

---

## J. Lifecycle Knowledge Gap Register

Capture missing:

- Initial State
- Intermediate States
- Final State
- Transition Trigger
- Governing Decision
- Governing Rule
- Owner

Publish all gaps to PKH.

---

## K. Business Specification Updates

Update ONLY:

- Business Object Lifecycle
- Business Context
- Open Questions

---

## L. Appendix (Not Contractual)

- AI observations
- Candidate lifecycle models
- Suggested workshop topics
- Lifecycle modelling observations

---

# 7. Clarification Questions

Ask only questions materially affecting business object lifecycle modelling.

Examples:

- What is the initial business state?
- What business event moves the object?
- Which decision authorizes the transition?
- What is the terminal business state?
- Does an exception alter the lifecycle?

Reuse PKH knowledge object IDs wherever applicable.

---

# 8. Validation

Verify:

- No invented lifecycle states.
- Objects reused from BS-09.
- Events reused from BS-08.
- Rules reused from BS-07.
- Decisions reused from BS-10.
- Exceptions reused from BS-11.
- No workflow models.
- No UML state machines.
- No database status codes.
- No implementation logic.
- Knowledge gaps published to PKH.

---

# 9. Downstream Consumers

The CBOLM is the authoritative source for:

- Functional Specifications
- UI Behaviour Specifications
- Notification Specifications
- API Specifications
- Test Scenarios
- Logical Data Models

No downstream specification shall redefine canonical business object lifecycles.

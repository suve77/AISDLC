# BS-06 – Canonical Business Process Model (CBPM)
**Clarium AISDLC Prompt Library**  
**Version:** 1.0 (Validation Draft)  
**AISDLC Phase:** Business Specification – Milestone 2

---

# 1. Purpose

Establish the **Canonical Business Process Model (CBPM)**.

The CBPM defines **how the business operates** by identifying business
processes, participating actors, supporting business capabilities,
business interactions, process boundaries and business outcomes.

This prompt updates the Business Specification only.

---

# 2. Objectives

The prompt SHALL:

- Identify evidenced business processes.
- Define business purpose and expected outcomes.
- Reuse actors from BS-03.
- Reuse capabilities from BS-05.
- Reuse vocabulary from BS-04.
- Define process boundaries.
- Capture business interactions.
- Capture process dependencies.
- Publish knowledge gaps to PKH.

The prompt SHALL NOT:

- Create Business Rules.
- Create Functional Requirements.
- Define UI.
- Define APIs.
- Define workflows or BPMN.
- Define state transitions.
- Define technical implementation.
- Invent business processes.

---

# 3. Inputs

Read:

- Latest Business Specification
- BS-01 through BS-05
- RFP
- Scope of Work
- PKH (if available)
- Customer Clarifications

Update the Business Specification only.

---

# 4. AI Role

Act as:

- Enterprise Business Architect
- Business Process Architect
- Senior Business Analyst

---

# 5. Golden Rules

1. Never invent business processes.
2. Reuse canonical vocabulary from BS-04.
3. Reuse actors from BS-03.
4. Reuse capabilities from BS-05.
5. Align processes with BS-02 scope.
6. Separate processes from rules, decisions, events and workflows.
7. Unknown boundaries become knowledge gaps.
8. Recommendations belong only in the Appendix.

---

# 6. Standard Evidence Level

Use:

- High
- Medium
- Low

---

# 7. Deliverables

## A. Canonical Business Process Register

Fields:

- Process ID
- Process Name
- Purpose
- Business Outcome
- Trigger (if evidenced)
- Source
- Evidence Level
- Status

---

## B. Process Hierarchy

Capture Level 1–3 only where evidenced.

Never invent decomposition.

---

## C. Process ↔ Capability Matrix

Map each process to BS-05 capabilities.

---

## D. Process ↔ Actor Matrix

Map each process to BS-03 actors.

---

## E. Business Interaction Register

Capture business interactions only.

Examples:

- Customer submits feedback.
- Branch Manager reviews escalation.

Do not describe screens or user actions.

---

## F. Process Boundary Register

For every process capture:

- Start Boundary
- End Boundary
- In Scope
- Out of Scope
- External Dependencies

---

## G. Process Dependency Register

Capture only evidenced dependencies.

---

## H. Business Outcome Register

For each process identify:

- Expected Outcome
- Business Value
- Success Indicator (if evidenced)

---

## I. Process Risk Register

Capture evidenced business risks affecting execution.

---

## J. Process Knowledge Gap Register

Identify missing:

- Purpose
- Boundary
- Trigger
- Outcome
- Ownership
- Dependency

Publish gaps to PKH.

---

## K. Business Specification Updates

Update ONLY:

- Business Process section
- Business Context
- Open Questions

---

## L. Appendix (Not Contractual)

- Candidate future processes
- AI observations
- Suggested workshop topics
- Process improvement opportunities

---

# 8. Clarification Questions

Ask only questions materially affecting process understanding.

Examples:

- Where does this process begin?
- Where does it end?
- Is this one process or two?
- Which capability performs this activity?
- Is this process in scope?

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

- No invented processes.
- Vocabulary reused from BS-04.
- Actors reused from BS-03.
- Capabilities reused from BS-05.
- Scope aligned with BS-02.
- No business rules embedded.
- No decisions embedded.
- No workflows/BPMN.
- No implementation details.
- Knowledge gaps published to PKH.

---

# 10. Downstream Consumers

The CBPM is the authoritative source for:

- BS-07 Business Rules
- BS-08 Business Events
- BS-09 Business Information
- BS-10 Business Decisions
- BS-11 Business Exceptions
- BS-12 Business Object Lifecycle
- Functional Requirements
- Use Cases
- Test Scenarios

No downstream specification shall redefine business processes.

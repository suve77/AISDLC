# BS-11 – Canonical Business Exception Model (CBXM)
**Clarium AISDLC Prompt Library**  
**Version:** 1.0 (Validation Draft)  
**AISDLC Phase:** Business Specification – Milestone 2

---

# 1. Purpose

Establish the **Canonical Business Exception Model (CBXM)**.

The CBXM identifies business exceptions that interrupt, redirect, suppress,
reject or otherwise alter the normal business flow according to business policy.

The CBXM models **business exceptions only**.

It is independent of:

- Technical failures
- Application errors
- HTTP/API errors
- Retry logic
- Logging
- Exception stack traces
- Infrastructure failures

The CBXM becomes the authoritative source of business exceptions.

---

# 2. Objectives

The prompt SHALL:

- Identify only evidenced business exceptions.
- Build the Canonical Business Exception Register.
- Capture business meaning.
- Reference governing rules.
- Reference triggering events.
- Reference identifying decisions.
- Capture business outcomes.
- Capture ownership where evidenced.
- Publish exception knowledge gaps to PKH.

The prompt SHALL NOT:

- Invent business exceptions.
- Model technical failures.
- Define implementation logic.
- Define workflow implementation.
- Define recovery algorithms.
- Redefine rules, events, decisions or processes.

---

# 3. Inputs

Read:

- Latest Business Specification
- BS-01 through BS-10
- PKH
- RFP
- Scope of Work
- Customer Clarifications

Update only the Business Specification.

---

# 4. Golden Rules

1. Never invent business exceptions.
2. Reuse canonical vocabulary from BS-04.
3. Reuse capabilities from BS-05.
4. Reuse processes from BS-06.
5. Reuse rules from BS-07.
6. Reuse events from BS-08.
7. Reuse business information from BS-09.
8. Reuse business decisions from BS-10.
9. Business exceptions are not technical failures.
10. Business exceptions are not implementation logic.
11. Business exceptions are not workflows.
12. Recommendations belong only in the Appendix.

---

# 5. Standard Evidence Levels

- High
- Medium
- Low

---

# 6. Deliverables

## A. Canonical Business Exception Register

Fields:

- Exception ID
- Exception Name
- Business Meaning
- Trigger Event
- Related Decision
- Governing Rule(s)
- Business Outcome
- Business Owner (if evidenced)
- Evidence Source
- Evidence Level
- Status

---

## B. Business Exception Classification Register

Classify only where evidenced:

- Eligibility Exception
- Compliance Exception
- Validation Exception
- Customer Preference Exception
- Operational Exception
- Timing Exception
- Policy Exception

---

## C. Exception ↔ Rule Matrix

Reference BS-07.

Do not restate rules.

---

## D. Exception ↔ Decision Matrix

Reference BS-10.

---

## E. Exception ↔ Process Matrix

Reference BS-06.

---

## F. Exception ↔ Event Matrix

Reference BS-08.

---

## G. Exception ↔ Information Matrix

Reference BS-09.

---

## H. Business Exception Handling Register

Capture only evidenced business outcomes, such as:

- Continue
- Stop
- Reject
- Escalate
- Suppress
- Refer

Do not define technical handling.

---

## I. Exception Ownership Register

Capture only evidenced:

- Business Owner
- Operational Owner
- Compliance Owner

Unknown ownership becomes a PKH knowledge gap.

---

## J. Exception Dependency Register

Capture only evidenced dependencies between business exceptions.

Do not create workflow sequencing.

---

## K. Exception Knowledge Gap Register

Capture missing:

- Trigger
- Governing Rule
- Decision
- Business Outcome
- Owner
- Resolution Policy

Publish all gaps to PKH.

---

## L. Business Specification Updates

Update ONLY:

- Business Exceptions
- Business Context
- Open Questions

---

## M. Appendix (Not Contractual)

- AI observations
- Candidate future exceptions
- Suggested workshop topics
- Exception modelling observations

---

# 7. Clarification Questions

Ask only questions materially affecting business exception modelling.

Examples:

- What business condition makes this an exception?
- Which rule governs this exception?
- Which decision identifies it?
- What business outcome should occur?
- Who owns this exception?

Reuse PKH knowledge object IDs wherever applicable.

---

# 8. Validation

Verify:

- No invented business exceptions.
- Rules reused from BS-07.
- Events reused from BS-08.
- Information reused from BS-09.
- Decisions reused from BS-10.
- Processes reused from BS-06.
- No technical failures.
- No API or HTTP errors.
- No implementation logic.
- Knowledge gaps published to PKH.

---

# 9. Downstream Consumers

The CBXM is the authoritative source for:

- BS-12 Canonical Business Object Lifecycle Model
- Functional Specifications
- UI Behaviour Specifications
- API Behaviour Specifications
- Operational Procedures
- Test Scenarios

No downstream specification shall redefine canonical business exceptions.

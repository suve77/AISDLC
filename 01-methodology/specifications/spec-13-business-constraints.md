# BS-13 – Canonical Business Constraints & Compliance Model (CBCCM)
**Clarium AISDLC Prompt Library**  
**Version:** 1.0 (Validation Draft)  
**AISDLC Phase:** Business Specification – Milestone 2

---

# 1. Purpose

Establish the **Canonical Business Constraints & Compliance Model (CBCCM)**.

The CBCCM identifies the business constraints that govern why the business must
behave in particular ways. It captures business obligations and compliance
drivers independently of implementation.

The CBCCM is independent of:

- Compliance controls
- Audit procedures
- Technical enforcement
- Security implementation
- System configuration
- Workflow implementation

The CBCCM becomes the authoritative source of business constraints.

---

# 2. Objectives

The prompt SHALL:

- Identify only evidenced business constraints.
- Build the Canonical Business Constraint Register.
- Capture business rationale.
- Capture constraint origin.
- Reference implementing business rules.
- Reference enforcing business decisions.
- Identify affected business processes, information and capabilities.
- Capture evidenced compliance obligations.
- Publish knowledge gaps to PKH.

The prompt SHALL NOT:

- Invent constraints.
- Invent compliance controls.
- Redefine business rules.
- Redefine business decisions.
- Design governance frameworks.
- Define implementation controls.

---

# 3. Inputs

Read:

- Latest Business Specification
- BS-01 through BS-12
- PKH
- RFP
- Scope of Work
- Customer Clarifications

Update only the Business Specification.

---

# 4. Golden Rules

1. Never invent business constraints.
2. Reuse canonical vocabulary from BS-04.
3. Reuse capabilities from BS-05.
4. Reuse processes from BS-06.
5. Reuse rules from BS-07.
6. Reuse events from BS-08 where applicable.
7. Reuse business information from BS-09.
8. Reuse business decisions from BS-10.
9. Reuse business exceptions from BS-11 where applicable.
10. Constraints explain WHY; rules define WHAT.
11. Do not invent compliance controls.
12. Recommendations belong only in the Appendix.

---

# 5. Standard Evidence Levels

- High
- Medium
- Low

---

# 6. Deliverables

## A. Canonical Business Constraint Register

Fields:

- Constraint ID
- Constraint Name
- Business Meaning
- Business Rationale
- Constraint Source
- Applies To
- Evidence Source
- Evidence Level
- Status

---

## B. Business Constraint Classification Register

Classify only where evidenced:

- Regulatory Constraint
- Legal Constraint
- Corporate Policy Constraint
- Customer Policy Constraint
- Operational Constraint
- Contractual Constraint
- Privacy Constraint
- Timing Constraint

---

## C. Constraint ↔ Rule Matrix

Reference BS-07 only.

---

## D. Constraint ↔ Decision Matrix

Reference BS-10 only.

---

## E. Constraint ↔ Process Matrix

Reference BS-06 only.

---

## F. Constraint ↔ Information Matrix

Reference BS-09 only.

---

## G. Constraint ↔ Capability Matrix

Reference BS-05 only.

---

## H. Compliance Obligation Register

Capture only evidenced:

- Compliance Obligation
- Compliance Owner
- Evidence Source

Do not invent controls.

---

## I. Constraint Dependency Register

Capture only evidenced dependencies.

Do not create governance models.

---

## J. Constraint Knowledge Gap Register

Capture missing:

- Constraint Source
- Business Rationale
- Compliance Owner
- Governing Rule
- Governing Decision
- Business Scope

Publish all gaps to PKH.

---

## K. Business Specification Updates

Update ONLY:

- Business Constraints
- Compliance Context
- Open Questions

---

## L. Appendix (Not Contractual)

- AI observations
- Candidate future constraints
- Suggested workshop topics
- Constraint modelling observations

---

# 7. Clarification Questions

Ask only questions materially affecting business constraints and compliance.

Examples:

- What business obligation creates this constraint?
- What regulation or policy is the source?
- Which business rule implements it?
- Which decision enforces it?
- Who owns compliance?

Reuse PKH knowledge object IDs wherever applicable.

---

# 8. Validation

Verify:

- No invented constraints.
- No duplicated business rules.
- No compliance controls.
- No audit procedures.
- No implementation logic.
- Constraints traced to rationale.
- Rules reused from BS-07.
- Decisions reused from BS-10.
- Knowledge gaps published to PKH.

---

# 9. Downstream Consumers

The CBCCM is the authoritative source for:

- Functional Specifications
- Non-Functional Specifications
- Security Specifications
- Privacy Specifications
- Compliance Specifications
- Audit Specifications
- Acceptance Criteria
- Test Strategy

No downstream specification shall redefine canonical business constraints.

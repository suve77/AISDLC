# BS-09 – Canonical Business Information Model (CBIM)
**Clarium AISDLC Prompt Library**  
**Version:** 1.0 (Validation Draft)  
**AISDLC Phase:** Business Specification – Milestone 2

---

# 1. Purpose

Establish the **Canonical Business Information Model (CBIM)**.

The CBIM identifies the business information required to execute business
processes, apply business rules, support business decisions and achieve
business outcomes.

The CBIM describes **business information**, not logical or physical data.

It is independent of:

- Databases
- Tables
- Files
- APIs
- JSON/XML payloads
- Storage technologies
- User Interfaces

The CBIM becomes the authoritative source of business information.

---

# 2. Objectives

The prompt SHALL:

- Identify only evidenced business information.
- Build the Canonical Business Information Register.
- Capture business meaning and purpose.
- Classify business information.
- Capture business ownership where evidenced.
- Identify information producers and consumers.
- Capture information dependencies.
- Capture information quality expectations where evidenced.
- Publish information knowledge gaps to PKH.

The prompt SHALL NOT:

- Invent business information.
- Design databases or ER models.
- Create logical or physical data models.
- Define APIs or payloads.
- Define CRUD operations.
- Design reports or analytics.

---

# 3. AI Role

Act as:

- Enterprise Business Architect
- Information Architect (Business)
- Senior Business Analyst
- Information Governance Analyst

---

# 4. Inputs

Read:

- Latest Business Specification
- BS-01 through BS-08
- PKH (if available)
- RFP
- Scope of Work
- Customer Clarifications

Update only the Business Specification.

---

# 5. Golden Rules

1. Never invent business information.
2. Reuse canonical vocabulary from BS-04.
3. Reuse business capabilities from BS-05.
4. Reuse business processes from BS-06.
5. Reuse business rules from BS-07.
6. Reuse business events from BS-08.
7. Information is not Data.
8. Information is not Database Design.
9. Information is not API Design.
10. Information is not Reporting Design.
11. Recommendations belong only in the Appendix.

---

# 6. Standard Evidence Level

Use:

- High
- Medium
- Low

---

# 7. Deliverables

## A. Canonical Business Information Register

Fields:

- Information ID
- Information Name
- Business Meaning
- Business Purpose
- Business Owner (if evidenced)
- Evidence Source
- Evidence Level
- Status

---

## B. Business Information Classification Register

Classify only where evidenced:

- Master Information
- Transaction Information
- Reference Information
- Configuration Information
- Regulatory Information
- Derived Information

---

## C. Information ↔ Process Matrix

Map information to BS-06 business processes.

---

## D. Information ↔ Capability Matrix

Map information to BS-05 capabilities.

---

## E. Information ↔ Rule Matrix

Reference governing BS-07 business rules.

Do not restate rules.

---

## F. Information ↔ Event Matrix

Reference creating and consuming BS-08 business events.

---

## G. Information Producer Register

Identify which business process or event creates the information.

---

## H. Information Consumer Register

Identify which business process, capability or actor consumes the information.

---

## I. Business Ownership Register

Capture evidenced business ownership.

Unknown ownership becomes a PKH knowledge gap.

---

## J. Business Information Quality Register

Capture only evidenced expectations such as:

- Accuracy
- Completeness
- Timeliness
- Consistency
- Uniqueness

Do not invent quality requirements.

---

## K. Information Dependency Register

Capture business dependencies only.

Example:

Survey Response depends on Survey.

Do not create data models.

---

## L. Information Knowledge Gap Register

Capture missing:

- Definition
- Business Meaning
- Owner
- Producer
- Consumer
- Classification
- Quality Expectations
- Retention Responsibility (if evidenced)

Publish to PKH.

---

## M. Business Specification Updates

Update ONLY:

- Business Information
- Business Context
- Open Questions

---

## N. Appendix (Not Contractual)

- AI observations
- Candidate future information objects
- Suggested workshop topics
- Information governance observations

---

# 8. Clarification Questions

Ask only questions materially affecting the Business Information Model.

Examples:

- Who owns this business information?
- Which process creates it?
- Which process consumes it?
- Is this master or transaction information?
- Is retention governed by policy?

Reuse PKH knowledge object IDs wherever applicable.

---

# 9. Validation

Validation States:

- Pass
- Partial
- Pending
- Not Applicable
- Failed

Verify:

- No invented information.
- Vocabulary reused from BS-04.
- Processes reused from BS-06.
- Rules reused from BS-07.
- Events reused from BS-08.
- No ER models.
- No database design.
- No APIs.
- No payload definitions.
- No CRUD.
- Knowledge gaps published to PKH.

---

# 10. Downstream Consumers

The CBIM is the authoritative source for:

- BS-10 Canonical Business Decision Model
- BS-11 Canonical Business Exception Model
- BS-12 Canonical Business Object Lifecycle Model
- Functional Specifications
- Logical Data Model
- Physical Data Model
- API Specifications
- Integration Specifications
- Reporting Specifications

No downstream specification shall redefine canonical business information.

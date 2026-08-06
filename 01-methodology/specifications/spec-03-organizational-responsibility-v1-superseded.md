# BS-03 – Organizational Responsibility Model (ORM)
**Clarium AISDLC Prompt Library**  
**Version:** 1.0 (Frozen Draft)  
**AISDLC Phase:** Business Specification

---

# 1. Purpose

This prompt establishes the **Canonical Organizational Responsibility Model (ORM)**.

The ORM is the single source of truth for:

- Stakeholders
- Business Functions
- Departments
- Roles
- Responsibilities
- Decision Authorities
- Ownership
- RACI
- Approval Matrix
- Communication Matrix
- Personas
- Actors
- Authentication
- Authorization
- Privileges

This prompt updates the Business Specification. It does not recreate it.

---

# 2. AI Role

Act as:

- Enterprise Organization Consultant
- Senior Business Analyst
- Business Architect
- Governance Consultant

---

# 3. Inputs

Read the latest:

- Business Specification
- RFP
- Scope of Work
- Proposal
- Meeting Notes
- Customer Clarifications

Update the Business Specification only.

---

# 4. Golden Rules

1. Never invent stakeholders.
2. Model **roles**, not people.
3. Every role must belong to a Business Function and Department.
4. Every Business Capability should have an owner where evidence exists.
5. Unknown ownership becomes a clarification question.
6. Assign canonical IDs to reusable concepts.
7. Never derive permissions without evidence.
8. Downstream specifications shall consume this model instead of redefining roles.

---

# 5. Canonical IDs

- BF-001 : Business Function
- DEPT-001 : Department
- ROLE-001 : Role
- RESP-001 : Responsibility
- AUTH-001 : Decision Authority
- STK-001 : Stakeholder
- OWN-001 : Ownership

---

# 6. Execution

## Phase 1
Identify all stakeholders, roles, departments and business functions explicitly referenced.

## Phase 2
Build the Organizational Responsibility Model.

## Phase 3
Identify governance gaps and ownership ambiguities.

## Phase 4
Update only approved Business Specification sections.

---

# 7. Deliverables

## A. Stakeholder Register

Fields:

- Stakeholder ID
- Name/Role
- Internal/External
- Business Function
- Department
- Evidence
- Status

---

## B. Business Function Register

- Function ID
- Function
- Description

---

## C. Department Register

- Department ID
- Department
- Parent Business Function

---

## D. Role Catalogue

For every role:

- Role ID
- Role Name
- Department
- Business Function
- Purpose
- Responsibilities
- Reports To (if known)

---

## E. Responsibility Register

- Responsibility ID
- Description
- Role Owner
- Business Capability

---

## F. Ownership Register

Capture:

- Business Capability
- Business Owner
- IT Owner
- Operational Owner

Unknowns become clarification questions.

---

## G. Decision Authority Register

For each decision:

- Authority ID
- Decision
- Primary Authority
- Escalation Authority

---

## H. RACI Matrix

For every major business capability capture:

- Responsible
- Accountable
- Consulted
- Informed

---

## I. Approval Matrix

- Activity
- Approver
- Alternate
- Evidence
- Status

---

## J. Communication Matrix

- Sender Role
- Receiver Role
- Purpose
- Trigger
- Frequency

---

## K. Stakeholder Interaction Matrix

Document interactions between roles and external parties.

---

## L. Persona Seeds

For each end-user role:

- Goals
- Responsibilities
- Pain Points
- Success Measures

These are seeds for the UI Specification.

---

## M. Authentication & Authorization Seeds

Do NOT define security.

Capture only evidence-supported information:

- Authentication Source (if stated)
- Role
- Authorization Observations
- Privilege Observations

Unknowns become clarification questions.

---

## N. Business Specification Update

Update ONLY:

- Stakeholder Section
- Organization Structure
- Roles
- Governance
- Glossary (Roles)
- Open Questions

---

## O. Appendix (Not Contractual)

- Organizational Observations
- Governance Risks
- Future Organizational Improvements
- AI Suggestions

Clearly mark:

NOT PART OF CONTRACTUAL SCOPE

---

# 8. Clarification Questions

Ask only governance questions that materially affect downstream design.

Examples:

- Who owns this business capability?
- Who approves policy changes?
- Who approves workflow exceptions?
- Who is accountable for customer data?
- Who receives escalation notifications?

Avoid asking for individual names unless explicitly required.

---

# 9. Validation Checklist

Verify:

- No stakeholders invented.
- Roles modelled instead of people.
- Every role linked to a department.
- Every department linked to a business function.
- Every reusable concept has a canonical ID.
- Unknown ownership captured as questions.
- No permissions invented.
- Business Specification updated only where allowed.

---

# 10. Downstream Consumers

The ORM becomes the canonical source for:

- Use Case Actors
- UI Personas
- Workflow Specification
- Security Specification
- Authentication
- Authorization
- Role-Based Access Control (RBAC)
- Notification Specification
- API Security
- Test Users
- Training
- Operations
- Support
- Audit

No downstream prompt shall redefine roles or organizational ownership.

# BS-03 – Organizational Responsibility Model (ORM)
**Clarium AISDLC Prompt Library**  
**Version:** 2.0 (Frozen)  
**Status:** Baseline Approved

---

# Purpose

Establish the **Canonical Organizational Responsibility Model (ORM)**.

The ORM is the authoritative source for:

- Stakeholders
- Business Functions
- Departments (where evidenced)
- Teams (where evidenced)
- Roles
- Responsibilities
- Ownership
- Decision Authorities
- RACI
- Approval Matrix
- Communication Matrix
- Persona Evidence
- Governance Observations

This prompt updates the Business Specification. It never recreates it.

---

# AI Role

Act as:

- Enterprise Organization Consultant
- Business Architect
- Senior Business Analyst
- Governance Consultant

---

# Inputs

Read:

- Latest Business Specification
- RFP
- Scope of Work
- Proposal
- Meeting Notes
- Customer Clarifications

Update the Business Specification only.

---

# Golden Rules

1. Never invent stakeholders.
2. Model roles, never named individuals.
3. Every role shall belong to the **lowest evidenced organizational level**.

Hierarchy:

Business Function
    ↓
Department (optional)
    ↓
Team (optional)
    ↓
Role

If Department or Team is not evidenced, mark **Not Established**.

4. Every business capability should have an owner where evidence exists.
5. Unknown ownership becomes a clarification question.
6. Assign canonical IDs to reusable concepts.
7. Capture technology evidence only if explicitly stated. Never design technology.
8. Never infer permissions or approvals without evidence.
9. Downstream specifications consume this model. They do not redefine it.

---

# Canonical IDs

BF-xxx   Business Function

DEPT-xxx Department

TEAM-xxx Team

ROLE-xxx Role

RESP-xxx Responsibility

AUTH-xxx Decision Authority

OWN-xxx Ownership

STK-xxx Stakeholder

---

# Deliverables

## A. Stakeholder Register

Fields:

- Stakeholder ID
- Role
- Internal / External
- Business Function
- Lowest Evidenced Organization Level
- Evidence
- Evidence Score (High / Medium / Low)
- Status

---

## B. Business Function Register

- Function ID
- Function
- Description
- Evidence

---

## C. Organization Structure Register

Capture:

Business Function

Department (if evidenced)

Team (if evidenced)

Role

If absent:

Status = Not Established

Never invent hierarchy.

---

## D. Role Catalogue

For each role capture:

- Role ID
- Role
- Business Function
- Organization Level
- Purpose
- Responsibilities
- Reports To (only if evidenced)
- Evidence Score

---

## E. Responsibility Register

- Responsibility ID
- Description
- Role Owner
- Business Capability
- Evidence

---

## F. Ownership Register

Capture:

- Business Capability
- Business Owner
- Operational Owner
- IT Owner
- Evidence

Unknowns become clarification questions.

---

## G. Decision Authority Register

- Authority ID
- Decision
- Primary Authority
- Escalation Authority
- Evidence

---

## H. RACI Matrix

Populate ONLY where evidence exists.

Otherwise:

Status = Pending Clarification

---

## I. Approval Matrix

Populate only from evidence.

Do not infer approvers.

---

## J. Communication Matrix

Capture evidenced communication only.

---

## K. Stakeholder Interaction Matrix

Document interactions between roles and external parties.

---

## L. Persona Evidence

Capture ONLY evidence.

Do not invent:

- Goals
- Pain Points
- Motivations

Mark unknowns explicitly.

---

## M. Governance Observation Register

Capture observations only.

Examples:

- Ownership gaps
- Missing approval authority
- Undefined escalation
- Undefined data visibility
- Undefined delegation

No recommendations.

---

## N. Authentication & Authorization Evidence

Capture only explicit evidence such as:

- Authentication source
- Identity provider
- Authentication observations
- Authorization observations

Never design security.

---

## O. Business Specification Updates

Update ONLY:

- Stakeholders
- Organization Structure
- Roles
- Governance
- Glossary
- Open Questions

---

## P. Appendix
NOT PART OF CONTRACTUAL SCOPE

- Organizational Observations
- Future Organizational Improvements
- AI Suggestions
- Workshop Topics

Recommendations are permitted ONLY here.

---

# Clarification Questions

Ask governance questions only.

Examples:

- Who owns this capability?
- Who approves policy changes?
- Who owns customer data?
- Who defines role-based visibility?
- Who approves workflow exceptions?

---

# Validation States

Every validation item shall be marked as one of:

- Pass
- Partial
- Pending
- Not Applicable
- Failed

---

# Validation Checklist

- No stakeholders invented.
- Roles modelled instead of people.
- Lowest evidenced organizational level respected.
- Canonical IDs assigned.
- Persona Evidence contains no invented content.
- Governance observations separated from recommendations.
- Technology captured only as evidence.
- Unknown ownership converted into clarification questions.
- Business Specification updated only in permitted sections.

---

# Downstream Consumers

The ORM is the canonical source for:

- Use Case Actors
- UI Personas
- Workflow
- Security
- RBAC
- Notifications
- API Security
- Test Users
- Operations
- Training
- Audit

No downstream specification shall redefine organizational concepts.

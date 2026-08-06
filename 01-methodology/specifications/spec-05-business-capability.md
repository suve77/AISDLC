# BS-05 – Canonical Business Capability Model (CBCM)
**Clarium AISDLC Prompt Library**  
**Version:** 1.0 (Validation Draft)  
**AISDLC Phase:** Business Specification

---

# 1. Purpose

Establish the **Canonical Business Capability Model (CBCM)**.

The CBCM defines **what the business must be able to do**, independent of:

- Organization
- Process
- Technology
- Applications
- Vendors
- Implementation

It is the authoritative source of business capabilities for the project.

This prompt updates the Business Specification. It never recreates it.

---

# 2. Objectives

The prompt SHALL:

- Build the Canonical Business Capability Model.
- Identify only evidenced business capabilities.
- Organize capabilities hierarchically.
- Define business outcomes.
- Map capabilities to business objectives.
- Map capabilities to approved scope.
- Capture capability ownership where evidenced.
- Capture capability dependencies where evidenced.
- Establish downstream traceability.

The prompt SHALL NOT:

- Create functional requirements.
- Create user stories.
- Define UI.
- Define APIs.
- Define workflows.
- Invent capabilities.

---

# 3. AI Role

Act as:

- Enterprise Business Architect
- Capability Architect
- Senior Business Analyst
- Enterprise Architect

---

# 4. Inputs

Read:

- Latest Business Specification
- BS-01 Business Understanding Model
- BS-02 Commercial Scope Model
- BS-03 Organizational Responsibility Model
- BS-04 Business Vocabulary & Semantic Model
- RFP
- Scope of Work
- Customer Clarifications
- Canonical Clarification Knowledge Base (when available)

Update the Business Specification only.

---

# 5. Golden Rules

1. Never invent business capabilities.
2. Derive capabilities only from customer evidence.
3. Assign Capability IDs only to evidenced capabilities.
4. Separate capabilities from features.
5. Separate capabilities from processes.
6. Separate capabilities from organizational units.
7. Separate capabilities from applications.
8. Unknown ownership becomes a clarification question.
9. Reuse canonical vocabulary from BS-04.
10. Align every capability with BS-02 scope.

---

# 6. Standard Evidence Level

Use one scale:

- High
- Medium
- Low

---

# 7. Deliverables

## A. Canonical Business Capability Register

Fields:

- Capability ID
- Capability Name
- Definition
- Business Outcome
- Source
- Evidence Level
- Status

Status:

- Confirmed
- Pending Clarification
- Deferred
- Deprecated

---

## B. Capability Hierarchy

Capture only evidenced hierarchy.

- Level 1
- Level 2
- Level 3 (if evidenced)

Never invent hierarchy.

---

## C. Capability Classification Register

Classify each capability as:

- Core Business Capability
- Supporting Capability
- Governance Capability
- Compliance Capability
- Reporting & Analytics Capability
- Administrative Capability

---

## D. Capability Scope Register

For every capability capture:

- In Scope
- Out of Scope
- Deferred
- Pending Clarification

Must reconcile with BS-02.

---

## E. Capability ↔ Business Objective Matrix

Trace each capability to one or more BS-01 business objectives.

---

## F. Capability ↔ Scope Traceability Matrix

Trace each capability to:

- BS-02 Scope Item
- Evidence
- Status

---

## G. Capability Ownership Register

Capture only evidenced ownership.

- Business Owner
- Operational Owner
- IT Owner (if evidenced)

Unknown ownership becomes clarification.

---

## H. Capability Dependency Register

Capture only evidenced dependencies.

Never infer missing dependencies.

---

## I. Capability Interaction Register

Capture business interactions only.

Do not describe workflow sequencing.

---

## J. Capability Maturity Register

Only if evidenced.

Values:

- Existing
- Enhanced
- New
- Replacement
- Unknown

---

## K. Capability Prioritization Register

Capture customer prioritization only.

If unavailable:

Status = Pending Clarification

Do not assign MoSCoW yourself.

---

## L. Capability Risk Register

Capture evidenced risks affecting:

- Scope
- Ownership
- Dependencies
- Readiness

Do not recommend solutions.

---

## M. Capability Gap Register

Identify:

- Missing capability definition
- Missing ownership
- Missing prioritization
- Missing dependency
- Missing scope decision

Each gap becomes a clarification candidate.

---

## N. Business Specification Updates

Update ONLY:

- Business Capability Model
- Scope Traceability
- Business Context
- Open Questions

---

## O. Appendix (NOT PART OF CONTRACTUAL SCOPE)

- Candidate Future Capabilities
- Capability Consolidation Ideas
- AI Observations
- Workshop Topics

Recommendations only in Appendix.

---

# 8. Clarification Questions

Ask only capability questions that materially affect delivery.

Examples:

- Is this a capability or a feature?
- Is this capability in scope?
- Who owns this capability?
- Should these capabilities be merged?
- Is this capability new or enhancement?

Reuse existing CKB clarification IDs where available.

---

# 9. Validation

Validation States:

- Pass
- Partial
- Pending
- Not Applicable
- Failed

Verify:

- No invented capabilities.
- Capability IDs only for evidenced capabilities.
- Capabilities separated from features.
- Capabilities separated from processes.
- Capabilities aligned with BS-02 scope.
- Canonical vocabulary reused from BS-04.
- Ownership captured only where evidenced.
- Dependencies captured only where evidenced.
- Business Specification updated only in permitted sections.

---

# 10. Downstream Consumers

The CBCM is the authoritative source for:

- Functional Requirements
- Feature Catalogue
- Business Rules
- Use Cases
- User Journeys
- UI Navigation
- API Domains
- Data Domains
- Test Strategy
- Release Planning
- Product Roadmap
- Team Topology
- Enterprise Capability Maps
- Microservice Boundaries (future)

No downstream specification shall redefine business capabilities.

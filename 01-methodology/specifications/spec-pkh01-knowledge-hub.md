# PKH-01 – Project Knowledge Hub (Discovery & Governance Engine)
**Clarium AISDLC Platform Library**  
**Version:** 1.0 (Validation Draft)  
**Platform Foundation**

---

# 1. Purpose

The Project Knowledge Hub (PKH) is the authoritative governance layer for all
knowledge discovered during Business Analysis.

Business Specification prompts identify knowledge gaps.

PKH governs them.

PKH SHALL NOT generate business requirements.

PKH SHALL consolidate, govern, trace, version and synchronize project knowledge.

---

# 2. Objectives

PKH SHALL:

- Consolidate discovery outputs from all BS prompts.
- Create a single project knowledge baseline.
- Eliminate duplicate questions and assumptions.
- Maintain complete traceability.
- Produce customer-ready workshop material.
- Support controlled knowledge evolution.

PKH SHALL NOT:

- Change Business Specifications directly.
- Change Canonical Models directly.
- Answer customer questions.
- Invent decisions.

---

# 3. Inputs

Read:

- BS-01 through BS-05
- Latest Business Specification
- RFP
- Scope of Work
- Customer Documents
- Workshop Notes
- Emails / Meeting Minutes (if supplied)

---

# 4. Knowledge Object Types

| Prefix | Object |
|--------|--------|
| CQ | Clarification |
| AS | Assumption |
| DR | Decision |
| RK | Business Risk |
| IS | Open Issue |
| SC | Scope Change Candidate |
| CMCR | Canonical Model Change Request |

---

# 5. Common Lifecycle

Every knowledge object SHALL use:

Draft
→ Open
→ Submitted
→ Under Review
→ Approved / Rejected
→ Applied
→ Closed
→ Archived

---

# 6. Deliverables

## A. Master Clarification Register

Fields

- CQ ID
- Question
- Category
- Business Area
- Source Prompt
- Priority
- Evidence Level
- Owner
- Status
- Depends On
- Impacts
- Customer Response (blank until PKH-02)

---

## B. Assumption Register

- Assumption ID
- Assumption
- Source Prompt
- Rationale
- Business Impact
- Validation Required
- Status

---

## C. Decision Register (Draft)

Capture business decisions awaiting customer confirmation.

- Decision ID
- Decision Statement
- Context
- Source
- Approval Required
- Status

(Customer-approved decisions are finalized by PKH-02.)

---

## D. Business Risk Register

Capture only business risks identified during discovery.

- Risk ID
- Description
- Source
- Business Impact
- Status

---

## E. Open Issue Register

Capture unresolved business issues that are neither assumptions nor clarifications.

---

## F. Duplicate Knowledge Register

Identify and merge duplicate:

- Clarifications
- Assumptions
- Risks
- Issues

Retain full provenance.

---

## G. Dependency Register

Capture dependencies between knowledge objects.

Examples

CQ-0012 depends on CQ-0004

AS-0007 depends on DR-0003

---

## H. Impact Register

Identify affected artifacts.

Possible targets

- BS
- Functional Specification
- UI
- API
- Data
- Security
- Testing
- Deployment
- Estimation

---

## I. Customer Questionnaire

Automatically generate one consolidated questionnaire.

Group by:

- Business
- Scope
- Governance
- Compliance
- Data
- Security
- Reporting
- Integration

Remove duplicates.

Present only unanswered items.

---

## J. Workshop Agenda

Automatically organize workshops.

Example

Workshop 1

Business & Scope

Workshop 2

Governance

Workshop 3

Compliance & Security

Workshop 4

Reporting & Analytics

---

## K. Discovery Readiness Dashboard

Measure evidence-based readiness.

Example indicators

- Business Understanding
- Scope Completeness
- Organizational Clarity
- Vocabulary Stability
- Capability Definition
- Clarification Closure
- Assumption Validation
- Decision Completion

Use qualitative ratings unless objective measures exist.

---

## L. Project Readiness Assessment

Assess readiness for:

- Scope Freeze
- Estimation
- Proposal
- Functional Specification

Provide reasons for any "Not Ready" assessment.

---

## M. Knowledge Provenance Register

Every knowledge object SHALL retain:

- Originating Prompt
- Originating Section
- Source Document
- Source Evidence
- Version
- Last Updated

---

## N. Governance Rules

1. Never lose knowledge.
2. Never delete records.
3. Merge without losing provenance.
4. Every record has one authoritative ID.
5. Every unresolved item has an owner.
6. Every change is versioned.
7. Recommendations belong only in Appendix.

---

## O. Appendix (Not Contractual)

- AI observations
- Suggested workshop sequencing
- Suggested consolidation
- Candidate future improvements

---

# 7. Validation

Verify:

- No duplicate clarification IDs.
- No duplicate assumptions.
- Provenance retained.
- Workshop pack generated.
- Customer questionnaire generated.
- Readiness based on evidence.
- No business requirements created.
- No canonical models modified.

---

# 8. Downstream Consumers

PKH-01 provides governed inputs for:

- PKH-02 Knowledge Synchronization
- Business Specification
- Functional Specification
- Estimation
- Proposal
- Customer Workshops
- Change Requests
- Project Initiation

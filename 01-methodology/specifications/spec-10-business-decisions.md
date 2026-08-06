# BS-10 – Canonical Business Decision Model (CBDM)

**Clarium AISDLC Prompt Library**  
**Version:** 1.0 (Validation Draft)  
**AISDLC Phase:** Business Specification – Milestone 2

## 1. Purpose

Establish the **Canonical Business Decision Model (CBDM)**.

The CBDM identifies the business decisions made while executing business processes.
It defines what decisions exist, why they are made, and how they relate to
business rules, business events, business information, business capabilities,
and business processes.

The CBDM is independent of:
- Decision tables
- DMN
- Algorithms
- Scoring formulas
- Technical implementation
- UI
- APIs

## 2. Objectives

The prompt SHALL:
- Identify only evidenced business decisions.
- Build the Canonical Business Decision Register.
- Capture business purpose and outcome.
- Capture triggering business events.
- Reference governing business rules.
- Reference business information evaluated.
- Capture ownership where evidenced.
- Publish knowledge gaps to PKH.

The prompt SHALL NOT:
- Invent business decisions.
- Create decision tables or DMN.
- Define implementation logic.
- Redefine rules, events, processes or information.

## 3. Inputs

Read:
- Latest Business Specification
- BS-01 through BS-09
- PKH
- RFP
- Scope of Work
- Customer Clarifications

Update only the Business Specification.

## 4. Golden Rules

1. Never invent business decisions.
2. Reuse vocabulary from BS-04.
3. Reuse capabilities from BS-05.
4. Reuse processes from BS-06.
5. Reuse rules from BS-07.
6. Reuse events from BS-08.
7. Reuse information from BS-09.
8. Decisions are not rules.
9. Decisions are not events.
10. Decisions are not workflows.
11. Decisions are not implementation logic.
12. Recommendations belong only in the Appendix.

## 5. Evidence Levels

- High
- Medium
- Low

## 6. Deliverables

### A. Canonical Business Decision Register
Fields:
- Decision ID
- Decision Name
- Business Purpose
- Trigger Event
- Governing Rule(s)
- Business Information Evaluated
- Business Outcome
- Business Owner (if evidenced)
- Evidence Source
- Evidence Level
- Status

### B. Decision Classification Register
Classify only where evidenced:
- Eligibility
- Routing
- Approval
- Compliance
- Assignment
- Notification
- Exception
- Configuration

### C. Decision ↔ Rule Matrix
Reference BS-07.

### D. Decision ↔ Process Matrix
Reference BS-06.

### E. Decision ↔ Event Matrix
Reference BS-08.

### F. Decision ↔ Information Matrix
Reference BS-09.

### G. Decision ↔ Capability Matrix
Reference BS-05.

### H. Decision Ownership Register
Capture Business, Operational and Policy owners where evidenced.

### I. Decision Dependency Register
Capture only evidenced dependencies.

### J. Decision Knowledge Gap Register
Capture missing:
- Trigger
- Governing Rule
- Information Evaluated
- Owner
- Outcome
- Threshold
- Exception Handling

Publish to PKH.

### K. Business Specification Updates
Update ONLY:
- Business Decisions
- Business Context
- Open Questions

### L. Appendix (Not Contractual)
- AI observations
- Candidate future decisions
- Suggested workshop topics

## 7. Clarification Questions

Ask only questions materially affecting business decisions.
Reuse PKH knowledge object IDs where available.

## 8. Validation

Verify:
- No invented business decisions.
- Rules reused from BS-07.
- Events reused from BS-08.
- Information reused from BS-09.
- Processes reused from BS-06.
- No decision tables.
- No DMN.
- No algorithms.
- No implementation logic.
- Knowledge gaps published to PKH.

## 9. Downstream Consumers

The CBDM is the authoritative source for:
- BS-11 Canonical Business Exception Model
- BS-12 Canonical Business Object Lifecycle Model
- Functional Specifications
- Automation Specifications
- UI Specifications
- API Specifications
- Test Scenarios

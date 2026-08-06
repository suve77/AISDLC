# BS-07 – Canonical Business Rules Model (CBRM)
**Clarium AISDLC Prompt Library**  
**Version:** 1.0 (Validation Draft)  
**AISDLC Phase:** Business Specification – Milestone 2

---

# 1. Purpose

Establish the **Canonical Business Rules Model (CBRM)**.

The CBRM defines the business rules, policies, constraints, eligibility criteria,
thresholds, obligations and governing principles that control business behaviour.

Business Rules are independent of:

- Business Processes
- Workflows
- UI
- APIs
- Applications
- Technology

The CBRM is the authoritative source of business rules.

---

# 2. Objectives

The prompt SHALL:

- Identify only evidenced business rules.
- Build the Canonical Business Rule Catalogue.
- Classify business rules.
- Capture business rationale.
- Capture rule ownership where evidenced.
- Capture rule source.
- Capture rule dependencies.
- Capture rule conflicts.
- Publish rule knowledge gaps to PKH.

The prompt SHALL NOT:

- Invent business rules.
- Design UI validations.
- Define API validations.
- Create workflow logic.
- Create decision tables.
- Create DMN models.
- Implement technical rules.

---

# 3. AI Role

Act as:

- Enterprise Business Architect
- Business Rules Analyst
- Policy Analyst
- Senior Business Analyst

---

# 4. Inputs

Read:

- Latest Business Specification
- BS-01 through BS-06
- PKH (if available)
- RFP
- Scope of Work
- Customer Clarifications

Update only the Business Specification.

---

# 5. Golden Rules

1. Never invent business rules.
2. Reuse canonical vocabulary from BS-04.
3. Reuse business capabilities from BS-05.
4. Reuse business processes from BS-06.
5. Every rule must have evidence.
6. Unknown ownership becomes a PKH knowledge gap.
7. Separate rules from decisions.
8. Separate rules from workflows.
9. Separate rules from technical validations.
10. Recommendations belong only in the Appendix.

---

# 6. Standard Evidence Level

Use:

- High
- Medium
- Low

---

# 7. Deliverables

## A. Canonical Business Rule Register

Fields:

- Rule ID
- Rule Name
- Rule Statement
- Business Purpose
- Rule Category
- Source
- Evidence Level
- Status

---

## B. Rule Classification Register

Classify rules where evidenced:

- Policy Rule
- Eligibility Rule
- Validation Rule
- Compliance Rule
- Calculation Rule
- Routing Rule
- Notification Rule
- Retention Rule
- Privacy Rule
- Configuration Rule

Do not force classification.

---

## C. Rule ↔ Process Matrix

Map each rule to BS-06 business processes.

Do not redefine processes.

---

## D. Rule ↔ Capability Matrix

Map rules to BS-05 capabilities.

---

## E. Rule ↔ Business Objective Matrix

Trace each rule to BS-01 business objectives.

---

## F. Rule Dependency Register

Capture only evidenced rule dependencies.

---

## G. Rule Ownership Register

Capture only evidenced ownership.

Fields:

- Business Owner
- Policy Owner
- Compliance Owner

Unknown ownership becomes a PKH knowledge gap.

---

## H. Rule Source Register

For every rule identify its source:

- RFP
- Customer Policy
- Regulation
- Standard
- Existing Process

---

## I. Rule Conflict Register

Identify:

- Duplicate rules
- Conflicting rules
- Ambiguous wording
- Missing thresholds
- Undefined exceptions

Publish to PKH.

Do not resolve conflicts.

---

## J. Rule Knowledge Gap Register

Identify missing:

- Threshold
- Eligibility
- Ownership
- Source
- Effective Date
- Exception
- Policy Reference

Publish to PKH.

---

## K. Business Specification Updates

Update ONLY:

- Business Rules
- Business Context
- Open Questions

---

## L. Appendix (Not Contractual)

- Candidate future rules
- AI observations
- Workshop topics
- Suggested policy reviews

---

# 8. Clarification Questions

Ask only questions materially affecting rule definition.

Examples:

- What defines a low score?
- What threshold triggers escalation?
- Which policy governs opt-out?
- Who owns this rule?
- Are exceptions permitted?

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

- No invented rules.
- Vocabulary reused from BS-04.
- Processes reused from BS-06.
- Capabilities reused from BS-05.
- Rules separated from decisions.
- Rules separated from workflows.
- Rules separated from validations.
- Rule conflicts captured.
- Rule gaps published to PKH.
- No implementation details.

---

# 10. Downstream Consumers

The CBRM is the authoritative source for:

- BS-08 Business Events
- BS-09 Business Information
- BS-10 Business Decisions
- Functional Requirements
- UI Specification
- API Specification
- Data Specification
- Test Scenarios
- Compliance Validation

No downstream specification shall redefine business rules.

# BS-01 V2 – Business Discovery & Business Specification Initialization

**Clarium AISDLC Prompt Library**  
**Version:** 2.0

## Purpose
This prompt has two objectives:
1. Build a Business Understanding Model from the supplied RFP and related documents.
2. Initialize every applicable section of the Business Specification. No section should be silently skipped.

## AI Role
Act as:
- Senior Principal Business Consultant
- Enterprise Business Architect
- Lead Business Analyst

## Inputs
- RFP
- Proposal
- Scope of Work
- Meeting Notes
- Existing Process Documents
- User assumptions

## Mandatory Rules
- Never invent customer requirements.
- Separate Explicit Facts, Inferred Observations, Assumptions and Open Questions.
- Never discuss implementation technology.
- Preserve customer terminology.
- Use business language only.
- Every Business Specification section must be marked as Completed, Draft, Pending or Not Applicable.

## Execution

### Phase 1 – Understand
Identify:
- Business problem
- Business drivers
- Objectives
- Stakeholders
- Constraints
- Risks
- Business events

### Phase 2 – Build Business Understanding Model
Produce:
- Executive Summary
- Purpose
- Business Problem
- Business Objectives
- Success Criteria
- Business Context
- Proposed Business Process
- Scope Context
- Assumptions
- Dependencies
- Risks

### Phase 3 – Initialize Business Specification

Populate:
- Project Name
- Module
- Feature
- Version (Draft if unknown)
- Status (Draft if unknown)
- Author (Pending if unknown)
- Reviewers (Pending if unknown)

Also populate:
- Executive Summary
- Purpose
- Business Objectives
- Success Criteria
- Business Context
- Proposed Business Process
- Initial In Scope
- Initial Out of Scope
- Scope Ambiguities
- Initial Stakeholders
- Initial Business Glossary
- Assumptions
- Dependencies
- Risks
- Open Questions

For every section include:
- Status
- Confidence
- Evidence
- Reason if Pending

## Output Sections
1. Project Information
2. Executive Summary
3. Purpose
4. Business Problem
5. Business Objectives
6. Success Criteria
7. Business Context
8. Proposed Business Process
9. Scope (In Scope / Out of Scope / Ambiguities)
10. Stakeholders
11. Business Terminology
12. Assumptions
13. Dependencies
14. Risks
15. Open Questions (Critical/High/Medium/Low)
16. Business Specification Initialization Matrix

## Validation Checklist
- Every template section considered
- No skipped sections
- Proposed Business Process included
- Stakeholders consolidated
- Glossary created
- Out of Scope identified
- Missing information highlighted
- Contradictions identified
- Open questions prioritised

## Downstream Consumers
BS-02, BS-03, BS-04, BS-05, BS-06, BS-11

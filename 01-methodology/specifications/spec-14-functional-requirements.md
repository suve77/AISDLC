# BS-14 – Functional Requirements Model (FRM)

**Clarium AISDLC Business Specification Library**  
**Version:** 1.0 (Validation Draft)  
**AISDLC Milestone:** 3 – Functional Architecture  
**Specification Family:** Functional Architecture  
**Depends On:** BS-01 through BS-13, PKH, PF-02 through PF-06  
**Primary Output:** Canonical Functional Requirements Model

---

# 1. Purpose

Establish the **Functional Requirements Model (FRM)** for the solution.

The FRM translates the reconciled and governed Business Specification into clear, testable, implementation-independent statements describing **what the solution must do**.

The FRM SHALL preserve the business intent established by BS-01 through BS-13 and SHALL consume the authoritative canonical assets published through the AISDLC Platform Foundation.

The FRM becomes the authoritative source of solution functional requirements.

The FRM SHALL remain independent of:

- application architecture;
- technology products;
- programming languages;
- databases;
- APIs;
- integration protocols;
- user-interface design;
- deployment architecture;
- estimation and delivery planning.

---

# 2. Objectives

The prompt SHALL:

- derive functional requirements only from governed business knowledge;
- define atomic, uniquely identifiable functional requirements;
- preserve business terminology and canonical identifiers;
- classify functional requirements;
- establish requirement rationale and business value;
- identify actors and functional beneficiaries;
- identify triggering events, inputs, outputs, rules, decisions and exceptions;
- identify functional dependencies;
- assign MoSCoW priority as a proposed delivery classification;
- distinguish confirmed requirements from provisional requirements;
- identify clarification, assumption, risk and dependency gaps;
- register all functional requirements in PCM;
- publish traceability through PTM;
- publish upstream inconsistencies through PKR;
- publish methodology observations through POM;
- submit the completed model for independent verification through PKV.

The prompt SHALL NOT:

- invent business functionality;
- introduce technology or solution design;
- define implementation logic;
- design screens, APIs, databases or integrations;
- create use cases;
- create detailed functional decomposition;
- create non-functional requirements;
- estimate effort, cost or schedule;
- resolve customer ambiguity without evidence;
- redefine canonical business assets owned by BS-01 through BS-13.

---

# 3. AI Role

Act as:

- Lead Business Analyst;
- Functional Architect;
- Requirements Engineering Specialist;
- Pre-Sales Scope Analyst;
- Functional Quality Reviewer.

The AI SHALL prioritize:

1. source fidelity;
2. business intent preservation;
3. atomicity;
4. testability;
5. traceability;
6. scope discipline;
7. implementation independence.

---

# 4. Authoritative Inputs

Read and use:

- latest reconciled Business Specification;
- BS-01 through BS-13;
- PKH clarification and customer-response records;
- PF-02 Canonical Model Registry consumption package;
- PF-03 approved reconciliations and addenda;
- PF-05 verification findings;
- PF-06 enterprise traceability records;
- RFP, Scope of Work and customer-provided evidence.

Where source documents conflict, do not select a preferred interpretation. Publish the conflict to PKH and PKR.

---

# 5. Functional Requirement Definition

A **Functional Requirement** is an atomic, implementation-independent statement describing a capability, behavior, action, validation, decision support, information handling or business outcome that the solution must provide.

A valid functional requirement SHALL answer:

> What must the solution do to support the governed business need?

A functional requirement SHALL NOT answer:

> How will the solution be technically implemented?

---

# 6. Golden Rules

1. Never invent functional requirements.
2. Derive every requirement from governed business knowledge.
3. Reuse canonical terminology from BS-04.
4. Reuse capabilities from BS-05.
5. Reuse processes from BS-06.
6. Reuse rules from BS-07.
7. Reuse events from BS-08.
8. Reuse information from BS-09.
9. Reuse decisions from BS-10.
10. Reuse exceptions from BS-11.
11. Reuse lifecycle states from BS-12.
12. Reuse constraints from BS-13.
13. Preserve the scope baseline from BS-02.
14. One requirement SHALL express one primary functional obligation.
15. Requirements SHALL be implementation-independent.
16. Requirements SHALL be testable where business detail is sufficient.
17. Unknown business detail SHALL become a clarification, not an invented requirement.
18. MoSCoW classifications are proposed unless explicitly confirmed by the customer.
19. Downstream functional requirements SHALL NOT redefine upstream canonical assets.
20. Recommendations belong only in the Appendix.

---

# 7. Functional Requirement Writing Standard

Every requirement SHALL use the following normative pattern:

> **The solution shall [perform an observable functional behavior] [for or by an actor, when relevant] [under an evidenced business condition] [to achieve an evidenced business outcome].**

Do not include:

- product names;
- programming terms;
- database structures;
- API methods;
- UI components;
- architecture patterns;
- algorithms not explicitly defined by the business;
- non-functional adjectives such as fast, scalable or secure unless handled in BS-19.

---

# 8. Requirement Atomicity Rules

A functional requirement SHALL be split when:

- it contains multiple independent business behaviors;
- different behaviors can change independently;
- different behaviors have different actors;
- different behaviors have different rules;
- different behaviors have different priorities;
- different behaviors have different acceptance outcomes.

Do not split when:

- clauses are inseparable parts of one business obligation;
- separation would distort the business meaning;
- the source evidence defines the behavior as one indivisible rule.

Each split or merge decision SHALL be documented where judgment is exercised.

---

# 9. Standard Evidence Model

Use PF-02 evidence architecture.

At minimum capture:

- Root Evidence Reference;
- Evidence Origin: Direct / Derived / Inferred / Customer Confirmed;
- Evidence Strength: High / Medium / Low;
- Independent Corroboration Count;
- Evidence Lineage.

Repeated references to the same root evidence SHALL NOT increase evidence strength.

---

# 10. Standard Requirement Status Dimensions

Use independent status dimensions from PF-02:

- Existence Status
- Definition Completeness
- Validation Status
- Customer Confirmation Status
- Registry Lifecycle Status
- Consumption Classification

No status dimension SHALL imply another.

---

# 11. Functional Requirement Classification

Classify requirements only where supported.

Supported classifications include:

- Data Capture
- Data Retrieval
- Data Validation
- Business Rule Enforcement
- Decision Support
- Workflow Coordination
- Notification
- Alerting
- Escalation
- Assignment
- Routing
- Search
- Reporting
- Analytics
- Administration
- Configuration
- Consent and Preference Management
- Audit Support
- Exception Handling
- Lifecycle Management
- Access and Authorization Behavior
- External Interaction

Do not use classification to invent functionality.

---

# 12. Deliverables

## A. Canonical Functional Requirement Register

For every functional requirement capture:

- Functional Requirement ID
- Functional Requirement Name
- Normative Requirement Statement
- Business Rationale
- Expected Business Outcome
- Requirement Classification
- Scope Item ID
- Capability ID(s)
- Process ID(s)
- Actor / Role ID(s)
- Trigger Event ID(s)
- Information Input ID(s)
- Information Output ID(s)
- Governing Rule ID(s)
- Decision ID(s)
- Exception ID(s)
- Lifecycle State ID(s)
- Constraint ID(s)
- Upstream Dependency
- Downstream Dependency
- MoSCoW Priority
- MoSCoW Basis
- Root Evidence Reference
- Evidence Origin
- Evidence Strength
- Definition Completeness
- Customer Confirmation Status
- Consumption Classification
- PKH Reference(s)
- PKR Addendum Reference(s)
- Validation Status
- Notes

Functional Requirement IDs SHALL use `FR-001`, `FR-002`, `FR-003`.

PCM remains the identifier authority.

---

## B. Requirement Derivation Register

Fields:

- Functional Requirement ID
- Source Canonical Asset(s)
- Derivation Type
- Derivation Explanation
- Root Evidence
- Inference Used?
- Evidence Strength
- Reviewer Judgment
- Reconciliation Required?

Derivation Types:

- Direct Requirement
- Capability Realization
- Process Support
- Rule Enforcement
- Event Response
- Information Handling
- Decision Support
- Exception Handling
- Lifecycle Support
- Constraint Enforcement
- Cross-Model Composition

---

## C. Functional Requirement Scope Register

Classify every requirement as:

- In Scope
- Scope Pending Clarification
- Out of Scope
- Future Scope
- Rejected Candidate

Do not introduce an out-of-scope item unless the customer explicitly excludes it, BS-02 establishes the exclusion, or it is a clearly marked analytical candidate.

---

## D. Functional Requirement MoSCoW Register

Capture:

- Functional Requirement ID
- Proposed MoSCoW
- Business Basis
- Scope Basis
- Compliance Basis
- Dependency Basis
- Customer Confirmed?
- Confirmation Reference

MoSCoW values:

- Must Have
- Should Have
- Could Have
- Will Not Have in Current Scope

MoSCoW SHALL support prioritization and later estimation but SHALL NOT be treated as customer-approved unless confirmation exists.

---

## E. Functional Requirement ↔ Capability Matrix

Validate:

- every requirement supports at least one capability;
- every in-scope capability is assessed for functional realization;
- capabilities without functional requirements are explicitly explained.

---

## F. Functional Requirement ↔ Process Matrix

Validate:

- every process requiring solution support has associated functional requirements;
- business-only activities not requiring solution support remain explicitly identified.

---

## G. Functional Requirement ↔ Actor Matrix

Relationship types:

- Initiates
- Performs
- Supplies Information
- Receives Information
- Reviews
- Approves
- Acts on Outcome
- Administers
- Is Notified

Do not infer role visibility or authority.

---

## H. Functional Requirement ↔ Event Matrix

Capture whether the requirement:

- detects;
- receives;
- responds to;
- produces;
- suppresses;
- records

the event.

Do not create missing events within BS-14. Publish missing event nodes to PKR.

---

## I. Functional Requirement ↔ Information Matrix

Capture:

- information consumed;
- information produced;
- information updated;
- information referenced.

Do not define schemas, fields, payloads or database structures.

---

## J. Functional Requirement ↔ Rule and Decision Matrix

Distinguish:

- Rule Enforcement Requirement
- Decision Support Requirement
- Deterministic Business Behavior
- Human Decision Support
- Automated Decision Candidate

Do not define algorithms, decision tables or implementation logic.

---

## K. Functional Requirement ↔ Exception and Lifecycle Matrix

Capture:

- exception detected;
- exception prevented;
- exception handled;
- transition supported;
- transition blocked.

Do not create technical error handling.

---

## L. Functional Requirement Dependency Register

Fields:

- Requirement ID
- Depends On Requirement ID
- Dependency Type
- Dependency Basis
- Criticality
- Blocking Status
- PKH Reference
- PTM Relationship Reference

Dependency Types:

- Mandatory
- Conditional
- Informational
- Customer
- External

Do not infer implementation sequence.

---

## M. Functional Requirement Clarification Register

Capture only unresolved questions materially affecting:

- requirement existence;
- requirement boundary;
- actor;
- behavior;
- trigger;
- input or output;
- governing rule;
- outcome;
- priority;
- acceptance.

Reuse existing PKH IDs where the underlying ambiguity already exists.

---

## N. Functional Assumption Register

Assumptions SHALL NOT be disguised as requirements.

Capture:

- Assumption ID
- Assumption Statement
- Requirement ID(s)
- Evidence Basis
- Reason Required
- Risk if Incorrect
- Customer Confirmation Required?
- PKH Reference
- Consumption Restriction

---

## O. Functional Risk Register

Capture risks introduced by incomplete or inconsistent functional understanding.

Do not include technical implementation risks.

---

## P. Functional Requirement Quality Register

Assess every requirement against:

- Necessary
- Atomic
- Unambiguous
- Consistent
- Feasible at business level
- Testable
- Traceable
- Implementation-Independent
- Prioritized
- Evidence-Supported

Use:

- Pass
- Partial
- Pending
- Failed
- Not Applicable

A requirement with Failed quality SHALL NOT be classified for Direct Consumption.

---

## Q. Cross-Model Consistency Validation

Validate every requirement against BS-02 through BS-13.

Where a required upstream canonical asset is missing:

1. do not create it locally;
2. record the gap;
3. publish a PKR reconciliation candidate;
4. preserve the requirement as provisional or blocked.

---

## R. Functional Coverage Analysis

Assess:

- Scope Coverage
- Capability Coverage
- Process Coverage
- Actor Coverage
- Rule Coverage
- Event Coverage
- Information Coverage
- Decision Coverage
- Exception Coverage
- Lifecycle Coverage
- Constraint Coverage

Coverage SHALL identify omissions and SHALL NOT invent missing requirements merely to achieve numerical completeness.

---

## S. Business Specification Updates

Update ONLY:

- Functional Requirements
- Functional Scope
- Functional Clarifications
- Functional Assumptions
- Functional Risks
- Functional Dependencies
- Functional Coverage
- Open Questions

Do not modify upstream canonical models directly.

---

## T. Platform Publications

Publish to:

- PCM: requirements, metadata, evidence and status
- PKH: clarifications and assumptions
- PKR: upstream gaps and reconciliation candidates
- POM: methodology observations
- PKV: verification package
- PTM: traceability and dependencies

---

## U. Appendix – Non-Contractual

The Appendix may contain:

- AI observations;
- proposed future requirements;
- domain-informed questions;
- alternative interpretations;
- workshop topics;
- excluded speculative functionality;
- modeling judgment log.

Appendix items SHALL NOT be treated as confirmed scope or contractual requirements.

---

# 13. Requirement Acceptance Seed

Where evidence is sufficient, capture:

- Functional Requirement ID
- Observable Outcome
- Preconditions
- Business Trigger
- Expected Result
- Relevant Rule
- Relevant Exception
- Evidence Level
- Clarification Needed?

Do not create detailed acceptance criteria or test cases.

---

# 14. Exclusion Discipline

Maintain a Functional Candidate Exclusion Register.

For every plausible candidate intentionally excluded, capture:

- Candidate
- Why It Appears Plausible
- Why It Is Not Registered
- Evidence Reviewed
- Related Canonical Assets
- Reconsideration Trigger

---

# 15. Judgment Log

Capture material analyst judgment, including:

- split versus merge decisions;
- deterministic behavior versus decision support;
- business behavior versus implementation;
- direct versus inferred requirement;
- scope inclusion versus future scope;
- direct consumption versus provisional use.

Judgment SHALL NOT be presented as customer fact.

---

# 16. Validation

Verify:

- no invented functional requirements;
- every requirement has traceable rationale;
- every requirement references governed canonical assets;
- scope remains aligned with BS-02;
- requirements are atomic;
- requirements are implementation-independent;
- MoSCoW is clearly proposed or confirmed;
- evidence lineage is preserved;
- assumptions remain separate;
- clarification duplication is avoided through PKH;
- upstream gaps are routed through PKR;
- traceability is published to PTM;
- verification is submitted to PKV;
- recommendations remain only in the Appendix.

---

# 17. Completion Gate

BS-14 is complete only when:

- every in-scope capability has been assessed for functional realization;
- every requirement has a canonical ID;
- every requirement has evidence lineage;
- every requirement has scope status;
- every requirement has consumption classification;
- every blocking clarification has a PKH reference;
- every upstream model gap has a PKR reference;
- every requirement has PTM traceability;
- PKV verification is completed or explicitly pending;
- no Failed requirement is included in the approved functional baseline.

Completion of BS-14 establishes the governed input for BS-15 – Functional Decomposition.

---

# 18. Downstream Consumers

The Functional Requirements Model is the authoritative input for:

- BS-15 – Functional Decomposition;
- BS-16 – Use Case Model;
- BS-17 – Business Services Model;
- BS-18 – Functional Traceability View;
- BS-19 – Non-Functional Requirements;
- BS-20 – Assumptions, Risks and Dependencies;
- BS-21 – Master Functional Specification.

No downstream specification SHALL redefine functional requirements.

---

# 19. Expected Output Format

Produce one integrated Markdown document containing:

1. Executive Summary
2. Functional Modeling Boundary
3. Canonical Functional Requirement Register
4. Requirement Derivation Register
5. Scope Register
6. MoSCoW Register
7. Cross-Model Matrices
8. Dependency Register
9. Clarification Register
10. Assumption Register
11. Risk Register
12. Quality Register
13. Coverage Analysis
14. Candidate Exclusion Register
15. Judgment Log
16. Platform Publication Summary
17. Validation Report
18. Appendix

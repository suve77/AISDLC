# BS-04 – Canonical Business Vocabulary & Business Semantic Model (CVBSM)
**Clarium AISDLC Prompt Library**
**Version:** 2.0 (Frozen)
**Status:** Baseline Approved

---

# 1. Purpose

Establish the **Canonical Business Vocabulary & Business Semantic Model (CVBSM)**.

This is the authoritative semantic model for the project.

It defines business language, concepts and relationships.

It does **not** define logical data models, databases or implementation.

This prompt updates the Business Specification only.

---

# 2. Objectives

The prompt SHALL:

- Build the Canonical Business Vocabulary.
- Build the Business Glossary.
- Build the Canonical Concept Catalog.
- Identify Business Entities.
- Capture Business Semantic Relationships.
- Normalize business terminology.
- Capture Acronyms and Regulatory Terminology.
- Provide semantic traceability.

---

# 3. Golden Rules

1. Never invent business terminology.
2. Use only evidenced customer terminology.
3. Canonical IDs may only be assigned to evidenced concepts.
4. A Canonical Term shall be nominated only when sufficient evidence proves two or more terms represent the same business concept.
5. If evidence is insufficient, mark the terminology as **Terminology Pending**, create a clarification question, and do not force a canonical choice.
6. Capture business semantics only.
7. Never create logical or physical data models.
8. Separate semantic observations from implementation.

---

# 4. Standard Evidence Levels

Use one evidence scale throughout:

- High
- Medium
- Low

Do not use multiple scoring names such as "Confidence" or "Evidence Score".

---

# 5. Deliverables

## A. Canonical Business Vocabulary

- TERM ID
- Canonical Term
- Definition
- Source
- Evidence Level
- Status

Status values:

- Confirmed
- Terminology Pending
- Deprecated
- Ambiguous

---

## B. Business Glossary

Plain-language definitions only.

---

## C. Synonym Register

- Source Term
- Candidate Canonical Term
- Resolution Status
- Clarification Required

Never force synonym resolution.

---

## D. Acronym Register

For each acronym capture:

- Acronym
- Expansion
- Classification
- Evidence Level

Classification:

- Explicit
- Industry Standard
- Inferred

---

## E. Regulatory Terminology Register

Capture only evidenced regulatory terminology.

---

## F. Canonical Concept Catalog

Classify each concept.

Examples:

- Actor
- Business Entity
- Business Event
- Business Capability
- Business Process
- Business Rule
- Business Document
- Business Metric

This catalog becomes the semantic backbone for downstream specifications.

---

## G. Business Entity Register

For every entity:

- Entity ID
- Name
- Business Meaning
- Source
- Evidence Level

Business entities only.

---

## H. Business Semantic Relationship Register

Capture only evidenced business relationships.

Do not model:

- Cardinality
- Keys
- Data Types
- Normalization
- ER notation

This is a Business Semantic Model.

---

## I. Business Data Dictionary

Business meaning only.

- Business Name
- Definition
- Purpose
- Business Owner (if evidenced)

---

## J. Semantic Traceability Register

Track where each canonical term is reused.

Columns:

- Business Specification
- Business Rules
- Capabilities
- Use Cases
- UI
- API
- Reports
- Test Cases

Note:

Early lifecycle stages will intentionally contain pending references.

---

## K. Terminology Conflict Register

Capture:

- Conflicting Terms
- Ambiguous Terms
- Candidate Canonical Terms
- Clarification Required

---

## L. Business Specification Update

Update ONLY:

- Business Vocabulary
- Glossary
- Business Context
- Open Questions

---

## M. Appendix (NOT PART OF CONTRACTUAL SCOPE)

- Candidate Future Terms
- Semantic Observations
- AI Suggestions
- Workshop Topics

---

# 6. Clarification Questions

Ask only semantic questions that materially affect downstream consistency.

Examples:

- Are Client and Customer the same business concept?
- Does Branch Interaction equal Client Interaction?
- Is Low Score different from Negative Feedback?
- Is this acronym customer-defined or industry-standard?

Reuse existing CKB clarification IDs where available.

---

# 7. Validation

Validation States:

- Pass
- Partial
- Pending
- Not Applicable
- Failed

Verify:

- No invented terminology.
- Canonical IDs only for evidenced concepts.
- Terminology Pending used where evidence is insufficient.
- One evidence scale used consistently.
- Business Semantic Model separated from data modeling.
- Acronym classifications applied.
- Semantic Traceability intentionally deferred where downstream artifacts do not yet exist.
- Business Specification updated only in permitted sections.

---

# 8. Downstream Consumers

This model is the canonical semantic source for:

- Business Rules
- Business Capability Model
- Use Cases
- UI Labels
- API Naming
- Logical Data Model
- Data Dictionary
- Reports
- Test Cases
- Documentation
- Knowledge Graph
- Ontology

No downstream specification shall redefine business terminology or semantic concepts.

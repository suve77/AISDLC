# BS-04 – Canonical Business Vocabulary & Domain Model (CBVDM)

**Clarium AISDLC Prompt Library**  
**Version:** 1.0 (Validation Draft)

## Purpose
Create the Canonical Business Vocabulary & Domain Model (CBVDM). This is the authoritative semantic model for the project and updates the Business Specification without recreating it.

## Objectives
- Build the Canonical Business Vocabulary.
- Build the Business Glossary.
- Identify Business Entities.
- Capture Business Concepts and Relationships.
- Normalize synonyms.
- Capture acronyms and regulatory terminology.
- Establish the semantic foundation for UI, API, Data, Business Rules and Testing.

## Golden Rules
1. Never invent business terminology.
2. Use only evidenced terms.
3. Assign Canonical IDs only to evidenced concepts.
4. Capture synonyms but nominate one canonical term.
5. Mark ambiguous terminology for clarification.
6. Capture business concepts, not implementation.
7. Do not design databases or ER models.

## Deliverables

### A. Canonical Business Vocabulary
- TERM ID
- Canonical Term
- Definition
- Source
- Evidence
- Status
- Confidence

### B. Business Glossary

### C. Synonym Register
- Source Term
- Canonical Term
- Evidence
- Status

### D. Acronym Register
- Acronym
- Expansion
- Business Meaning
- Evidence

### E. Regulatory Terminology Register

### F. Business Entity Register
- Entity ID
- Name
- Description
- Source
- Evidence Score

### G. Business Concept Relationship Register
Capture only evidenced relationships between business entities.

### H. Business Data Dictionary
Business meaning only:
- Business Name
- Definition
- Purpose
- Owner (if known)

### I. Semantic Traceability Register
Trace every canonical term to:
- Business Specification
- Business Rules
- Use Cases
- UI
- API
- Reports
- Test Cases

### J. Terminology Conflict Register
- Conflicting Terms
- Ambiguous Terms
- Duplicate Meanings
- Clarification Required

### K. Business Specification Update
Update only:
- Business Vocabulary
- Glossary
- Business Context
- Open Questions

### L. Appendix
NOT PART OF CONTRACTUAL SCOPE
- Candidate Future Terms
- AI Observations
- Semantic Improvements
- Workshop Topics

## Clarification Questions
Ask only semantic questions affecting downstream consistency.

## Validation
- No invented terminology.
- Canonical IDs only for evidenced concepts.
- One canonical term per concept.
- Synonyms mapped.
- No implementation details.
- Traceability established.

## Downstream Consumers
Business Rules, Business Capability Model, Use Cases, UI Labels, API Naming, Data Dictionary, Reports, Test Cases, Documentation, Knowledge Graph and Ontology (future).

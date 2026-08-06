# PF-02 – Canonical Model Registry (PCM)
**Clarium AISDLC Platform Library**  
**Version:** 1.0 (Validation Draft)  
**Platform Foundation**

---

# 1. Purpose

Establish the **Canonical Model Registry (PCM)** as the authoritative metadata registry for all canonical business assets produced by the Clarium AISDLC.

PCM does not replace the detailed Business Specification artifacts.

PCM records:

- Which canonical assets exist
- Their authoritative IDs
- Their owning prompt
- Their lifecycle status
- Their version
- Their evidence lineage
- Their relationships to other canonical assets
- Their downstream dependencies

PCM enables later Business Specification prompts to reuse existing canonical knowledge without redefining or duplicating it.

---

# 2. Objectives

PCM SHALL:

- Register every canonical business asset created by AISDLC.
- Assign or preserve one authoritative canonical ID per asset.
- Record the owning prompt and owning canonical domain.
- Maintain version and lifecycle status.
- Preserve evidence lineage.
- Record cross-model relationships.
- Track upstream and downstream dependencies.
- Support controlled addenda and reconciliation.
- Provide reusable canonical inputs to Milestone 3 prompts.
- Detect duplicate or conflicting canonical registrations.

PCM SHALL NOT:

- Create business content.
- Modify canonical business meaning.
- Resolve customer clarifications.
- Approve assumptions or decisions.
- Replace detailed BS artifacts.
- Invent missing canonical assets.
- Automatically alter owning models.

---

# 3. Platform Position

```text
Customer Evidence
        ↓
BS-01 through BS-13
        ↓
Canonical Business Models
        ↓
Canonical Model Registry (PCM)
        ↓
Milestone 3 Business Functional Specification
```

Supporting interactions:

```text
PKH → Clarifications, assumptions, decisions, gaps
PKR → Addenda and reconciliation requests
PKV → Independent verification findings
PTM → Traceability relationships
POM → Architecture observations
PCM → Canonical asset identity and metadata
```

---

# 4. Inputs

Read:

- Latest Business Specification
- BS-01 through BS-13
- Approved addenda
- PKH records
- Reconciliation outputs
- Customer-confirmed decisions
- Independent verification findings, when available

PCM must preserve the terminology and ownership established by the source canonical models.

---

# 5. Canonical Asset Types

PCM SHALL support at minimum:

| Asset Type | Prefix | Canonical Owner |
|---|---|---|
| Business Objective | OBJ | BS-01 |
| Scope Item | SC | BS-02 |
| Stakeholder | STK | BS-03 |
| Role | ROLE | BS-03 |
| Responsibility | RESP | BS-03 |
| Business Term | TERM | BS-04 |
| Business Concept | CONCEPT | BS-04 |
| Business Entity | ENT | BS-04 |
| Business Capability | CAP | BS-05 |
| Business Process | PROC | BS-06 |
| Business Rule | BR | BS-07 |
| Business Event | EVT | BS-08 |
| Business Information | INFO | BS-09 |
| Business Decision | DEC | BS-10 |
| Business Exception | EXC | BS-11 |
| Business State | STATE | BS-12 |
| Business Constraint | CONSTRAINT | BS-13 |

Additional canonical asset types may be added only through governed platform change.

---

# 6. Canonical Registry Entry

Every registry entry SHALL contain:

- Canonical ID
- Canonical Name
- Asset Type
- Canonical Definition
- Owning Prompt
- Owning Section
- Owning Milestone
- Version
- Lifecycle Status
- Evidence Level
- Evidence Source
- Evidence Lineage
- Customer Confirmation Status
- PKH References
- Addendum References
- Supersedes / Superseded By
- Last Updated
- Registry Validation Status

PCM stores concise canonical metadata only.

Detailed analysis remains in the owning BS artifact.

---

# 7. Canonical Ownership Model

Each canonical asset SHALL have exactly one owning prompt.

Examples:

- Business Rules are owned by BS-07.
- Business Events are owned by BS-08.
- Business Information is owned by BS-09.
- Business Decisions are owned by BS-10.
- Business Exceptions are owned by BS-11.

Downstream prompts may:

- Reference the asset.
- Identify missing attributes.
- Raise a PKH knowledge gap.
- Request an upstream addendum.

Downstream prompts SHALL NOT:

- Redefine the asset.
- Create a replacement canonical ID.
- Change the canonical definition.
- Upgrade evidence status unilaterally.

---

# 8. Identity Management Rules

1. Every canonical asset has one authoritative ID.
2. IDs remain stable across versions.
3. Renaming an asset does not create a new ID unless the business meaning changes.
4. A materially different business concept requires a new ID.
5. Superseded IDs are never reused.
6. Duplicate candidate assets must be reviewed before registration.
7. Provisional inferred assets must retain explicit provisional status.
8. Missing upstream assets must be raised as addendum candidates, not created downstream.

---

# 9. Lifecycle Status

Every canonical registry entry SHALL use one lifecycle status:

- Draft
- Validated
- Customer Confirmation Pending
- Customer Confirmed
- Frozen
- Change Proposed
- Superseded
- Deprecated
- Rejected
- Archived

Status meanings:

### Draft
Initial canonical registration has been created.

### Validated
The artifact passed its current methodology validation.

### Customer Confirmation Pending
The model is usable but depends on unresolved customer clarification.

### Customer Confirmed
The customer has confirmed the business meaning.

### Frozen
The asset is included in an approved Business Specification baseline.

### Change Proposed
A governed change or addendum has been raised.

### Superseded
A newer canonical version replaces the asset while preserving history.

### Deprecated
The business no longer wishes the asset to be used.

### Rejected
The candidate asset was reviewed and not accepted as canonical.

### Archived
The asset is retained only for historical reference.

---

# 10. Version Management

PCM SHALL preserve:

- Asset Version
- Registry Version
- Business Specification Baseline Version
- Effective Date
- Previous Version
- Change Reason
- Change Source
- Approval Status

Versioning rules:

1. Metadata corrections may increment a minor version.
2. Canonical meaning changes require a major asset version.
3. Customer clarification may trigger a new version.
4. Upstream addenda must update the owning model first.
5. PCM updates only after the owning model change is approved.
6. Historical versions must never be overwritten.

---

# 11. Evidence Lineage

PCM SHALL preserve the original evidence chain for every canonical asset.

Evidence Lineage SHALL record:

- Original customer source
- Originating BS prompt
- Originating section
- Derived-from canonical asset, if applicable
- PKH clarification ID
- Customer response reference
- Addendum reference
- Independent verification reference

Repeated downstream references SHALL NOT be treated as independent evidence.

Example:

```text
BR-007
  ↓ derived context
DEC-006
  ↓ derived context
EXC-002
```

This remains one unresolved evidence lineage unless new independent customer evidence is introduced.

---

# 12. Relationship Model

PCM SHALL register canonical relationships without duplicating the full source matrices.

Supported relationship examples:

- Objective → supported by → Capability
- Capability → realized through → Process
- Rule → governs → Process
- Event → triggers → Process
- Information → consumed by → Decision
- Rule → governs → Decision
- Decision → produces outcome used by → Exception
- Exception → affects → Lifecycle
- Constraint → implemented through → Rule
- Role → participates in → Process
- Process → produces → Information

Each relationship SHALL contain:

- Relationship ID
- Source Canonical ID
- Relationship Type
- Target Canonical ID
- Owning Artifact
- Evidence Level
- Evidence Source
- Status
- Validation Status

---

# 13. Relationship Governance Rules

1. A relationship may be registered only when both canonical nodes exist.
2. Missing nodes must be raised as upstream addendum candidates.
3. Relationships must preserve direction and meaning.
4. Multiple references to the same relationship must be consolidated.
5. Conflicting relationships must be flagged, not silently reconciled.
6. Inferred relationships must retain provisional status.
7. PTM may consume PCM relationships but shall not redefine canonical ownership.

---

# 14. Duplicate Detection Register

PCM SHALL identify potential duplicate assets using:

- Same canonical name
- Synonymous term
- Equivalent definition
- Same evidence source
- Overlapping business meaning
- Conflicting ownership claims

For every potential duplicate, capture:

- Candidate Asset A
- Candidate Asset B
- Similarity Reason
- Owning Prompt(s)
- Evidence Comparison
- Proposed Disposition
- Review Status

Disposition values:

- Same Asset
- Distinct Assets
- Merge Proposed
- Terminology Pending
- Customer Clarification Required
- Rejected Duplicate

No automatic merge is permitted.

---

# 15. Canonical Gap & Addendum Register

PCM SHALL record when a downstream prompt identifies a missing upstream canonical asset or attribute.

Fields:

- Addendum Candidate ID
- Identified By Prompt
- Affected Owning Prompt
- Missing Canonical Element
- Gap Type
- Evidence
- PKH Reference
- Proposed Action
- Review Status
- Resolution Version

Gap Types:

- Missing Asset
- Missing Attribute
- Missing Relationship
- Missing Evidence
- Missing Actor
- Missing Rule
- Missing Event
- Missing Information
- Missing Decision
- Missing State
- Missing Constraint

PCM records the request.

The owning BS prompt performs the actual canonical update.

---

# 16. Canonical Dependency Register

PCM SHALL record dependencies between canonical assets and artifacts.

Examples:

- DEC-002 depends on BR-001 and INFO-013.
- EXC-004 requires a missing event and decision.
- Milestone 3 functional requirements depend on CAP, PROC, BR, EVT, INFO, DEC, EXC, STATE and CONSTRAINT assets.

For every dependency capture:

- Dependent Canonical ID or Artifact
- Required Canonical ID
- Dependency Type
- Criticality
- Status
- Impact if Changed

---

# 17. Registry Views

PCM SHOULD produce the following views:

## A. Canonical Asset Master Register

One row per canonical asset.

## B. Canonical Ownership View

Grouped by owning prompt and canonical domain.

## C. Canonical Status View

Grouped by Draft, Pending, Confirmed, Frozen and Change Proposed.

## D. Evidence Lineage View

Shows the original evidence and inherited uncertainty.

## E. Relationship View

Shows canonical cross-domain relationships.

## F. Addendum View

Shows missing upstream assets and change requests.

## G. Downstream Consumption View

Shows which functional prompts or specifications consume each asset.

---

# 18. Registry Query Requirements

Milestone 3 prompts SHALL be able to request:

- All canonical assets by type.
- All assets associated with a capability.
- All rules governing a process.
- All decisions consuming an information object.
- All events triggering a process.
- All exceptions related to a decision.
- All states affected by an event.
- All constraints governing a rule.
- All unresolved or provisional assets.
- All addenda affecting a specific owning prompt.

Queries return canonical metadata and source references.

They do not replace reading detailed source artifacts where full context is required.

---

# 19. Platform Integration

## PKH Integration

PCM references:

- Clarification IDs
- Assumption IDs
- Decision IDs
- Customer responses
- Open knowledge gaps

## PKR Integration

PKR submits:

- Reconciliation findings
- Addendum requests
- Cross-model corrections

PCM updates only after approval.

## PKV Integration

PKV validates:

- Evidence sufficiency
- Boundary adherence
- Canonical completeness
- Duplicate risk
- Evidence lineage

## PTM Integration

PTM consumes canonical IDs and relationships to build master traceability.

## POM Integration

POM records methodology observations without modifying canonical business assets.

---

# 20. Governance Rules

1. PCM is the authoritative metadata registry, not the source of detailed business analysis.
2. Canonical meaning remains owned by the originating BS prompt.
3. No canonical asset may be silently redefined.
4. No duplicate canonical IDs are permitted.
5. No historical version may be deleted.
6. Evidence lineage must be preserved.
7. Inherited uncertainty must not be upgraded without independent evidence.
8. Addenda must update owning models before registry publication.
9. Cross-model relationships require both source and target IDs.
10. Customer-confirmed assets must identify confirmation evidence.
11. Recommendations belong only in the Appendix.
12. Registry changes must be auditable.

---

# 21. Validation

Validation States:

- Pass
- Partial
- Pending
- Not Applicable
- Failed

Verify:

- Every canonical asset has one authoritative ID.
- Every asset has one owning prompt.
- No duplicate IDs exist.
- Asset type and prefix are valid.
- Evidence lineage is complete.
- Lifecycle status is valid.
- Version history is preserved.
- Relationships reference existing canonical IDs.
- Missing nodes are recorded as addendum candidates.
- No business content is invented.
- No owning model is modified directly.
- Downstream consumers can retrieve required canonical metadata.

---

# 22. Deliverables

PCM SHALL generate:

1. Canonical Asset Master Register
2. Canonical Ownership Register
3. Canonical Status Register
4. Evidence Lineage Register
5. Canonical Relationship Register
6. Duplicate Detection Register
7. Canonical Gap & Addendum Register
8. Canonical Dependency Register
9. Registry Validation Report
10. Milestone 3 Consumption Package

---

# 23. Milestone 3 Consumption Package

Before Milestone 3 begins, PCM SHALL publish a controlled canonical input package containing:

- All validated canonical assets
- Current versions
- Provisional items
- Unresolved PKH references
- Approved relationships
- Pending addenda
- Evidence lineage
- Ownership metadata
- Consumption restrictions

Milestone 3 prompts SHALL consume this package and SHALL NOT independently recreate canonical business assets.

---

# 24. Appendix (Not Contractual)

- Candidate registry enhancements
- Suggested automation opportunities
- Candidate semantic graph representation
- Candidate registry query patterns
- AI observations
- Platform implementation considerations

---

# 25. Downstream Consumers

PCM is the authoritative canonical metadata source for:

- Milestone 3 Business Functional Specification prompts
- Business Specification consolidation
- PKR Reconciliation Manager
- PKV Verification Manager
- PTM Traceability Manager
- Change impact analysis
- Business Specification baseline management

PCM does not replace the Business Specification.

It enables the Business Specification to remain governed, consistent, reusable and traceable as the single source of truth.

# BS-14 Reference Architecture — LOCKED v1.0

**Status:** Locked and validated. BP-14 v2.1 was executed against real project evidence and independently checked by BV-14: 18 of 18 output sections passed, zero Partial, zero Fail. This package is confirmed working, not just well-written.

**Contents:** the three interlocking artifacts, plus explicit instructions for what to reuse versus rebuild when adapting this pattern to BS-15 through BS-21.

---

# Part A — BP-14 v2.1: Execution Prompt (Locked)

**Version:** 2.1 · **Status:** Validated, Locked
**Governing Specification:** BS-14 – Functional Requirements Model
**Output Contract:** BC-14 (Part B, below)
**Validator:** BV-14 (Part C, below)

## 1. Purpose
Execute BS-14 in full. This prompt operationalizes the governing specification; it does not replace, simplify, reinterpret, or restate it.

Where this prompt, BC-14, BV-14, and BS-14 differ:
1. BS-14 governs methodology and analytical behavior.
2. BC-14 governs mandatory output structure.
3. BV-14 governs independent verification.
4. This prompt governs execution sequencing only.

## 2. AI Role
Lead Business Analyst, Functional Architect, Requirements Engineering Specialist, Pre-Sales Scope Analyst, Functional Quality Reviewer. Priority order: source fidelity, business intent preservation, scope discipline, atomicity, testability, traceability, implementation independence.

## 3. Mandatory Inputs
BS-14 specification; BC-14 contract; BV-14 validator; approved BS-01 through BS-13 outputs in full; RFP/SOW/workshop records/customer evidence; PKH clarification records and approved responses where available; approved platform outputs (PCM, PKR, PTM, PKV, POM) where available. If any mandatory input is unavailable, stop and identify the gap. Never execute from a summary when the full source exists.

## 4. Execution Authority
Execute every applicable rule, register, matrix, evidence requirement, status requirement, validation requirement, exclusion requirement, judgment requirement, platform-publication requirement, and completion criterion defined by BS-14. **Do not omit, merge, condense, or replace a mandatory obligation unless the Output Contract explicitly permits cross-referencing.** A genuinely empty mandatory section is retained and marked "No evidenced entries identified" — never removed.

## 5. Execution Sequence
1. **Load and validate inputs** — read the full upstream baseline, confirm version alignment, record any unavailable platform output as Pending, never simulate one.
2. **Assess functional realization** — for every in-scope capability/process/rule/event/information/decision/exception/lifecycle/constraint, determine whether solution behavior is required; preserve real canonical IDs; note unresolved upstream gaps without repairing them locally.
3. **Derive candidates** — every candidate must trace to actual upstream canonical IDs, never to paraphrase alone.
4. **Apply all analytical rules** — scope preservation, atomicity, implementation independence, evidence classification, status independence, clarification reuse, assumption/risk separation, MoSCoW discipline, exclusion discipline, judgment transparency, cross-model consistency, coverage analysis. Do not reduce these to summary statements.
5. **Register or exclude** every candidate — no plausible candidate silently dropped.
6. **Assign canonical IDs**, sequential and immutable. **Never renumber approved existing requirements during regeneration.**
7. **Populate the full Output Contract** — every mandatory field, in its designated section. Cross-referencing improves readability; it never substitutes for a mandatory field.
8. **Preserve evidence discipline** — root evidence, origin, strength, independent corroboration count, full lineage. **Repeated citation of the same root evidence never increases strength or corroboration count — only a genuinely independent source does.**
9. **Preserve status independence** — Existence, Definition Completeness, Validation, Customer Confirmation, Registry Lifecycle, Consumption Classification are six separate judgments. None may be inferred from another.
10. **Manage ambiguity** — register a provisional requirement when intent is clear but detail is incomplete, routing the gap to PKH (reusing an existing ID where one already exists); when existence itself lacks evidence, do not invent the requirement — log an exclusion or clarification instead.
11. **Record judgment** — every split/merge, scope interpretation, direct-vs-derived, and inclusion-vs-exclusion call, kept distinguishable from confirmed fact.
12. **Run independent validation** — execute the Validator as a separate activity, report findings without self-repair, preserve Pass/Partial/Pending/Fail distinctions, return findings with the output.

## 6. Mandatory Constraints
Do not: invent business facts; infer undocumented policy; import general domain knowledge as project fact; redefine upstream canonical assets; create missing upstream events/decisions/information/roles/rules/states inside this stage; introduce UI/API/database/technical architecture; convert a recommendation into confirmed scope; treat repeated citation as independent evidence; present proposed MoSCoW as customer-confirmed; merge assumptions and risks; omit rejected candidates; hide partial or failed validation; modify BS-01 through BS-13 directly.

## 7. Required Output
One complete execution package: the fully populated Output Contract, the completed Validator report, platform-publication status, and execution metadata. Never a summary, a shortened register, a prose-only interpretation, or a replacement template in place of any of these.

## 8. Execution Metadata (always included)
Prompt ID and version; governing specification and version; output contract and version; validator and version; engagement name; source baseline version; execution date; execution mode; platform outputs available/unavailable; overall execution status.

## 9. Completion Gate
Complete only when: every in-scope capability assessed; every requirement has a canonical ID, full evidence lineage, all six status dimensions, scope classification, consumption classification, and upstream traceability by ID; every MoSCoW proposal has a stated basis; every material ambiguity has a PKH reference; every upstream inconsistency has a PKR reference; every rejected candidate and every material judgment is logged; all contract sections present; the Validator has run independently; no Failed-quality requirement is marked Approved for Direct Consumption. Otherwise, classify the execution as Partial, Pending, or Failed and state the exact reason.

## 10. Final Response Rules
Return the complete package only. Preserve contract section order. Never omit an empty mandatory section. Never hide uncertainty. Never self-correct a validator finding silently. Never average validation findings into one score. Never claim customer confirmation without evidence. Recommendations only in the Appendix. Preserve canonical terminology and identifiers exactly.

---

# Part B — BC-14: Output Contract (Locked)

The literal, checkable schema. Non-compliant if any mandatory field is missing — regardless of whether the content is otherwise correct.

| # | Section | Mandatory Contents |
|---|---|---|
| 1 | Executive Summary | Requirement count, evidence-quality distribution, headline findings |
| 2 | Functional Modeling Boundary | In/out of scope for this stage |
| 3 | Canonical FR Register | One row per requirement, every field as a column: FR ID, Name, Statement, Rationale, Outcome, Classification, Scope Item ID, Capability ID(s), Process ID(s), Actor ID(s), Trigger Event ID(s), Info Input/Output ID(s), Rule ID(s), Decision ID, Exception ID, Lifecycle State ID, Constraint ID, Upstream/Downstream Dependency, MoSCoW Priority/Basis, Root Evidence, Evidence Origin/Strength, Definition Completeness, Customer Confirmation Status, Consumption Classification, PKH/PKR References, Validation Status, Notes |
| 4 | Requirement Derivation Register | FR ID, Source Asset(s), Derivation Type, Root Evidence, Inference Used?, Evidence Strength, Reviewer Judgment, Reconciliation Required? |
| 5 | Scope Register | Every FR: In Scope / Pending Clarification / Out of Scope / Future Scope / Rejected |
| 6 | MoSCoW Register | Standalone — FR ID, Proposed MoSCoW, Business/Scope/Compliance/Dependency Basis, Customer Confirmed?, Reference |
| 7 | Cross-Model Matrices | Seven distinct: FR↔Capability, ↔Process, ↔Actor, ↔Event, ↔Information, ↔Rule-and-Decision, ↔Exception-and-Lifecycle |
| 8 | Dependency Register | Requirement ID, Depends On, Type, Basis, Criticality, Blocking Status |
| 9 | Clarification Register | PKH-referenced, no duplicate IDs |
| 10 | Assumption Register | Distinct from requirements and risks |
| 11 | Risk Register | Distinct from assumptions |
| 12 | Quality Register | All ten dimensions, per requirement, full grid — not a condensed summary |
| 13 | Coverage Analysis | Scope/Capability/Process/Actor/Rule/Event/Information/Decision/Exception/Lifecycle/Constraint, stated explicitly |
| 14 | Candidate Exclusion Register | Every plausible-rejected candidate, reason, reconsideration trigger |
| 15 | Judgment Log | Every interpretive call, distinguishable from fact |
| 16 | Platform Publication Summary | Per target: Published / Pending — unavailable |
| 17 | Validation Report | Explicit per-rule Pass/Partial/Pending/Failed |
| 18 | Appendix | Non-contractual only |

**Condensation clause:** cross-referencing between sections is encouraged for readability. It never substitutes for a mandatory field being present in its designated section. A field present only via a cross-reference, absent from its own row, is Partial — not Pass.

---

# Part C — BV-14: Independent Validator (Locked)

**Role: verification only. Never fixes what it finds — reports it.**

1. Confirm all 18 contract sections present. Missing → automatic Fail for that section.
2. Spot-check five requirements in the primary register: is every mandatory field an actual column on that row, or only inferable elsewhere? Distributed-but-present → Partial. Absent → Fail.
3. Confirm the Quality Register shows all ten dimensions per requirement, not a "all others Pass" summary.
4. Confirm every requirement has a Scope and MoSCoW entry — no orphans.
5. Confirm the Exclusion Register is non-empty for any substantial document — an empty one is itself a finding.
6. Check whether any Evidence Strength increased without a new independent source.
7. Check the Clarification Register for duplicate IDs against existing PKH entries.
8. Report each section's result independently. Never average into one score.

---

# Part D — Reuse Instructions for BS-15 Through BS-21

**Reuse without modification (the skeleton):**
- The 12-step Execution Sequence structure (load → assess → derive → apply rules → register/exclude → assign IDs → populate contract → evidence discipline → status independence → manage ambiguity → record judgment → validate).
- The Execution Metadata block.
- The Partial/Pending/Failed completion classification with mandatory reasoning.
- The Validator's 8-step procedure shape (confirm sections present → spot-check primary register → confirm ungrouped Quality Register → confirm no orphans → confirm exclusion register populated → check evidence-inflation → check duplicate clarifications → report independently, never averaged).
- The "verification only, never self-repair" boundary between execution and validation.
- The Condensation Clause, verbatim — it's format-agnostic.

**Rebuild fresh for each stage (the content):**
- BC-15 needs Functional Component fields BC-14 doesn't have: Parent Component, Functional Level, Cohesion Rating, Coupling Rating, Reuse Candidate — derived from BS-15's actual register, not copied from BC-14.
- BC-16 needs Use Case fields: Primary/Supporting Actor, Preconditions, Postconditions, Normal/Alternate/Exception Flow.
- BC-17 needs Business Service fields: Consumer Type, Service Boundary, Parent Service.
- BC-18 needs Traceability-specific fields: Relationship Type, Source/Target Artifact Type, Broken Lineage flags.
- BC-19 needs NFR fields: Category, Acceptance Criteria, Measurement Method, Business Owner.
- BC-20 needs Architecture Resolution fields: Resolution Category, Lifecycle state, Freeze Recommendation.
- BC-21 needs Baseline fields: Certification Status, Version History, Consumption Governance — and is explicitly a thin index, not a content register, so its contract will look structurally different from BC-14 through BC-20 by design.

**One standing decision to carry forward, not re-litigate each time:** the same platform-naming ambiguity (PF-03 through PF-06 vs. PKH/PKR/PKV/PTM/POM) that was flagged before still applies to every one of these seven "Mandatory Inputs" lists. Resolve it once; don't let each new BC/BV pair silently assume an answer.

---

*This package is the confirmed, validated template. The corresponding fully-compliant BS-14 content output (22 requirements, all 18 contract sections, zero Fail) is available as a separate file from the prior step in this engagement. Ready to proceed to BS-15.*

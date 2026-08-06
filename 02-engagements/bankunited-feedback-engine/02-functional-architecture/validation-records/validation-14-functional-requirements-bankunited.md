# BS-14 Execution Architecture — Prompt, Output Contract, and Validator

**Purpose:** close the three gaps ChatGPT correctly identified. These three artifacts are designed to be reused as the template for BP-15 through BP-21, not just BS-14.

---

# Part A — BP-14 v2: Execution Prompt

## 1. Purpose
Execute BS-14 in full. This prompt operationalizes the governing specification; it does not replace or simplify its rules. Where this prompt and BS-14 conflict, BS-14 governs.

## 2. AI Role
Lead Business Analyst, Functional Architect, Requirements Engineering Specialist, Pre-Sales Scope Analyst, Functional Quality Reviewer. Prioritize, in order: source fidelity, business intent preservation, atomicity, testability, traceability, scope discipline, implementation independence.

## 3. Mandatory Inputs
Approved Business Specification (BS-01 through BS-13, in full — not summarized); PKH clarification records; the RFP and any customer-provided evidence. If the Business Specification is unavailable, stop execution and say so.

## 4. Execution Sequence
1. Read BS-01 through BS-13 completely. Do not sample.
2. For every canonical capability (CAP-xxx), determine whether it requires functional realization.
3. Derive candidate functional requirements only from evidenced upstream assets — a requirement must trace to at least one of: Business Objective, Scope Item, Capability, Process, Rule, Event, Information, Decision, Exception, Lifecycle State, or Constraint, cited by its actual canonical ID, not by paraphrase.
4. Apply the Atomicity Test (Section 6) to every candidate before registering it.
5. For every candidate considered and rejected, log it in the Candidate Exclusion Register (Section 8) with a reason — do not silently drop it.
6. Assign canonical IDs: `FR-001`, `FR-002`, sequential, immutable.
7. Populate every field in the Output Contract (Part B) for every requirement. Do not condense the primary register — cross-referencing to matrices is permitted *in addition to*, not *instead of*, the full field set on each FR row.
8. Assign Evidence per the model in Section 5. If the same root evidence is cited more than once, do not increase its recorded strength.
9. Assign all six status dimensions independently (Section 7). No dimension may be inferred from another.
10. Propose MoSCoW with an explicit basis (business intent, compliance risk, dependency, or scope) — never present a proposal as customer-confirmed.
11. Route every ambiguity to the Clarification Register, reusing an existing PKH ID if the same ambiguity is already tracked there. Do not mint a new ID for something already open.
12. Run the Validator (Part C) against your own output before presenting it. Report the result; do not silently self-correct and hide what failed.

## 5. Evidence Model (mandatory, not optional)
Every requirement carries:
- **Root Evidence Reference** — the original source citation (e.g., "Slide 2").
- **Evidence Origin** — Direct / Derived / Inferred / Customer Confirmed.
- **Evidence Strength** — High / Medium / Low.
- **Independent Corroboration Count** — an integer. Zero unless a second, genuinely independent source exists.
- **Rule:** repeated citation of the same root evidence, however many times, never increases Evidence Strength or Corroboration Count. Only a new, independent source does.

## 6. Atomicity Test
Split a candidate requirement when its behaviors have different actors, different governing rules, different priorities, or different acceptance outcomes. Do not split when the source evidence itself defines the behavior as one indivisible obligation, or when separation would distort business meaning. Every split-or-merge call must be logged in the Judgment Log with the reasoning, not just the outcome.

## 7. Status Dimensions (six, independent, none implies another)
Existence Status · Definition Completeness · Validation Status · Customer Confirmation Status · Registry Lifecycle Status · Consumption Classification. Assign each on its own merits.

## 8. Constraints
Do not invent business facts. Do not infer undocumented policy. Do not introduce UI, API, database, or implementation technology. Do not resolve a customer ambiguity by picking the more convenient reading. Do not present a judgment call as a confirmed fact.

## 9. Required Output
Produce the full BC-14 Output Contract (Part B) — all eighteen sections, not a subset. If a section is genuinely empty (e.g., no risks found), say so explicitly rather than omitting the section.

## 10. Completion Gate
Execution is complete only when every requirement has a canonical ID, full evidence lineage, all six status dimensions, a MoSCoW proposal with stated basis, and traceability to at least one upstream asset by ID. No requirement with Failed quality may be marked Approved for Direct Consumption.

---

# Part B — BC-14: Output Contract

This is the literal, checkable schema. A candidate BS-14 output is non-compliant if any mandatory field below is missing, not just if content is wrong.

## Section-by-Section Requirements

| # | Section | Mandatory Contents |
|---|---|---|
| 1 | Executive Summary | Requirement count, evidence-quality distribution, headline findings |
| 2 | Functional Modeling Boundary | What's in/out of scope for this stage specifically |
| 3 | Canonical Functional Requirement Register | **One row per requirement, every field present as a column, not distributed elsewhere as a substitute:** FR ID, Name, Normative Statement, Business Rationale, Expected Outcome, Classification, Scope Item ID, Capability ID(s), Process ID(s), Actor/Role ID(s), Trigger Event ID(s), Information Input ID(s), Information Output ID(s), Governing Rule ID(s), Decision ID(s), Exception ID(s), Lifecycle State ID(s), Constraint ID(s), Upstream Dependency, Downstream Dependency, MoSCoW Priority, MoSCoW Basis, Root Evidence Reference, Evidence Origin, Evidence Strength, Definition Completeness, Customer Confirmation Status, Consumption Classification, PKH Reference(s), PKR Reference(s), Validation Status, Notes |
| 4 | Requirement Derivation Register | FR ID, Source Canonical Asset(s), Derivation Type, Root Evidence, Inference Used?, Evidence Strength, Reviewer Judgment, Reconciliation Required? |
| 5 | Scope Register | Every FR classified: In Scope / Scope Pending Clarification / Out of Scope / Future Scope / Rejected Candidate |
| 6 | MoSCoW Register | **Full register, not a column inside Section 3 alone** — FR ID, Proposed MoSCoW, Business Basis, Scope Basis, Compliance Basis, Dependency Basis, Customer Confirmed?, Confirmation Reference |
| 7 | Cross-Model Matrices | **Seven distinct matrices**, each fully populated: FR↔Capability, FR↔Process, FR↔Actor, FR↔Event, FR↔Information, FR↔Rule-and-Decision, FR↔Exception-and-Lifecycle |
| 8 | Dependency Register | Requirement ID, Depends On, Dependency Type, Basis, Criticality, Blocking Status |
| 9 | Clarification Register | PKH-referenced, no new IDs for existing ambiguities |
| 10 | Assumption Register | Distinct from requirements; each with Risk-if-Incorrect and Customer Confirmation Required |
| 11 | Risk Register | Distinct from Assumption Register |
| 12 | Quality Register | **All ten dimensions, per requirement, not a condensed summary**: Necessary, Atomic, Unambiguous, Consistent, Feasible, Testable, Traceable, Implementation-Independent, Prioritized, Evidence-Supported — each Pass/Partial/Pending/Failed/NA |
| 13 | Coverage Analysis | Scope, Capability, Process, Actor, Rule, Event, Information, Decision, Exception, Lifecycle, Constraint coverage, each stated explicitly |
| 14 | Candidate Exclusion Register | Every plausible-but-rejected candidate, with reason and reconsideration trigger |
| 15 | Judgment Log | Every split/merge and interpretive call, distinguishable from confirmed fact |
| 16 | Platform Publication Summary | Per target (PCM/PKH/PKR/POM/PKV/PTM): Published / Pending — component unavailable |
| 17 | Validation Report | Explicit Pass/Partial/Pending/Failed against every Golden Rule |
| 18 | Appendix | Non-contractual only — observations, excluded speculative functionality |

**Condensation clause:** cross-referencing between sections is encouraged for readability. It does not substitute for the mandatory fields being present in their designated section. A field that exists only inside a cross-reference matrix, and not in the primary register row it belongs to, is a Partial compliance, not a Pass.

---

# Part C — BV-14: Independent Validator

**Role: verification only. The Validator does not fix anything it finds — it reports.** This is deliberately a separate function from execution, mirroring the platform's own PKV role (independent verification, distinct from the analysis itself).

## Validation Procedure
For a candidate BS-14 output:
1. Confirm all 18 BC-14 sections are present. Missing section → automatic Fail for that section.
2. For Section 3, spot-check five requirements: does every mandatory field in the contract actually appear as a column on that row, or is it only inferable from a separate matrix? Distributed-but-present → Partial. Absent entirely → Fail.
3. For Section 12 (Quality Register), confirm all ten dimensions are assessed per requirement, not summarized as "all others Pass."
4. For Section 5/6 (Scope, MoSCoW), confirm every requirement has an entry — no orphans.
5. For Section 14 (Exclusion Register), confirm it is non-empty for any output covering more than a handful of capabilities — an empty exclusion register on a substantial document is itself a finding, not a clean pass.
6. Check the evidence model: does any requirement's Evidence Strength appear to have increased across versions without a new independent source? Flag if so.
7. Check for orphaned clarification IDs: does the Clarification Register duplicate anything already in PKH rather than cross-referencing it?
8. Produce a per-section Pass/Partial/Fail with a one-line reason for anything not a clean Pass. Do not average sections into one score — report each independently.

---

# Part D — Validator Execution: BV-14 Run Against the Existing Canonical BS-14 Output

*This is the actual execution requested — run against the real, already-produced BS-14 output (22 requirements, FR-001 through FR-022), not a newly re-derived one, per the reasoning at the top of this document.*

| BC-14 Section | Present? | Validator Finding |
|---|---|---|
| 1. Executive Summary | Yes | **Pass** |
| 2. Functional Modeling Boundary | Yes | **Pass** |
| 3. Canonical FR Register | Yes, but condensed | **Partial** — the primary register table carries only FR ID, Name, Statement, Classification, Evidence, MoSCoW (6 of ~30 contract fields). The remaining fields (Capability ID, Process ID, Actor ID, Event ID, Information ID, Rule ID, Decision ID, Exception ID, Lifecycle State ID, Constraint ID, Root Evidence Reference, Evidence Origin, Definition Completeness, Customer Confirmation Status, Consumption Classification, PKH/PKR References) are genuinely present in the document, but distributed across Sections 4 and 7 rather than consolidated per-row in Section 3 itself. Per the Condensation Clause, this is Partial, not Pass or Fail — the information exists, the contract's literal structure doesn't. |
| 4. Requirement Derivation Register | Yes, full field set | **Pass** |
| 5. Scope Register | Yes, all 22 classified | **Pass** |
| 6. MoSCoW Register | Present as a column plus narrative, not a standalone register with all six sub-fields (Business/Scope/Compliance/Dependency Basis, Customer Confirmed, Confirmation Reference) per FR | **Partial** — basis distinction (business vs. compliance) is present narratively for the compliance cluster (FR-018–021) but not tabulated per-FR against all four basis types |
| 7. Cross-Model Matrices | Present, but condensed into one summary section rather than seven distinct matrices | **Partial** — the content is real and traceable, but not structured as seven independently-checkable matrices; a reviewer cannot isolate "show me only the FR↔Exception matrix" without re-reading prose |
| 8. Dependency Register | Yes, full field set | **Pass** |
| 9. Clarification Register | Yes, all PKH-cross-referenced, zero new IDs where an existing one applied | **Pass** |
| 10. Assumption Register | Yes, 2 entries, distinct from requirements | **Pass** |
| 11. Risk Register | Yes, 2 entries, distinct from Assumptions | **Pass** |
| 12. Quality Register | Condensed — states which requirements need attention on 3 of 10 dimensions, asserts "all other dimensions Pass across all 22" rather than showing all ten per requirement | **Partial** — this is the same condensation pattern as Section 3; the summary claim may well be accurate, but it isn't independently checkable the way a full 22×10 grid would be |
| 13. Coverage Analysis | Yes, all eleven capabilities and their downstream layers addressed | **Pass** |
| 14. Candidate Exclusion Register | Yes, four genuine exclusions with stated reasoning | **Pass** — this is one of the stronger sections; the exclusions are specific (role-based visibility, auto-resurvey, escalation closure, non-response reminder) and each ties to a real, already-tracked PKH gap rather than a generic placeholder |
| 15. Judgment Log | Yes, four logged judgments including the FR-014 merge and the FR-009 upstream-gap derivation | **Pass** |
| 16. Platform Publication Summary | Yes, every target marked Published/Pending with reasons | **Pass** |
| 17. Validation Report | Yes, but self-assessed within the same execution pass that produced the content — no independent check was run against it until this document | **Partial** — the report itself is honest and mostly accurate (this Validator run confirms most of its Pass claims), but a self-assessed validation is structurally weaker evidence than an independent one, regardless of accuracy |
| 18. Appendix | Yes | **Pass** |

## Overall Validator Result

**13 of 18 sections: Pass. 5 of 18: Partial. 0: Fail.**

**The pattern across every Partial is the same one:** the original BS-14 execution made a deliberate, stated choice to condense multi-field registers into cross-referenced prose for readability, rather than produce several very wide tables. That was a reasonable editorial judgment at the time — but measured against BC-14's literal contract, it's a real, consistent deviation, not five unrelated issues. A stricter execution following BP-14 v2 exactly would produce the same underlying findings, just spread across explicit, isolated columns rather than folded into narrative.

**What this validation run actually proves:** the Validator works — it found real, specific, defensible gaps rather than rubber-stamping a document I already knew was solid. That's the point of building it as a genuinely separate function rather than trusting the original self-assessment. Whether the condensed format is an acceptable tradeoff for readability or a compliance gap that should be fixed is a judgment call worth making deliberately — not something either the original execution or this Validator should decide unilaterally.

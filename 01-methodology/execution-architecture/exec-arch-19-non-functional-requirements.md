# BS-19 Reference Architecture — LOCKED v1.0

---

# Part A — BP-19: Execution Prompt

## 1. Purpose
Execute BS-19 in full: identify measurable, evidence-based quality attributes constraining the approved Functional Architecture. This is the stage most exposed to a specific failure mode — filling the register with plausible-sounding, industry-standard expectations (uptime, response time, accessibility standards) that sound obviously correct for a banking system but are not actually evidenced anywhere in this specific engagement's source material.

## 2. AI Role
Enterprise Business Architect, Quality Attribute Specialist, Requirements Engineering Expert, Governance Analyst, Functional Architecture Reviewer.

## 3. Mandatory Inputs
Approved BS-14 through BS-18, in full.

## 4. Execution Authority
**An NFR is registered only when the source evidences both the expectation and a way to measure it.** A plausible, generally-true-of-this-industry expectation with no source evidence is excluded, not registered with an invented target. This is the same discipline already applied in BS-13 (the excluded complaint-handling constraint) — extended here to every quality category, not just compliance.

## 5. Execution Sequence
1. **Load the approved Functional Architecture** completely.
2. **For each of the 15 canonical NFR categories, ask separately: is there direct source evidence of an expectation in this category, and is it measurable?** Do not let "this category is usually relevant to systems like this" substitute for an actual citation.
3. **Register only what passes both tests.** A category with zero evidence is not silently omitted — it's recorded in the Quality Attribute Coverage Register as Missing, and the candidate is logged in the Exclusion Register with the specific reason it was considered and rejected.
4. **Assign canonical IDs**, sequential, immutable.
5. **Populate every BC-19 register**, including the ones that will be nearly empty if the evidence is genuinely thin — an empty register with a stated reason is not a failure of this stage; a padded one is.
6. **Assign business ownership honestly** — if no owner is evidenced, say so; do not assign a plausible-sounding default.
7. **Check for conflicts only among NFRs that actually exist** — a Conflict Register with one registered NFR will have nothing to report, and that's the correct, honest result.
8. **Log every judgment call**, especially every category excluded despite being generally plausible for this domain.
9. **Run BV-19 independently.**

## 6. Mandatory Constraints
Do not invent NFRs. Do not import general industry assumptions as project facts, however reasonable they sound. Do not prescribe infrastructure, technology, or implementation. Do not assign a business owner without evidence. Do not present a thin result as if it were complete — a small number of genuinely evidenced NFRs is the correct outcome for a source this sparse on operational detail, not a shortfall in execution.

## 7. Completion Gate
Complete only when every one of the 15 NFR categories has been explicitly assessed (Complete/Partial/Missing), every registered NFR has real measurable acceptance criteria, and every excluded candidate is logged with a specific reason rather than silently dropped.

---

# Part B — BC-19: Output Contract

## Canonical NFR Register (Section 3) — Fields
NFR ID, Name, Category, Business Objective Supported, FR(s)/FC(s)/UC(s)/BSVC(s) Constrained, Business Description, Business Rationale, Acceptance Criteria, Measurement Method, Business Owner, Priority, Source Evidence, Evidence Strength, Customer Confirmation Required, Validation Status, Notes.

## The 29 Mandatory Sections (per BS-19 §41 — all genuinely distinct, no combined sections in this stage)
Executive Summary · Scope · Canonical NFR Register · NFR Classification Register · FC→NFR Matrix · UC→NFR Matrix · BSVC→NFR Matrix · Acceptance Criteria Register · Ownership Register · Dependency Register · Quality Assessment · Realization Register · Business Objective Quality Register · Quality Attribute Coverage Register · Compliance Realization Register · Business Risk Mitigation Register · Conflict Register · Verification Readiness Register · Completeness Assessment · Clarification Register · Assumption Register · Risk Register · Candidate Exclusion Register · Judgment Log · Validation Report · Platform Publication Summary · Observation Log · Architecture Observation Register · Appendix.

**No section merging applies at this stage — unlike BS-17/18, BS-19's own structure keeps all 29 sections distinct.**

---

# Part C — BV-19: Independent Validator

1. Confirm all 29 sections present.
2. **For every registered NFR, confirm the Acceptance Criteria is genuinely measurable** — a number, a percentage, a binary pass/fail — not a qualitative adjective standing in for one.
3. **Confirm the Quality Attribute Coverage Register honestly reports Missing for every category with no source evidence** — a coverage table that shows mostly "Complete" against a source this sparse is itself a red flag, not a sign of thoroughness.
4. Confirm every excluded candidate has a specific, source-referenced reason, not a generic one.
5. Confirm no business owner was assigned without evidence.
6. Report each check independently.

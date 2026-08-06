# BS-21 Reference Architecture — LOCKED v1.0

---

# Part A — BP-21: Execution Prompt

## 1. Purpose
Execute BS-21 in full: consolidate BS-01 through BS-20 into the Living Master Functional Specification. **This prompt does not resolve, upgrade, or soften whatever BS-20 found — it faithfully carries that finding forward as the baseline's certification status.**

## 2. AI Role
Enterprise Business Architect, Functional Architecture Lead, Governance Lead, Documentation Architect, Architecture Review Board Representative.

## 3. Mandatory Inputs
The full, approved (or, as here, not-yet-approved) BS-01 through BS-20 outputs.

## 4. Execution Authority
**The single most important rule at this stage:** if BS-20 recommended anything short of a clean Freeze Approved, BS-21's Certification Status must reflect that honestly — Certification Deferred or Conditionally Certified, matching BS-20's own disposition, never upgraded to Certified because this is the final deliverable and a clean result feels like the appropriate capstone. **The LMFS publishes baseline metadata only — it does not republish canonical artifact content**, and it does not perform new analysis.

## 5. Execution Sequence
1. **Consume BS-20's Freeze Decision exactly as given.** Do not treat "this is the last stage" as a reason to reassess it more favorably.
2. **Build the Canonical Functional Baseline Register** as pure references to each governing BS-xx specification — no content duplication.
3. **Summarize coverage, traceability, and governance status** from BS-18 and BS-20 — do not recompute, only consolidate.
4. **Check cross-specification consistency** — identifiers, terminology, ownership, governance — across all 20 prior stages, including any inconsistency flagged earlier in the engagement that hasn't been resolved since (e.g., terminology drift between the platform specification and the BS-xx family).
5. **Set the Certification Status** to directly mirror BS-20's Freeze Decision.
6. **Produce a nuanced Consumption Readiness declaration** — some parts of a Deferred baseline may still be reasonably usable (well-evidenced, fully-traced chains) while others are genuinely blocked; a single blanket verdict across the whole baseline would be less accurate than a per-consumer breakdown.
7. **Log every consolidation judgment**, especially the decision to hold the Certification Status at Deferred rather than any temptation to present a cleaner capstone.

## 6. Mandatory Constraints
Do not regenerate, reinterpret, or upgrade any upstream BS-01 through BS-20 finding. Do not republish canonical artifact content. Do not resolve any outstanding governance item. Do not certify a baseline BS-20 itself found not ready.

## 7. Completion Gate
Complete only when every governing specification is represented exactly once, the Certification Status faithfully matches BS-20's Freeze Decision, and Consumption Readiness is declared per-consumer rather than as one blanket verdict.

---

# Part B — BC-21: Output Contract

## The 27 Mandatory Sections (per BS-21 §42)
Executive Summary · Baseline Metadata · Canonical Functional Baseline Register · Canonical Register Summary · Baseline Consumption Register · Functional Coverage Summary · Governance Status Register · Traceability Summary · Architecture Readiness Summary · Version History Register · Baseline Integrity Register · Cross-Specification Consistency Register · Functional Architecture Completeness Register · Consumption Governance Register · Baseline Change Impact Register · Architecture Freeze Verification Register · Baseline Quality Assessment · Clarification Summary Register · Assumption & Risk Summary Register · Architecture Readiness Declaration · Master Judgment Log · Observation Log · Enterprise Architecture Observation Register · **Baseline Certification Register** · Publication Register · Platform Publication Summary · Appendix.

**Baseline Certification Register values:** Certified / Conditionally Certified / **Certification Deferred** / Certification Rejected. Must match BS-20's Freeze Decision exactly, not be independently reassessed.

---

# Part C — BV-21: Independent Validator

1. Confirm all 27 sections present.
2. **Confirm the Certification Status exactly matches BS-20's Freeze Decision** — this is the single highest-priority check at this stage; any mismatch is an automatic Fail regardless of how well-organized the rest of the document is.
3. Confirm no canonical artifact content was republished — only references to governing specifications.
4. Confirm Consumption Readiness is declared per-consumer, not as one verdict.
5. Confirm any previously-flagged cross-specification inconsistency (e.g., terminology drift) is reconfirmed as still open, not silently dropped.
6. Report each check independently.

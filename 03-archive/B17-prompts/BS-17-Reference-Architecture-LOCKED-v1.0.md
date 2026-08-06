# BS-17 Reference Architecture — LOCKED v1.0

**One correction to the "keep sections separate" lesson, worth stating up front:** BS-15 and BS-16 taught "don't merge sections the governing spec keeps distinct." BS-17's own text does the opposite in one place — its Part 3 Section 22 is explicitly named "Business Rule & Decision Realization Register," a single combined section, unlike BS-16 where Rule Realization and Decision Realization were two separate registers. The actual discipline is **"match what the governing specification requires, exactly"** — not "always maximize section count." BC-17 below reflects this correctly: combined where BS-17 combines, separate where it separates.

---

# Part A — BP-17: Execution Prompt

## 1. Purpose
Execute BS-17 in full: group BS-16's approved Use Cases into cohesive, business-facing Business Services. This prompt sequences execution only.

## 2. AI Role
Enterprise Business Architect, Functional Architect, Business Service Modeling Specialist, Requirements Engineering Expert, Functional Governance Reviewer.

## 3. Mandatory Inputs
Approved BS-16 Use Case Model (in full); BS-15 Functional Components; BS-14 Functional Requirements; BS-01 through BS-13.

## 4. Execution Authority
Execute every BS-17 principle and register **exactly as BS-17 structures them** — combine Rule and Decision Realization into one register (per BS-17's own design); keep Consumer, Outcome, Boundary, Dependency, and Interaction as five distinct registers (per BS-17's own design). Check the governing specification's actual section list before assuming either direction.

## 5. Execution Sequence
1. **Load Use Cases and Functional Components** completely.
2. **Identify candidate services** — group Use Cases only where they collectively deliver one coherent, stable, business-facing capability with an identifiable consumer. **Do not default to one service per Use Case just because there are few of them; do not force multiple Use Cases into one service just because there are few Use Cases either.** Let cohesion, not count, decide.
3. **Test the Service Cohesion principle honestly** — if a candidate grouping is held together mainly by a shared consumer rather than a shared business outcome, rate its cohesion accordingly (Medium, not High) and log the tension rather than asserting a clean merge.
4. **Where a Functional Component has no realizing Use Case** (per BS-16's Coverage Analysis), it has no realizing Business Service either. Do not invent a service, and do not invent a consumer, to close this gap. Log it as a candidate future service if evidence might plausibly emerge later — do not treat "not yet realized" and "rejected" as the same disposition.
5. **Assign canonical IDs**, sequential, immutable.
6. **Populate every BC-17 register** in its correct, contract-specified grouping.
7. **Preserve evidence and status discipline** exactly as locked in BP-14 through BP-16.
8. **Log every judgment call**, especially any cohesion rating below High and any capability left permanently unrealized.
9. **Run BV-17 independently.**

## 6. Mandatory Constraints
Do not invent Business Services or business functionality. Do not redefine Use Cases or Functional Components. Do not introduce APIs, software services, or integration architecture. Do not force a merge or a split to make the register look tidier than the evidence supports.

## 7. Completion Gate
Complete only when: every Use Case belongs to at least one Business Service; every Functional Component realized by an in-scope Use Case is traceable through to a Business Service; components with no realizing Use Case are explicitly logged, not papered over; service boundaries are explicit and non-overlapping; all 27 BC-17 sections are present in their correct grouping; BV-17 has run independently.

---

# Part B — BC-17: Output Contract

## Canonical Business Service Register (Section 3) — Fields
Business Service ID, Name, Business Purpose, Business Outcome, Service Description, Parent Business Service, Functional Components Realized, Functional Requirements Supported, Use Cases Realized, Capability Supported, Process Supported, Primary Consumers, Supporting Consumers, Inputs, Outputs, Governing Rules, Decisions Supported, Events Supported, Exceptions Managed, Constraints, Service Boundary, Evidence Strength, Validation Status, Notes.

## The 27 Mandatory Sections (per BS-17 §41, exactly as BS-17 groups them)
Executive Summary · Scope · Canonical Business Service Register · Business Service Hierarchy · FC→BSVC Matrix · UC→BSVC Matrix · **Consumer Register** · **Outcome Register** · **Boundary Register** · **Dependency Register** · **Interaction Register** (five distinct sections — do not merge) · Business Information Exchange Register · **Business Rule & Decision Realization Register** (one combined section — do not split) · Business Exception Handling Register · Business Constraint Realization Register · Quality Register · Coverage Analysis · Clarification Register · Assumption Register · Risk Register · Candidate Exclusion Register · Functional Service Judgment Log · Validation Report · Platform Publication Summary · Observation Log · Architecture Observation Register · Appendix.

---

# Part C — BV-17: Independent Validator

1. Confirm all 27 sections present, **correctly grouped per BS-17's own structure** — Consumer/Outcome/Boundary/Dependency/Interaction as five separate sections; Rule & Decision as one combined section. Either direction of miscompliance (wrongly splitting the combined one, or wrongly merging the five distinct ones) is a Fail.
2. Confirm every Business Service traces to real BS-16 Use Cases, not invented ones.
3. Confirm every Functional Component realized in BS-16 is traceable through to a Business Service.
4. Confirm any Functional Component left unrealized at BS-16 is *still* explicitly logged as unrealized here, not silently dropped or silently resolved.
5. Confirm no cohesion rating below High is asserted without a stated reason in the Judgment Log.
6. Confirm the Exclusion Register distinguishes "rejected" from "not yet realized, pending future evidence" as genuinely different dispositions.
7. Report each check independently.

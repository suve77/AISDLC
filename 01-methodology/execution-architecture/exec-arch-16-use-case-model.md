# BS-16 Reference Architecture — LOCKED v1.0

---

# Part A — BP-16: Execution Prompt

## 1. Purpose
Execute BS-16 in full: realize BS-15's approved Functional Components through actor-driven business interactions (Use Cases). This prompt sequences execution only.

## 2. AI Role
Lead Functional Architect, Senior Business Analyst, Use Case Modeling Specialist, Requirements Engineering Expert, Functional Validation Reviewer.

## 3. Mandatory Inputs
Approved BS-15 Functional Components (in full); approved BS-14 Functional Requirements; BS-01 through BS-13, especially BS-03 (Actors) and BS-11 (Exceptions); PKH outputs.

## 4. Execution Authority
Execute every BS-16 principle and register. **Preconditions and Postconditions are two separate registers, never one. Normal, Alternate, and Exception Flows are three separate registers, never combined into one "Flows" section — this is the same condensation risk that produced BS-15's original Partial findings, applied to a stage with more separable registers, not fewer.**

## 5. Execution Sequence
1. **Load Functional Components and Requirements** completely.
2. **Identify actor-driven interactions** — for each candidate, confirm an actual Actor (reused from BS-03, never invented) initiates it and a measurable business outcome results. **A Functional Component realized entirely by automated, non-actor-driven steps is not itself a Use Case** — model it as a Normal Flow step within the Use Case the actor actually experiences.
3. **Test before registering**: does this candidate produce business value independently understood by a stakeholder? Or is it an implementation step, a screen, or a technical process wearing a Use Case's clothes? Reject the latter.
4. **Where a Functional Component has no confirmed consuming Actor**, do not invent one to give it a realizing Use Case. Log it as a Coverage gap and a Candidate Exclusion instead.
5. **Where a Functional Component's obligation is continuously enforced rather than actor-invoked** (e.g., a data-protection or retention constraint), model it as a Constraint Realization *within* the Use Case it operates inside, not as its own standalone Use Case.
6. **Assign canonical IDs**, sequential, immutable.
7. **Populate every BC-16 register**, each in its own section. Cross-referencing aids readability; it never substitutes for a register existing.
8. **Build Preconditions and Postconditions as two distinct registers.**
9. **Build Normal Flow, Alternate Flow, and Exception Flow as three distinct registers** — Alternate Flows are legitimate business variations achieving the same objective; Exception Flows are business exceptions (reused from BS-11) requiring recovery or a different outcome. Do not conflate the two, and do not invent either without direct evidence.
10. **Preserve evidence and status discipline** exactly as locked in BP-14/BP-15 — root evidence, no confidence inflation from repeated citation, six independent status dimensions.
11. **Log every judgment call**, especially any decision not to create a Use Case for a Functional Component, and any decision to model a component's realization as an embedded Constraint rather than a standalone Use Case.
12. **Run BV-16 independently.**

## 6. Mandatory Constraints
Do not invent Use Cases, Actors, alternate flows, or exception flows. Do not redefine Functional Requirements or Functional Components. Do not introduce UI, API, or workflow-engine detail. Do not force every Functional Component into a Use Case if the evidence doesn't support one.

## 7. Completion Gate
Complete only when: every approved Functional Component is either realized by a Use Case or explicitly logged as an unrealized gap with reasoning; every Use Case has a real Primary Actor from BS-03; Normal Flow is defined for every Use Case; Alternate/Exception Flows exist only where evidenced; all 31 BC-16 sections are present and distinct; BV-16 has run independently.

---

# Part B — BC-16: Output Contract

## Canonical Use Case Register (Section 3) — Fields
Use Case ID, Name, Business Goal, Primary Actor, Supporting Actors, Trigger, Preconditions, Postconditions, Functional Components Realized, Functional Requirements Supported, Capability Supported, Process Supported, Governing Rules, Business Events, Business Information, Business Decisions, Business Exceptions, Business Constraints, Scope Classification, Evidence Strength, Validation Status, Notes.

## The 31 Mandatory Sections (each distinct, per BS-16 §42)
Executive Summary · Use Case Modeling Scope · Canonical Use Case Register · Actor Register · Actor→UC Matrix · FC→UC Matrix · UC Relationship Register · Business Trigger Register · **Preconditions Register** · **Postconditions Register** · **Normal Business Flow Register** · **Alternate Flow Register** · **Exception Flow Register** · Business Outcome Register · Business Rule Realization Register · Decision Realization Register · Information Usage Register · Lifecycle Participation Register · Constraint Realization Register · Quality Register · Coverage Analysis · Clarification Register · Assumption Register · Risk Register · Candidate Exclusion Register · Judgment Log · Validation Report · Platform Publication Summary · Observation Log · Architecture Observation Register · Appendix.

**The five bolded sections are the specific condensation risk for this stage** — five conceptually adjacent registers (two states-of-being, three flow types) that must not collapse into fewer sections.

**Actor Register rule:** reuse BS-03 exclusively. An actor appearing in this register with no corresponding BS-03 ID is a contract violation, not a stylistic choice.

---

# Part C — BV-16: Independent Validator

1. Confirm all 31 sections present and **distinct** — Preconditions merged with Postconditions, or any two of the three Flow registers merged, is a Fail for each affected section.
2. Confirm every Actor in the Actor Register traces to a real BS-03 ID.
3. Confirm every Functional Component from BS-15 is either realized by a Use Case (with a real relationship type) or explicitly logged in Coverage Analysis / Candidate Exclusion as unrealized, with reasoning.
4. Confirm no Use Case exists whose "Primary Actor" is invented rather than evidenced.
5. Confirm Alternate and Exception Flows exist only where BS-11 (Exceptions) or direct evidence supports them.
6. Confirm the Exclusion Register is non-empty and specific for a document covering this many components.
7. Report each check independently.

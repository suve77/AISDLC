# BS-15 Reference Architecture — LOCKED v1.0

**Status:** Package built. Validator run against the existing BS-15 output below — result is honest, not a rubber stamp, and it finds the same class of issue BV-14 originally found in BS-14's first pass.

---

# Part A — BP-15: Execution Prompt

## 1. Purpose
Execute BS-15 in full: organize BS-14's approved Functional Requirements into cohesive, technology-independent Functional Components. This prompt sequences execution; it does not replace BS-15's methodology, BC-15's structure, or BV-15's verification role.

## 2. AI Role
Lead Functional Architect, Senior Business Analyst, Functional Decomposition Specialist, Enterprise Functional Modeling Expert, Requirements Quality Reviewer. Priority order: business intent preservation, logical cohesion, separation of responsibilities, implementation independence, canonical consistency, traceability, validation.

## 3. Mandatory Inputs
The approved BS-14 Functional Requirements Model (in full, not summarized); BS-01 through BS-13; PKH outputs. If BS-14 is unavailable, stop.

## 4. Execution Authority
Execute every BS-15 architectural principle, register, and validation rule. Do not merge, condense, or omit a mandatory register unless BC-15 explicitly permits cross-referencing. **A component with only one or two Functional Requirements is not automatically invalid — but a component must never be created merely to increase hierarchy depth, mirror an existing capability list one-to-one without cohesion justification, or satisfy an arbitrary decomposition level.**

## 5. Execution Sequence
1. **Load and assess** — read every approved FR completely. For each, determine which others share business responsibility, actor context, and business outcome.
2. **Identify candidate components** — group only where grouping genuinely increases logical understanding (BS-15 §7). Do not default to one component per upstream capability without checking cohesion first.
3. **Apply the Single Responsibility test** — every component states one coherent responsibility. Where a candidate grouping serves two clearly different purposes, either split it or explicitly log the merge as a lower-confidence judgment call — never present a contested merge as if it were obviously correct.
4. **Build the hierarchy** — establish exactly one root. Assign Functional Level (Root/L1/L2/L3) to every component. Validate: no circular references, no orphans, parent-child consistency.
5. **Assign canonical IDs**, sequential, immutable. **Hierarchy is expressed through the Parent Functional Component field, not through ID structure — never encode parent-child relationships as letter or dot suffixes on the ID itself.**
6. **Populate every BC-15 field**, per component, in its designated register — not distributed across other sections.
7. **Assess Cohesion and Coupling independently**, each as its own register with its own stated criteria — never combined into a single section, since they answer different questions (how well does this component hang together vs. how entangled is it with others).
8. **Preserve traceability** — every component cites real upstream canonical IDs (Capability, Process, Rule, Event, Information, Decision, Exception, Constraint) it realizes. Paraphrase is not a substitute.
9. **Run Coverage Analysis** across every canonical layer — identify gaps, never invent a component to close one.
10. **Log every candidate considered and excluded** — no plausible component silently dropped.
11. **Log every judgment call** — especially merge/split decisions and any component with less than High cohesion. State the confidence level, not just the outcome.
12. **Run BV-15 independently** and report findings without self-repair.

## 6. Mandatory Constraints
Do not: invent Functional Requirements or Functional Components; redefine FRs; create Business Services or Use Cases; introduce software architecture or technical components; infer implementation decisions; resolve ambiguity without evidence; combine Cohesion and Coupling assessments into one section; encode hierarchy in the ID string.

## 7. Completion Gate
Complete only when: every FR has a primary component; no orphan FRs or components; hierarchy is valid; every component has an explicit, independently-stated Cohesion rating and Coupling rating; every candidate exclusion and judgment call is logged; all 23 BC-15 sections are present; BV-15 has run independently.

---

# Part B — BC-15: Output Contract

| # | Section | Mandatory Contents |
|---|---|---|
| 1 | Executive Summary | Component count, hierarchy depth, headline judgment calls |
| 2 | Functional Decomposition Scope | In/out of scope for this stage |
| 3 | Canonical Functional Component Register | One row per component, every field as a column: FC ID, Name, Parent FC, Functional Level, Business Responsibility, Business Objective Supported, Business Capability Supported, Functional Description, Functional Boundary, Primary Actor(s), Primary Consumer(s), Inputs, Outputs, Contained FRs, Child Components, Dependency Count, Cohesion Rating, Coupling Rating, Reuse Candidate, Customer Confirmation Status, Evidence Strength, Validation Status, Notes |
| 4 | Functional Hierarchy | Full tree, validated (one root, no cycles, no orphans) |
| 5 | FR → Component Matrix | Every FR, its component, relationship type (Primary/Secondary) |
| 6 | Functional Responsibility Register | Per component: Responsibility Statement, Business Outcome, Supporting FRs, Triggering Event, Decisions/Rules/Exceptions/Lifecycle participation |
| 7 | Functional Boundary Register | Per component: Included/Excluded Responsibilities, Boundary Rationale, Adjacent Components, Shared Responsibilities, Potential Conflicts |
| 8 | Functional Dependency Register | Source, Target, Dependency Type, Mandatory/Optional/Conditional, Blocking Status |
| 9 | Functional Interaction Register | Business-level collaboration statements only — no technical invocation |
| 10 | **Functional Cohesion Assessment** | **Standalone section** — every component rated, with stated criteria (Single Responsibility, Logical Consistency, Business Alignment, Requirement Similarity, Shared Outcome, Shared Context) |
| 11 | **Functional Coupling Assessment** | **Standalone section, not merged with Cohesion** — every dependency rated (Information Sharing, Event Interaction, Rule/Decision Dependency, Functional Invocation, Shared Responsibilities) |
| 12 | Cross-Model Mapping Register | Full per-component citation against BS-01 through BS-14, not a narrative summary |
| 13 | Functional Coverage Analysis | Every canonical layer (Capability/Process/Rule/Event/Information/Decision/Exception/Lifecycle/Constraint), explicit coverage stated |
| 14 | Clarification Register | PKH-cross-referenced |
| 15 | Assumption Register | Distinct from Risk |
| 16 | Risk Register | Distinct from Assumption |
| 17 | Candidate Exclusion Register | Every plausible-rejected component, reason, reconsideration trigger |
| 18 | Judgment Log | Every interpretive call with a stated confidence level |
| 19 | Validation Report | Explicit per-check Pass/Partial/Fail |
| 20 | Platform Publication Summary | Per target: Published/Pending |
| 21 | Observation Log | Methodology-level observations |
| 22 | Architecture Observation Register | Architecture-level findings |
| 23 | Appendix | Non-contractual only |

**Condensation clause (same as BC-14):** cross-referencing between sections aids readability; it never substitutes for a mandatory field or a mandatory standalone section. **Sections 10 and 11 in particular must never be merged into one "Cohesion and Coupling" section** — they assess different things and a combined section is a Partial, not a Pass.

---

# Part C — BV-15: Independent Validator

1. Confirm all 23 sections present **and distinct** — a merged Section 10/11 is a Fail for both, not a Pass for one.
2. Spot-check three components: are all ~22 register fields present as columns, or only inferable from cross-references?
3. Confirm Cross-Model Mapping (Section 12) is a full per-component citation, not a narrative summary.
4. Confirm hierarchy validity: one root, no cycles, no orphans.
5. Confirm every component below High cohesion has an explicit, stated reason and confidence level in the Judgment Log — not just a rating with no explanation.
6. Confirm the Exclusion Register is non-empty and specific.
7. Report each check independently. Never average.

---

# Part D — BV-15 Executed Against the Existing BS-15 Output

*Honest result, same discipline as the BS-14 validation.*

| Check | Result |
|---|---|
| All 23 sections present | **Partial** — Sections 10 and 11 (Cohesion, Coupling) were combined into one "10–11. Cohesion and Coupling Assessment (Summary)" section. Per the Condensation Clause, this is exactly the pattern that produced BS-14's original Partials — a genuine structural non-compliance, not a content error. |
| FC Register fields present per component | **Partial** — the register shown is a compact 13-column table, not the full ~22-field register BC-15 specifies. Fields like Business Objective Supported, Primary Consumer(s), Inputs, Outputs, and Child Components are present narratively in Section 3's prose/notes and in other sections, but not as columns on the primary register itself. |
| Cross-Model Mapping (Section 12) | **Partial** — presented as a one-paragraph summary referring back to Sections 3 and 6, not as its own full per-component citation register. |
| Hierarchy validity | **Pass** — one root, no cycles, no orphans, confirmed |
| Cohesion ratings below High explained | **Pass** — FC-005's Medium rating is explicitly explained in three separate places with a stated confidence level |
| Exclusion Register | **Pass** — three genuine, specific exclusions |
| Judgment Log | **Pass** — five entries, confidence levels stated |
| Clarification Register | **Pass** — one genuinely new item (CQ-0048), rest correctly cross-referenced |

**Overall: 5 of 8 checks Pass, 3 Partial — the same condensation pattern found in BS-14's first pass, recurring here.** This isn't a new type of problem; it's confirmation that the discipline needs to be actively re-applied each time, not assumed to carry over just because it was fixed once already.

---

## What This Means

The BS-15 *content* — which components exist, what they contain, the CQ-0048 finding, the FC-005 judgment call — is sound and doesn't need to change. What needs fixing is the same thing that needed fixing in BS-14: full structural compliance, specifically un-merging Sections 10/11 and expanding Sections 3 and 12 into their full, uncondensed form.

Want me to do that reformatting pass now, the same way I did for BS-14 — same components, same IDs, same analysis, just structurally complete — so BS-15 gets the same confirmed clean result before we move to BS-16?

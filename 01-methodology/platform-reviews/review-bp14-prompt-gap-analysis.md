# BP-14-Prompt.md vs. the Actual BS-14 Specification — Gap Analysis

**Verdict up front: this prompt is not a faithful operationalization of BS-14. It's a generic, lightweight BA-prompt template that references BS-14 by name without carrying most of its actual rigor forward.** The self-description in the prompt is honest about this ("intentionally lightweight... MVP... to prove the pipeline") — the issue isn't dishonesty, it's that treating this as usable BS-14 execution would produce a materially weaker artifact than what BS-15 onward needs to consume.

---

## The One Thing to Realize Before Anything Else

**BS-14 has already been executed — properly, in full, in this conversation — producing 22 real functional requirements with complete registers.** Running BP-14-Prompt against it now doesn't prove the pipeline works; it produces a second, thinner BS-14 output that risks being mistaken for or preferred over the one that already exists. If anything downstream ends up built on BP-14-Prompt's version instead, that's a regression, not progress. The actual open question isn't "does this prompt work for BS-14" — it's "is this prompt's *style* good enough to use as the template for BS-15 through BS-21," which haven't been run yet. On that question, the answer below still applies.

---

## Golden Rules: 20 in BS-14, roughly half survive in BP-14-Prompt

| BS-14 Golden Rule | Present in BP-14-Prompt? |
|---|---|
| 1. Never invent functional requirements | Present, reworded |
| 2. Derive from governed business knowledge | Present, implicitly |
| 3–12. Reuse canonical terminology/capabilities/processes/rules/events/information/decisions/**exceptions**/**lifecycle states**/**constraints** from BS-04 through BS-13, individually | **Collapsed into one vague phrase** — "upstream business artifacts (objectives, scope, actors, processes, rules, events, information, decisions, exceptions, constraints)" as a generic input list, with no rule forcing specific-ID citation or non-redefinition per source |
| 13. Preserve scope baseline from BS-02 | **Absent** — BS-02/scope not mentioned anywhere |
| 14. Atomicity (one primary obligation per requirement) | Reduced to the single word "atomic" — **BS-14's actual Section 8 gives six specific split criteria, three specific non-split criteria, and requires documenting every judgment call. None of that operational guidance survived.** |
| 15. Implementation independence | Present |
| 16. Testable "where business detail is sufficient" | Reduced to "be testable" — **the qualifier is gone**, meaning no room for a requirement to be legitimately registered with Testable: Partial when a threshold is still undefined, which is how roughly a third of the real BS-14 output is actually classified |
| 17. Unknown detail → clarification, not invention | Present |
| 18. MoSCoW is proposed, never confirmed without customer sign-off | **Absent — no MoSCoW register or concept exists anywhere in this prompt** |
| 19. Downstream shall not redefine upstream canonical assets | Weakly implied |
| 20. Recommendations only in Appendix | **Absent — no Appendix concept at all** |

---

## Deliverables: 21 lettered registers in BS-14, 10 generic sections in BP-14-Prompt

| Missing entirely from BP-14-Prompt | Why it matters |
|---|---|
| **MoSCoW Register** | No prioritization output at all — BS-15 onward has nothing to consume for delivery sequencing |
| **6 of 7 Cross-Model Matrices** (Capability, Process, Actor, Event, Information, Rule&Decision, Exception&Lifecycle) — collapsed into one generic "Traceability Matrix" | Loses the field-level discipline that forces every requirement to be checked against every upstream artifact type individually, not just "at least one" |
| **Risk Register** (separate from Assumptions) | Real BS-14 output found 2 requirement-specific risks distinct from assumptions; this prompt has no place for that distinction |
| **Quality Register** (10-dimension: Necessary/Atomic/Unambiguous/Consistent/Feasible/Testable/Traceable/Implementation-Independent/Prioritized/Evidence-Supported, each Pass/Partial/Pending/Failed/NA) | No mechanism to formally flag which requirements are weak on which specific dimension |
| **Coverage Analysis** (Scope/Capability/Process/Actor/Rule/Event/Information/Decision/Exception/Lifecycle/Constraint) | No check that every capability actually got assessed for functional realization |
| **Candidate Exclusion Register** | This is the register that proves "never invent" was actually followed — every real BS-xx execution so far has used it to show specific plausible requirements that were considered and rejected. Its absence removes the one structural mechanism that demonstrates restraint rather than just claiming it. |
| **Judgment Log** | Section 8's own atomicity rule requires documenting every split/merge decision — there's no section in this prompt's output for that documentation to go |
| **Formal Validation Report** | Reduced to a generic "Execution Summary" — no explicit Pass/Partial/Pending/Failed accounting against the methodology's own rules |
| **Business Specification Updates** section | No accounting of which parts of the master spec this stage is even allowed to touch |

---

## Evidence and Status Models: Both Substantially Collapsed

**BS-14 requires** (via PF-02's evidence architecture): Root Evidence Reference, Evidence Origin (Direct/Derived/Inferred/Customer Confirmed), Evidence Strength (High/Medium/Low), Independent Corroboration Count, and explicitly: **"Repeated references to the same root evidence SHALL NOT increase evidence strength."**

**BP-14-Prompt gives:** "record originating evidence" — one bullet, no dimensions, and critically, **no version of the non-increasing-confidence rule.** This is the exact rule that stops a fact cited three times across three documents from looking like three independent confirmations — one of the more important governance mechanisms in the whole platform, and it's gone.

**BS-14 requires** six independent status dimensions (Existence, Definition Completeness, Validation, Customer Confirmation, Registry Lifecycle, Consumption Classification), explicitly non-implying. **BP-14-Prompt has none of this** — just "record validation status" as one bullet under a conditional "if supported" publications section.

---

## Requirement Register Fields: ~30 in BS-14, undefined in BP-14-Prompt

The real BS-14 Functional Requirement Register (Deliverable A) specifies close to thirty fields per requirement — Scope Item ID, Capability ID(s), Process ID(s), Actor/Role ID(s), Trigger Event ID(s), Information Input/Output ID(s), Governing Rule ID(s), Decision ID(s), Exception ID(s), Lifecycle State ID(s), Constraint ID(s), upstream/downstream dependencies, MoSCoW priority and basis, full evidence lineage, all six status dimensions, PKH/PKR references, and notes.

BP-14-Prompt's equivalent is a single generic section called "Requirement Metadata" with no field list at all. If executed literally, there is no guarantee an output would ever capture which Exception ID, Lifecycle State ID, or Constraint ID applies to a given requirement — those categories aren't even named as things to check.

---

## What BP-14-Prompt Gets Right

To be fair to it: the core spirit survives. "Never invent, evidence over inference, record clarifications instead of guessing, stay implementation-independent" — all present, all correctly stated. If the goal were a two-paragraph reminder of BS-14's philosophy, this would do the job. It just isn't an execution engine capable of producing what BS-15 needs to consume.

---

## What This Means Practically

1. **Don't re-run BS-14 through this prompt.** The real output already exists and is more rigorous than anything this prompt would produce.
2. **If ChatGPT intends to write BP-15 through BP-21 in this same lightweight style, stop and flag it now** — the gaps above (especially the missing MoSCoW register, Candidate Exclusion Register, and the evidence non-increase rule) will compound at every subsequent stage, since BS-15 through BS-21 each explicitly depend on the *previous* stage's full field set, not just its headline output.
3. **A reasonable middle path, if "lightweight" is a genuine goal for speed:** keep the shorter prose style, but restore the non-negotiable structural pieces — the field-level traceability list, the Candidate Exclusion Register, the Judgment Log, and the "repeated evidence doesn't increase confidence" rule. Those four are what actually keep the pipeline governable; everything else in BS-14's 764 lines is elaboration on top of them.

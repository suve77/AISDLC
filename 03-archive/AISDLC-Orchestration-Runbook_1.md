# AISDLC Orchestration Runbook — Sequencing BS-01 Through BS-21

**The honest split up front:** orchestrating the *content* sequence (BS-01 through BS-21 producing real output in order) is proven — we just did it, twenty-one times, with validation at each step. Orchestrating the *platform integration* layer (PCM/PKR/PKV/PTM/POM actually intercepting and gating each stage) is not yet real, because five of those six components have never been specified as documents, let alone built as running systems. This runbook gives you the first as an actual, repeatable playbook, and is explicit about exactly where the second stops being real and starts being a target architecture.

---

## Part A — The Content Execution Loop (Proven, Repeatable Now)

This is the actual sequence that was followed for every stage from BS-14 onward, and it generalizes cleanly to any future run of this methodology, including BS-01–13.

### The Loop, Per Stage

```
1. LOAD
   Read every prerequisite stage's approved output in full — never a summary.
   Confirm the specific "Mandatory Inputs" list for this stage (each BS-xx
   specification states its own).

2. EXECUTE
   Run BP-N (the execution prompt) against real evidence.
   Apply every Golden Rule literally — never invent, never infer beyond
   evidence, always cross-reference existing PKH items before minting new ones.

3. POPULATE
   Fill every BC-N (output contract) section and field, in its own
   designated place — not condensed into a cross-reference elsewhere.

4. VALIDATE — INDEPENDENTLY
   Run BV-N against the output just produced.
   This should ideally be a SEPARATE pass, not the same execution grading
   its own homework — that's the one discipline this whole engagement never
   fully achieved (see Part C).

5. GATE CHECK
   Pass  → proceed to stage N+1.
   Partial/Fail → reformat the specific non-compliant sections (not a full
   re-derivation) and re-run BV-N until it passes.

6. PUBLISH
   To PKH: real, always — clarifications and assumptions get logged and
   cross-referenced here regardless of platform maturity.
   To PCM/PKR/PKV/PTM/POM: mark explicitly Pending until Part B is resolved.
   Never simulate what these would say.

7. ADVANCE
   Only move to stage N+1 once step 5 returns Pass.
```

### The Actual Sequence, With Gates

```
BS-01 → BS-02 → BS-03 → BS-04 → BS-05 → BS-06 → BS-07
  → BS-08 → BS-09 → BS-10 → BS-11 → BS-12 → BS-13
                    │
                    ▼
              [ PKH-01 : consolidate all BS-01–13 open items ]
                    │
                    ▼
        [ GATE : customer engagement / workshop — PKH-02
          confirms whether responses exist before proceeding ]
                    │
                    ▼
  BS-14 → BS-15 → BS-16 → BS-17 → BS-18 → BS-19 → BS-20 → BS-21
                                                       │
                                                       ▼
                                          [ Architecture Freeze
                                            Decision — governing
                                            authority ratifies or
                                            overrides BS-20's
                                            recommendation ]
```

**Two hard gates in this sequence, not just a straight line:** after BS-13 (customer engagement checkpoint) and after BS-20 (freeze decision checkpoint). Both are points where the methodology explicitly stops and waits for a human, not another prompt.

---

## Part B — Platform Integration: What's Real, What Isn't

| Component | Status | What "Orchestrating" It Actually Means Right Now |
|---|---|---|
| PCM (PF-02) | Specified, five review passes complete, **never patched** | Its role in the loop above is entirely conceptual — there's no running registry to actually register an ID against. "Publish to PCM" currently means "note the ID in this document," nothing more. |
| PKH | Specified and executed twice (PKH-01, PKH-02) | **The one platform component that's genuinely real.** Its loop (consolidate → dedupe → publish questionnaire → await response → reconcile) is proven and should be run for real, not simulated, whenever this pipeline runs again. |
| PKR, PKV, PTM, POM | **Never specified as documents** | Referenced by every BS-14 through BS-21 stage as mandatory inputs and publication targets. Every single one of those references currently resolves to "Pending." This is not an orchestration problem to solve — it's a specification gap to close first (see the V1 Closure Report, Section 3). |

**The honest implication:** you cannot yet orchestrate integration with a platform layer that's four-fifths unspecified. What you *can* do — and what actually matters right now — is orchestrate the content loop in Part A faithfully, while treating every platform-publication step as an explicit placeholder rather than pretending it's wired up.

---

## Part C — What a Real Orchestrator Would Need to Add, Once Part B Closes

For when PF-03 through PF-06 (or whatever they turn out to be) actually exist as specifications:

1. **A genuinely independent validation pass.** Every BV-N in this engagement was run by the same process that generated the content it was checking. A real orchestration would route validation through a separate execution — a different session, a different model call, or at minimum a deliberately adversarial prompt — so "the validator passed it" carries more weight than "I checked my own work and it seemed fine."
2. **A real PKH loop, not a one-time snapshot.** PKH-01/02 were run once each in this engagement. A live orchestration would re-run PKH's consolidation every time a new stage surfaces a clarification, not just at the two points we happened to invoke it.
3. **Cascading re-validation on upstream change.** If a Customer Decision (DR-0001, for instance) gets answered after BS-21 has already run, every downstream artifact that assumed the opposite answer needs to be flagged for re-validation, not silently left stale. Nothing in the current methodology automates this — it would need to be Part B's job once it exists.
4. **A single canonical CKB/clarification numbering authority.** Every stage cross-referenced PKH IDs manually and correctly, but there's still no enforced, automatic mechanism preventing a future execution from minting a duplicate ID for an already-tracked question — that enforcement currently lives entirely in careful prompt discipline, not in any actual system.

None of these four are required to use what you have today. They're the difference between "a proven, disciplined manual pipeline" (what you have) and "an automated, self-healing orchestration platform" (what PF-02's own vision describes). Closing the gap between those two is a real project in its own right, separate from finishing this methodology's content.

---

## Summary: What To Actually Do Next

- **Run the loop in Part A** for any future stage or re-run — it's real, it's proven, use it as-is.
- **Treat Part B's platform columns as honestly Pending** until PF-03–06 are resolved (per the Closure Report) — don't let orchestration ambition outrun what's actually specified.
- **Part C is your roadmap for later**, not a blocker for using this methodology now. A human running this loop manually, stage by stage, with real judgment at each gate, is a completely legitimate way to operate this pipeline indefinitely — automating it is a separate, additional project, not a prerequisite.

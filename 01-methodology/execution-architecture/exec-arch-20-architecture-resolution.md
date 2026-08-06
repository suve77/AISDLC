# BS-20 Reference Architecture — LOCKED v1.0

---

# Part A — BP-20: Execution Prompt

## 1. Purpose
Execute BS-20 in full: consolidate every unresolved assumption, risk, dependency, clarification, customer decision, validation finding, and reconciliation candidate from BS-01 through BS-19 into one governed Architecture Resolution Register, and produce a formal, evidence-based Architecture Freeze recommendation.

## 2. AI Role
Enterprise Business Architect, Functional Governance Lead, Architecture Review Board Facilitator, Risk Analyst, Requirements Governance Specialist.

## 3. Mandatory Inputs
The full, approved BS-01 through BS-19 outputs and PKH-01/PKH-02, in full.

## 4. Execution Authority
**This stage consolidates and deduplicates — it does not resolve anything.** Where the same underlying issue was raised at multiple stages with escalating severity (the way FC-005 was raised at BS-05, BS-14 through BS-19), consolidate into one Architecture Resolution Item carrying its full escalation history, rather than listing each mention as a separate item. **The AI may recommend a freeze status and may propose resolution options. The AI shall not make a customer decision or unilaterally resolve an open item.**

## 5. Execution Sequence
1. **Enumerate every open item** across PKH-01/02 and BS-14 through BS-19's own Clarification/Assumption/Risk/Judgment registers.
2. **Deduplicate deliberately** — the same discipline PKH-01 applied to BS-01–13's raw mentions, now applied to BS-14–19's. State explicitly which raw mentions collapsed into which consolidated item.
3. **Classify every item** into one of the eight Resolution Categories (Assumption, Risk, Dependency, Clarification, Customer Decision, Validation Finding, Reconciliation Candidate, Governance Issue).
4. **Assign Business Impact and Architectural Impact independently** — a high-business-impact item can have low architectural impact and vice versa; don't conflate them.
5. **Set every item's Resolution Lifecycle stage honestly.** Given zero customer responses exist anywhere in this engagement, no item may be marked past "Registered" — do not invent an "Assigned" owner or "Under Review" status that hasn't actually happened.
6. **Build the Architecture Freeze Decision Register last**, only after every other register is complete, and let the evidence — not a desire for a tidy conclusion — determine the recommendation.
7. **Log every governance judgment**, especially any deduplication call that could be contested.
8. **Run BV-20 independently.**

## 6. Mandatory Constraints
Do not invent resolutions. Do not mark anything Resolved, Validated, or Closed without actual evidence that a customer or governing authority acted on it. Do not make a customer decision on the customer's behalf, even when proposing options. Do not modify any BS-14 through BS-19 artifact directly — route corrections through this register only.

## 7. Completion Gate
Complete only when every open item across the entire engagement is classified, owned (or explicitly marked unowned), and lifecycle-staged; the Architecture Freeze recommendation is produced with full reasoning; and the recommendation is explicitly framed as advisory to the governing authority, not final.

---

# Part B — BC-20: Output Contract

## The 27 Mandatory Sections (per BS-20 §42)
Executive Summary · Scope · Architecture Resolution Register · Assumption Register · Risk Register · Dependency Register · Clarification Register · Customer Decision Register · Validation Findings Register · Reconciliation Register · Resolution Ownership Register · Resolution Lifecycle Register · Resolution Traceability Register · Resolution Dependency Register · Resolution Readiness Register · Resolution Quality Register · Architecture Readiness Assessment · **Architecture Freeze Decision Register** · Clarification Consolidation Register · Assumption Validation Register · Resolution Risk Assessment · Candidate Resolution Register · Governance Judgment Log · Validation Report · Platform Publication Summary · Observation Log · Architecture Observation Register · Appendix.

---

# Part C — BV-20: Independent Validator

1. Confirm all 27 sections present.
2. **Confirm every item's lifecycle stage is actually justified by evidence of real governance action** — not a single item should show "Resolved" or "Closed" given zero customer engagement has occurred.
3. Confirm the deduplication is genuine — spot-check that a consolidated item (e.g., the FC-005 thread) actually traces back to its named raw sources.
4. Confirm the Architecture Freeze recommendation cites specific Critical items as its basis, not a vague overall impression.
5. Confirm no customer decision was made by the AI rather than merely framed for one.
6. Report each check independently.

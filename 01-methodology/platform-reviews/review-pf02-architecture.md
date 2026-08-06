# Enterprise Architecture Review — PF-02 V2 (Canonical Model Registry)
## Reviewer role: Enterprise Architecture Reviewer / Methodology Reviewer / Knowledge Management Architect
## Scope: Parts 1–5, full specification

---

## Major Architectural Strengths

**The Evidence Architecture (Part 3, §16) is the best-engineered section in the document, and it directly fixes a real, previously-observed failure.** Root Evidence → Derived Evidence → Independent Corroboration, with the explicit rule that repeated citation of the same fact never increases confidence, is exactly the discipline needed to stop a chain like "BR-007 → DEC-006 → EXC-002" from looking like three independent confirmations when it's one unresolved fact cited three times. This isn't a theoretical concern — it's the literal shape of a chain that emerged when this methodology was run end-to-end. The spec now canonizes the fix.

**Splitting lifecycle into five independent status dimensions (§17) is a mature, correct move.** Existence / Definition Completeness / Validation / Customer Confirmation / Registry Lifecycle Status not implying one another is the right answer to the classic single-overloaded-status anti-pattern. The explicit worked example in §17.6 (a rule that's Existence-Confirmed, Definition-Partial, Validation-Validated, Customer-Pending, Lifecycle-Active, all simultaneously) is exactly the right way to demonstrate the model isn't just decorative.

**Cross-Type Representation (§11.1, §26.4) is a genuinely elegant resolution to a real problem.** Two canonical models independently describing the same underlying concept from different semantic layers (an Entity and the Information that describes it) is not hypothetical — it is precisely the situation that arises when a Business Entity Register and a Business Information Register are built by different stages without cross-referencing each other. Recording the relationship instead of forcing a merge is the correct architectural instinct.

**The five-way Consumption Classification (§21.1: Direct / With Assumptions / Scenario Only / Blocked / Retired) is more useful than a binary confirmed/unconfirmed split.** It gives Milestone 3 a real decision tree instead of a single gate, and it's more actionable than an ad hoc "Validated vs. Pending" scheme improvised without this framework.

**Principle 9 (Separation of Analysis and Governance) is consistently honored almost everywhere.** PCM's Registration, Discovery, Relationship, and Duplicate Detection services all stay on the metadata side of the line without drifting into making business judgments — with one notable exception flagged below.

**Relationships as first-class governed objects (§24.4), with their own ID, evidence reference, and status, rather than being buried as tables inside each BS document, is the right call** — it's what makes the Relationship Service (§28.3) and impact queries (§29) possible at all.

---

## Architectural Weaknesses

**Two status/progression models exist and are never reconciled.** Part 3 §17.5 defines "Registry Lifecycle Status" with seven values (Draft / Active / Frozen / Change Proposed / Superseded / Deprecated / Archived). Part 5 §35.2 defines "Publication States" with five values (Working / Validated / Published / Frozen / Superseded). They share two labels and otherwise diverge completely, and Part 5 introduces its model without so much as referencing Part 3's five-dimension framework. This is the exact overloaded-status risk Part 3 opens by explicitly warning against — reintroduced one part later, by a different section, seemingly without checking back.

**Governance Architecture, as delivered, has no humans in it.** Part 5's Responsibility Matrix (§33.2) assigns responsibilities to PCM, PKH, PKR, PKV, PTM, POM — all AI-driven Platform Components. Nowhere in the finished five parts is there a named role, board, or individual with actual approval authority. "Who can move an asset to Frozen?" and "who approves an addendum?" are never answered by anything other than another automated component.

**The Semantic Relationship taxonomy (Part 2 §11.1, 8 categories) and the Duplicate Disposition taxonomy (Part 4 §26.3, 7 categories) overlap substantially without a stated mapping.** "Same Concept" (Part 2) doesn't appear in Part 4's disposition list; "Related but Distinct" (Part 4) isn't quite "Related Concept" (Part 2); "Parent-Child" and "Derived Concept" exist in Part 2 but have no corresponding disposition option in Part 4 at all. Is a disposition a renamed subset of a semantic relationship type, or an independent classification that happens to share vocabulary? The document doesn't say.

**The identifier-opacity principle is already contradicted by the system's own practice.** §10.4 states identifiers are opaque and "consumers SHALL NOT derive business semantics from numbering." But when a capability was decomposed into sub-capabilities in actual use, the result was CAP-008a / CAP-008b / CAP-008c — a letter suffix that *is* semantic (it encodes "child of CAP-008"). Either hierarchical suffixes are a sanctioned exception to opacity, or hierarchy should be expressed only through Parent-Child relationships between fully independent IDs. Neither is stated, and the gap isn't hypothetical — it already happened.

**No cascading impact / change-propagation rule exists anywhere, despite three separate sections gesturing at "impact."** Version Architecture (§19) never states what happens to a dependent asset when the asset it depends on takes a Major version bump. Consumption Architecture (§21) never states what happens to a downstream consumer's classification when an upstream asset it relied on gets reclassified from Direct to Blocked. The Dependency Service (§28.4) is explicitly described as returning "impact paths" — but nothing defines what triggers an impact recalculation or what the automatic (or semi-automatic) consequence of a change actually is. Three different sections assume "impact" is handled; none of them own it.

---

## Missing Platform Capabilities

**A human governance layer.** No Registry Steward, Governance Board, or named approval authority exists anywhere in the finished spec, despite this being exactly what Part 5's title promises.

**A Registry Operating Model.** The literal day-to-day sequence — asset registered → PCM validation → duplicate detection → PKH cross-check → approval → publication — never appears as a defined workflow in the finished five parts, only as a diagram fragment in an earlier planning outline that didn't make it into the final document.

**A Registry Health Model and Metrics.** No coverage/completeness/evidence-health/relationship-health/duplicate-health metrics exist anywhere, despite the same earlier outline explicitly flagging these as important. There is no way, as currently specified, to answer "is this registry in good shape" except by manual inspection.

**A Registry Compliance / audit mechanism.** Nothing in the finished spec defines how a BS-xx prompt gets checked for conformance to PF-02 itself (missing metadata, missing evidence, missing owner, invalid status) — again, present in the earlier outline, absent from the finished version.

**Worked templates and examples.** The finished spec has no appendix at all. An earlier planning pass explicitly called this "the biggest appendix... invaluable when writing or validating future BS prompts." It isn't here.

**A namespacing model for multi-project reuse.** §37 and §40 both explicitly anticipate "Cross-project canonical reuse" and "Enterprise canonical libraries" as future capabilities, but §10.2 scopes identifier uniqueness "within the Business Specification" — i.e., per project. Two projects can each mint a BR-001 today with no collision detection between them. The future ambition and the current identity rule are structurally incompatible, and nothing acknowledges it.

**A genuine ownership-conflict resolution process, distinct from duplicate detection.** Duplicate detection handles "these two things look similar." Nothing handles "two BS specifications each claim to be the authoritative owner of the same canonical meaning" — a different and more serious problem than semantic overlap.

**A stated minimum bar for "independent."** §16.5 lists examples of independent corroboration (second workshop, independent stakeholder, additional documentation) but never defines what makes corroboration independent as opposed to a restatement of the same underlying fact through a different channel.

---

## Design Smells

**"Relationship Count" as mandatory identity metadata (§9.5).** This is a derived, denormalizable value being specified as a stored, mandatory field on every asset — exactly the kind of counter that goes stale the moment a relationship is added or removed anywhere else in the system. A Relationship Service that can answer "how many relationships does this asset have" on demand makes this field redundant and risky to maintain.

**Nine independently-tracked dimensions per asset (four Evidence Dimensions in §16.6, plus five Status Dimensions in §17), on top of seven metadata groups in §9.** This is a lot of combinatorial richness to maintain accurately for every one of what could be hundreds of assets, especially when — as a concrete data point — a real engagement run against this exact methodology collapsed evidence assessment down to a single High/Medium/Low judgment per asset because that's what the underlying source material could actually support. A theoretical model this much richer than the evidence density it will typically be fed is a smell, not a strength.

**Two semantic categories that sound similar and mean opposite things, with no worked example to tell them apart.** "Semantic Alias" (different words, same meaning) and "Terminology Overlap" (similar words, different meaning) get one line of definition each. Every other non-trivial concept in this document (Cross-Type Representation, the evidence chain, the status independence example) gets a worked example. These two — arguably the pair most likely to be confused in practice — don't.

**Registration is the least-specified service in a document otherwise obsessed with precision.** §28.1 gives the Registration Service one sentence ("Registers new canonical assets") while Relationship, Dependency, and Duplicate Detection services each get real definition elsewhere in the document. Registration is the front door to the entire registry; it should not be the thinnest-specified service in it.

---

## Governance Risks

**This is currently a fully closed-loop AI governance system with no mandatory human checkpoint.** Every approval reference in the document points to another Platform Component (PKH, PKR, PKV, PTM, POM) — never to a person or named role. Nothing in the spec, as written, requires a human to sign off before an asset reaches Frozen, before a Consumption Package is published, or before Milestone 3 begins consuming it. Given that the operating assumption elsewhere in this methodology has been that a human is always the one deciding whether to proceed past an unresolved gap, this document doesn't actually encode that assumption anywhere.

**Undefined "independence" creates a real evidence-inflation risk.** Because independent corroboration is the *only* way evidence strength increases (§16.5), and because "independent" is never precisely bounded, there's a real risk of technically-compliant-but-substantively-weak corroboration — the same contact confirming the same fact through two different channels — being treated as a genuine confidence increase when it isn't.

**No separation-of-duties rule.** Nothing prevents the same actor (human or automated execution) that registered an asset from also being the one who approves its transition to Frozen or Published. For a governance-focused specification, this is a notable omission.

---

## Scalability Risks

**Identity and future ambition are in direct tension.** §10.2's per-project uniqueness scope cannot support §37/§40's stated cross-project reuse ambition without a namespacing scheme that doesn't exist. This isn't a distant concern — it's a structural incompatibility between two sections of the same document.

**No non-functional targets exist anywhere.** Despite Principle 10's technology-independence stance, there isn't a single stated expectation for asset volume, query latency, or concurrent registration handling. It's currently impossible to assess whether this architecture holds at ten times its current scale, let alone at enterprise scale across many engagements.

**The missing cascading-impact rule (flagged above as a weakness) becomes a correctness risk, not just an inconvenience, at scale.** Manually re-checking every downstream dependency after every upstream change is tractable at ~130 assets. It stops being tractable well before "enterprise canonical library" scale is reached, and nothing in the current design anticipates that.

---

## Future Evolution Suggestions

1. **Reconcile Registry Lifecycle Status and Publication States** into a single explicit mapping table — the document already knows how to do this (§18's Evidence-to-Status mapping table is the template), it just wasn't applied to itself.
2. **Restore, or explicitly and deliberately descope with a stated reason,** the Registry Operating Model, Health Model, Metrics, Compliance, and Appendix content that an earlier planning pass called for and the finished document dropped.
3. **Add a human governance role** — even a lightweight one (a single named "Registry Steward" role with Freeze/Publish authority) closes the most consequential gap in the document.
4. **Add a namespacing scheme to the Identity Architecture now,** ahead of cross-project reuse becoming an active requirement, rather than retrofitting identifiers after multiple engagements already exist under the current per-project scheme.
5. **Give Version, Dependency, and Consumption Architectures one shared, explicit change-propagation rule** rather than three sections that each assume impact analysis is someone else's problem.

---

## Things I Would Change Before Freezing PF-02 V2

1. **Reconcile the two status/publication models** — this is the single highest-priority fix, since it directly undermines Part 3's own stated reason for existing.
2. **Resolve the identifier-opacity contradiction** — explicitly permit semantic sub-ID suffixes as a stated exception, or mandate Parent-Child relationships instead and stop the sub-ID pattern from recurring.
3. **Either restore or formally, visibly descope** the governance-role, operating-model, health-metrics, and appendix sections — right now they're simply absent with no explanation, which reads as an oversight rather than a decision.
4. **Add the missing cascading-impact rule** connecting Version, Dependency, and Consumption Architectures before any component is built that depends on "impact analysis" actually working end-to-end.
5. **Name an accountable approval authority**, even minimally — a specification titled around governance should not be entirely governable by other specifications.
6. **Fix the POM omission** from the Part 5 architecture diagram (§32.2) so the diagram matches the surrounding text.
7. **Reconcile the Semantic Relationship taxonomy against the Duplicate Disposition taxonomy** into one vocabulary, or state explicitly why two are needed.
8. **Define a minimum bar for "independent" corroboration** before the evidence model's central mechanism (the only path to increased confidence) is exercised at scale.

---

*Reviewed against: Part 1 (Vision, Scope, Architecture Principles), Part 2 (Meta-Model, Asset Types, Semantic Layer), Part 3 (Evidence, Status, Version, Consumption), Part 4 (Relationships, Dependencies, Duplicate Detection, Reconciliation), Part 5 (Platform Integration, Conformance, Evolution).*

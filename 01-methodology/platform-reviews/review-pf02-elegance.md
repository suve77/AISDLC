# PF-02 Elegance Review — What Should Not Survive to Freeze
## Reviewed as: Enterprise Architecture Reviewer, optimizing for elegance, not completeness

**Framing, stated up front:** the previous three reviews all asked "what's missing." This one asks the opposite question, and it's a harder discipline to hold — it's tempting to keep praising the good parts. I'm not going to. Some of what I called a strength in the first review gets challenged here on different grounds: not "is it wrong" but "does it earn the weight it adds." A few genuinely do. Several don't.

**The single biggest finding, up front, because it's the sharpest one in this whole pass:** Dependency Architecture (§25, Part 4) should not exist as a separate architecture at all. Section 24.3 already defines "Dependency Relationships" (Depends On / Requires / Enables / Blocks) as one of five categories under the unified Relationship Architecture. Section 25 then builds an entire second, parallel governance system — its own record schema, its own ID scheme, its own service (§28.4) — for what the document already classified, one section earlier, as a type of relationship. There is no stated reason a "Depends On" connection needs different governance machinery than a "Triggers" or "Governs" connection. This is the cleanest, most self-evident redundancy in the document, and it isn't subtle once named: fold Criticality, Blocking Status, and Resolution Status into the existing Relationship Record as optional fields that apply when Relationship Type is a dependency type, delete §25 as an independent architecture, and merge the Dependency Service (§28.4) into the Relationship Service (§28.3).

---

## Every Section That Is Unnecessary

**§1.2 (Vision Statement) and §1.3 (Business Objective), Part 1.** Four consecutive framing subsections (Purpose, Vision, Business Objective, Platform Objective) say one idea — "PCM governs canonical knowledge without replacing the specs that discover it" — four times at increasing rhetorical temperature. §1.2 in particular ("shall become the authoritative knowledge backbone...") is marketing language wearing a SHALL-statement's clothes; it contains no testable content beyond what §1.1 and §1.4 already state plainly. Cut both, keep one merged Purpose/Objective section.

**§6.3 (Canonical Asset Hierarchy tree), Part 2.** A tree diagram (Foundation / Organization / Vocabulary / Architecture) that adds no information beyond what §7's asset type table already conveys more usefully, in a format that's actually queryable. See the duplication finding below — this is the weakest of three restatements of the same fact.

**§12 (Cross-Type Representation Model), Part 2.** Restates, with its own diagram, an entry that already exists in full inside §11.1's semantic relationship taxonomy. There's no content in §12 that isn't already in §11.1's "Cross-Type Representation" bullet, including the identical Entity-described-by-Information example.

**§20 (Change Architecture), Part 3.** Six lines listing "allowed change sources" (customer clarification, PKH, PKR, workshop, verification, addendum). This is a strict subset of what §27 (Reconciliation Architecture) and §33.2 (Responsibility Matrix) each cover more thoroughly. It doesn't add anything neither of the other two already says.

**Redundant "X.1 Purpose" preambles, throughout.** At minimum §6.1, §8.1, §10.1, §16.1, §19.1, §21.1, §24.1, §25.1, §26.1, §27.1, §32.1, §35.1, §36.1 — roughly fifteen instances of a one-sentence subsection that restates the section's own title in prose ("The Evidence Architecture establishes how canonical business knowledge is justified..."). None of these fifteen sentences would be missed if deleted; the section title already carries the information. This is bureaucratic scaffolding, not governance content.

---

## Every Section That Duplicates Another Section

| Duplicated content | Where it appears | Recommendation |
|---|---|---|
| Domain/asset-type ownership structure | §5 (Part 1, prose list), §6.3 (Part 2, tree), §7 (Part 2, table) | Keep §7 only — it's the most information-dense and the only one that's actually usable as a reference. Cut §5 and §6.3. |
| Platform architectural position diagram | §4 (Part 1) and §32.2 (Part 5) | Nearly identical diagrams. This duplication is *why* the POM-inconsistency bug (present in one diagram, absent from the other) exists at all — one canonical diagram, referenced twice, would have made that bug structurally impossible. Keep one. |
| Cross-Type Representation | §11.1 (Part 2) and §12 (Part 2) | Fold §12 into §11.1 entirely. |
| Allowed sources of canonical change | §20 (Part 3), §27 (Part 4), §33.2 (Part 5) | Keep §27 (fullest treatment). Cut §20. Trim §33.2 to cross-reference §27 rather than re-listing. |
| Conformance requirements per component | §36.2 (prose, Part 5) and §39 (checklist, Part 5) | Same requirements, two formats, back to back. Keep §39 (more actionable), cut §36's prose duplicate. |
| Validation/integrity checklists | §15, §23, §30, §31, §38 — five separate closing checklists across four parts, with real content overlap (§15 and §30 both check "no duplicate identifiers" almost verbatim) | Consolidate into one master Validation & Conformance section, organized by category, rather than one checklist bolted onto the end of every part. |
| "How do platform components interact" | §32 (position diagram), §33 (responsibility table), §34 (example interaction sequence) | Not fully redundant — each adds a genuinely different angle (static position, responsibility, sequence-over-time) — but three separate top-level sections for three angles on one question is more than the content needs. Tighten into two sections at most. |

---

## Every Section That Belongs in Another Platform Component

**§27 (Addendum & Reconciliation Architecture) contradicts PF-02's own stated boundary.** Section 33.3 states explicitly: "PCM SHALL NOT... perform reconciliation." Section 27 then spends an entire architecture section specifying, in detail, how reconciliation works — workflow diagram, principles, the full Addendum Candidate record schema. This isn't a soft judgment call; it's the document contradicting its own responsibility matrix in its own text. If reconciliation is PKR's job (which §33.2 also states), the detailed workflow in §27 belongs in PKR's specification. PCM should retain only the thin interface: "PCM exposes an Addendum Candidate registration point; the reconciliation workflow is governed by PKR."

**§16.5 (Independent Corroboration) is an evidence-quality judgment, which is PKV's stated job, not PCM's.** Section 33.2 assigns "independently verify canonical knowledge" to PKV. Deciding whether a second workshop or a third stakeholder confirmation counts as sufficiently *independent* to raise evidence strength is exactly that kind of verification judgment — it is not metadata governance, which is what Principle 9 scopes PCM to. PCM should record the Evidence Strength value PKV determines; it should not be the one specifying how independence gets assessed.

**The bulk of §26 (Duplicate & Semantic Overlap Architecture) is a strong candidate to become its own component now, not later.** Section 37 already names "Semantic Manager" as a future Platform Component. Given how much machinery §26 already carries (a seven-step comparison workflow, a seven-value disposition model, cross-type representation logic), keeping all of it inside PCM's core spec means PCM's own future evolution stays coupled to how semantic-matching technology evolves — exactly the coupling Principle 10 is trying to prevent elsewhere. This doesn't need to wait for "future evolution." Scope it out at freeze time: PCM keeps the *rule* that duplicates must be checked and never auto-merged; the *mechanism* for checking becomes a named, separately-versioned service from day one.

---

## Everything I Would Remove Before Freezing V2

In priority order:

1. **Merge §25 (Dependency Architecture) into §24 (Relationship Architecture).** The single highest-value cut in the document — removes an entire duplicated governance system, one service, and simplifies the query surface in §29.
2. **Move §27's detailed reconciliation workflow to PKR**, leaving PCM with a thin interface reference. This resolves a direct self-contradiction (§27 vs. §33.3), not just a redundancy.
3. **Consolidate §15, §23, §30, §31, and §38 into one master Validation & Conformance section.** Five checklists with real content overlap become one, organized by category.
4. **Cut §5, §6.3, §4, §12, and §20 outright**, per the duplication table above — none of them carry content the surviving section doesn't already have.
5. **Cut §1.2 and §1.3**, merging into a single Purpose/Objective statement.
6. **Strip the ~15 redundant "Purpose" preamble sentences** throughout — zero governance content lost, meaningfully shorter document.
7. **Delete §35's Publication States model and use §17.5's existing Registry Lifecycle Status instead.** Not "reconcile the two" (my earlier recommendation) — under an elegance mandate, the sharper answer is that a second five-state progression model doesn't need to exist when a better-specified one, with mapping rules and worked examples, already does. Absorb §35's actual governance content (publication requires complete metadata, sufficient evidence, completed validation) as two sentences under §17.5's "Frozen"/"Active" definitions.
8. **Move §16.5 (Independent Corroboration assessment) to PKV**, keeping only the resulting field in PCM.

---

## Design Decisions Worth Challenging Directly

**Should evidence really have four independent dimensions (§16.6)?** Source Reliability, Strength, Origin, and Stability are presented as fully orthogonal. In practice, "Origin: Direct" and "Strength: High" — or "Origin: Inferred" and "Strength: Low" — will co-occur so often that tracking them as genuinely separate dimensions is unlikely to earn its cost. Recommend merging Strength and Origin into one dimension, keeping Source Reliability and Stability as the two that are actually independent of it.

**Should Version have three tiers (§19.2)?** Semver's Major/Minor/Patch split makes sense for software, where a Patch is a behavior-preserving bug fix distinct from an added capability. For a business-knowledge registry, "administrative correction" (Patch) and "metadata improvement" (Minor) don't have a sharp enough boundary — no example anywhere in the document shows a change that's clearly one and not the other. Recommend collapsing to a two-tier Major/Minor model.

**Should identifiers really be opaque (§10.4), given that practice already violates it?** CAP-008a/b/c already encodes semantic hierarchy in the ID itself. There are two honest ways to resolve this, and they trade off differently: enforce opacity strictly and require Parent-Child relationships instead (architecturally purer, adds machinery), or relax the rule and explicitly permit semantic sub-ID suffixes for child assets (simpler, matches what's already happening). Under an elegance mandate specifically, the second option is the cheaper fix — don't build new relationship machinery to preserve a purity rule that's already broken in practice and that nobody seems to have needed enforced.

**What I'm *not* recommending cutting, and why — the honest counterpart to a subtractive review.** The five-dimension Status Architecture (§17) looks, on the surface, like the same kind of over-specification as the Evidence Dimensions above. It isn't. Existence Status and Definition Completeness answer genuinely different questions — whether a thing exists at all versus how well it's understood — and the worked example in §17.6 demonstrates real, independent variation across all five values simultaneously. This is earned complexity. An elegance review that cuts this just because the brief says "not completeness" would be optimizing for a shorter document over a correct one. The two-tier distinction — cut what's redundant or misplaced, keep what's genuinely doing five different jobs — is the actual point of this exercise, not uniform reduction.

---

## What PF-02 Looks Like After This Pass

Roughly 42 numbered sections across five parts, reducing to something closer to 25–28: two evidence dimensions merged rather than four, dependencies absorbed into relationships rather than duplicated, five scattered checklists becoming one, three restatements of the domain structure becoming one, and two whole sections' real content relocated to PKR and PKV where the document's own responsibility matrix already says it belongs. Nothing genuinely load-bearing is lost. What's lost is apparatus that looked like rigor and was actually repetition.

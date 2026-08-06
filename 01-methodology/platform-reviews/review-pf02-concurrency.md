# PF-02 Concurrency Stress Test — 100 Simultaneous Publishing Agents
## Reviewed as: Enterprise Architecture Reviewer / Concurrency & Distributed Systems Analyst

**The one-line finding, up front:** this is a different failure class from the volume stress test. Volume degrades PF-02's *performance*. Concurrency breaks PF-02's *correctness*. Every workflow in Parts 1–5 — registration, duplicate detection, versioning, reconciliation — is written in a narrative voice that assumes exactly one thing is happening to the registry at a time. There is no mention anywhere across five parts of locking, transactions, atomicity, isolation, or conflict resolution between simultaneous writers. That's not an implementation detail Principle 10 is entitled to wave away — whether the registry produces *correct* results under concurrent access is an architectural property, independent of which database or platform eventually implements it.

**One encouraging discovery while working through this:** most of the fixes don't require new architecture. PF-02 already built the right machinery for asynchronous conflict resolution — Registry Lifecycle Status's "Draft" value, the Addendum & Reconciliation Architecture, the seven-way Duplicate Disposition model — it just only ever wired that machinery to one trigger condition ("a downstream stage later discovered a gap or overlap"). None of it is currently reachable from a second, equally real trigger condition: "two agents proposed conflicting content at the same instant." Extending existing mechanisms to a new trigger is architecturally cheap. That's the throughline of the recommendations below.

---

## Would Concurrency Create Problems?

Yes, and not in a minor way. Section 26.2 describes duplicate detection as something PCM "SHALL perform" when "a new asset is registered" — phrased as a single, self-contained event. Section 19's versioning rules assume one asset, one editor, one write. Section 27's reconciliation workflow assumes one addendum, reviewed by one process, against a stable upstream target. None of these assumptions were wrong for a document meant to be run by one human working through one BS-xx prompt at a time. All of them are wrong the moment 100 agents can be mid-registration simultaneously.

---

## Would Duplicate Detection Still Work?

**No — it fails via a textbook check-then-act race.**

Imagine Agent 17 and Agent 84 both independently arrive at "client consent must be honored" as a new Constraint at nearly the same moment. Both run §26.2's seven-step comparison against the registry as it exists *at the instant they check*. Neither has committed yet, so neither sees the other. Both correctly find "no duplicate" — and both proceed to register, producing two distinct canonical IDs (say CONSTRAINT-001 and CONSTRAINT-047) for the same underlying business meaning.

This is worse than an ID collision, because nothing in the identifier-uniqueness check would ever catch it — the IDs themselves are perfectly valid and distinct. Only content-duplicate detection would catch this, and content-duplicate detection is exactly the check that just got raced past. §26 as specified has no defense against this at all: no isolation guarantee that a duplicate-check-then-register sequence can't be invalidated by another concurrent registration landing in the gap between the check and the commit.

The same race applies one layer up, at relationships: §24.5's "relationships SHALL NOT duplicate existing relationships" is checked the same way and is vulnerable to the identical check-then-act gap if two agents simultaneously notice the same Cross-Type Representation between two assets and both try to register it.

---

## Would Ownership Remain Deterministic?

**Partially.** Deterministic at the *type* level — which asset types belong to which BS-xx domain doesn't degrade under concurrency, that's just a static table. Not deterministic at the *instance* level.

Principle 2 says each canonical asset has one owning Business Analysis Specification. It doesn't say what happens when two different agents are both, in effect, executing "BS-07" concurrently — against different partitions of a large corpus, or against overlapping scope — and both believe themselves the sole current authority for the Business Rule domain. If both register a "BR-005 Escalation Trigger Rule" independently, with slightly different rule statements, because neither knew the other was running, ownership was never actually violated at the type level (BS-07 still owns Rules) — but it was violated at the level that actually matters: which specific execution's content is authoritative. Nothing in PF-02 distinguishes "owning specification" (a role, static) from "owning execution instance" (a specific run of that role, one of possibly many concurrent ones). That distinction doesn't exist anywhere in the current metadata model, and it needs to.

---

## Would Evidence Lineage Remain Correct?

**At risk of causality violations, not corruption of existing evidence.**

§16.4's derived-evidence chains (Rule → Decision → Exception) implicitly assume strict causal ordering: the Rule commits before the Decision that derives from it, which commits before the Exception that derives from the Decision. Concurrency doesn't guarantee that ordering. An agent registering an Exception that cites a Decision ID could commit *before* that Decision has actually finished committing — a dangling forward reference — or, worse, before that Decision's own ID has even been finally assigned (see the ID-assignment race below), meaning the Exception ends up pointing at an ID that either doesn't exist yet or gets reassigned differently once the underlying race resolves. This isn't a case of evidence lineage silently degrading in quality — it's a case of the chain being structurally broken, pointing at nothing, purely because of timing, with no wrongdoing by any individual agent.

---

## Would Versioning Survive Concurrent Publishing?

**No, not without an explicit fix — and the failure mode directly violates PF-02's own stated rule.**

§19.1 states, as an absolute: "Business meaning SHALL never be overwritten," and historical versions must be retained. Under naive concurrent writes, here's the standard lost-update scenario: Agent A and Agent B both read BR-007 at Version 1.0. Both independently make a legitimate, non-conflicting Minor version improvement. Both write "Version 1.1" back at nearly the same time. Whichever write lands second silently overwrites the first — and the first agent's content isn't preserved anywhere, even though it was a distinct, validly-submitted version. This is precisely what §19.1 says must never happen, and a naive implementation of the spec as written would violate it as a direct, mechanical consequence of concurrent access rather than through any deliberate action.

---

## Additional Risks Found Beyond the Five Questions Asked

**ID-assignment race.** If the next sequential number for a prefix (say, the next BR-xxx) is assigned by simply reading the current highest ID and incrementing, two concurrent registrations reading the same "highest so far" value will both mint the identical next ID for two entirely different rules — a true identifier collision, and a more basic failure than the semantic-duplicate race above, since it requires no conceptual overlap at all, just simultaneous timing.

**Relationship-registration-against-uncommitted-target race.** §24.5 requires both source and target assets to exist before a relationship registers. Under concurrency, an agent could attempt to register "BR-007 governs DEC-006" in the exact window where DEC-006 is still mid-registration and hasn't committed. Nothing specifies whether this is rejected, queued, or allowed to reference a not-yet-real ID.

**Addendum collision.** §27's reconciliation workflow assumes one addendum candidate is reviewed at a time against a stable target. Two different agents could simultaneously notice the same upstream gap (e.g., both flag that BS-09 never registered a contact-history information object) and both raise independent addendum candidates for it. If both get approved, the owning specification ends up with two new assets describing the identical gap — the same duplicate-content problem as the primary registration race, just reachable through a side door the fix for the main race wouldn't close on its own.

**Query/read consistency.** The Registry Query Architecture (§29) never states whether a query sees a consistent snapshot or can reflect partially-committed writes in flight. At 100 concurrent publishers, "show all Business Rules governing CAP-004" could plausibly return a relationship pointing at a rule that hasn't finished registering yet, depending on exactly when the query runs relative to the writes.

---

## Recommended Improvements

1. **Make ID issuance its own atomic, centrally-serialized step, separate from the rest of registration.** Even if everything else about validating and registering an asset happens in parallel across 100 agents, minting the next PREFIX-NNN value must be a single, serialized operation — this closes the ID-assignment race outright and is architecturally analogous to how any system handles a shared sequence under concurrent writers, without prescribing a specific technology.

2. **Require optimistic concurrency control on every write, stated as an architectural rule, not an implementation choice.** Every registration or version update must declare which state of the registry it was computed against; if that state has changed by the time the write is attempted, the write is rejected and the agent re-evaluates against current state. This directly closes the versioning lost-update problem in §19 and gives the duplicate-check-then-register sequence in §26 the isolation guarantee it currently lacks.

3. **Treat "no duplicate found" as provisional, not final, and add a second, asynchronous reconciliation pass.** New registrations enter a Provisional state — this maps cleanly onto Registry Lifecycle Status's existing "Draft" value, requiring no new status vocabulary — and aren't eligible for "Direct" Consumption Classification until an asynchronous sweep confirms no colliding concurrent registration slipped through. This accepts that a perfectly race-free real-time check is expensive at high concurrency and resolves the remainder eventually instead, which is the standard, practical answer to this class of problem.

4. **Scope ownership to an execution instance, not just a specification role, and reuse the existing Addendum & Reconciliation Architecture to resolve collisions between concurrent instances of the "same" owning specification.** Add "Owning Execution" as its own metadata field distinct from "Owning Specification." When two executions of nominally the same BS-xx role produce overlapping content, route the collision through §27's existing reconciliation chain — this is a new *trigger condition* for existing machinery, not new machinery.

5. **Only resolve evidence-lineage references against committed assets, never in-flight ones** — a propose-then-commit model where a Decision must fully commit before any Exception is permitted to cite it, closing the dangling-reference risk without requiring anything as heavy as full two-phase commit to be mandated at the architecture level.

6. **Narrow the serialization boundary using the same bucketing idea that also fixes duplicate-detection performance at scale.** Rather than locking the entire registry during a check, serialize only among agents proposing assets of the same type and concept classification — the same pre-filtering strategy recommended in the earlier scalability review turns out to double as the natural, cheap concurrency boundary here. Scale and concurrency share one fix, not two.

7. **Give collision an explicit, deterministic outcome instead of leaving it undefined.** When two concurrent registrations do collide despite the above, apply a stated tie-breaking rule (e.g., earliest-committed-evidence-timestamp holds provisional authority) and automatically route the loser into the *existing* Duplicate Disposition Register (§26.3) — reachable, again, via a new trigger ("concurrent collision detected") rather than only its current trigger ("downstream stage discovered an overlap"). No new disposition values are needed, only a second path into the ones that already exist.

---

*This stress test is independent of the earlier volume-scaling review (13 → 200 prompts). That review found PF-02 slows down and requires redesign for throughput at scale. This one finds PF-02, as literally specified, can produce actively incorrect results — duplicate canonical IDs for one concept, silently lost versions, broken evidence chains — the moment more than one writer touches it at once, regardless of total volume. The two problems compound: the same 100-agent scenario that breaks correctness here is also the scenario most likely to be running at the asset volumes where the earlier review's bottlenecks bite hardest.*

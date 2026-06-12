# Migration Wave Plan (Candidate)

This plan sequences candidate work based on evidence confidence and coupling. It assumes **no target technology stack** and makes **no final boundary claims** — it sequences *investigation and extraction-readiness* work.

## Wave 0: Foundational Documentation (Blocking)

Goal: resolve evidence gaps that block all later waves.

- Document `src/Infrastructure` contents (DbContext, repositories, Identity store) — resolves open-questions.md item 1, APP-RISK-004.
- Document `src/BlazorShared` contents and its role in BlazorAdmin <-> PublicApi integration — resolves open-questions.md items 2 and 6.
- Document exact routes/verbs for the 6 unconfirmed PublicApi catalog endpoints — resolves open-questions.md item 3.
- Document `OrderController`, `UserController`, `ManageController` action-level detail — resolves open-questions.md item 4.
- Clarify division of responsibility between `src/Web` and `src/PublicApi` — resolves open-questions.md item 5, ARCH-VIOL-002.
- Re-trace the basket checkout flow (FLOW-003), including `Checkout.cshtml` code-behind, currently at confidence 0.45.

**Confidence**: 1.0 (this wave is about closing evidence gaps, not making architecture decisions)
**Evidence**: `final/open-questions.md` (items 1-6), `final/forward-engineering-input-map.md` (Migration Blockers)

## Wave 1: Catalog Extraction Readiness (CAP-001 / Option A)

Goal: prepare the most cohesive, best-evidenced module for potential extraction.

- Confirm and document all Catalog PublicApi endpoint contracts (depends on Wave 0).
- Confirm BlazorAdmin -> Catalog PublicApi integration (decorator-based, currently inferred).
- Identify Catalog's data ownership boundary once `src/Infrastructure` is documented.

**Pre-condition**: Wave 0 items related to Infrastructure and Catalog endpoints complete.
**Confidence**: 0.65
**Evidence**: `final/diagrams/component-view.mmd`, `final/forward-engineering-input-map.md`

## Wave 2: Identity & Authentication Stabilization

Goal: stabilize the most widely-depended-upon module before any other extraction depends on it.

- Confirm `SignInManager`/`ApplicationUser` backing store details (depends on Wave 0 Infrastructure documentation).
- Document `UserController`/`ManageController` actions and decide Web vs. PublicApi placement (depends on Wave 0).
- Confirm FLOW-001 (`/api/authenticate`) end-to-end including Infrastructure dependencies.

**Pre-condition**: Wave 0 complete for Infrastructure and Web/PublicApi clarification.
**Confidence**: 0.5
**Evidence**: `final/diagrams/call-flow-view.mmd` (FLOW-001), `final/forward-engineering-input-map.md`

## Wave 3: Basket/Orders Coupling Resolution

Goal: address ARCH-VIOL-001 before considering any Basket or Orders extraction.

- Re-trace FLOW-003 (basket checkout) fully.
- Define an explicit cross-module contract (e.g., basket snapshot DTO) to replace the direct `EmptyBasketOnCheckoutException` dependency between `OrderService` and `BasketService`.
- Design an explicit API surface for Basket (none currently exists in PublicApi, per open-questions.md item 10).

**Pre-condition**: Wave 0 (FLOW-003 re-trace) and Wave 1/2 stable enough that Basket/Orders are not blocked on Catalog/Identity contract churn.
**Confidence**: 0.45
**Evidence**: `final/diagrams/component-view.mmd` (ARCH-VIOL-001), `final/diagrams/call-flow-view.mmd` (FLOW-003)

## Wave 4: Admin Frontend (BlazorAdmin) Modernization Readiness

Goal: confirm BlazorAdmin's integration contract so it can evolve independently.

- Confirm BlazorShared's role (depends on Wave 0).
- Confirm HTTP client setup, base URL configuration, and DTO contracts between BlazorAdmin and PublicApi.

**Pre-condition**: Wave 0 (BlazorShared documentation) complete; benefits from Wave 1 (stable Catalog contracts).
**Confidence**: 0.5
**Evidence**: `final/diagrams/container-view.mmd`, `final/open-questions.md` (items 2, 6)

## Wave 5: ApplicationCore Partitioning

Goal: reduce shared-kernel coupling (ARCH-VIOL-004) once consuming modules have clearer boundaries.

- Analyze `ApplicationCore` usage per module (Catalog, Basket, Orders, Identity) using results from Waves 1-3.
- Propose a partitioning split (per-capability libraries + minimal shared kernel) — no split proposed in this stage.

**Pre-condition**: Waves 1-3 provide enough per-module clarity to inform partitioning.
**Confidence**: 0.4
**Evidence**: `final/diagrams/dependency-view.mmd`, `final/forward-engineering-input-map.md` (ARCH-VIOL-004)

## Sequencing Rationale

Waves are ordered by **evidence dependency**, not business priority: each wave either resolves a blocker for later waves or operates on the best-evidenced area first. Architects should re-prioritize based on business value once Wave 0 closes the major evidence gaps.
# Service Boundary Options (Candidate, Not Final)

Per `00-global-rules.md` and the stage rules for this prompt, this document presents **options** for service boundaries derived from current evidence. It does **not** claim final service boundaries, and does not select a future technology stack.

## Option A: Conservative — Extract Catalog Only First

- **Boundary**: Catalog Service = `CatalogItem`, `CatalogBrand`, `CatalogType` entities + existing PublicApi catalog endpoints.
- **Rationale**: This is the most cohesive existing grouping (CAP-001, CONSOL-001), with the fewest unresolved dependencies. BlazorAdmin already calls it via a decorator pattern (inferred HTTP).
- **Pros**: Lowest risk; validates extraction approach before tackling more coupled modules.
- **Cons**: Exact endpoint routes/verbs for 6 of 7 catalog endpoints are unconfirmed (open-questions.md item 3) — must be documented first.
- **Confidence**: 0.65
- **Evidence**: `final/diagrams/component-view.mmd`, `final/forward-engineering-input-map.md`

## Option B: Identity-First (Foundational Service)

- **Boundary**: Identity/Authentication Service = `AuthenticateEndpoint`, `ITokenClaimsService`, Identity Razor Pages, `UserController`, `ManageController`.
- **Rationale**: Nearly all other modules and BlazorAdmin depend on authentication (high afferent coupling per `forward-engineering-input-map.md`). Establishing a stable identity service early could simplify later extractions.
- **Pros**: Removes the most widely-shared dependency early.
- **Cons**: Highest blast radius if done first — every consumer must be updated. `SignInManager`/`ApplicationUser` backing store is in `src/Infrastructure`, which is entirely undocumented (open-questions.md item 1), making this the riskiest option to start with.
- **Confidence**: 0.4
- **Evidence**: `final/diagrams/call-flow-view.mmd` (FLOW-001), `final/open-questions.md` (item 1)

## Option C: Defer Basket/Orders Split Until Coupling Resolved

- **Boundary**: Treat Basket and Orders as a single "Ordering" boundary initially, rather than splitting immediately.
- **Rationale**: `OrderService` directly references `BasketService` state via `EmptyBasketOnCheckoutException` (ARCH-VIOL-001), and the checkout flow (FLOW-003) is only partially evidenced (confidence 0.45). Splitting these prematurely risks replicating the existing violation across a network boundary.
- **Pros**: Avoids distributing a tightly-coupled, poorly-understood flow.
- **Cons**: Delays modularization of two business-significant capabilities; requires re-tracing the checkout flow (code-behind for `Checkout.cshtml` not in evidence) before any split decision.
- **Confidence**: 0.5
- **Evidence**: `final/diagrams/component-view.mmd`, `final/diagrams/call-flow-view.mmd` (FLOW-003)

## Option D: Keep Web/PublicApi Overlap As-Is Pending Clarification

- **Boundary**: No boundary change for Order/Identity/Catalog logic currently duplicated or split across `src/Web` and `src/PublicApi` (ARCH-VIOL-002).
- **Rationale**: It is unknown whether `src/Web` and `src/PublicApi` serve distinct audiences (storefront vs. external/admin API) or duplicate logic (open-questions.md item 5). Defining a boundary here without that clarification risks codifying confusion.
- **Pros**: Avoids premature commitment.
- **Cons**: Leaves an architectural ambiguity unresolved into the next phase.
- **Confidence**: 0.4
- **Evidence**: `final/forward-engineering-input-map.md` (ARCH-VIOL-002), `final/open-questions.md` (item 5)

## Cross-Cutting Considerations (All Options)

- **Data ownership** for any boundary cannot be finalized until `src/Infrastructure` is documented (APP-RISK-004, open-questions.md item 1). This affects every option above.
- **BlazorAdmin** is already a separately deployable unit and is a relatively low-risk candidate to keep separate from any backend service split, but its contract with `BlazorShared`/PublicApi needs documentation first (open-questions.md items 2, 6).

## Recommendation Framing (Not a Decision)

Of the options above, **Option A (Catalog-first)** has the strongest evidence base and lowest blast radius, and is consistent with the recommendation already noted in `final/forward-engineering-input-map.md`. This is presented as input for architects, not as a committed decision.
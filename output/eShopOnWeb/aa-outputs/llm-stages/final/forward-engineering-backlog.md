# Forward Engineering Backlog (Candidate)

Backlog items derived from this stage's analysis, grouped by the migration wave they belong to (see `final/migration-wave-plan.md`). All items are candidates for architect prioritization, not committed work.

## Wave 0 — Foundational Documentation (Blocking)

- [ ] **BL-001**: Document `src/Infrastructure` — DbContext(s), entity configurations, repository implementations, Identity user store mapping. (Resolves open-questions.md item 1, APP-RISK-004) — Confidence: 1.0
- [ ] **BL-002**: Document `src/BlazorShared` contents and its role in BlazorAdmin <-> PublicApi integration. (Resolves open-questions.md items 2, 6, APP-RISK-002) — Confidence: 1.0
- [ ] **BL-003**: Document exact routes/HTTP verbs for the 6 unconfirmed PublicApi catalog endpoints (`CatalogItemListPagedEndpoint`, `CatalogItemGetByIdEndpoint`, `CreateCatalogItemEndpoint`, `UpdateCatalogItemEndpoint`, `DeleteCatalogItemEndpoint`, `CatalogBrandListEndpoint`, `CatalogTypeListEndpoint`). (Resolves open-questions.md item 3) — Confidence: 1.0
- [ ] **BL-004**: Document action-level routes/verbs for `OrderController`, `UserController`, `ManageController` (src/Web). (Resolves open-questions.md item 4) — Confidence: 1.0
- [ ] **BL-005**: Clarify the division of responsibility between `src/Web` and `src/PublicApi` for Orders/Catalog/Identity. (Resolves open-questions.md item 5, ARCH-VIOL-002) — Confidence: 1.0
- [ ] **BL-006**: Re-trace FLOW-003 (basket checkout), including `Checkout.cshtml` code-behind, to raise confidence above 0.45. — Confidence: 1.0
- [ ] **BL-007**: Resolve the filename anomaly for `CachedCatalogLookupDataServiceDecorator .cs` (trailing space) — confirm whether real, typo, or tooling artifact, without modifying legacy source. (Resolves open-questions.md item 7, ARCH-VIOL-003) — Confidence: 1.0
- [ ] **BL-008**: Identify the two solution files and which projects belong to each. (Resolves open-questions.md item 8) — Confidence: 1.0
- [ ] **BL-009**: Confirm docker-compose service topology (3 services reported). (Resolves open-questions.md item 9) — Confidence: 1.0
- [ ] **BL-010**: Determine Basket's intended API surface / confirm absence of any PublicApi entry point. (Resolves open-questions.md item 10) — Confidence: 1.0

## Wave 1 — Catalog Extraction Readiness

- [ ] **BL-011**: Once BL-003 is complete, formally specify the Catalog API contract (OpenAPI or equivalent) for all 7 catalog endpoints. — Confidence: 0.65
- [ ] **BL-012**: Confirm and document the BlazorAdmin -> Catalog PublicApi integration currently inferred via `CachedCatalogItemServiceDecorator`. — Confidence: 0.6

## Wave 2 — Identity & Authentication Stabilization

- [ ] **BL-013**: Once BL-001 and BL-004 are complete, decide placement of `UserController`/`ManageController` (Web vs. PublicApi vs. dedicated Identity service). — Confidence: 0.5
- [ ] **BL-014**: Document FLOW-001 end-to-end including `SignInManager`/`ApplicationUser` Infrastructure dependencies. — Confidence: 0.5

## Wave 3 — Basket/Orders Coupling Resolution

- [ ] **BL-015**: Design an explicit cross-module contract (e.g., basket snapshot DTO) to replace the direct `EmptyBasketOnCheckoutException` dependency between `OrderService` and `BasketService` (ARCH-VIOL-001). — Confidence: 0.55
- [ ] **BL-016**: Design an explicit API surface for Basket (none currently exists). — Confidence: 0.5

## Wave 4 — Admin Frontend (BlazorAdmin) Modernization Readiness

- [ ] **BL-017**: Once BL-002 is complete, confirm HTTP client setup, base URL configuration, and DTO contracts between BlazorAdmin and PublicApi. — Confidence: 0.5

## Wave 5 — ApplicationCore Partitioning

- [ ] **BL-018**: Analyze `ApplicationCore` usage per module (post Waves 1-3) and propose a partitioning split into per-capability libraries plus minimal shared kernel (ARCH-VIOL-004). — Confidence: 0.4

## Cross-Cutting

- [ ] **BL-019**: Inventory test projects (referenced by the 2 reported solution files) and gather any available runtime/telemetry data, to enable future "retire" classifications and risk-weighted sequencing. — Confidence: 0.3

## Prioritization Note

Items BL-001 through BL-010 (Wave 0) should be prioritized first — they are documentation tasks that unblock or de-risk every subsequent item, and carry the highest confidence (1.0) because they are tasks, not architectural decisions.
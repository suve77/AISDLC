# Module Consolidation Map (Candidate)

This map identifies candidate groupings of existing modules for forward-engineering planning. All groupings are **candidates for architect review** — none represent committed consolidation decisions.

## Consolidation Candidates

### CONSOL-001: Catalog Module (preserve as candidate service)
- **Modules**: Catalog Module (entities + PublicApi endpoints + BlazorAdmin list/decorator)
- **Action**: Preserve as-is for forward engineering — already cohesive.
- **Confidence**: 0.7
- **Evidence**: `final/diagrams/component-view.mmd`

### CONSOL-002: Identity/Authentication (review)
- **Modules**: PublicApi `AuthenticateEndpoint`/`ITokenClaimsService` + Web `UserController`/`ManageController`/Identity Razor Pages
- **Action**: Review — possible consolidation into a single identity capability, but action-level detail for `UserController`/`ManageController` is unknown.
- **Confidence**: 0.45
- **Evidence**: `final/forward-engineering-input-map.md`, `final/open-questions.md` (items 4, 5)

### CONSOL-003: ApplicationCore Partitioning (redesign review)
- **Modules**: `ApplicationCore` (used by every module)
- **Action**: Redesign review — partition into per-capability libraries plus minimal shared kernel. No specific split proposed; requires deeper dependency analysis.
- **Confidence**: 0.6
- **Evidence**: `final/diagrams/dependency-view.mmd` (ApplicationCore marked high coupling), ARCH-VIOL-004

### CONSOL-004: Basket + Orders Coupling (redesign review)
- **Modules**: Basket Module, Orders Module
- **Action**: Redesign review — `OrderService` directly depends on `BasketService` via `EmptyBasketOnCheckoutException` (ARCH-VIOL-001). Do not replicate this in-process coupling; design an explicit cross-service contract (e.g., basket snapshot DTO).
- **Confidence**: 0.55
- **Evidence**: `final/diagrams/component-view.mmd`, `final/diagrams/call-flow-view.mmd` (FLOW-003, 0.45)

### CONSOL-005: BlazorAdmin + BlazorShared (review)
- **Modules**: Admin-UI Module (BlazorAdmin), BlazorShared (contents unknown)
- **Action**: Review — clarify whether BlazorShared remains a shared library or is replaced by versioned API contracts.
- **Confidence**: 0.3
- **Evidence**: `final/diagrams/container-view.mmd`, `final/open-questions.md` (items 2, 6)

## Do Not Consolidate

- **Web + PublicApi**: Both currently expose overlapping order/catalog/identity functionality with unclear audience separation (ARCH-VIOL-002, open-questions.md item 5). Do not merge until ownership is clarified — merging now would hard-code existing ambiguity into the target architecture.

## Dependencies on Open Questions

All consolidation decisions involving `ApplicationCore`, `src/Infrastructure`, `BlazorShared`, and `Web`/`PublicApi` overlap are blocked or weakened by unresolved items in `final/open-questions.md` (items 1, 2, 4, 5, 6). These should be resolved before architects finalize any consolidation decision.
# Preserve / Redesign / Review / Retire Map (Conservative)

Per stage rules, **nothing is marked "retire" without usage evidence**, and decisions are conservative — most items are "review" pending Wave 0 documentation (see `migration-wave-plan.md`).

| Item | Decision | Rationale | Evidence | Confidence |
|------|----------|-----------|----------|------------|
| `POST /api/authenticate` (PublicApi `AuthenticateEndpoint`) | **Preserve** | Confirmed contract (ENTRY-0001), confirmed flow FLOW-001 (0.75) | `src/PublicApi/AuthEndpoints/AuthenticateEndpoint.cs:36`, `final/diagrams/call-flow-view.mmd` | 0.75 |
| `ITokenClaimsService` | **Preserve** | Directly used in confirmed FLOW-001 | `final/diagrams/call-flow-view.mmd` | 0.7 |
| Catalog PublicApi endpoints (6 of 7: Item List/GetById/Create/Update/Delete, Brand List, Type List) | **Preserve, redesign with explicit contracts** | Functionality appears used (BlazorAdmin consumes via decorator), but exact routes/verbs unconfirmed | `final/forward-engineering-input-map.md`, `final/open-questions.md` item 3 | 0.5 |
| `CatalogItem`, `CatalogBrand`, `CatalogType` entities | **Preserve** | Core domain model for the strongest-evidenced module (CAP-001) | `final/diagrams/component-view.mmd` | 0.7 |
| `Basket`, `BasketItem`, `BasketService` | **Preserve, redesign API surface** | Entities/service evidenced, but no PublicApi surface exists — needs new API design, not a lift-and-shift | `final/diagrams/component-view.mmd`, `final/open-questions.md` item 10 | 0.55 |
| `Order`, `OrderItem`, `OrderService`, `OrderController` | **Review** | Action-level detail for `OrderController` unknown; `OrderService`'s direct dependency on `BasketService` (ARCH-VIOL-001) must be redesigned, not preserved as-is | `final/diagrams/component-view.mmd`, `final/open-questions.md` item 4 | 0.5 |
| `EmptyBasketOnCheckoutException` cross-module call (Orders -> Basket) | **Redesign** | Explicitly flagged as ARCH-VIOL-001 — direct in-process coupling should become an explicit cross-service contract (e.g., basket snapshot DTO) | `final/diagrams/component-view.mmd`, `final/forward-engineering-input-map.md` | 0.6 |
| `UserController`, `ManageController` (Web) | **Review** | Action-level routes/verbs unknown; placement (Web vs. PublicApi) unresolved (ARCH-VIOL-002) | `final/open-questions.md` items 4, 5 | 0.4 |
| `src/Web` vs `src/PublicApi` overlap for Orders/Catalog/Identity | **Review** | Unclear whether distinct audiences or duplicated logic; do not assign single ownership until clarified | `final/forward-engineering-input-map.md` (ARCH-VIOL-002), `final/open-questions.md` item 5 | 0.4 |
| `ApplicationCore` (shared kernel, as a whole) | **Redesign (partition)** | Used by every module, marked high-coupling; should be partitioned into per-capability libraries plus minimal shared kernel — no specific split proposed | `final/diagrams/dependency-view.mmd`, `final/forward-engineering-input-map.md` (ARCH-VIOL-004) | 0.6 |
| `src/Infrastructure` (entire project) | **Review (cannot classify)** | Contents entirely absent from evidence; no preserve/redesign/retire decision possible until documented | `final/open-questions.md` item 1, APP-RISK-004 | 0.2 |
| `src/BlazorShared` (entire project) | **Review (cannot classify)** | Contents and role unconfirmed | `final/open-questions.md` item 2 | 0.2 |
| `BlazorAdmin` (deployable unit) | **Preserve** | Already an independently deployable admin SPA-style app; reasonable to keep as a separate frontend going forward | `final/diagrams/container-view.mmd`, `final/forward-engineering-input-map.md` | 0.6 |
| `CachedCatalogItemServiceDecorator`, `CachedCatalogLookupDataServiceDecorator ` (BlazorAdmin) | **Review** | Functional pattern (HTTP-backed decorator) appears sound and reusable, but the second class has a filename anomaly (trailing space) requiring clarification before any tooling/build changes are made | `final/diagrams/component-view.mmd`, `final/open-questions.md` items 6, 7 | 0.4 |

## Items Explicitly Not Marked Retire

No component, endpoint, or module is marked **retire** in this map. No usage evidence in `architecture-output/final/` indicates any component is unused or dead code. Any future retire decision requires runtime/usage evidence (see `test-runtime-evidence-map.json`), which is currently `unknown` for all components.
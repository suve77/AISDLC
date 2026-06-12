# Business Capability Map (Candidate)

All capabilities below are **candidates** pending architect review. None represent confirmed final service boundaries. Confidence scores reflect the strength of underlying evidence in `architecture-output/final/`.

| ID | Capability | Status | Confidence | Key Components | Evidence |
|----|-----------|--------|-----------|-----------------|----------|
| CAP-001 | Product Catalog Management | candidate | 0.7 | CatalogItem/Brand/Type entities, PublicApi catalog endpoints, BlazorAdmin catalog list/decorator | component-view.mmd, forward-engineering-input-map.md |
| CAP-002 | Identity & Authentication | candidate | 0.6 | AuthenticateEndpoint, ITokenClaimsService, SignInManager (unknown), UserController, ManageController, CustomAuthStateProvider | call-flow-view.mmd (FLOW-001, 0.75), forward-engineering-input-map.md |
| CAP-003 | Shopping Basket Management | candidate | 0.55 | Basket, BasketItem, BasketService | component-view.mmd, open-questions.md item 10 |
| CAP-004 | Order Management | candidate | 0.5 | Order, OrderItem, OrderService, OrderController | component-view.mmd, call-flow-view.mmd (FLOW-003, 0.45) |
| CAP-005 | Store Administration (Admin UI) | candidate | 0.6 | BlazorAdmin, CatalogItemPage/List.razor, decorators, CustomAuthStateProvider | container-view.mmd, forward-engineering-input-map.md |
| CAP-006 | Data Persistence / Identity Store | unknown | 0.2 | src/Infrastructure (contents unknown) | open-questions.md item 1 |

## Notes

- **CAP-001 (Catalog)** is the strongest-evidenced candidate boundary and is recommended in `forward-engineering-input-map.md` as a first extraction target. Endpoint route/verb detail is largely unconfirmed beyond `/api/authenticate`.
- **CAP-002 (Identity & Authentication)** has high afferent coupling — nearly every other module depends on it (storefront login, admin login via `CustomAuthStateProvider`, JWT issuance for PublicApi consumers). This makes it a candidate for a shared/foundational service, but also the riskiest to extract first.
- **CAP-003 (Basket)** has no confirmed HTTP API surface today (`open-questions.md` item 10). Any service boundary requires designing a new API contract, not just lifting an existing one.
- **CAP-004 (Orders)** has a direct in-process dependency on Basket state via `EmptyBasketOnCheckoutException` (ARCH-VIOL-001). This coupling must be resolved (e.g., via a basket snapshot DTO) before Orders can be split out.
- **CAP-005 (Admin UI)** is already an independently deployable unit (BlazorAdmin). Its integration with PublicApi is inferred (dashed edges in component/dependency views), not confirmed.
- **CAP-006 (Data Persistence)** cannot be scoped as a capability — `src/Infrastructure` contents are entirely absent from evidence. This is a hard blocker for any data-ownership or persistence-boundary planning (APP-RISK-004).

## Out of Scope for This Stage

Per `00-global-rules.md`, this map does not perform business architecture (e.g., business outcomes, KPIs, customer journeys) — it maps **application/technical capability candidates** derived from the existing codebase structure, for use as input to a later business-architecture or service-design exercise.
</br>
</br>
</br>
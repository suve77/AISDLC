# Forward Engineering Input Map

## Candidate Future Modules/Services

- **Catalog Service**: `CatalogItem`, `CatalogBrand`, `CatalogType` entities plus PublicApi endpoints (`CatalogItemListPagedEndpoint`, `CatalogItemGetByIdEndpoint`, `CreateCatalogItemEndpoint`, `UpdateCatalogItemEndpoint`, `DeleteCatalogItemEndpoint`, `CatalogBrandListEndpoint`, `CatalogTypeListEndpoint`). Strongest boundary; good first extraction target.
- **Identity/Authentication Service**: `AuthenticateEndpoint` (JWT issuance), `ITokenClaimsService`, ASP.NET Identity Razor Pages (`Areas/Identity/Pages/Account/*`), `UserController`, `ManageController`. High afferent coupling - candidate for a shared auth service consumed by all other modules.
- **Basket Service**: `Basket`, `BasketItem`, `BasketService`, `IBasketService`/`IBasketQueryService`, Razor Pages (`Pages/Basket/*`). Needs an explicit API surface (none found in PublicApi today).
- **Order Service**: `Order`, `OrderItem`, `Address`, `CatalogItemOrdered`, `OrderService`, `OrderController`. Should be extracted last, after Catalog and Basket contracts stabilize.
- **Admin Frontend (BlazorAdmin)**: Already a separate deployable SPA-style app; candidate to become an independent frontend calling stabilized Catalog/Identity APIs.

## APIs To Preserve Or Redesign

- Preserve: `POST /api/authenticate` (ENTRY-0001, evidence: `src/PublicApi/AuthEndpoints/AuthenticateEndpoint.cs:36`) - confirmed, evidence-backed contract.
- Preserve (shape unknown, redesign with explicit contracts): all six `CatalogItemEndpoints`/`CatalogBrandEndpoints`/`CatalogTypeEndpoints` - exact routes/verbs not in evidence and should be documented before redesign.
- Redesign candidates: `OrderController`, `UserController`, `ManageController` (in `src/Web`) - action-level detail unknown; recommend documenting current routes before deciding whether to keep in Web or move to PublicApi.

## Important Call Flows To Preserve

- FLOW-001 (API Authentication via `/api/authenticate`) - confirmed flow, preserve as-is pending Infrastructure detail on `SignInManager`/`ApplicationUser`.
- FLOW-003 (Basket Checkout) - partial/low-confidence; must be fully re-traced (code-behind for `Checkout.cshtml` not in evidence) before any redesign, since it crosses Basket and Orders modules.
- FLOW-004 (Catalog CRUD via PublicApi) - partial; preserve general shape (entity -> repository) once Infrastructure repository implementation is confirmed.

## Architecture Violations Not To Copy

- ARCH-VIOL-001: Direct in-process coupling of Orders to Basket aggregate state via `EmptyBasketOnCheckoutException` - replace with explicit cross-service contract (e.g., basket snapshot DTO) in any future service split.
- ARCH-VIOL-002: Overlapping/unclear responsibilities between `src/Web` and `src/PublicApi` for Orders/Catalog/Identity - do not replicate; assign single ownership per capability in target architecture.
- ARCH-VIOL-004: Broad shared kernel (`ApplicationCore`) used by every module - in target architecture, partition into per-service libraries plus a minimal shared kernel.

## Migration Blockers

- APP-RISK-004: `src/Infrastructure` contents (EF Core DbContext, repositories, Identity store) are entirely absent from evidence. No data ownership or persistence-boundary decisions can be made until this is documented.
- BlazorAdmin <-> PublicApi integration contract (`src/BlazorShared`) is undocumented (APP-RISK-002) - blocks frontend modernization planning.

## Recommended Modernization Sequence

1. Re-run evidence extraction including `src/Infrastructure` and `src/BlazorShared` contents.
2. Document and stabilize Catalog APIs (PublicApi) as the first bounded-context contract.
3. Stand up Identity-Authentication as a shared/central auth capability consumed by all other modules.
4. Define an explicit Basket API contract (currently Web-page-only).
5. Extract Orders last, consuming stable Catalog and Basket contracts via well-defined interfaces (not shared in-process aggregates).
6. Modernize BlazorAdmin against the stabilized Catalog/Identity contracts once documented.
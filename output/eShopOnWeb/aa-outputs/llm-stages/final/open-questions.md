# Open Questions

1. **Infrastructure project contents are entirely unknown.** No files from `src/Infrastructure/` appeared in `source_files_used` across any evidence pack, despite `src/Infrastructure/Infrastructure.csproj` being referenced as a project dependency by PublicApi. Data access (EF Core DbContext, repository implementations), Identity user store (`ApplicationUser`, `SignInManager` backing store), and table/schema ownership cannot be determined. (Affects: system-inventory.json, dependency-graph.json, application-risk-register.json APP-RISK-004)

2. **BlazorShared project contents and role are unknown.** Listed in `system-inventory-pack.json` source files but no internal files were provided. Likely contains DTOs/contracts shared between BlazorAdmin and PublicApi, but this is unconfirmed. (Affects: module-boundary-map.json MOD-005, application-risk-register.json APP-RISK-002)

3. **Exact routes/HTTP verbs for most PublicApi CatalogItem/CatalogBrand/CatalogType endpoints are unknown.** Only `/api/authenticate` (ENTRY-0001) had a confirmed line-level route attribute in the entry-point-pack; the other 6 catalog endpoints were only confirmed by file path/name. (Affects: application-interface-catalogue.json INT-002 through INT-008)

4. **OrderController, UserController, and ManageController action methods, routes, and HTTP verbs are unknown.** These were listed as HTTP_API entry points by file path only, with no method-level detail. (Affects: application-interface-catalogue.json INT-009 to INT-011, component-registry.json COMP-017 to COMP-019)

5. **Relationship between `src/Web` and `src/PublicApi` is unclear.** Both projects appear to expose order/catalog/identity-related functionality. It is unknown whether they serve distinct audiences (storefront vs. admin/external API) or duplicate logic. (Affects: architecture-violation-register.json ARCH-VIOL-002, strangler-candidate-report.md)

6. **BlazorAdmin's HTTP integration with PublicApi is inferred, not confirmed.** The decorator pattern (`CachedCatalogItemServiceDecorator`, `CachedCatalogLookupDataServiceDecorator`) implies an HTTP-backed service, but the actual HTTP client setup, base URL configuration, and DTO contracts (likely in BlazorShared) were not in evidence. (Affects: dependency-graph.json edges, call-flow-map.json FLOW-002)

7. **Filename anomaly:** `src/BlazorAdmin/Services/CachedCatalogLookupDataServiceDecorator .cs` contains a trailing space before the file extension in the source listing. Unclear whether this is a real filename, a typo in the legacy repo, or an inventory/tooling artifact. Legacy source must not be modified to investigate. (Affects: architecture-violation-register.json ARCH-VIOL-003)

8. **Two solution files were reported (`solution_count: 2`)** but neither solution file path nor which projects belong to which solution was provided in evidence. This may indicate separate deployment groupings (e.g., one solution for Web+ApplicationCore+Infrastructure+PublicApi, another for BlazorAdmin+BlazorShared, or a tests-only solution). (Affects: system-inventory.json)

9. **`docker_compose_service_count: 3` was reported** in system-inventory-pack extracted_facts, but no docker-compose file content was provided. The 3 services likely correspond to Web, PublicApi, and a database (e.g., SQL Server), but this is unconfirmed. (Affects: system-inventory.json deployable units)

10. **Basket module has no PublicApi (HTTP_API) entry point in evidence.** It is unknown whether Basket functionality is exposed only via `src/Web/Pages/Basket/*` Razor Page handlers, or whether a BasketController/BasketEndpoints exists elsewhere not captured in the entry-point-pack. (Affects: module-boundary-map.json MOD-002, strangler-candidate-report.md)

11. **Checkout flow (FLOW-003) is low-confidence (0.45).** The code-behind for `src/Web/Pages/Basket/Checkout.cshtml` (e.g., `Checkout.cshtml.cs`) was not present in evidence, so the actual sequence of calls from the Basket page to OrderService is reconstructed only from entity/exception names, not direct call evidence.

12. **Direction of dependency between ApplicationCore and Infrastructure is assumed, not confirmed.** Standard Clean Architecture has Infrastructure depend on ApplicationCore (implementing its interfaces), but no Infrastructure source files were available to verify this direction. (Affects: dependency-graph.json edge ApplicationCore->Infrastructure)
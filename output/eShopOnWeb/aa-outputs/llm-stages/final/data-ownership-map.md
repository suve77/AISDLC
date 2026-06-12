# Data Ownership Map

## Status: Largely Blocked (APP-RISK-004)

Per `final/open-questions.md` (item 1), `src/Infrastructure` — which contains the EF Core `DbContext`, repository implementations, and the Identity user store — is **entirely absent from evidence**, despite being a referenced project dependency of PublicApi (`final/diagrams/container-view.mmd`, `final/diagrams/dependency-view.mmd`).

As a result, **no table/schema-level data ownership decisions can be made** for any candidate capability. The table below records what can be inferred from entity definitions in `ApplicationCore` (per `component-view.mmd`), with the explicit caveat that persistence details (table names, schema, DbContext boundaries, migrations) are `unknown`.

| Candidate Capability | Domain Entities (evidenced) | Persistence Details | Confidence |
|----------------------|------------------------------|----------------------|-----------|
| Catalog (CAP-001) | `CatalogItem`, `CatalogBrand`, `CatalogType` | unknown | 0.3 |
| Basket (CAP-003) | `Basket`, `BasketItem` | unknown | 0.3 |
| Orders (CAP-004) | `Order`, `OrderItem`, `Address`*, `CatalogItemOrdered`* | unknown | 0.25 |
| Identity (CAP-002) | `ApplicationUser`* (Identity store) | unknown | 0.2 |

\* `Address`, `CatalogItemOrdered`, and `ApplicationUser` are referenced only in `final/forward-engineering-input-map.md` / call-flow notes, not directly confirmed in component evidence — treat as `unknown` pending Infrastructure documentation.

## Database / Deployment Inference

- `final/diagrams/system-context.mmd` shows a single `DB` node ("likely SQL Server, via Infrastructure") consumed by both `Web` and `PublicApi`, with the access path marked `unknown`.
- `system-inventory.json` reportedly indicates `docker_compose_service_count: 3`, plausibly Web + PublicApi + a database, but the actual docker-compose file content was not provided (open-questions.md item 9) — this is `unknown`.

## Cross-Module Data Coupling

- `OrderService` has a cross-module dependency on `BasketService` state (`EmptyBasketOnCheckoutException`, ARCH-VIOL-001). Whether this implies shared table access, shared `DbContext`, or purely in-memory/service-level coupling is `unknown` without Infrastructure evidence.

## What Must Happen Before Data Ownership Can Be Finalized

1. Document `src/Infrastructure`: `DbContext` definition(s), entity configurations, repository implementations, and Identity store mapping.
2. Determine whether a single shared database/schema is used by both `Web` and `PublicApi`, or whether there are separate persistence boundaries.
3. Resolve whether `Order`/`Basket` coupling implies shared tables or is purely a service-layer dependency.
4. Confirm the docker-compose service topology (open-questions.md item 9) to understand deployed database instance(s).

## Conclusion

**No data ownership map can be finalized at this stage.** This document records the candidate entity groupings derived from domain evidence and explicitly flags persistence/ownership as `unknown`, consistent with APP-RISK-004 and global rule "If evidence is missing, write `unknown`."
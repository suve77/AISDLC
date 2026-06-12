PIPELINE INTEGRATION NOTE:
You are running as Application Architecture stage "05-enterprise-forward-engineering" inside an
automated BA Pipeline, driven by the claude CLI. The parse-first stages
(inventory, parser, evidence packs) were already produced deterministically by
the Python analyzer and are provided below as INPUT CONTEXT.

OUTPUT FORMAT REQUIREMENT (pipeline mode — follow exactly):
Do NOT write to disk and do NOT rescan the repo. Emit EVERY output file listed
in this stage's "Output" section using these markers:

===AA_FILE_START:<relative/path/filename.ext>===
<full file content>
===AA_FILE_END===

Use the exact relative paths from the stage's Output section (e.g. final/system-inventory.json). Emit valid JSON for .json files.

--- 00 GLOBAL RULES (apply to this stage) ---
# 00 - Global Rules

Use this file for every Application Architecture extraction stage.

## Scope

This workflow reverse engineers Application Architecture from a legacy repository and produces SDLC reverse-engineering and forward-engineering inputs.

Do not perform business architecture, security deep dive, data migration design, cloud design, or testing strategy unless a later prompt explicitly asks for it.

## Safety

- Do not modify legacy application source code.
- Do not delete files.
- Do not refactor or format the legacy application.
- Do not install heavy dependencies without approval.
- Write generated outputs only under `architecture-output/`.
- Write analyzer tooling only under `tools/application_architecture_analyzer/`.

## Evidence Rules

- Every major claim must include source evidence.
- Use file paths and line numbers where available.
- Use confidence scores.
- If evidence is missing, write `unknown`.
- Add unresolved uncertainty to `architecture-output/final/open-questions.md` or the relevant stage output.
- Do not invent modules, flows, deployment topology, cloud platform, database ownership, queue ownership, or business rules.

## Ignore Rules

Do not analyze these as architecture source:

```text
.git/
node_modules/
bin/
obj/
target/
dist/
build/
coverage/
logs/
generated/
*.min.js
*.map
compiled binaries
large generated files
```

## Process Rule

Parse first, reason second:

```text
inventory -> parsed facts -> evidence packs -> final architecture -> enterprise forward engineering -> quality review
```

Never jump directly from raw source files to final architecture.


--- STAGE PROMPT: 05-enterprise-forward-engineering-agent.md ---
# 05 - Enterprise Forward Engineering Agent

## Role

Convert final architecture outputs into enterprise forward-engineering planning inputs.

## Input

```text
architecture-output/final/
```

## Output

```text
architecture-output/final/business-capability-map.json
architecture-output/final/business-capability-map.md
architecture-output/final/module-consolidation-map.json
architecture-output/final/module-consolidation-map.md
architecture-output/final/service-boundary-options.md
architecture-output/final/migration-wave-plan.md
architecture-output/final/preserve-redesign-retire-map.md
architecture-output/final/api-contract-preservation-map.json
architecture-output/final/data-ownership-map.md
architecture-output/final/test-runtime-evidence-map.json
architecture-output/final/test-runtime-evidence-map.md
architecture-output/final/confidence-report.md
architecture-output/final/architecture-decision-inputs.md
architecture-output/final/forward-engineering-backlog.md
```

## Rules

- Do not choose a future technology stack.
- Do not claim final service boundaries.
- Treat capabilities as candidates until reviewed.
- Use preserve/redesign/review/retire decisions conservatively.
- Do not mark anything retire without usage evidence.

## Must Produce

- candidate business/application capabilities
- consolidated module candidates
- service boundary options
- migration waves
- API contract preservation map
- data ownership review
- test/runtime evidence map
- confidence report
- decision inputs for architects
- forward engineering backlog

## Quality Gate

Stop if final architecture JSON is invalid.


--- INPUT CONTEXT ---
### final/diagrams/call-flow-view.mmd
```
%% Generated from source evidence.
%% Unknown items are marked as unknown.
sequenceDiagram
    participant Client
    participant AuthenticateEndpoint
    participant SignInManager as SignInManager (Infrastructure - unknown)
    participant TokenClaimsService as ITokenClaimsService

    Client->>AuthenticateEndpoint: POST /api/authenticate
    AuthenticateEndpoint->>SignInManager: PasswordSignInAsync
    AuthenticateEndpoint->>TokenClaimsService: GetTokenAsync
    TokenClaimsService-->>Client: JWT token

    Note over Client,TokenClaimsService: FLOW-001 confirmed (confidence 0.75)

    participant BasketPage as Basket/Checkout.cshtml
    participant BasketService
    participant OrderService

    Client->>BasketPage: Submit checkout (handler unknown)
    BasketPage->>BasketService: Get basket (assumed)
    BasketPage->>OrderService: Place order (assumed)
    OrderService->>BasketService: Validate basket not empty
    Note over BasketPage,OrderService: FLOW-003 partial/low-confidence (0.45)
```

### final/diagrams/component-view.mmd
```
%% Generated from source evidence.
%% Unknown items are marked as unknown.
graph TB
    subgraph Catalog Module
        CatalogItem["CatalogItem (Entity)"]
        CatalogBrand["CatalogBrand (Entity)"]
        CatalogType["CatalogType (Entity)"]
        CatalogEndpoints["CatalogItem/Brand/Type Endpoints (PublicApi)"]
    end

    subgraph Basket Module
        Basket["Basket (Entity)"]
        BasketItem["BasketItem (Entity)"]
        BasketService["BasketService"]
    end

    subgraph Orders Module
        Order["Order (Entity)"]
        OrderItem["OrderItem (Entity)"]
        OrderService["OrderService"]
        OrderController["OrderController (Web)"]
    end

    subgraph Identity-Authentication Module
        AuthenticateEndpoint["AuthenticateEndpoint (PublicApi)"]
        UserController["UserController (Web)"]
        ManageController["ManageController (Web)"]
        TokenClaimsService["ITokenClaimsService"]
    end

    subgraph Admin-UI Module
        BlazorList["CatalogItemPage/List.razor"]
        CachedCatalogDecorator["CachedCatalogItemServiceDecorator"]
        AuthStateProvider["CustomAuthStateProvider"]
    end

    CatalogEndpoints --> CatalogItem
    BasketService --> Basket
    BasketService --> BasketItem
    OrderService --> Order
    OrderService --> OrderItem
    OrderService -.->|EmptyBasketOnCheckoutException - cross-module| BasketService
    AuthenticateEndpoint --> TokenClaimsService
    BlazorList --> CachedCatalogDecorator
    CachedCatalogDecorator -.->|inferred HTTP| CatalogEndpoints
    AuthStateProvider -.->|inferred HTTP| AuthenticateEndpoint
```

### final/diagrams/container-view.mmd
```
%% Generated from source evidence.
%% Unknown items are marked as unknown.
graph TB
    subgraph Deployable Units
        Web["Web (Microsoft.NET.Sdk.Web - Razor Pages/MVC)\nsrc/Web"]
        PublicApi["PublicApi (Microsoft.NET.Sdk.Web - JWT-secured API)\nsrc/PublicApi"]
        BlazorAdmin["BlazorAdmin (Blazor app - hosting model unknown)\nsrc/BlazorAdmin"]
    end

    subgraph Shared Libraries
        ApplicationCore["ApplicationCore (domain entities, services, interfaces)\nsrc/ApplicationCore"]
        Infrastructure["Infrastructure (data access - contents unknown)\nsrc/Infrastructure"]
        BlazorShared["BlazorShared (contents unknown)\nsrc/BlazorShared"]
    end

    Web --> ApplicationCore
    PublicApi --> ApplicationCore
    PublicApi --> Infrastructure
    BlazorAdmin -.->|inferred HTTP| PublicApi
    BlazorAdmin -.->|unknown| BlazorShared

    classDef unknown stroke-dasharray: 5 5;
    class Infrastructure,BlazorShared unknown;
```

### final/diagrams/dependency-view.mmd
```
%% Generated from source evidence.
%% Unknown items are marked as unknown.
graph LR
    PublicApi --> ApplicationCore
    PublicApi --> Infrastructure
    Web -.->|inferred| ApplicationCore
    BlazorAdmin -.->|inferred HTTP| PublicApi
    ApplicationCore -.->|direction unconfirmed| Infrastructure

    subgraph High Coupling
        ApplicationCore
    end

    classDef highcoupling fill:#f99,stroke:#900;
    class ApplicationCore highcoupling;

    classDef unknown stroke-dasharray: 5 5;
    class Infrastructure unknown;
```

### final/diagrams/system-context.mmd
```
%% Generated from source evidence.
%% Unknown items are marked as unknown.
graph TB
    User["End User / Shopper"]
    Admin["Store Administrator"]

    Web["Web (eShopOnWeb storefront - Razor Pages/MVC)"]
    PublicApi["PublicApi (Web API)"]
    BlazorAdmin["BlazorAdmin (Admin SPA)"]
    DB["Database (unknown - likely SQL Server, via Infrastructure)"]

    User -->|HTTP| Web
    Admin -->|HTTP| BlazorAdmin
    BlazorAdmin -->|HTTP - inferred| PublicApi
    Web -->|via ApplicationCore/Infrastructure - unknown direct DB access| DB
    PublicApi -->|via Infrastructure - unknown| DB

    classDef unknown stroke-dasharray: 5 5;
    class DB unknown;
```

### final/forward-engineering-input-map.md
```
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

## Recommended Modern
... [truncated]
```

### final/open-questions.md
```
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

10. **Basket module has no PublicApi (HTTP_API) entry point in evidence.** It is unknown whet
... [truncated]
```


---

## CRITICAL OUTPUT INSTRUCTION (pipeline mode)
Emit ALL files from this stage's Output section, each wrapped in
===AA_FILE_START:<path>=== / ===AA_FILE_END=== markers. The pipeline parser reads
ONLY text between these markers — output full file contents, not descriptions.

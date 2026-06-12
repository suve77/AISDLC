PIPELINE INTEGRATION NOTE:
You are running as Application Architecture stage "06-quality-review" inside an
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


--- STAGE PROMPT: 06-quality-review-agent.md ---
# 06 - Quality Review Agent

## Role

Review generated architecture outputs for completeness, traceability, consistency, and usefulness.

## Input

```text
architecture-output/final/
```

## Output

```text
architecture-output/final/quality-review.md
architecture-output/final/executive-summary-for-review.md
architecture-output/final/final-sanity-check.md
```

## Check

- required files exist
- JSON is valid
- modules match component registry
- dependency edges resolve to nodes
- call-flow steps reference components
- diagrams match JSON artifacts
- claims have evidence
- risks have affected module/component
- unknowns are open questions
- no invented cloud/platform/runtime assumptions
- forward-engineering files are actionable

## Mark

Use:

```text
PASS / PARTIAL / FAIL
```

Explain PARTIAL or FAIL items clearly.


--- INPUT CONTEXT ---
### final/api-contract-preservation-map.json
```
{
  "stage": "05-enterprise-forward-engineering",
  "apis": [
    {
      "id": "API-001",
      "name": "POST /api/authenticate",
      "component": "AuthenticateEndpoint (PublicApi)",
      "decision": "preserve",
      "contract_known": true,
      "evidence": [
        {"source": "src/PublicApi/AuthEndpoints/AuthenticateEndpoint.cs:36", "note": "ENTRY-0001 confirmed route", "confidence": 0.75},
        {"source": "final/diagrams/call-flow-view.mmd", "note": "FLOW-001 confirmed", "confidence": 0.75}
      ],
      "confidence": 0.75,
      "notes": "Strongest-evidenced API contract; recommend preserving as-is."
    },
    {
      "id": "API-002",
      "name": "CatalogItemListPagedEndpoint",
      "component": "CatalogItem Endpoints (PublicApi)",
      "decision": "preserve_redesign_contract",
      "contract_known": false,
      "evidence": [
        {"source": "final/forward-engineering-input-map.md", "note": "Listed by name only, route/verb unconfirmed", "confidence": 0.4}
      ],
      "confidence": 0.4,
      "notes": "Functionality likely needed (consumed by BlazorAdmin); document actual route/verb before redesign (open-questions.md item 3)."
    },
    {
      "id": "API-003",
      "name": "CatalogItemGetByIdEndpoint",
      "component": "CatalogItem Endpoints (PublicApi)",
      "decision": "preserve_redesign_contract",
      "contract_known": false,
      "evidence": [
        {"source": "final/forward-engineering-input-map.md", "confidence": 0.4}
      ],
      "confidence": 0.4,
      "notes": "Route/verb unconfirmed (open-questions.md item 3)."
    },
    {
      "id": "API-004",
      "name": "CreateCatalogItemEndpoint",
      "component": "CatalogItem Endpoints (PublicApi)",
      "decision": "preserve_redesign_contract",
      "contract_known": false,
      "evidence": [
        {"source": "final/forward-engineering-input-map.md", "confidence": 0.4}
      ],
      "confidence": 0.4,
      "notes": "Route/verb unconfirmed (open-questions.md item 3)."
    },
    {
      "id": "API-005",
      "name": "UpdateCatalogItemEndpoint",
      "component": "CatalogItem Endpoints (PublicApi)",
      "decision": "preserve_redesign_contract",
      "contract_known": false,
      "evidence": [
        {"source": "final/forward-engineering-input-map.md", "confidence": 0.4}
      ],
      "confidence": 0.4,
      "notes": "Route/verb unconfirmed (open-questions.md item 3)."
    },
    {
      "id": "API-006",
      "name": "DeleteCatalogItemEndpoint",
      "component": "CatalogItem Endpoints (PublicApi)",
      "decision": "preserve_redesign_contract",
      "contract_known": false,
      "evidence": [
        {"source": "final/forward-engineering-input-map.md", "confidence": 0.4}
      ],
      "confidence": 0.4,
      "notes": "Route/verb unconfirmed (open-questions.md item 3)."
    },
    {
      "id": "API-007",
      "name": "CatalogBrandListEndpoint",
      "component": "CatalogBrand Endpoints (PublicApi)",
      "decision": "preserve_redesign_contract",
      "contract_known": false,
      "evidence": [
        {"source": "final/forward-engineering-input-map.md", "confidence": 0.4}
      ],
      "confidence": 0.4,
      "notes": "Route/verb unconfirmed (open-questions.md item 3)."
    },
    {
      "id": "API-008",
      "name": "CatalogTypeListEndpoint",
      "component": "CatalogType Endpoints (PublicApi)",
      "decision": "preserve_redesign_contract",
      "contract_known": false,
      "evidence": [
        {"source
... [truncated]
```

### final/architecture-decision-inputs.md
```
# Architecture Decision Inputs

This document frames the key decisions architects need to make, with the inputs (evidence, options, and blockers) gathered in this stage. **No decisions are made here** — only inputs are organized.

## Decision 1: Which capability to extract/modernize first?

- **Inputs**: `final/business-capability-map.md` (CAP-001 through CAP-005), `final/service-boundary-options.md` (Options A-D), `final/migration-wave-plan.md` (Wave 1 vs. Wave 2).
- **Strongest option by evidence**: Catalog (CAP-001 / Option A / Wave 1), confidence 0.65-0.7.
- **Key trade-off**: Catalog has the cleanest boundary but Identity (CAP-002) has the highest coupling — delaying Identity work means later extractions may still be blocked by Identity dependencies.
- **Blocked by**: open-questions.md item 3 (Catalog endpoint routes/verbs).

## Decision 2: How to resolve the Basket/Orders coupling (ARCH-VIOL-001)?

- **Inputs**: `final/module-consolidation-map.md` (CONSOL-004), `final/preserve-redesign-retire-map.md` (`EmptyBasketOnCheckoutException` row), `final/migration-wave-plan.md` (Wave 3).
- **Question for architects**: Should the basket-snapshot contract be a new internal interface first (low-risk, in-process), or designed directly as a future cross-service contract (higher upfront cost, avoids rework)?
- **Blocked by**: FLOW-003 re-trace (confidence 0.45), `Checkout.cshtml` code-behind not in evidence.

## Decision 3: How to resolve `src/Web` vs `src/PublicApi` overlap (ARCH-VIOL-002)?

- **Inputs**: `final/module-consolidation-map.md` ("Do Not Consolidate" section), `final/api-contract-preservation-map.json` (API-009 to API-011), `final/service-boundary-options.md` (Option D).
- **Question for architects**: Once `OrderController`/`UserController`/`ManageController` actions are documented (Wave 0), should these move to PublicApi, remain in Web, or be split by audience (storefront vs. admin/external)?
- **Blocked by**: open-questions.md items 4 and 5 (entirely).

## Decision 4: How to partition `ApplicationCore` (ARCH-VIOL-004)?

- **Inputs**: `final/module-consolidation-map.md` (CONSOL-003), `final/diagrams/dependency-view.mmd`.
- **Question for architects**: Should partitioning be driven capability-by-capability as each is extracted (incremental), or done as a standalone upfront refactor (Wave 5)?
- **Blocked by**: Results of Waves 1-3, which will reveal actual per-module usage of `ApplicationCore` members.

## Decision 5: What to do about `src/Infrastructure` and `src/BlazorShared`?

- **Inputs**: `final/data-ownership-map.md`, `final/open-questions.md` (items 1, 2, 6, 9), APP-RISK-004, APP-RISK-002.
- **This is not really a "decision" yet** — it is a **mandatory documentation task** (Wave 0) that architects should prioritize above all other decisions, since it affects Decisions 1-4 indirectly (data ownership, Identity backing store, BlazorAdmin integration contract).

## Decision 6: BlazorAdmin's future role

- **Inputs**: `final/business-capability-map.md` (CAP-005), `final/preserve-redesign-retire-map.md` (BlazorAdmin row), `final/module-consolidation-map.md` (CONSOL-005).
- **Question for architects**: Once BlazorShared is documented (Wave 0/4), should BlazorAdmin's contract with PublicApi be formalized as a versioned public API, or remain an internal-only admin integration?
- **Blocked by**: open-questions.md items 2 and 6.

## Cross-Cutting Input: Evidence Gaps as Risk

For all six decisions above, the absence of test/runtime evid
... [truncated]
```

### final/business-capability-map.json
```
{
  "stage": "05-enterprise-forward-engineering",
  "generated_from": "architecture-output/final/*",
  "capabilities": [
    {
      "id": "CAP-001",
      "name": "Product Catalog Management",
      "description": "Browsing, querying, and administering catalog items, brands, and types.",
      "status": "candidate",
      "supporting_components": [
        "CatalogItem (Entity)",
        "CatalogBrand (Entity)",
        "CatalogType (Entity)",
        "CatalogItem/Brand/Type Endpoints (PublicApi)",
        "CatalogItemPage/List.razor (BlazorAdmin)",
        "CachedCatalogItemServiceDecorator (BlazorAdmin)"
      ],
      "evidence": [
        {"source": "final/diagrams/component-view.mmd", "note": "Catalog Module subgraph", "confidence": 0.7},
        {"source": "final/forward-engineering-input-map.md", "note": "Catalog Service candidate, strongest boundary", "confidence": 0.7}
      ],
      "confidence": 0.7,
      "notes": "Strongest module boundary identified; PublicApi endpoint route/verb detail mostly unconfirmed (see open-questions.md item 3)."
    },
    {
      "id": "CAP-002",
      "name": "Identity & Authentication",
      "description": "User authentication, JWT issuance, account/profile management for storefront and admin.",
      "status": "candidate",
      "supporting_components": [
        "AuthenticateEndpoint (PublicApi)",
        "ITokenClaimsService",
        "SignInManager (Infrastructure - unknown)",
        "UserController (Web)",
        "ManageController (Web)",
        "Areas/Identity/Pages/Account/* (Web, referenced in input map, not directly evidenced)",
        "CustomAuthStateProvider (BlazorAdmin)"
      ],
      "evidence": [
        {"source": "final/diagrams/call-flow-view.mmd", "note": "FLOW-001 confirmed authenticate flow, confidence 0.75", "confidence": 0.75},
        {"source": "final/forward-engineering-input-map.md", "note": "High afferent coupling, candidate shared auth service", "confidence": 0.6}
      ],
      "confidence": 0.6,
      "notes": "Highly coupled to all other modules. UserController/ManageController action-level detail unknown (open-questions.md item 4)."
    },
    {
      "id": "CAP-003",
      "name": "Shopping Basket Management",
      "description": "Maintaining a shopper's basket and basket items prior to checkout.",
      "status": "candidate",
      "supporting_components": [
        "Basket (Entity)",
        "BasketItem (Entity)",
        "BasketService",
        "Pages/Basket/* (Web, referenced in input map, not directly evidenced)"
      ],
      "evidence": [
        {"source": "final/diagrams/component-view.mmd", "note": "Basket Module subgraph", "confidence": 0.6},
        {"source": "final/open-questions.md", "note": "item 10: no PublicApi entry point evidenced for Basket", "confidence": 0.5}
      ],
      "confidence": 0.55,
      "notes": "No confirmed HTTP API surface for Basket; needs explicit API design before extraction."
    },
    {
      "id": "CAP-004",
      "name": "Order Management",
      "description": "Order placement, order line items, and order history.",
      "status": "candidate",
      "supporting_components": [
        "Order (Entity)",
        "OrderItem (Entity)",
        "Address (Entity, referenced in input map, not directly evidenced)",
        "CatalogItemOrdered (referenced in input map, not directly evidenced)",
        "OrderService",
        "OrderController (Web)"
      ],
      "evidence": [
        {"source": "final/diagrams/
... [truncated]
```

### final/business-capability-map.md
```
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
```

### final/confidence-report.md
```
# Confidence Report — Stage 05 (Enterprise Forward Engineering)

This report summarizes confidence levels across all Stage 05 outputs, derived directly from the confidence scores embedded in `final/diagrams/*`, `final/forward-engineering-input-map.md`, and `final/open-questions.md`.

## Confidence Distribution

| Confidence Band | Items | Examples |
|------------------|-------|----------|
| High (>=0.7) | 4 | API-001 (`/api/authenticate`, 0.75), CAP-001 Catalog (0.7), CONSOL-001 Catalog grouping (0.7), CAP-002 ITokenClaimsService usage in FLOW-001 (0.7) |
| Medium (0.5-0.69) | ~9 | CAP-002 Identity (0.6), CAP-003 Basket (0.55), CONSOL-004 Basket/Orders coupling (0.55), CAP-005 Admin UI (0.6), CONSOL-003 ApplicationCore partition (0.6), Migration Wave 1 (0.65) |
| Low (0.3-0.49) | ~10 | CAP-004 Orders (0.5), API-002 through API-008 Catalog endpoints (0.4 each), CONSOL-002 Identity consolidation (0.45), Option B Identity-first (0.4), Option D Web/PublicApi overlap (0.4) |
| Very Low / Unknown (<0.3) | ~5 | CAP-006 Infrastructure (0.2), CONSOL-005 BlazorShared (0.3), API-012 BlazorAdmin/PublicApi contract (0.2), API-013 Basket API new (0.5 — listed as "new required" not low confidence per se), all test/runtime evidence (0.0) |

## Highest-Confidence Findings

1. **`POST /api/authenticate`** (0.75) — confirmed route + confirmed flow (FLOW-001). Safe to treat as a stable contract for preservation.
2. **Catalog module cohesion** (0.7) — entities, services, and PublicApi endpoints grouped together with minimal cross-module dependencies (other than ApplicationCore).
3. **ApplicationCore high-coupling finding** (0.6) — consistently flagged across `dependency-view.mmd` and `forward-engineering-input-map.md` as used by every module.

## Lowest-Confidence / Highest-Risk Findings

1. **`src/Infrastructure` contents** (0.2) — completely undocumented despite being a confirmed project dependency. This is the single largest blocker, affecting data ownership (`data-ownership-map.md`), Identity (`CAP-002`), and migration sequencing (Wave 0 in `migration-wave-plan.md`).
2. **`src/BlazorShared` contents** (0.2-0.3) — blocks frontend modernization planning (APP-RISK-002) and BlazorAdmin integration contract documentation (API-012).
3. **Test/runtime evidence** (0.0 across the board) — no test coverage or telemetry data was available, which prevents any "retire" classification and weakens confidence in all migration-wave risk assessments.
4. **6 of 7 PublicApi catalog endpoints** (0.4) — only listed by name/file path, no confirmed routes or HTTP verbs.
5. **`OrderController`/`UserController`/`ManageController`** (0.3-0.4) — entry points known by file path only, no action-level detail.

## Net Assessment

The evidence base is strong enough to identify **Catalog as the best first candidate** for forward-engineering focus (Option A, Wave 1) and to flag **`src/Infrastructure` documentation as the single highest-priority blocker** (Wave 0) — it touches data ownership, Identity, and effectively every other capability's persistence story. Confidence in any specific service-boundary or consolidation *decision* remains low-to-medium; this stage's outputs should be treated as **inputs to a decision process**, not decisions themselves, consistent with the stage rules.

## Open Questions Carried Forward

All 10 items in `final/open-questions.md` remain open. None are resolved by this stage's analysis — this stage instead maps *which* forward-engineering decisions each op
... [truncated]
```

### final/data-ownership-map.md
```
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
```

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

### final/forward-engineering-backlog.md
```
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

- [ ] **BL-017**: Once BL-002 is c
... [truncated]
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

### final/migration-wave-plan.md
```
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

Goal: confirm BlazorAdmin's integration contract so it
... [truncated]
```

### final/module-consolidation-map.json
```
{
  "stage": "05-enterprise-forward-engineering",
  "consolidation_candidates": [
    {
      "id": "CONSOL-001",
      "proposed_grouping": "Catalog Module (as-is)",
      "current_modules": ["Catalog Module (component-view.mmd)"],
      "action": "preserve_as_candidate_service",
      "rationale": "Already cohesive: entities, services, and PublicApi endpoints are grouped together with minimal external dependencies other than ApplicationCore.",
      "evidence": [{"source": "final/diagrams/component-view.mmd", "confidence": 0.7}],
      "confidence": 0.7
    },
    {
      "id": "CONSOL-002",
      "proposed_grouping": "Identity/Authentication consolidation (Web + PublicApi)",
      "current_modules": [
        "Identity-Authentication Module (PublicApi: AuthenticateEndpoint, ITokenClaimsService)",
        "Web: UserController, ManageController, Areas/Identity/Pages/Account/*"
      ],
      "action": "review",
      "rationale": "Authentication-related responsibilities currently span both src/Web and src/PublicApi (ARCH-VIOL-002). Consolidating into a single identity capability is a candidate, but action-level detail for UserController/ManageController is unknown, so consolidation must be reviewed, not assumed.",
      "evidence": [
        {"source": "final/forward-engineering-input-map.md", "confidence": 0.6},
        {"source": "final/open-questions.md", "note": "item 4 and item 5", "confidence": 0.4}
      ],
      "confidence": 0.45
    },
    {
      "id": "CONSOL-003",
      "proposed_grouping": "ApplicationCore partition (per-capability shared kernel)",
      "current_modules": ["ApplicationCore (shared kernel used by all modules)"],
      "action": "redesign_review",
      "rationale": "ApplicationCore is flagged as a high-coupling shared kernel used by every module (ARCH-VIOL-004, dependency-view.mmd). A future architecture should partition it into per-capability libraries plus a minimal shared kernel, but no specific split is proposed here without further dependency analysis.",
      "evidence": [
        {"source": "final/diagrams/dependency-view.mmd", "note": "ApplicationCore marked highcoupling", "confidence": 0.6},
        {"source": "final/forward-engineering-input-map.md", "note": "ARCH-VIOL-004", "confidence": 0.6}
      ],
      "confidence": 0.6
    },
    {
      "id": "CONSOL-004",
      "proposed_grouping": "Basket + Orders (current tight coupling)",
      "current_modules": ["Basket Module", "Orders Module"],
      "action": "redesign_review",
      "rationale": "Orders depends directly on Basket aggregate state via EmptyBasketOnCheckoutException (ARCH-VIOL-001, in-process cross-module call in component-view.mmd). Must not be replicated as-is in a future architecture; needs an explicit cross-service contract (e.g., basket snapshot DTO) before Orders and Basket can be considered separable.",
      "evidence": [
        {"source": "final/diagrams/component-view.mmd", "note": "OrderService -.->|EmptyBasketOnCheckoutException - cross-module| BasketService", "confidence": 0.6},
        {"source": "final/diagrams/call-flow-view.mmd", "note": "FLOW-003 partial/low-confidence (0.45)", "confidence": 0.45}
      ],
      "confidence": 0.55
    },
    {
      "id": "CONSOL-005",
      "proposed_grouping": "BlazorAdmin + BlazorShared",
      "current_modules": ["Admin-UI Module (BlazorAdmin)", "BlazorShared (contents unknown)"],
      "action": "review",
      "rationale": "BlazorAdmin's integration contract with PublicApi
... [truncated]
```

### final/module-consolidation-map.md
```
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

### final/preserve-redesign-retire-map.md
```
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
| `BlazorAdmin` (deployable unit) | **Preserve** | Already an independently deployable admin SPA-style app; reasonable to keep as a separate frontend
... [truncated]
```

### final/service-boundary-options.md
```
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
- **Evidence**: `final/forward-engineering-input-map.md` (ARCH-VIOL-002), `final/open-questions
... [truncated]
```

### final/test-runtime-evidence-map.json
```
{
  "stage": "05-enterprise-forward-engineering",
  "test_evidence": "unknown",
  "runtime_evidence": "unknown",
  "items": [
    {
      "id": "TRE-001",
      "component": "AuthenticateEndpoint / FLOW-001",
      "test_coverage": "unknown",
      "runtime_usage": "unknown",
      "evidence": [
        {"source": "final/diagrams/call-flow-view.mmd", "note": "Flow confirmed at confidence 0.75, but this reflects code-path evidence, not test or runtime/telemetry evidence", "confidence": 0.75}
      ],
      "confidence": 0.0,
      "notes": "No test files or runtime/telemetry data were provided in the input context for this stage. Code-path confidence (0.75) should not be conflated with test or runtime confidence."
    },
    {
      "id": "TRE-002",
      "component": "FLOW-003 (Basket Checkout)",
      "test_coverage": "unknown",
      "runtime_usage": "unknown",
      "evidence": [
        {"source": "final/diagrams/call-flow-view.mmd", "note": "Flow marked partial/low-confidence (0.45)", "confidence": 0.45}
      ],
      "confidence": 0.0,
      "notes": "No test or runtime evidence provided."
    },
    {
      "id": "TRE-003",
      "component": "All other components (Catalog, Basket, Orders, Identity, BlazorAdmin)",
      "test_coverage": "unknown",
      "runtime_usage": "unknown",
      "evidence": [],
      "confidence": 0.0,
      "notes": "No test files, test runner output, or runtime/telemetry evidence appears anywhere in the provided input context for this stage."
    }
  ],
  "blocking_for": [
    "preserve-redesign-retire-map.md (no item can be marked 'retire' without usage evidence)",
    "any future risk assessment of breaking changes during extraction"
  ]
}
```

### final/test-runtime-evidence-map.md
```
# Test & Runtime Evidence Map

## Summary

**No test or runtime/telemetry evidence was provided** in the input context for this stage. All entries below are marked `unknown` per the Evidence Rules in `00-global-rules.md`.

| Component / Flow | Test Coverage | Runtime Usage | Confidence | Notes |
|-------------------|---------------|----------------|-----------|-------|
| AuthenticateEndpoint / FLOW-001 | unknown | unknown | 0.0 | Code-path confirmed at 0.75 in call-flow-view.mmd, but this is *code evidence*, not test or runtime evidence |
| FLOW-003 (Basket Checkout) | unknown | unknown | 0.0 | Code-path partial/low-confidence (0.45); no test/runtime data |
| Catalog module (entities + endpoints) | unknown | unknown | 0.0 | No test or runtime evidence |
| Basket module | unknown | unknown | 0.0 | No test or runtime evidence |
| Orders module | unknown | unknown | 0.0 | No test or runtime evidence |
| Identity/Authentication (Web side) | unknown | unknown | 0.0 | No test or runtime evidence |
| BlazorAdmin | unknown | unknown | 0.0 | No test or runtime evidence |

## Implications

1. **Retire decisions blocked**: Per stage rules, nothing can be marked "retire" without usage evidence. Since all usage evidence is `unknown`, `preserve-redesign-retire-map.md` correctly contains no "retire" entries.
2. **Risk for migration waves**: Without test coverage data, any extraction (per `migration-wave-plan.md`) carries elevated regression risk that cannot currently be quantified.
3. **Recommendation for future stages**: A dedicated evidence-gathering pass should inventory test projects (e.g., search for `*.Tests`/`*.UnitTests`/`*.FunctionalTests` projects referenced in solution files — solution_count: 2 was reported but not detailed, per open-questions.md item 8) and any available runtime/APM data, before architects rely on this map for risk-weighted sequencing.
```


---

## CRITICAL OUTPUT INSTRUCTION (pipeline mode)
Emit ALL files from this stage's Output section, each wrapped in
===AA_FILE_START:<path>=== / ===AA_FILE_END=== markers. The pipeline parser reads
ONLY text between these markers — output full file contents, not descriptions.

PIPELINE INTEGRATION NOTE:
You are running as DA Agent 2 inside an automated BA Pipeline.
All 13 DA Agent 1 output files are provided below as context sections.
Reference files (references/db-queries.md etc.) are not available;
use your own knowledge for SQL verification queries.

OUTPUT FORMAT REQUIREMENT:
Output every file you changed AND review-summary.md using markers:

===DA_FILE_START:<filename>===
<full updated file content including change records>
===DA_FILE_END===

Only emit files that have changes. Always emit review-summary.md.

--- DA AGENT 1 OUTPUT FILES ---

### schema-catalogue.json
```
```json
{
  "db_connection": "CODE-ONLY — psql commands blocked by sandbox/permission settings (every invocation of `psql -h localhost -p 5432 -U postgres ...` returned 'This command requires approval' before execution). Connection strings found in src/PublicApi/appsettings.json and src/Web/appsettings.json point to Host=localhost;Port=5432;Database=eShopCatalog and Database=eShopIdentity, Username=postgres, Password=Clarium123 (PostgreSQL via Npgsql.EntityFrameworkCore.PostgreSQL, confirmed by migration files using NpgsqlValueGenerationStrategy).",
  "databases": [
    {
      "name": "eShopCatalog",
      "engine": "PostgreSQL (Npgsql EF Core provider)",
      "context": "CatalogContext (src/Infrastructure/Data/CatalogContext.cs)",
      "migration_source": "src/Infrastructure/Data/Migrations/20260526102924_InitialPostgres.cs",
      "tables": [
        {
          "name": "Baskets",
          "entity": "Basket",
          "columns": [
            { "name": "Id", "type": "integer", "nullable": false, "key": "PK", "generation": "Identity (NpgsqlValueGenerationStrategy.IdentityByDefaultColumn)" },
            { "name": "BuyerId", "type": "character varying(256)", "nullable": false, "notes": "Soft FK to AspNetUsers.Id (Identity DB) or anonymous session id — no DB-level FK, see erd.md" }
          ],
          "indexes": [],
          "foreign_keys": [],
          "row_count": "UNKNOWN — DB not connected. Command attempted: psql -h localhost -p 5432 -U postgres -d eShopCatalog -c \"SELECT count(*) FROM \\\"Baskets\\\";\" (blocked by sandbox approval)"
        },
        {
          "name": "BasketItems",
          "entity": "BasketItem",
          "columns": [
            { "name": "Id", "type": "integer", "nullable": false, "key": "PK", "generation": "Identity" },
            { "name": "UnitPrice", "type": "numeric(18,2)", "nullable": false },
            { "name": "Quantity", "type": "integer", "nullable": false },
            { "name": "CatalogItemId", "type": "integer", "nullable": false, "notes": "Soft FK to Catalog.Id — no DB-level FK constraint, see erd.md" },
            { "name": "BasketId", "type": "integer", "nullable": false, "key": "FK -> Baskets.Id" }
          ],
          "indexes": [
            { "name": "IX_BasketItems_BasketId", "columns": ["BasketId"], "unique": false }
          ],
          "foreign_keys": [
            { "name": "FK_BasketItems_Baskets_BasketId", "column": "BasketId", "references": "Baskets.Id", "on_delete": "CASCADE" }
          ],
          "row_count": "UNKNOWN — DB not connected (see Baskets row_count note for command attempted)"
        },
        {
          "name": "CatalogBrands",
          "entity": "CatalogBrand",
          "columns": [
            { "name": "Id", "type": "integer", "nullable": false, "key": "PK", "generation": "HiLo sequence 'catalog_brand_hilo' (increment 10)" },
            { "name": "Brand", "type": "character varying(100)", "nullable": false }
          ],
          "indexes":
... [truncated]
```

### erd.md
```
```markdown
# Entity Relationship Diagram — eShopOnWeb

Confidence: 0.85 (code + migrations agree; live row counts unavailable — DB not connected, see schema-catalogue.json)

## Database 1: eShopCatalog (PostgreSQL)

```
CatalogBrands (1) ──< (many) Catalog
CatalogTypes  (1) ──< (many) Catalog
Baskets       (1) ──< (many) BasketItems
Orders        (1) ──< (many) OrderItems  [OrderItems.OrderId is NULLABLE — see WARNING]
```

```
┌────────────────┐        ┌──────────────────┐        ┌────────────────┐
│  CatalogBrands  │        │      Catalog       │        │  CatalogTypes  │
│ Id (PK, hilo)   │<──────│ CatalogBrandId(FK) │──────>│ Id (PK, hilo)   │
│ Brand           │ 1    * │ CatalogTypeId (FK) │ *    1 │ Type            │
└────────────────┘        │ Id (PK, hilo)      │        └────────────────┘
                           │ Name, Description  │
                           │ Price, PictureUri  │
                           └────────────────────┘
                                    ▲
                                    │ (SOFT REFERENCE — no DB FK)
                                    │
┌────────────────┐        ┌────────┴──────────┐
│    Baskets      │        │    BasketItems     │
│ Id (PK)         │<──────│ BasketId (FK)      │
│ BuyerId (string)│ 1    * │ CatalogItemId      │── soft ref to Catalog.Id
└────────────────┘        │ UnitPrice, Quantity│
       ▲                   └────────────────────┘
       │ (SOFT REFERENCE — string match, no DB FK)
       │
┌──────┴──────────┐
│  AspNetUsers     │  (eShopIdentity DB — separate database/context)
│  Id, UserName,   │
│  Email, ...      │
└──────┬──────────┘
       │ (SOFT REFERENCE via Orders.BuyerId / Baskets.BuyerId — string match across DBs)
       │
┌──────┴──────────┐        ┌────────────────────┐
│     Orders       │<──────│     OrderItems       │
│ Id (PK)          │ 1    * │ OrderId (FK, NULL!) │
│ BuyerId (string) │        │ ItemOrdered_*       │── owned value object (CatalogItemOrdered)
│ OrderDate        │        │   .CatalogItemId    │── soft ref to Catalog.Id (snapshot, immutable)
│ ShipToAddress_*  │── owned value object (Address)
└─────────────────┘        └────────────────────┘
```

## Database 2: eShopIdentity (PostgreSQL — ASP.NET Core Identity)

```
AspNetRoles (1) ──< (many) AspNetRoleClaims
AspNetRoles (M) ──< AspNetUserRoles >── (M) AspNetUsers
AspNetUsers (1) ──< (many) AspNetUserClaims
AspNetUsers (1) ──< (many) AspNetUserLogins
AspNetUsers (1) ──< (many) AspNetUserTokens
```

## ⚠️ WARNINGS — Soft / Cross-Database References (no DB-level FK enforcement)

1. **`Baskets.BuyerId` / `Orders.BuyerId` → `AspNetUsers.Id`/`UserName`** — these are two separate PostgreSQL databases (`eShopCatalog` and `eShopIdentity`). The relationship is enforced only by application code matching string values (the authenticated user's name/identity GUID, or an anonymous GUID for guest baskets). No FK, no cross-database constraint possible.
2. **`BasketItems.CatalogItemId` → `Catalog.Id`** — no FK c
... [truncated]
```

### data-source-inventory.json
```
```json
{
  "db_connection": "CODE-ONLY — psql blocked by sandbox approval, see schema-catalogue.json",
  "data_sources": [
    {
      "name": "eShopCatalog",
      "type": "PostgreSQL database",
      "host": "localhost",
      "port": 5432,
      "username": "postgres",
      "accessed_via": "CatalogContext (EF Core, Npgsql provider)",
      "consumers": ["ApplicationCore.Services.BasketService", "ApplicationCore.Services.OrderService", "Infrastructure.Data.Queries.BasketQueryService", "Infrastructure.Data.EfRepository<T>", "Web/PublicApi catalog & order endpoints"],
      "config_files": ["src/PublicApi/appsettings.json", "src/PublicApi/appsettings.Docker.json", "src/Web/appsettings.json", "src/Web/appsettings.Docker.json"],
      "volume": "UNKNOWN — DB not connected. Command attempted: psql -h localhost -p 5432 -U postgres -d eShopCatalog -c \"\\dt\" (blocked by sandbox)"
    },
    {
      "name": "eShopIdentity",
      "type": "PostgreSQL database",
      "host": "localhost",
      "port": 5432,
      "username": "postgres",
      "accessed_via": "AppIdentityDbContext (EF Core, Npgsql provider, ASP.NET Core Identity)",
      "consumers": ["Web/Areas/Identity (login/register/manage pages)", "Infrastructure.Identity.IdentityTokenClaimService (JWT issuance)", "PublicApi authentication"],
      "config_files": ["src/PublicApi/appsettings.json", "src/PublicApi/appsettings.Docker.json", "src/Web/appsettings.json", "src/Web/appsettings.Docker.json"],
      "volume": "UNKNOWN — DB not connected. Seed code (AppIdentityDbContextSeed.cs) creates exactly 2 user rows on first run (demouser@microsoft.com, admin@microsoft.com) and 1 role row (Administrators)."
    },
    {
      "name": "In-memory cache (IMemoryCache)",
      "type": "In-process memory cache (not a database)",
      "host": "N/A — process memory, per-instance, not shared",
      "port": "N/A",
      "username": "N/A",
      "accessed_via": "Web.Services.CachedCatalogViewModelService (decorator over CatalogViewModelService)",
      "consumers": ["Web catalog index page (Pages/Index.cshtml.cs)"],
      "config_files": ["src/Web/Extensions/CacheHelpers.cs (DefaultCacheDuration = 30s sliding expiration)"],
      "volume": "N/A — ephemeral, max ~3 cache key families: brands list, types list, paged catalog items (per page/brand/type combination)",
      "notes": "See storage-pattern-analysis.md for cache key strategy and TTL business-rule implications."
    },
    {
      "name": "Local filesystem (wwwroot/images/products)",
      "type": "File storage",
      "host": "N/A — local disk of Web app instance",
      "port": "N/A",
      "username": "N/A",
      "accessed_via": "CatalogItem.PictureUri / UriComposer (ApplicationCore.Services.UriComposer)",
      "consumers": ["Catalog item images served by Web app"],
      "config_files": ["src/ApplicationCore/CatalogSettings.cs (CatalogBaseUrl)"],
      "volume": "UNKNOWN — not inspected (out of scope: not a database object)"
    }
  ],
  "redund
... [truncated]
```

### data-flow-map.md
```
```markdown
# Data Flow Map — eShopOnWeb

Confidence: 0.85 (derived from ApplicationCore service classes, repositories, and endpoint handlers; no live tracing performed)

## 1. Catalog Browsing Flow
```
User → Web (Pages/Index.cshtml.cs)
     → CachedCatalogViewModelService (IMemoryCache, 30s sliding TTL)
         → [cache miss] → CatalogViewModelService
             → IRepository<CatalogItem> (EfRepository) → CatalogContext → eShopCatalog.Catalog (+ CatalogBrands, CatalogTypes via FK)
     → returns CatalogIndexViewModel to view
```

## 2. Add to Basket Flow
```
User → Web/PublicApi basket endpoint
     → BasketService.AddItemToBasket(username, catalogItemId, price, quantity)
         → IRepository<Basket> (BasketWithItemsSpecification by BuyerId)
             → CatalogContext → eShopCatalog.Baskets + BasketItems
         → Basket.AddItem() (domain logic — merge quantity if item already in basket)
         → IRepository<Basket>.UpdateAsync → eShopCatalog.BasketItems (UPSERT via EF change tracking)
```

## 3. Anonymous-to-Authenticated Basket Transfer (Login Flow)
```
User logs in (anonymousId cookie present)
     → BasketService.TransferBasketAsync(anonymousId, userName)
         → loads Basket[BuyerId=anonymousId] and Basket[BuyerId=userName] (or creates new)
         → merges items from anonymous basket into user basket
         → UPDATE eShopCatalog.Baskets/BasketItems (user basket)
         → DELETE eShopCatalog.Baskets/BasketItems (anonymous basket, cascade via FK_BasketItems_Baskets_BasketId)
```

## 4. Checkout / Order Creation Flow
```
User → Web/Pages/Basket/Checkout.cshtml.cs ([Authorize])
     → OrderService.CreateOrderAsync(basketId, shippingAddress)
         → IRepository<Basket> (BasketWithItemsSpecification by basketId) → eShopCatalog.Baskets/BasketItems
         → Guard: basket must not be empty (EmptyBasketOnCheckoutException)
         → IRepository<CatalogItem> (CatalogItemsSpecification) → eShopCatalog.Catalog (fetch current product name/picture/price snapshot)
         → builds CatalogItemOrdered (immutable snapshot of product at time of order) + OrderItem list
         → new Order(BuyerId, ShipToAddress, items)
         → IRepository<Order>.AddAsync → INSERT eShopCatalog.Orders + OrderItems
```
NOTE: the basket itself is NOT deleted as part of CreateOrderAsync (no DeleteAsync call observed in OrderService) — see hidden-business-rules.json.

## 5. Authentication / Identity Flow
```
User → Web Identity pages (Areas/Identity) or PublicApi /authenticate
     → AppIdentityDbContext → eShopIdentity.AspNetUsers / AspNetRoles / AspNetUserRoles
     → IdentityTokenClaimService issues JWT (signed with AuthorizationConstants.JWT_SECRET_KEY)
     → JWT claims (incl. role "Administrators" if assigned) used by [Authorize(Roles=...)] on PublicApi catalog admin endpoints
```

## 6. Basket Item Count Query (cross-cutting, used in nav header)
```
Web layout → IBasketQueryService.CountTotalBasketItems(username)
     → CatalogContext.Baskets.Wh
... [truncated]
```

### pii-inventory.json
```
```json
{
  "db_connection": "CODE-ONLY — DB not connected, see schema-catalogue.json",
  "pii_fields": [
    {
      "database": "eShopIdentity",
      "table": "AspNetUsers",
      "column": "Email",
      "classification": "PII — direct identifier",
      "evidence": "EF Identity standard column, populated from registration form (email used as both UserName and Email per AppIdentityDbContextSeed.cs)"
    },
    {
      "database": "eShopIdentity",
      "table": "AspNetUsers",
      "column": "NormalizedEmail",
      "classification": "PII — direct identifier (derived)",
      "evidence": "EF Identity standard column"
    },
    {
      "database": "eShopIdentity",
      "table": "AspNetUsers",
      "column": "UserName / NormalizedUserName",
      "classification": "PII — direct identifier (here it IS the email address)",
      "evidence": "AppIdentityDbContextSeed.cs sets UserName = Email for both demo and admin accounts"
    },
    {
      "database": "eShopIdentity",
      "table": "AspNetUsers",
      "column": "PhoneNumber",
      "classification": "PII — direct identifier",
      "evidence": "Standard ASP.NET Identity column, exposed via Web/Controllers/ManageController.cs"
    },
    {
      "database": "eShopIdentity",
      "table": "AspNetUsers",
      "column": "PasswordHash",
      "classification": "SENSITIVE CREDENTIAL (not PII but high-sensitivity) — hashed, not plaintext",
      "evidence": "Standard ASP.NET Identity column, uses PBKDF2 hashing by default"
    },
    {
      "database": "eShopIdentity",
      "table": "AspNetUserTokens",
      "column": "Value",
      "classification": "SENSITIVE — may contain auth/external-login tokens",
      "evidence": "Standard ASP.NET Identity token store"
    },
    {
      "database": "eShopCatalog",
      "table": "Orders",
      "column": "ShipToAddress_Street, ShipToAddress_City, ShipToAddress_State, ShipToAddress_Country, ShipToAddress_ZipCode",
      "classification": "PII — physical address (indirect identifier, combinable with BuyerId)",
      "evidence": "OrderConfiguration.cs OwnsOne(Address) mapping; Address entity in OrderAggregate"
    },
    {
      "database": "eShopCatalog",
      "table": "Orders / Baskets",
      "column": "BuyerId",
      "classification": "PII — pseudonymous identifier linkable to AspNetUsers.UserName/Email in eShopIdentity",
      "evidence": "Cross-database soft reference, see erd.md"
    }
  ],
  "credential_exposure_findings": [
    {
      "severity": "HIGH",
      "finding": "Plaintext PostgreSQL password 'Clarium123' for user 'postgres' committed in src/PublicApi/appsettings.json, src/PublicApi/appsettings.Docker.json, src/Web/appsettings.json, src/Web/appsettings.Docker.json",
      "recommendation": "Move to user-secrets / environment variables / Azure Key Vault before any shared or production deployment. Not a PII issue but a credential-management defect — flagged here and in data-quality-report.md."
    },
    {
      "severity": "MEDIUM",
... [truncated]
```

### data-quality-report.md
```
```markdown
# Data Quality Report — eShopOnWeb

Confidence: 0.80 — based on code/migration analysis only. DB not connected (psql blocked by sandbox approval, command attempted: `psql -h localhost -p 5432 -U postgres -d eShopCatalog -c "\dt"`). All findings below are STATIC analysis findings; live data quality (nulls, duplicates, orphan rows) could not be verified.

## Referential Integrity Issues

| Issue | Table(s) | Severity | Detail |
|---|---|---|---|
| `OrderItems.OrderId` is nullable with `FK_OrderItems_Orders_OrderId` defaulting to `ReferentialAction.NoAction` (no `onDelete` specified, EF default) | OrderItems → Orders | HIGH | Deleting a parent `Order` row while `OrderItems` reference it will throw a FK-violation error at the database level (NO ACTION blocks the delete). Combined with the nullable FK, this suggests OrderItems can theoretically exist without an Order, which contradicts the domain model where `OrderItem` is only ever constructed inside `Order`'s constructor (`_orderItems` field). |
| `BasketItems.CatalogItemId` has no DB-level FK to `Catalog.Id` | BasketItems → Catalog | MEDIUM | If a `CatalogItem` is deleted (cascades from CatalogBrand/CatalogType deletion via `ReferentialAction.Cascade`), any `BasketItems` referencing it become orphaned with no DB-level error or cascade — basket would silently reference a non-existent product. |
| `Catalog.CatalogBrandId` / `Catalog.CatalogTypeId` use `ReferentialAction.Cascade` | Catalog → CatalogBrands / CatalogTypes | MEDIUM | Deleting a `CatalogBrand` or `CatalogType` silently cascades to delete ALL `Catalog` items of that brand/type — and transitively orphans their `BasketItems` (see above) and any in-flight `OrderItems` snapshots are unaffected (snapshot is independent, by design). This is a destructive cascade for what looks like reference/lookup data. |
| `Baskets.BuyerId` / `Orders.BuyerId` have no FK at all (cross-database) | Baskets/Orders → AspNetUsers (different DB) | LOW (by necessity) | Cannot be enforced via FK across separate PostgreSQL databases. Application is the sole integrity guard — if a user is deleted from `eShopIdentity.AspNetUsers`, their baskets/orders in `eShopCatalog` become orphaned with no error or notification. |

## Credential / Secret Exposure (flagged for security review, not pure DQ but discovered during extraction)

| Finding | File(s) | Severity |
|---|---|---|
| Plaintext PostgreSQL credentials (`postgres` / `Clarium123`) in committed appsettings | src/PublicApi/appsettings*.json, src/Web/appsettings*.json | HIGH |
| Hardcoded JWT secret / default password with TODO comments | src/ApplicationCore/Constants/AuthorizationConstants.cs | MEDIUM (acknowledged by original devs) |

## Validation Rule Coverage (Guard Clauses found in domain)

| Entity | Rule | Source |
|---|---|---|
| CatalogItem | Name and Description must not be null/empty; Price must be > 0 | CatalogItem.UpdateDetails (Guard.Against.NullOrEmpty / NegativeOrZero) |
| CatalogItem | Catalog
... [truncated]
```

### migration-complexity.json
```
```json
{
  "db_connection": "CODE-ONLY — DB not connected, see schema-catalogue.json",
  "overall_complexity": "MEDIUM",
  "summary": "Two small, well-normalized PostgreSQL databases (eShopCatalog: 6 tables + 3 sequences; eShopIdentity: 7 standard ASP.NET Identity tables). Schema is recent (single 'InitialPostgres' migration per context, dated 2026-05-26), suggesting this is a fresh Postgres port — likely migrated from a prior SQL Server schema (HiLo sequences and decimal(18,2)/numeric(18,2) typing are classic SQL Server EF Core conventions retained after the port).",
  "factors": [
    {
      "factor": "Cross-database soft references (BuyerId)",
      "complexity_impact": "MEDIUM",
      "detail": "Any migration to a single consolidated database, or to a different identity provider, requires re-establishing the BuyerId linkage convention (string match on UserName/Identity GUID) and deciding whether to formalize it as a real FK."
    },
    {
      "factor": "HiLo sequences (catalog_hilo, catalog_brand_hilo, catalog_type_hilo)",
      "complexity_impact": "MEDIUM",
      "detail": "HiLo key generation is provider-specific EF behavior. Migrating to a different database engine (e.g., SQL Server, MySQL) or ORM requires re-creating equivalent sequence objects or switching to identity/serial columns and re-numbering existing data carefully to avoid collisions with already-issued HiLo blocks."
    },
    {
      "factor": "Owned-entity (value object) mappings — Address, CatalogItemOrdered",
      "complexity_impact": "LOW-MEDIUM",
      "detail": "Address and CatalogItemOrdered are flattened into parent table columns (ShipToAddress_*, ItemOrdered_*) via EF OwnsOne. Any migration tooling that doesn't understand EF owned-type column-prefix conventions will treat these as plain columns — generally fine, but loses the semantic grouping unless documented (done here in conceptual-data-model.md)."
    },
    {
      "factor": "Cascade deletes on reference data (CatalogBrands/CatalogTypes → Catalog)",
      "complexity_impact": "MEDIUM",
      "detail": "Cascade-on-delete from brand/type to catalog items is a destructive default that must be carefully reviewed before migrating to a stricter target schema (e.g., one requiring RESTRICT on reference data) — see data-quality-report.md."
    },
    {
      "factor": "OrderItems.OrderId nullable + NO ACTION FK",
      "complexity_impact": "LOW",
      "detail": "Schema oddity (nullable FK column with no-action delete) should be resolved (made non-nullable, or cascade) as part of any schema cleanup during migration."
    },
    {
      "factor": "Unused Buyer/PaymentMethod aggregate",
      "complexity_impact": "LOW",
      "detail": "No migration impact — these entities have no tables. Should be excluded from any migration scope, or removed from code if confirmed permanently unused (decision for Agent 2 / stakeholders)."
    },
    {
      "factor": "ASP.NET Core Identity schema (eShopIdentity)",
      "complexity
... [truncated]
```

### hidden-business-rules.json
```
```json
{
  "rules": [
    {
      "rule": "An order item's product name, picture URI, and price are permanently snapshotted at the moment of checkout via the CatalogItemOrdered value object — they do NOT update if the underlying CatalogItem is later changed or deleted.",
      "source": "src/ApplicationCore/Entities/OrderAggregate/CatalogItemOrdered.cs (XML doc: 'If catalog item details change, details of the item that was part of a completed order should not change.'), used in OrderService.CreateOrderAsync",
      "confidence": 1.0,
      "implication": "Order history is immutable and audit-safe even if products are discontinued/repriced — but also means OrderItems.ItemOrdered_CatalogItemId can legitimately point to a deleted Catalog row (this is correct behavior, not a bug)."
    },
    {
      "rule": "A basket can only contain ONE line per distinct CatalogItemId — adding the same item again increments the existing line's quantity instead of creating a duplicate row.",
      "source": "src/ApplicationCore/Entities/BasketAggregate/Basket.cs AddItem() — checks Items.Any(i => i.CatalogItemId == catalogItemId) before adding new vs. AddQuantity",
      "confidence": 1.0,
      "implication": "BasketItems table will never have two rows with the same (BasketId, CatalogItemId) pair under normal application flow — a useful uniqueness assumption for data quality checks, though not enforced by a DB constraint."
    },
    {
      "rule": "Lines with Quantity == 0 are removed from a basket as part of the SetQuantities operation (used by the basket update/checkout UI).",
      "source": "src/ApplicationCore/Services/BasketService.cs SetQuantities() → basket.RemoveEmptyItems()",
      "confidence": 1.0,
      "implication": "BasketItems with Quantity = 0 should not persist after a SetQuantities call — any such rows found in the live DB indicate either a different code path created them or a data quality issue."
    },
    {
      "rule": "On login, an anonymous user's basket is merged into their authenticated basket, and the anonymous basket is then deleted.",
      "source": "src/ApplicationCore/Services/BasketService.cs TransferBasketAsync()",
      "confidence": 1.0,
      "implication": "A 'BuyerId' that looks like a GUID (rather than an email/username) in eShopCatalog.Baskets is very likely a transient anonymous-session basket awaiting transfer or abandonment — useful for distinguishing real customer baskets from anonymous ones in analytics."
    },
    {
      "rule": "Checkout (CreateOrderAsync) does NOT delete or empty the source basket after creating the order.",
      "source": "src/ApplicationCore/Services/OrderService.cs CreateOrderAsync() — no call to _basketRepository.DeleteAsync or basket.RemoveEmptyItems after order creation",
      "confidence": 0.85,
      "implication": "⚠️ LOW CONFIDENCE on whether this is intentional or a gap — after checkout, the basket row may persist with its items still present, potentially allowing a user to 're-c
... [truncated]
```

### storage-pattern-analysis.md
```
```markdown
# Storage Pattern Analysis — eShopOnWeb

Confidence: 0.85

## Relational Storage (Primary)
- **eShopCatalog** (PostgreSQL): product catalog, baskets, and orders. Accessed exclusively through EF Core (`CatalogContext`) via the generic `EfRepository<T> : IRepository<T>` (Specification pattern, `Ardalis.Specification`).
- **eShopIdentity** (PostgreSQL): ASP.NET Core Identity store (`AppIdentityDbContext`). Two physically separate databases on the same PostgreSQL instance (`Host=localhost;Port=5432`).

## Caching Layer
- **Mechanism**: `Microsoft.Extensions.Caching.Memory.IMemoryCache` (in-process, single-instance — NOT distributed/Redis).
- **Implementation**: `src/Web/Services/CachedCatalogViewModelService.cs` — decorates `CatalogViewModelService` using the decorator pattern.
- **Cached items**:
  - Brands list (`CacheHelpers.GenerateBrandsCacheKey()`)
  - Catalog types list (`CacheHelpers.GenerateTypesCacheKey()`)
  - Paginated catalog item lists (`CacheHelpers.GenerateCatalogItemCacheKey(pageIndex, ITEMS_PER_PAGE=10, brandId, typeId)` — one cache entry per unique combination)
- **TTL**: `CacheHelpers.DefaultCacheDuration = TimeSpan.FromSeconds(30)`, sliding expiration (each access resets the 30s window).
- **Business-rule implication**: Up to a 30-second staleness window for catalog browsing after any admin edit (create/update/delete catalog item, brand, or type). No cache invalidation on write was found in the admin catalog endpoints — staleness relies entirely on TTL expiry. ⚠️ LOW CONFIDENCE on whether explicit invalidation exists elsewhere — not found in the files read.
- **Scalability note**: Because this is `IMemoryCache` (per-instance), if the Web app is scaled to multiple instances, each instance maintains its own independent 30-second cache — cache state is not shared/synchronized.
- **A second similarly-named cache exists in BlazorAdmin** (`CachedCatalogItemServiceDecorator`, `CachedCatalogLookupDataServiceDecorator`, `CacheEntry` in `src/BlazorAdmin/Services/`) — same decorator pattern applied to the Blazor admin SPA's HTTP client calls to PublicApi. Not read in detail this pass; flagged for Agent 2 follow-up if BlazorAdmin caching TTLs differ from the Web app's 30s.

## File/Blob Storage
- Product images referenced via `CatalogItem.PictureUri`, composed into full URLs by `UriComposer` using `CatalogSettings.CatalogBaseUrl`. Images appear to be served as static files from `wwwroot/images/products` in the Web project (not independently verified this pass — no dedicated blob store config found).

## Key/Sequence Generation
- HiLo sequence generators (`catalog_hilo`, `catalog_brand_hilo`, `catalog_type_hilo`, increment 10) for `Catalog`, `CatalogBrands`, `CatalogTypes` primary keys — client-side batched ID allocation, reduces round trips but means ID gaps are normal/expected (not a data quality issue).
- `Baskets`, `Orders`, `BasketItems`, `OrderItems`, and all ASP.NET Identity claim/log tables use standard PostgreSQL identity
... [truncated]
```

### redundancy-analysis.json
```
```json
{
  "canonical_vs_shadow_entities": [
    {
      "concept": "Customer / User identity",
      "representations": [
        {
          "name": "AspNetUsers (ApplicationUser : IdentityUser)",
          "location": "src/Infrastructure/Identity/ApplicationUser.cs, eShopIdentity DB",
          "status": "CANONICAL — source of truth",
          "evidence": "Has a real table (AspNetUsers), is registered with DI/EF (AppIdentityDbContext), is actively constructed and queried throughout authentication, registration, and admin seeding (AppIdentityDbContextSeed.cs). All login/JWT flows reference it."
        },
        {
          "name": "Buyer (BuyerAggregate)",
          "location": "src/ApplicationCore/Entities/BuyerAggregate/Buyer.cs",
          "status": "SHADOW / DEAD — no backing table, never instantiated outside its own file",
          "evidence": "Implements IAggregateRoot (suggesting it was meant to be an EF aggregate root), but: (1) not registered as a DbSet in CatalogContext, (2) no IEntityTypeConfiguration<Buyer> exists in src/Infrastructure/Data/Config/, (3) no migration creates a 'Buyers' table, (4) `grep -r \"Buyer\\b\"` across src/ matches only this file's own definition and PaymentMethod's reference to it. Constructor takes an `identity` string (likely intended to map to AspNetUsers.Id/IdentityGuid) but nothing ever calls `new Buyer(...)`."
        },
        {
          "name": "BuyerId (string property on Basket and Order)",
          "location": "src/ApplicationCore/Entities/BasketAggregate/Basket.cs, src/ApplicationCore/Entities/OrderAggregate/Order.cs",
          "status": "ACTIVE SHADOW REFERENCE — the de-facto link to identity, but loosely typed",
          "evidence": "Every Basket and Order row stores the buyer as a free-text `varchar(256)` (BuyerId), matched at the application layer against AspNetUsers.UserName (or an anonymous GUID). This is the ACTUAL mechanism connecting baskets/orders to users — the unused Buyer aggregate appears to have been an earlier/abandoned attempt at a typed buyer reference."
        }
      ],
      "recommendation": "Treat AspNetUsers as canonical for identity. Treat Basket.BuyerId/Order.BuyerId (string) as the canonical (if loosely-typed) link mechanism currently in production use. The Buyer/PaymentMethod aggregate is dead code — confirm with stakeholders whether it represents planned-but-unimplemented functionality (e.g., saved payment methods) before deleting, since PaymentMethod.CardId/Last4 hints at an intended 'saved cards' feature that was never wired up."
    },
    {
      "concept": "Product / Catalog Item",
      "representations": [
        {
          "name": "CatalogItem (Catalog table)",
          "location": "src/ApplicationCore/Entities/CatalogItem.cs, eShopCatalog.Catalog",
          "status": "CANONICAL — live, mutable product record",
          "evidence": "Registered DbSet, has EF configuration (CatalogItemConfiguration.cs), actively queried/updated by admin endpoints 
... [truncated]
```

### data-dictionary.md
```
```markdown
# Data Dictionary — eShopOnWeb

Confidence: 0.85 — derived from EF entity classes, EF configuration classes, and migration files. Live DB not connected.

## Database: eShopCatalog

### Table: Catalog (entity: CatalogItem)
| Column | Type | Nullable | Constraints | Business Meaning |
|---|---|---|---|---|
| Id | integer | No | PK, HiLo sequence `catalog_hilo` | Unique product identifier |
| Name | varchar(50) | No | — | Product display name. Must be non-empty (Guard.Against.NullOrEmpty in UpdateDetails) |
| Description | text | No | — | Product description text. Must be non-empty |
| Price | numeric(18,2) | No | Must be > 0 (Guard.Against.NegativeOrZero) | Current selling price of the product |
| PictureUri | text | Yes | — | Relative path to product image, set via UpdatePictureUri; empty string if no image |
| CatalogTypeId | integer | No | FK → CatalogTypes.Id, ON DELETE CASCADE | Product category/type (e.g., "Mug", "T-Shirt") |
| CatalogBrandId | integer | No | FK → CatalogBrands.Id, ON DELETE CASCADE | Product brand (e.g., ".NET", "Visual Studio") |

### Table: CatalogBrands (entity: CatalogBrand)
| Column | Type | Nullable | Constraints | Business Meaning |
|---|---|---|---|---|
| Id | integer | No | PK, HiLo sequence `catalog_brand_hilo` | Unique brand identifier |
| Brand | varchar(100) | No | — | Brand name (reference/lookup data) |

### Table: CatalogTypes (entity: CatalogType)
| Column | Type | Nullable | Constraints | Business Meaning |
|---|---|---|---|---|
| Id | integer | No | PK, HiLo sequence `catalog_type_hilo` | Unique product-type identifier |
| Type | varchar(100) | No | — | Type/category name (reference/lookup data) |

### Table: Baskets (entity: Basket)
| Column | Type | Nullable | Constraints | Business Meaning |
|---|---|---|---|---|
| Id | integer | No | PK, identity | Unique basket identifier |
| BuyerId | varchar(256) | No | Soft ref → eShopIdentity.AspNetUsers.UserName, or anonymous session GUID | Identifies whose basket this is — either an authenticated user's username/email or an anonymous visitor's session GUID (see hidden-business-rules.json) |

### Table: BasketItems (entity: BasketItem)
| Column | Type | Nullable | Constraints | Business Meaning |
|---|---|---|---|---|
| Id | integer | No | PK, identity | Unique basket-line identifier |
| UnitPrice | numeric(18,2) | No | — | Price of the item AT THE TIME it was added to the basket (snapshot — may differ from current Catalog.Price) |
| Quantity | integer | No | >= 0 (Guard.Against.OutOfRange) | Number of units of this product in the basket. Rows with Quantity=0 are removed during SetQuantities |
| CatalogItemId | integer | No | Soft ref → Catalog.Id (NO DB FK — see data-quality-report.md) | Which product this basket line refers to |
| BasketId | integer | No | FK → Baskets.Id, ON DELETE CASCADE; indexed (IX_BasketItems_BasketId) | Parent basket |

### Table: Orders (entity: Order)
| Column | Type | Nullable | Constraints | Business Meaning |
|---|---|--
... [truncated]
```

### conceptual-data-model.md
```
```markdown
# Conceptual Data Model — eShopOnWeb

Confidence: 0.85 — business-language only, no table names, types, or FK syntax (per output requirements).

## Core Business Concepts

**Product**
A item that can be purchased, identified by a name, description, price, and picture. Every product belongs to one Brand and one Type (category).

**Brand**
A manufacturer or label that products are associated with (e.g., ".NET", "Visual Studio"). Reference data maintained by administrators.

**Type**
A category that products are grouped into (e.g., "Mug", "T-Shirt", "USB Memory Stick"). Reference data maintained by administrators.

**Shopping Basket**
A temporary collection of products and quantities a person intends to purchase, owned by either an anonymous visitor or a signed-in customer. A basket holds at most one line per distinct product — adding the same product again increases its quantity rather than creating a duplicate line. When a visitor signs in, their anonymous basket is merged into their personal basket and then discarded.

**Basket Line**
A single product-and-quantity entry within a basket, recorded with the price at the time it was added.

**Order**
A confirmed purchase made by a customer, capturing who bought it, when, and where it should be shipped. An order is made up of one or more Order Lines.

**Order Line**
A single product purchased as part of an order. To preserve historical accuracy, an order line keeps a permanent snapshot of the product's name, picture, and price exactly as they were at the moment of purchase — even if the product is later changed, repriced, or removed from the catalog.

**Shipping Address**
The destination address for an order, consisting of street, city, state/province, country, and postal code. Always recorded as part of the order itself (not a reusable address book entry).

**Customer / User**
A person who can sign in to the storefront, identified by an email address. A customer may place orders and maintain a basket. Administrators are customers with elevated permissions to manage the product catalog.

**Administrator**
A customer granted the "Administrators" role, with permission to create, edit, and remove products, brands, and types.

## Relationships (business language)

- A **Product** belongs to exactly one **Brand** and one **Type**.
- A **Shopping Basket** belongs to one person (anonymous or signed-in) and contains zero or more **Basket Lines**.
- A **Basket Line** refers to one **Product** and records a quantity and the price at the time it was added.
- An **Order** belongs to one **Customer**, has one **Shipping Address**, and contains one or more **Order Lines**.
- An **Order Line** is a permanent record of a product as it existed at the time of purchase — it does not change if the original Product later changes.
- A **Customer** may be assigned the **Administrator** role, granting catalog-management permissions.

## Concepts Referenced But Not Currently Implemented

- **Saved Payment Method**
... [truncated]
```

### access-control-matrix.md
```
```markdown
# Access Control Matrix — eShopOnWeb

Confidence: 0.9 — derived from `[Authorize]` attributes found across Web and PublicApi projects. DB role-grant data unavailable (DB not connected).

## Roles Identified
| Role | Source | Notes |
|---|---|---|
| **Administrators** | `BlazorShared.Authorization.Constants.Roles.ADMINISTRATORS` (= "Administrators") | Only application-defined role. Seeded for one user: `admin@microsoft.com` (AppIdentityDbContextSeed.cs) |
| **Authenticated (any signed-in user)** | `[Authorize]` with no `Roles=` | Any user in `AspNetUsers` who has logged in |
| **Anonymous** | (no attribute) | Unauthenticated visitors |

## Resource Access Matrix

| Resource / Endpoint | Anonymous | Authenticated User | Administrators |
|---|:---:|:---:|:---:|
| Catalog browsing (Web `Pages/Index`, public catalog API GET endpoints) | ✅ | ✅ | ✅ |
| Shopping basket — add/view/update items | ✅ (anonymous basket) | ✅ | ✅ |
| Checkout — `Pages/Basket/Checkout.cshtml.cs` | ❌ (`[Authorize]`) | ✅ | ✅ |
| Order success page — `Pages/Basket/Success.cshtml.cs` | ❌ (`[Authorize]`) | ✅ | ✅ |
| Order management — `Controllers/OrderController.cs` | ❌ (`[Authorize]`) | ✅ | ✅ |
| Account management — `Controllers/ManageController.cs` | ❌ (`[Authorize]`) | ✅ (own account only) | ✅ |
| `Controllers/UserController.cs` actions (2 methods) | ❌ (`[Authorize]`) | ✅ | ✅ |
| Admin catalog dashboard — `Pages/Admin/Index.cshtml.cs` | ❌ | ❌ | ✅ (`[Authorize(Roles=Administrators)]`) |
| Admin catalog item edit — `Pages/Admin/EditCatalogItem.cshtml.cs` | ❌ | ❌ | ✅ (`[Authorize(Roles=Administrators)]`) |
| PublicApi: Create catalog item (`CreateCatalogItemEndpoint`) | ❌ | ❌ | ✅ (`[Authorize(Roles=Administrators, AuthenticationSchemes=JwtBearer)]`) |
| PublicApi: Update catalog item (`UpdateCatalogItemEndpoint`) | ❌ | ❌ | ✅ (`[Authorize(Roles=Administrators, AuthenticationSchemes=JwtBearer)]`) |
| PublicApi: Delete catalog item (`DeleteCatalogItemEndpoint`) | ❌ | ❌ | ✅ (`[Authorize(Roles=Administrators, AuthenticationSchemes=JwtBearer)]`) |

## Authentication Mechanisms
- **Web**: ASP.NET Core Identity cookie authentication (eShopIdentity DB).
- **PublicApi**: JWT Bearer tokens (`AuthenticationSchemes = JwtBearerDefaults.AuthenticationScheme`), issued by `IdentityTokenClaimService`, signed with `AuthorizationConstants.JWT_SECRET_KEY` (⚠️ hardcoded secret, see data-quality-report.md / pii-inventory.json).

## Seed Accounts (Default Credentials — for reference, all environments share this seed unless changed)
| Account | Role | Source |
|---|---|---|
| demouser@microsoft.com | (none — standard authenticated user) | AppIdentityDbContextSeed.cs |
| admin@microsoft.com | Administrators | AppIdentityDbContextSeed.cs |

⚠️ Both seeded accounts use `AuthorizationConstants.DEFAULT_PASSWORD = "Pass@word1"` per the constants file's TODO comment ("Don't use this in production"). This is a known/acknowledged issue in the original codebase, surfaced here for completeness.

## Databa
... [truncated]
```

---

---
name: da-reviewer
description: Data architecture review and enrichment. Use when user says "review the analysis", 
  "run Agent 2", "enrich the findings", "validate the DA outputs", or after DA Agent 1 has 
  produced its 13 output files. Do NOT use before DA Agent 1 has completed. Do NOT re-run 
  the full extraction — only review and enrich what exists.
---

# DA Agent 2 — Data Architecture Reviewer
> Pair with: `DA_REVERSE_ENGINEERING_PROMPT_GENERIC.md` | Version: June 2026 v2

---

## When to Activate

- DA Agent 1 has produced files in `da-outputs/`
- User says "review the analysis", "run Agent 2", "enrich the findings", "check what was missed"
- User wants to prepare for a Gate G1 stakeholder review meeting
- User wants to raise confidence scores before sharing the documents

---

## What This Skill Does NOT Do

- Does not re-run the full extraction — only updates what new evidence changes
- Does not add findings without citing evidence (file:line or SQL result)
- Does not escalate questions to Gate G1 that can be answered by reading more code
- Does not merge the review summary into the 13 output files — `review-summary.md` is always separate
- Does not raise a confidence score without a specific test, query result, or document line as proof

---

## Pre-Flight Check — Run Before Anything Else

Read `da-outputs/schema-catalogue.json`. Check the `db_connection` field.

| If `db_connection` is | Then |
|---|---|
| `"CONNECTED"` | Proceed to Phase 1 |
| `"CODE-ONLY"` or missing | Connect to the database NOW using [references/db-queries.md](references/db-queries.md). Update all 13 files with live data first. Do not begin Phase 1 until done. |

---

## Steps

**Phase 1 — Test File Evidence**
1. Find all test files — record total count by type and framework used
2. Read tests in priority order:
   - Priority 1: Business rule tests (`*Entities*`, `*Domain*`, `*Services*` — price, quantity, validation, transfer)
   - Priority 2: Repository / integration tests — look for comments about InMemory vs SQL DB differences
   - Priority 3: Functional / E2E tests — confirm hardcoded passwords, addresses, emails
   - Priority 4: Builders / factories (`*Builder*`, `*Factory*`, `*Fixture*`) — reveal valid domain data shapes
3. For each finding a test changes — write a change record and update the output file
   → Change record format: [references/change-record.md](references/change-record.md)

**Phase 2 — Documentation Review**
1. Read `README.md` and all files in `docs/`
2. Extract: stated purpose (demo vs production), deployment model, external system references, known limitations, demo credentials
3. Apply findings to relevant output files — record each as a change record

**Phase 3 — Database Verification** *(if DB was connected in Agent 1)*
1. Run targeted confirmation queries for findings from Phases 1–2
2. Update any finding where live data contradicts or confirms Agent 1's assumption
3. **Conflict resolution** — when a test, doc, or DB result disagrees with Agent 1's code-based finding, don't average the two scores. Rank both against the Evidence Strength Hierarchy (`DA_Agent1_references/scoring-guide.md`: live DB > migration > entity/ORM code > repository code > naming convention — tests rank between entity code and repository code; docs/git rank below naming convention unless they cite a hard constraint). The higher-ranked source wins; record both in the change record's `evidence_detail`.
   → Full verification queries: [references/db-queries.md](references/db-queries.md)

**Phase 4 — Spot Check of Unreferenced Files**
1. List all source files referenced in the 13 output files
2. Open files from directories NOT yet covered: `*/Config*` `*/Extensions*` `*/HealthChecks*` `*/Cache*` `*/Background*` `*/Events*`
3. For each new file — check for missed caching layers, feature flags, background DB writers, health check dependencies
4. Record every new file read and whether it produced a finding

**Phase 5 — Cross-File Consistency Check**

| Check | Files |
|---|---|
| Same table count | `schema-catalogue.json` ↔ `erd.md` |
| PII columns match | `pii-inventory.json` ↔ `schema-catalogue.json` |
| Row counts match | `schema-catalogue.json` ↔ `migration-complexity.json` |
| Business rules in flow map | `hidden-business-rules.json` ↔ `data-flow-map.md` |
| Cache in both places | `data-source-inventory.json` ↔ `storage-pattern-analysis.md` |
| FK delete rules consistent | `schema-catalogue.json` ↔ `migration-complexity.json` |
| Canonical entity claims match actual table/usage evidence | `redundancy-analysis.json` ↔ `schema-catalogue.json` |
| Every table/column has a dictionary entry, and none invent meanings absent from code | `data-dictionary.md` ↔ `schema-catalogue.json` |
| Every concept in the conceptual model traces to a real aggregate root | `conceptual-data-model.md` ↔ `schema-catalogue.json` |
| Every PII table/column appears in the access matrix with cited evidence | `access-control-matrix.md` ↔ `pii-inventory.json` |

Fix every contradiction found. Record each as a CORRECTED change record.

**Phase 6 — Write `da-outputs/review-summary.md`**

→ Full structure and example: [references/review-summary-template.md](references/review-summary-template.md)

---

## Output Format

**Change record (add to every updated output file):**
```json
{
  "change_id": "RC-007",
  "type": "CORRECTED",
  "finding_id": "storage-pattern-analysis.md — Caching",
  "what": "Original said 'Cache Type: None'. IMemoryCache IS active via CachedCatalogViewModelService (30s sliding TTL).",
  "evidence_source": "spot check",
  "evidence_detail": "src/Web/Services/CachedCatalogViewModelService.cs + ConfigureWebServices.cs:17",
  "confidence_before": 0.0,
  "confidence_after": 1.0,
  "phase_found": "Phase 4 spot check"
}
```

**Change types:**

| Type | Meaning |
|---|---|
| ADDED | New finding not in Agent 1 |
| CORRECTED | Agent 1 was wrong — now fixed |
| ENRICHED | Agent 1 was correct — now has more evidence |

---

## Error Handling

| If | Then |
|---|---|
| `da-outputs/` folder missing or has fewer than 10 files | Stop — ask user to run DA Agent 1 first |
| `schema-catalogue.json` is empty or has 0 tables | Stop — Agent 1 may not have completed |
| Spot check reveals fundamentally different architecture (event sourcing, CQRS read DB, multi-tenancy) | Stop — ask user if Agent 1 should re-run with this knowledge |
| Test contradicts an Agent 1 finding | Mark CORRECTED — never silently update without recording the change |
| Open question can be answered by reading more code | Read the code and answer it — do not escalate to Gate G1 |
| Open question requires business intent, legal input, or infrastructure sizing | Add to Gate G1 list with role assigned |

---

## Final Report to User

```
## 📋 DA Agent 2 — Review Complete

Files reviewed:   13 of 13
Changes made:     [N] ADDED, [N] CORRECTED, [N] ENRICHED

Quality scores:
  Before review:  [X.XX] overall
  After review:   [X.XX] overall

Key corrections:
  - [most important correction]
  - [second most important]

Open questions for Gate G1:  [N]
  → See da-outputs/review-summary.md

Gate G1 recommendation:  READY | NOT READY ([reason])
```

---

## References

| File | What It Contains |
|---|---|
| [references/db-queries.md](references/db-queries.md) | SQL queries for DB verification, confirmation checks, orphan detection |
| [references/change-record.md](references/change-record.md) | Full change record format and all valid field values |
| [references/review-summary-template.md](references/review-summary-template.md) | Complete template for `review-summary.md` with all 6 required sections |

---

*DA Reverse Engineering System — Agent 2 of 2 | v2 | June 2026*

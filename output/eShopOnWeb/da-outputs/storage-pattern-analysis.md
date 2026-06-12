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
- `Baskets`, `Orders`, `BasketItems`, `OrderItems`, and all ASP.NET Identity claim/log tables use standard PostgreSQL identity (serial-like) columns (`NpgsqlValueGenerationStrategy.IdentityByDefaultColumn`).

## No Other Storage Patterns Found
- No NoSQL/document stores, no message queues, no Redis, no blob storage SDKs, no search indexes detected in the scanned source.
```
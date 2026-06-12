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
     → CatalogContext.Baskets.Where(BuyerId == username).SelectMany(Items).Sum(Quantity)
     → single SQL aggregate query against eShopCatalog.Baskets/BasketItems (server-side SUM, not in-memory)
```

## Cross-Database Coupling
- `eShopCatalog.Baskets.BuyerId` and `eShopCatalog.Orders.BuyerId` are matched by application code against `eShopIdentity.AspNetUsers.UserName`/`Id` — there is NO database-level join; this is resolved entirely at the application layer using the authenticated principal's name/identity claim.
```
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
2. **`BasketItems.CatalogItemId` → `Catalog.Id`** — no FK constraint defined in `BasketItemConfiguration.cs` or the migration. Deleting a `Catalog` row will NOT cascade or block, leaving an orphaned basket item referencing a non-existent product.
3. **`OrderItems.ItemOrdered_CatalogItemId` → `Catalog.Id`** — intentionally a snapshot (owned value object `CatalogItemOrdered`), not a live FK. This is BY DESIGN to preserve historical order data if catalog items change/are removed (see hidden-business-rules.json).
4. **`OrderItems.OrderId` is nullable** with `FK_OrderItems_Orders_OrderId` having `onDelete: NO ACTION` (default, not Cascade) — see data-quality-report.md for the operational implication.
5. **`Buyer` / `PaymentMethod` entities** (ApplicationCore.Entities.BuyerAggregate) have NO corresponding table in either database — they are dead/shadow code. See redundancy-analysis.json.

## Cross-Database Topology

```
┌─────────────────┐         ┌──────────────────┐
│  eShopCatalog    │         │  eShopIdentity     │
│  (CatalogContext)│         │ (AppIdentityDbCtx) │
│                  │ string  │                    │
│  Baskets.BuyerId │<-------match------>│ AspNetUsers.UserName/Id │
│  Orders.BuyerId  │         │                    │
└─────────────────┘         └──────────────────┘
        ▲ both hosted on Host=localhost:5432, Username=postgres (shared PG instance, separate databases)
```
```
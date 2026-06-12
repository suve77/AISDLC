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
| CatalogItem | CatalogBrandId / CatalogTypeId must not be 0 | CatalogItem.UpdateBrand/UpdateType (Guard.Against.Zero) |
| BasketItem | Quantity must be in range [0, int.MaxValue] (i.e., non-negative) | BasketItem.SetQuantity/AddQuantity (Guard.Against.OutOfRange) |
| Order | BuyerId must not be null/empty | Order constructor (Guard.Against.NullOrEmpty) |
| Order checkout | Basket must not be empty | OrderService.CreateOrderAsync (Guard.Against.EmptyBasketOnCheckout → EmptyBasketOnCheckoutException) |
| CatalogItemOrdered | catalogItemId must be >= 1; productName/pictureUri must not be null/empty | CatalogItemOrdered constructor |

## Field-Length Constraints (potential truncation risk)

| Column | Max Length | Risk |
|---|---|---|
| Catalog.Name | 50 | Medium — long product names will fail insert (NOT truncate silently in Postgres `varchar(n)` — raises an error). Application-level validation should mirror this 50-char limit (not confirmed present). |
| OrderItems.ItemOrdered_ProductName | 50 | Same as above — snapshot of Catalog.Name, inherits same risk |
| Orders.ShipToAddress_Street | 180 | Low |
| Orders.BuyerId / Baskets.BuyerId | 256 | Low — matches AspNetUsers.UserName/Email max length (256), consistent |

## Live Data Findings
UNKNOWN — DB not connected. No row counts, null-rate analysis, or duplicate checks could be performed. Re-run Phase 2 once `psql` access is approved or DB connectivity is otherwise available.
```
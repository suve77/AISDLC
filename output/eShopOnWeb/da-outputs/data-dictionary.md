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
|---|---|---|---|---|
| Id | integer | No | PK, identity | Unique order identifier |
| BuyerId | varchar(256) | No | Non-empty (Guard.Against.NullOrEmpty), soft ref → eShopIdentity.AspNetUsers.UserName | Customer who placed the order |
| OrderDate | timestamptz | No | Defaults to DateTimeOffset.Now at construction (app-side, not DB default) | Date/time the order was placed |
| ShipToAddress_Street | varchar(180) | No | Part of owned Address value object | Shipping street address |
| ShipToAddress_City | varchar(100) | No | Part of owned Address value object | Shipping city |
| ShipToAddress_State | varchar(60) | No | Part of owned Address value object | Shipping state/province |
| ShipToAddress_Country | varchar(90) | No | Part of owned Address value object | Shipping country |
| ShipToAddress_ZipCode | varchar(18) | No | Part of owned Address value object | Shipping postal code |

### Table: OrderItems (entity: OrderItem)
| Column | Type | Nullable | Constraints | Business Meaning |
|---|---|---|---|---|
| Id | integer | No | PK, identity | Unique order-line identifier |
| ItemOrdered_CatalogItemId | integer | No | Snapshot of Catalog.Id at order time (no live FK, by design) | Which product was ordered (immutable reference) |
| ItemOrdered_ProductName | varchar(50) | No | Snapshot of Catalog.Name at order time | Product name as it appeared when ordered (won't change if product is later renamed) |
| ItemOrdered_PictureUri | text | No | Snapshot of composed picture URI at order time | Product image URL as it appeared when ordered |
| UnitPrice | numeric(18,2) | No | — | Price actually charged per unit at checkout |
| Units | integer | No | — | Quantity of this product in the order |
| OrderId | integer | Yes | FK → Orders.Id, ON DELETE NO ACTION; indexed (IX_OrderItems_OrderId) | Parent order. ⚠️ Nullable despite OrderItems only ever being created inside Order's constructor — see data-quality-report.md |

## Database: eShopIdentity (ASP.NET Core Identity — standard schema)

### Table: AspNetUsers (entity: ApplicationUser : IdentityUser)
| Column | Type | Nullable | Constraints | Business Meaning |
|---|---|---|---|---|
| Id | text | No | PK | Unique user identifier (GUID string) |
| UserName / NormalizedUserName | varchar(256) | Yes | Unique index (UserNameIndex) | Login username — set equal to Email by seed/registration convention |
| Email / NormalizedEmail | varchar(256) | Yes | Index (EmailIndex), PII | User's email address |
| EmailConfirmed | boolean | No | — | Whether the email has been verified |
| PasswordHash | text | Yes | Sensitive (hashed) | Hashed credential |
| SecurityStamp / ConcurrencyStamp | text | Yes | — | Identity framework internals (invalidate tokens on credential change) |
| PhoneNumber / PhoneNumberConfirmed | text/boolean | Yes/No | PII | Optional phone number for 2FA |
| TwoFactorEnabled | boolean | No | — | Whether 2FA is enabled |
| LockoutEnd / LockoutEnabled / AccessFailedCount | timestamptz/boolean/int | varies | — | Account lockout policy state |

### Table: AspNetRoles (entity: IdentityRole)
| Column | Type | Nullable | Constraints | Business Meaning |
|---|---|---|---|---|
| Id | text | No | PK | Unique role identifier |
| Name / NormalizedName | varchar(256) | Yes | Unique index (RoleNameIndex) | Role name — only "Administrators" is seeded |
| ConcurrencyStamp | text | Yes | — | Identity framework internals |

### Tables: AspNetRoleClaims, AspNetUserClaims, AspNetUserLogins, AspNetUserRoles, AspNetUserTokens
Standard ASP.NET Core Identity join/claims tables — store role-to-user mappings, custom claims, external login provider links, and 2FA/refresh tokens. No application-specific customization found (AppIdentityDbContext.OnModelCreating contains no overrides).

## Entities With No Table (excluded from above — see redundancy-analysis.json)
- `Buyer`, `PaymentMethod` (ApplicationCore.Entities.BuyerAggregate) — dead/shadow code, no schema presence.
```
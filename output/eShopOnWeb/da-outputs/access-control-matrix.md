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

## Database-Level Access Control
UNKNOWN — DB not connected (psql blocked by sandbox approval). Could not enumerate PostgreSQL roles/grants for `eShopCatalog` or `eShopIdentity`. Both connection strings use a single `postgres` superuser account for both databases — this means the application has unrestricted DB-level privileges (no least-privilege DB role separation observed in config).
```
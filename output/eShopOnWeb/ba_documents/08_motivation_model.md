# Business Motivation Model
## eShopOnWeb

> INFERRED from code analysis — requires business validation

### Mission (inferred)
eShopOnWeb exists to provide an online retail platform where customers can browse a product catalog, build a shopping basket (whether browsing anonymously or as a registered buyer), and complete purchases that are recorded as orders with a full snapshot of what was bought. The platform also provides administrators with tools to maintain the product catalog, ensuring customers always see accurate, valid product information.

### Business Drivers (inferred)
- **Frictionless shopping experience:** Evidence — anonymous users can build a basket without registering (Anonymous User role, Add Item to Basket process), and that basket is preserved through login (Transfer Anonymous Basket process)
- **Data integrity of product catalog:** Evidence — strict validation rules (BR001, BR002, BR003) prevent incomplete or invalid catalog entries
- **Accurate order record-keeping:** Evidence — orders capture immutable snapshots of product details (BR009) and calculate totals directly from line items (BR010), supporting accurate financial and historical records
- **Operational efficiency for administrators:** Evidence — Admin Portal Operations capability with cached catalog services to minimize repeated lookups

### Goals (inferred from processes)
| Goal | Evidence | Process |
|---|---|---|
| Allow customers to purchase without forced registration | Anonymous basket support | Add Item to Basket |
| Preserve customer shopping intent across sessions | Anonymous-to-authenticated basket merge | Transfer Anonymous Basket to Authenticated User |
| Prevent invalid or empty orders from being placed | Empty basket guard | Place Order (Checkout) |
| Maintain a clean, valid product catalog | Catalog item validation rules | Manage Catalog Items (Admin) |
| Securely identify customers and administrators | Token-based authentication with role claims | Customer Authentication |

### Constraints (extracted from rules)
| Constraint | Source Rule | Business Impact |
|---|---|---|
| Catalog item price must be greater than zero | BR001 | Prevents free or negative-priced listings from being saved |
| Catalog item name/description cannot be empty | BR001 | Ensures every product has a minimum viable listing |
| Brand and type identifiers must be valid (non-zero) | BR002, BR003 | Prevents orphaned or miscategorized catalog items |
| Basket item quantity cannot be negative | BR007 | Prevents corrupted basket totals |
| Buyer must have a linked identity | BR008 | Ensures every buyer record is tied to an authenticated account |
| Order line items must include full product snapshot | BR009 | Guarantees order history remains accurate even if catalog items later change |
| Order must be linked to a buyer | BR011 | Prevents orphaned orders |
| Checkout requires a non-empty basket | BR012 | Prevents zero-value or invalid orders from being created |
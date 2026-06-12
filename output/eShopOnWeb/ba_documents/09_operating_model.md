# Operating Model
## eShopOnWeb

> INFERRED from code analysis — requires business validation

### Organizational Roles Identified
- **Customer (Buyer):** Registered customers who browse the catalog, manage a basket, and place orders
- **Anonymous User:** Unregistered visitors who can browse and build a basket, with the option to convert to a registered Customer
- **Administrator:** Back-office staff responsible for maintaining the product catalog (items, brands, types) through a dedicated admin portal

### Decision Authority (inferred)
| Decision | Who Decides | Rule Reference |
|---|---|---|
| Whether a catalog item can be saved/updated | System (automated validation) | BR001, BR002, BR003 |
| Whether a basket item quantity is acceptable | System (automated validation) | BR007 |
| Whether checkout can proceed | System (automated guard) | BR012 |
| Whether an order can be created | System (automated validation) | BR009, BR011 |
| What products are available in the catalog | Administrator | Manage Catalog Items (Admin) process |
| What price/description a product has | Administrator | BR001 |

### Process Ownership (inferred)
| Process | Owner Role | Supporting Roles |
|---|---|---|
| Add Item to Basket | Customer / Anonymous User | System |
| Transfer Anonymous Basket to Authenticated User | Customer | System |
| Place Order (Checkout) | Customer | System |
| Customer Authentication | Customer | System |
| Manage Catalog Items (Admin) | Administrator | System |

---
> Note: Org chart and reporting lines require HR/business input.
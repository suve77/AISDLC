# Stakeholder Map
## eShopOnWeb

### Internal Stakeholders (System Users)

#### Customer (Buyer)
- **Responsibilities:** Browse catalog items, add items to basket, manage basket quantities, checkout to place orders, view order history
- **System Access:** Catalog browsing, catalog brand listings, basket management, order placement, authentication
- **Key Processes:** Add Item to Basket, Transfer Anonymous Basket to Authenticated User, Place Order (Checkout), Customer Authentication
- **Permission Level:** Standard

#### Anonymous User
- **Responsibilities:** Browse catalog items, add items to a temporary basket
- **System Access:** Catalog browsing, catalog brand listings, basket management (session-based)
- **Key Processes:** Add Item to Basket, Transfer Anonymous Basket to Authenticated User (as the source of the transfer)
- **Permission Level:** Standard

#### Administrator
- **Responsibilities:** Create, update, and delete catalog items; manage catalog brands and types; access the admin portal
- **System Access:** Admin portal (catalog item management screens), catalog item services, catalog lookup data services
- **Key Processes:** Manage Catalog Items (Admin)
- **Permission Level:** Admin

### External Stakeholders

> INFERRED — not directly visible in extracted code, but implied by the business domain

- **End Customers:** The general public purchasing goods through the storefront — represented in-system by the Customer (Buyer) and Anonymous User roles
- **Brand/Manufacturer Partners:** Suppliers whose products are represented via Catalog Brand records
- **Payment Providers:** External services associated with Buyer payment methods (not detailed in extracted rules)

---
> Note: Influence levels and org hierarchy require business validation.
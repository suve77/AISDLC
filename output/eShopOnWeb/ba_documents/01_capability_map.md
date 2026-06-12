# Business Capability Map
## eShopOnWeb

> Extracted from legacy codebase. Status: Active/Dormant per code evidence.

### L1: Catalog Management
The business can define, browse, and maintain the product catalog including items, brands, types, and pictures.

#### L2: Product Information Management
- **L3: Catalog Item Detail Maintenance** — Maintain product name, description, and price with validation `[ACTIVE]`
- **L3: Product Image Management** — Generate and store versioned product image paths `[ACTIVE]`

#### L2: Product Classification
- **L3: Brand Assignment** — Associate products with a brand/manufacturer `[ACTIVE]`
- **L3: Type Assignment** — Categorize products by type (e.g. Mug, T-Shirt) `[ACTIVE]`

#### L2: Catalog Browsing
- **L3: Catalog Lookup & Listing** — Provide paged catalog browsing for customers and admins `[ACTIVE]`

---

### L1: Basket / Shopping Cart Management
The business can let customers (anonymous or authenticated) build and maintain a shopping basket prior to checkout.

#### L2: Basket Maintenance
- **L3: Add Item to Basket** — Add products to a basket, consolidating quantities for existing items `[ACTIVE]`
- **L3: Quantity Validation** — Ensure basket item quantities are never negative `[ACTIVE]`
- **L3: Empty Item Cleanup** — Remove basket lines whose quantity has dropped to zero `[ACTIVE]`

#### L2: Basket Continuity
- **L3: Anonymous-to-Authenticated Basket Transfer** — Merge an anonymous session's basket into a logged-in customer's basket `[ACTIVE]`

---

### L1: Order Management
The business can convert a customer's basket into a confirmed order, calculate totals, and retain a snapshot of purchased items.

#### L2: Order Creation
- **L3: Checkout Validation** — Reject checkout attempts with an empty basket `[ACTIVE]`
- **L3: Order Snapshot Capture** — Record product id, name, image, and price at time of order `[ACTIVE]`
- **L3: Order-Buyer Association** — Require every order to be linked to a valid buyer `[ACTIVE]`

#### L2: Order Valuation
- **L3: Order Total Calculation** — Calculate order total as sum of unit price x quantity across all lines `[ACTIVE]`

---

### L1: Customer & Identity Management
The business can register, authenticate, and authorize customers and administrators, and associate buyers with payment methods.

#### L2: Identity & Access
- **L3: Customer Authentication** — Validate credentials and issue role-based tokens `[ACTIVE]`
- **L3: Buyer Registration** — Link a buyer record to an authenticated identity `[ACTIVE]`

#### L2: Payment Profile Management
- **L3: Payment Method Association** — Maintain payment methods linked to a buyer `[ACTIVE]`

---

### L1: Admin Portal Operations
The business can manage catalog data through a dedicated admin interface with caching and notifications.

#### L2: Catalog Administration
- **L3: Catalog Item Create/Delete** — Administrators create and remove catalog items via the admin portal `[ACTIVE]`
- **L3: Cached Catalog Refresh** — Refresh cached catalog lists after administrative changes `[ACTIVE]`

---
**Summary**
| Level | Count |
|---|---|
| L1 Capabilities | 5 |
| L2 Sub-Capabilities | 11 |
| L3 Functions | 16 |
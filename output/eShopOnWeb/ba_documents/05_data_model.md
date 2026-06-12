# Information / Data Model
## eShopOnWeb

### Core Entities

#### Catalog Item
- **Business Definition:** A product available for sale in the catalog, including its name, description, price, image, brand, and type
- **Key Attributes:** Id, Name, Description, Price, Picture (image path), Catalog Brand, Catalog Type
- **States/Lifecycle:** Not formally tracked in code (inferred: Available -> Updated -> Discontinued/Removed)
- **Relationships:**
  - Belongs to Catalog Brand
  - Belongs to Catalog Type
  - Ordered as an Order Item Snapshot
  - Added to Basket Item
- **Business Rules:** BR001, BR002, BR003, BR004

#### Catalog Type
- **Business Definition:** A classification/category of catalog products (e.g. Mug, T-Shirt)
- **Key Attributes:** Id, Type Name
- **States/Lifecycle:** Not tracked
- **Relationships:**
  - Categorizes Catalog Items
- **Business Rules:** BR003

#### Catalog Brand
- **Business Definition:** A brand/manufacturer associated with catalog products
- **Key Attributes:** Id, Brand Name
- **States/Lifecycle:** Not tracked
- **Relationships:**
  - Associated with Catalog Items
- **Business Rules:** BR002

#### Basket
- **Business Definition:** A shopping cart belonging to a customer (registered or anonymous) holding items they intend to purchase
- **Key Attributes:** Id, Buyer Id (or anonymous session id), List of Basket Items
- **States/Lifecycle:** Active -> Transferred (anonymous to authenticated) -> Converted to Order on checkout
- **Relationships:**
  - Belongs to Buyer / anonymous user
  - Has many Basket Items
  - Transferred to Order at checkout
- **Business Rules:** BR005, BR006, BR007

#### Basket Item
- **Business Definition:** A single product line within a customer's shopping basket, including the quantity and price at the time of adding
- **Key Attributes:** Id, Catalog Item reference, Unit Price, Quantity
- **States/Lifecycle:** Added -> Quantity adjusted -> Removed (if quantity reaches zero)
- **Relationships:**
  - Belongs to Basket
  - References Catalog Item
- **Business Rules:** BR005, BR006, BR007

#### Buyer
- **Business Definition:** A registered customer who has placed or can place orders, identified by their authenticated identity
- **Key Attributes:** Id, Identity Reference, Payment Methods
- **States/Lifecycle:** Registered -> Active (placing orders)
- **Relationships:**
  - Has many Payment Methods
  - Places many Orders
- **Business Rules:** BR008

#### Order
- **Business Definition:** A confirmed customer purchase, capturing the buyer, shipping address, and ordered items at time of checkout
- **Key Attributes:** Id, Buyer Id, Shipping Address, Order Items
- **States/Lifecycle:** Created (no further states tracked in extracted code)
- **Relationships:**
  - Belongs to Buyer
  - Has many Order Items
  - Ships to an Address
- **Business Rules:** BR010, BR011, BR012

#### Order Item
- **Business Definition:** A single product line within a placed order, capturing a snapshot of the product, unit price, and quantity ordered
- **Key Attributes:** Id, Item Ordered (product snapshot: catalog item id, name, image), Unit Price, Units
- **States/Lifecycle:** Created at order time as an immutable snapshot
- **Relationships:**
  - Belongs to Order
  - Snapshots a Catalog Item via the Order Item Snapshot
- **Business Rules:** BR009, BR010

---
### Entity Relationship Summary
| Entity | Relates To | Relationship Type |
|---|---|---|
| Catalog Item | Catalog Brand | Many-to-One |
| Catalog Item | Catalog Type | Many-to-One |
| Catalog Item | Basket Item | One-to-Many (referenced) |
| Catalog Item | Order Item | One-to-Many (snapshotted) |
| Basket | Basket Item | One-to-Many |
| Basket | Buyer | Many-to-One (or anonymous) |
| Buyer | Payment Method | One-to-Many |
| Buyer | Order | One-to-Many |
| Order | Order Item | One-to-Many |
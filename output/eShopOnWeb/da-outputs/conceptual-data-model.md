```markdown
# Conceptual Data Model — eShopOnWeb

Confidence: 0.85 — business-language only, no table names, types, or FK syntax (per output requirements).

## Core Business Concepts

**Product**
A item that can be purchased, identified by a name, description, price, and picture. Every product belongs to one Brand and one Type (category).

**Brand**
A manufacturer or label that products are associated with (e.g., ".NET", "Visual Studio"). Reference data maintained by administrators.

**Type**
A category that products are grouped into (e.g., "Mug", "T-Shirt", "USB Memory Stick"). Reference data maintained by administrators.

**Shopping Basket**
A temporary collection of products and quantities a person intends to purchase, owned by either an anonymous visitor or a signed-in customer. A basket holds at most one line per distinct product — adding the same product again increases its quantity rather than creating a duplicate line. When a visitor signs in, their anonymous basket is merged into their personal basket and then discarded.

**Basket Line**
A single product-and-quantity entry within a basket, recorded with the price at the time it was added.

**Order**
A confirmed purchase made by a customer, capturing who bought it, when, and where it should be shipped. An order is made up of one or more Order Lines.

**Order Line**
A single product purchased as part of an order. To preserve historical accuracy, an order line keeps a permanent snapshot of the product's name, picture, and price exactly as they were at the moment of purchase — even if the product is later changed, repriced, or removed from the catalog.

**Shipping Address**
The destination address for an order, consisting of street, city, state/province, country, and postal code. Always recorded as part of the order itself (not a reusable address book entry).

**Customer / User**
A person who can sign in to the storefront, identified by an email address. A customer may place orders and maintain a basket. Administrators are customers with elevated permissions to manage the product catalog.

**Administrator**
A customer granted the "Administrators" role, with permission to create, edit, and remove products, brands, and types.

## Relationships (business language)

- A **Product** belongs to exactly one **Brand** and one **Type**.
- A **Shopping Basket** belongs to one person (anonymous or signed-in) and contains zero or more **Basket Lines**.
- A **Basket Line** refers to one **Product** and records a quantity and the price at the time it was added.
- An **Order** belongs to one **Customer**, has one **Shipping Address**, and contains one or more **Order Lines**.
- An **Order Line** is a permanent record of a product as it existed at the time of purchase — it does not change if the original Product later changes.
- A **Customer** may be assigned the **Administrator** role, granting catalog-management permissions.

## Concepts Referenced But Not Currently Implemented

- **Saved Payment Method**: The codebase contains the seed of a concept for customers to have saved payment details (an alias, a card reference, and the last 4 digits of a card number), but this concept is not currently connected to any customer, basket, or order — it appears to be planned-but-unbuilt functionality. See redundancy-analysis.json.
```
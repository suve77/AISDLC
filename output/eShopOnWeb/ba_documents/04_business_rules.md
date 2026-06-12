# Business Rules Inventory
## eShopOnWeb

> Total Rules: 12 | Critical: 5 | High: 2 | Medium: 4 | Low: 1

### Validation Rules
| Rule ID | Business Statement | Priority | Source |
|---|---|---|---|
| BR001 | If a catalog item's name, description, or price are updated, the name and description must not be empty and the price must be greater than zero | High | CatalogItem.cs |
| BR002 | If a catalog item's brand is updated, the brand identifier must be a non-zero value | Medium | CatalogItem.cs |
| BR003 | If a catalog item's type is updated, the type identifier must be a non-zero value | Medium | CatalogItem.cs |
| BR007 | If the quantity added to a basket item is set, it must not be negative | High | BasketItem.cs |
| BR008 | If a Buyer record is created, it must be linked to a non-empty identity (user) reference | Critical | Buyer.cs |
| BR009 | If an order line item is created, the catalog item id, product name, and product image must all be present and the catalog item id must be valid | Critical | CatalogItemOrdered.cs |
| BR011 | If a new order is created, it must be associated with a non-empty buyer identifier | Critical | Order.cs |

### Calculation Rules
| Rule ID | Business Statement | Priority | Source |
|---|---|---|---|
| BR004 | If a product picture name is provided, store a versioned image path under images/products; if no picture name is provided, clear the picture reference | Low | CatalogItem.cs |
| BR005 | If a product is added to a basket and that product is already in the basket, increase the quantity of the existing item; otherwise add it as a new basket line item | Critical | Basket.cs |
| BR006 | If a basket item's quantity is zero, remove it from the basket | Medium | Basket.cs |
| BR010 | Calculate the order total as the sum of (unit price x quantity) across all order line items | Critical | Order.cs |

### Approval Rules
| Rule ID | Business Statement | Priority | Source |
|---|---|---|---|
| _(none identified)_ | | | |

### Restriction Rules
| Rule ID | Business Statement | Priority | Source |
|---|---|---|---|
| BR012 | If a customer attempts to checkout, their basket must contain at least one item, otherwise reject the checkout | Critical | GuardExtensions.cs |

---
### Config-Driven Rules
Rules whose values come from configuration (can be changed without code deployment):

| Rule ID | Parameter | Current Value | Effect |
|---|---|---|---|
| _(none identified)_ | None of the extracted rules are currently configuration-driven | N/A | All thresholds and conditions are hard-coded in application logic |
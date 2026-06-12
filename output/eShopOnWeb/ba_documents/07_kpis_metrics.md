# KPIs & Metrics
## eShopOnWeb

### Operational Metrics (extracted from code/config)
| Metric | Source | Current Threshold | Business Meaning |
|---|---|---|---|
| Catalog item price validity | BR001 (CatalogItem.UpdateDetails) | Price > 0 | Ensures no product can be listed or sold at zero or negative price |
| Catalog item completeness | BR001 (CatalogItem.UpdateDetails) | Name and description must not be empty | Ensures every catalog listing has minimum descriptive information |
| Basket item quantity validity | BR007 (BasketItem.AddQuantity) | Quantity >= 0 | Prevents negative quantities from entering basket calculations |
| Order line item completeness | BR009 (CatalogItemOrdered) | Catalog item id, product name, and image all required | Ensures every order retains a complete audit snapshot of what was purchased |

### Process Metrics
| Process | Metric | How Measured |
|---|---|---|
| Add Item to Basket | Basket consolidation rate | Proportion of "add item" actions that increase an existing line (BR005) vs. create a new line |
| Place Order (Checkout) | Empty basket rejection rate | Count of checkout attempts blocked by BR012 (empty basket guard) |
| Place Order (Checkout) | Average order value | Derived from BR010 — sum of (unit price x quantity) per order |
| Transfer Anonymous Basket | Basket transfer success rate | Proportion of logins where an anonymous basket is successfully merged |

### Business Health Indicators
- **Catalog data quality:** Frequency of validation failures on BR001/BR002/BR003 may indicate poor admin data entry practices
- **Basket abandonment vs. conversion:** Comparing baskets created vs. orders placed (BR012 enforcement point) gives a proxy for cart abandonment
- **Average basket size at checkout:** Derived from order item counts (BR009/BR010), useful for tracking upsell/cross-sell effectiveness

---
> Note: Target values and benchmarks require business input.
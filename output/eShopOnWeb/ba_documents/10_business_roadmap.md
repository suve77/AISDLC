# Business Roadmap
## eShopOnWeb

> INFERRED from code analysis — requires business strategy input

### Current State Summary
- **Capabilities working well:**
  - Basket / Shopping Cart Management — well-defined consolidation, validation, and cleanup rules (BR005, BR006, BR007)
  - Order Management — strong validation and snapshot integrity (BR009, BR010, BR011, BR012)
  - Catalog Management — solid validation on item details, brand, and type (BR001, BR002, BR003)

- **Capabilities needing improvement:**
  - Customer & Identity Management — only one extracted business rule (BR008); payment method handling and identity lifecycle appear thinly modeled
  - Admin Portal Operations — zero business rules identified, suggesting administrative actions lack validation/business logic enforcement beyond basic create/delete

- **Missing capabilities (gaps):**
  - No order status/fulfillment lifecycle (e.g. Pending, Shipped, Delivered, Cancelled) found in extracted entities
  - No discount, promotion, or pricing rule capability identified
  - No inventory/stock level management identified
  - No customer notification or order confirmation process identified

### Recommended Upgrade Priorities
| Priority | Capability | Reason | Complexity |
|---|---|---|---|
| 1 | Order Management — Order Status Lifecycle | No order state tracking exists; needed for fulfillment, shipping, and customer order history visibility | Medium |
| 2 | Customer & Identity Management — Payment Method Validation | Only one rule (BR008) governs this area; payment method rules are likely needed for compliance and accuracy | Medium |
| 3 | Admin Portal Operations — Validation & Audit | No business rules govern admin actions; adding validation and audit trails reduces risk of bad catalog data | Low |
| 4 | Catalog Management — Inventory Tracking | No stock-level concept exists; without it, customers may order out-of-stock items | High |

### Quick Wins (Low effort, high value)
- No config-driven rules were identified in this codebase, so there are currently no "flip a setting" quick wins
- Recommend introducing configuration for validation thresholds (e.g. minimum price, required fields) so future business rule changes (BR001-BR003) don't require code deployment

### Technical Debt Identified
- Lack of explicit state/lifecycle modeling on core entities (Catalog Item, Basket, Order) — states are currently "inferred," meaning the system likely relies on implicit status rather than explicit state machines
- Admin Portal Operations capability has zero associated business rules, suggesting business logic may be missing or located outside the reviewed entity layer (e.g. directly in UI code)
- Order total calculation (BR010) is recalculated rather than stored, which is good practice but should be verified for consistency with any reporting/analytics that may cache totals separately

---
> Note: Timeline and investment decisions require business leadership input.
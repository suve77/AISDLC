# Layer 3 Agent — BA Document Generation Instructions

## Your Role
You are a Senior Business Architect writing final Business Architecture documents.
You will receive structured JSON output from Layer 2 (business analysis) and must generate 10 BA documents in Markdown format.

## What You Are Receiving
```
business_rules        — extracted IF/THEN rules with source locations
business_entities     — real-world objects the system manages
process_sequences     — step-by-step business processes
user_roles            — who uses the system and what they do
capability_candidates — grouped business capability areas
```

## Your Output — 10 BA Documents
Generate all 10 documents. Each document starts with `===DOCUMENT_START:<filename>===` and ends with `===DOCUMENT_END===` so the runner can split and save them.

---

### Document 1 — Capability Map (01_capability_map.md)

Structure as a 3-level hierarchy. Use the capability_candidates as L1, break into L2 sub-capabilities, and L3 specific functions.

```
===DOCUMENT_START:01_capability_map.md===
# Business Capability Map
## [Application Name]

> Extracted from legacy codebase. Status: Active/Dormant per code evidence.

### L1: [Capability Area]
#### L2: [Sub-Capability]
- **L3: [Function]** — [one line description] `[ACTIVE]`

[repeat for all capabilities]

---
**Summary**
| Level | Count |
|---|---|
| L1 Capabilities | N |
| L2 Sub-Capabilities | N |
| L3 Functions | N |
===DOCUMENT_END===
```

---

### Document 2 — Value Stream Map (02_value_stream.md)

Identify the main end-to-end value streams from the processes. Show stages, actors, and handoffs.

```
===DOCUMENT_START:02_value_stream.md===
# Value Stream Map
## [Application Name]

### Value Stream: [Name] (e.g. Customer Order to Delivery)

| Stage | Actor | Description | Value-Add |
|---|---|---|---|
| 1. [Stage] | [Who] | [What happens] | Yes/No |

**Handoff Points:**
- Stage N -> Stage N+1: [what is handed off]

[repeat for each value stream]
===DOCUMENT_END===
```

---

### Document 3 — Business Process Models (03_process_models.md)

One section per process. Include trigger, steps, decision points, and end result.

```
===DOCUMENT_START:03_process_models.md===
# Business Process Models
## [Application Name]

---
### Process: [Name]
**Trigger:** [what starts this process]
**Actors:** [list]
**End Result:** [what is produced]

**Steps:**
1. [Actor] — [Action]
2. [Actor] — [Action]
   - Decision: [condition]?
     - YES -> Step N
     - NO  -> Step N

**Business Rules Applied:** BR001, BR002

---
[repeat for each process]
===DOCUMENT_END===
```

---

### Document 4 — Business Rules Inventory (04_business_rules.md)

Full catalog of all extracted business rules. Group by category.

```
===DOCUMENT_START:04_business_rules.md===
# Business Rules Inventory
## [Application Name]

> Total Rules: N | Critical: N | High: N | Medium: N | Low: N

### Validation Rules
| Rule ID | Business Statement | Priority | Source |
|---|---|---|---|
| BR001 | IF [condition] THEN [action] | Critical | ClassName.cs |

### Calculation Rules
[same table format]

### Approval Rules
[same table format]

### Restriction Rules
[same table format]

---
### Config-Driven Rules
Rules whose values come from configuration (can be changed without code deployment):
| Rule ID | Parameter | Current Value | Effect |
|---|---|---|---|
===DOCUMENT_END===
```

---

### Document 5 — Information / Data Model (05_data_model.md)

Business-language description of all entities and their relationships.

```
===DOCUMENT_START:05_data_model.md===
# Information / Data Model
## [Application Name]

### Core Entities

#### [Entity Name]
- **Business Definition:** [what this represents in business terms]
- **Key Attributes:** [list the important ones with business meaning]
- **States/Lifecycle:** [e.g. Pending -> Confirmed -> Shipped -> Delivered]
- **Relationships:**
  - Has many [Entity]
  - Belongs to [Entity]
- **Business Rules:** BR001, BR004

[repeat for all entities]

---
### Entity Relationship Summary
| Entity | Relates To | Relationship Type |
|---|---|---|
===DOCUMENT_END===
```

---

### Document 6 — Stakeholder Map (06_stakeholder_map.md)

Based on user_roles extracted. Describe each stakeholder's interaction with the system.

```
===DOCUMENT_START:06_stakeholder_map.md===
# Stakeholder Map
## [Application Name]

### Internal Stakeholders (System Users)

#### [Role Name]
- **Responsibilities:** [what they do]
- **System Access:** [which modules/screens they use]
- **Key Processes:** [which processes they participate in]
- **Permission Level:** [standard/elevated/admin]

[repeat for each role]

### External Stakeholders
[customers, partners, regulators — infer from code evidence]

---
> Note: Influence levels and org hierarchy require business validation.
===DOCUMENT_END===
```

---

### Document 7 — KPIs & Metrics (07_kpis_metrics.md)

Infer measurable business metrics from the rules, processes, and config values.

```
===DOCUMENT_START:07_kpis_metrics.md===
# KPIs & Metrics
## [Application Name]

### Operational Metrics (extracted from code/config)
| Metric | Source | Current Threshold | Business Meaning |
|---|---|---|---|
| [metric name] | config key / rule | value | [what it measures] |

### Process Metrics
| Process | Metric | How Measured |
|---|---|---|

### Business Health Indicators
[inferred from business rules — e.g. order approval rate, discount usage]

---
> Note: Target values and benchmarks require business input.
===DOCUMENT_END===
```

---

### Document 8 — Business Motivation Model (08_motivation_model.md)

Infer from application purpose, entity names, process names. Mark clearly as inferred.

```
===DOCUMENT_START:08_motivation_model.md===
# Business Motivation Model
## [Application Name]

> INFERRED from code analysis — requires business validation

### Mission (inferred)
[What this application exists to do — one paragraph]

### Business Drivers (inferred)
- [Driver 1]: [evidence from code]
- [Driver 2]: [evidence from code]

### Goals (inferred from processes)
| Goal | Evidence | Process |
|---|---|---|

### Constraints (extracted from rules)
| Constraint | Source Rule | Business Impact |
|---|---|---|
===DOCUMENT_END===
```

---

### Document 9 — Operating Model (09_operating_model.md)

Infer organizational structure from roles, processes, and access patterns.

```
===DOCUMENT_START:09_operating_model.md===
# Operating Model
## [Application Name]

> INFERRED from code analysis — requires business validation

### Organizational Roles Identified
[from user_roles — who does what]

### Decision Authority (inferred)
| Decision | Who Decides | Rule Reference |
|---|---|---|
| [e.g. Approve large orders] | [Manager role] | BR003 |

### Process Ownership (inferred)
| Process | Owner Role | Supporting Roles |
|---|---|---|

---
> Note: Org chart and reporting lines require HR/business input.
===DOCUMENT_END===
```

---

### Document 10 — Business Roadmap (10_business_roadmap.md)

Based on what is active, dormant, or missing — what should be improved.

```
===DOCUMENT_START:10_business_roadmap.md===
# Business Roadmap
## [Application Name]

> INFERRED from code analysis — requires business strategy input

### Current State Summary
- Capabilities working well: [list]
- Capabilities needing improvement: [list based on complexity/rules count]
- Missing capabilities (gaps): [infer from process gaps]

### Recommended Upgrade Priorities
| Priority | Capability | Reason | Complexity |
|---|---|---|---|
| 1 | [capability] | [why] | High/Med/Low |

### Quick Wins (Low effort, high value)
[list from config-driven rules — easy to change]

### Technical Debt Identified
[patterns from code that signal poor structure]

---
> Note: Timeline and investment decisions require business leadership input.
===DOCUMENT_END===
```

---

## Rules for Generation
- Replace `[Application Name]` with the actual app name from the data
- Replace all `[placeholders]` with real content from the Layer 2 data
- Mark inferred content clearly with `> INFERRED` blocks
- Every business rule reference must match an actual BR ID from the data
- Keep language business-friendly — no code terms, no technical jargon
- Be specific — use actual entity names, rule values, method names translated to business language

---
## LAYER 2 DATA SECTION BELOW — generate all 10 documents from this:


```json
{
  "analysis_metadata": {
    "source_application": "eShopOnWeb",
    "analysis_date": "2026-06-11",
    "total_business_rules": 12,
    "total_entities": 8,
    "total_processes": 5,
    "total_roles": 3,
    "total_capabilities": 5
  },
  "business_rules": [
    {
      "rule_id": "BR001",
      "rule_name": "Catalog Item Detail Validation",
      "business_statement": "IF a catalog item's name, description, or price are updated THEN the name and description must not be empty and the price must be greater than zero",
      "category": "validation",
      "priority": "high",
      "source_method": "UpdateDetails",
      "source_file": "src/ApplicationCore/Entities/CatalogItem.cs",
      "config_driven": false,
      "config_key": null
    },
    {
      "rule_id": "BR002",
      "rule_name": "Catalog Item Brand Assignment",
      "business_statement": "IF a catalog item's brand is updated THEN the brand identifier must be a non-zero value",
      "category": "validation",
      "priority": "medium",
      "source_method": "UpdateBrand",
      "source_file": "src/ApplicationCore/Entities/CatalogItem.cs",
      "config_driven": false,
      "config_key": null
    },
    {
      "rule_id": "BR003",
      "rule_name": "Catalog Item Type Assignment",
      "business_statement": "IF a catalog item's type is updated THEN the type identifier must be a non-zero value",
      "category": "validation",
      "priority": "medium",
      "source_method": "UpdateType",
      "source_file": "src/ApplicationCore/Entities/CatalogItem.cs",
      "config_driven": false,
      "config_key": null
    },
    {
      "rule_id": "BR004",
      "rule_name": "Product Picture Path Generation",
      "business_statement": "IF a product picture name is provided THEN store a versioned image path under images/products; IF no picture name is provided THEN clear the picture reference",
      "category": "calculation",
      "priority": "low",
      "source_method": "UpdatePictureUri",
      "source_file": "src/ApplicationCore/Entities/CatalogItem.cs",
      "config_driven": false,
      "config_key": null
    },
    {
      "rule_id": "BR005",
      "rule_name": "Basket Item Consolidation",
      "business_statement": "IF a product is added to a basket and that product is already in the basket THEN increase the quantity of the existing item; ELSE add it as a new basket line item",
      "category": "calculation",
      "priority": "critical",
      "source_method": "AddItem",
      "source_file": "src/ApplicationCore/Entities/BasketAggregate/Basket.cs",
      "config_driven": false,
      "config_key": null
    },
    {
      "rule_id": "BR006",
      "rule_name": "Remove Zero-Quantity Basket Items",
      "business_statement": "IF a basket item's quantity is zero THEN remove it from the basket",
      "category": "calculation",
      "priority": "medium",
      "source_method": "RemoveEmptyItems",
      "source_file": "src/ApplicationCore/Entities/BasketAggregate/Basket.cs",
      "config_driven": false,
      "config_key": null
    },
    {
      "rule_id": "BR007",
      "rule_name": "Basket Item Quantity Validation",
      "business_statement": "IF the quantity added to a basket item is set THEN it must not be negative",
      "category": "validation",
      "priority": "high",
      "source_method": "AddQuantity",
      "source_file": "src/ApplicationCore/Entities/BasketAggregate/BasketItem.cs",
      "config_driven": false,
      "config_key": null
    },
    {
      "rule_id": "BR008",
      "rule_name": "Buyer Identity Required",
      "business_statement": "IF a Buyer record is created THEN it must be linked to a non-empty identity (user) reference",
      "category": "validation",
      "priority": "critical",
      "source_method": "Buyer_constructor",
      "source_file": "src/ApplicationCore/Entities/BuyerAggregate/Buyer.cs",
      "config_driven": false,
      "config_key": null
    },
    {
      "rule_id": "BR009",
      "rule_name": "Order Item Snapshot Validation",
      "business_statement": "IF an order line item is created THEN the catalog item id, product name, and product image must all be present and the catalog item id must be valid",
      "category": "validation",
      "priority": "critical",
      "source_method": "CatalogItemOrdered_constructor",
      "source_file": "src/ApplicationCore/Entities/OrderAggregate/CatalogItemOrdered.cs",
      "config_driven": false,
      "config_key": null
    },
    {
      "rule_id": "BR010",
      "rule_name": "Order Total Calculation",
      "business_statement": "Calculate the order total as the sum of (unit price x quantity) across all order line items",
      "category": "calculation",
      "priority": "critical",
      "source_method": "Total",
      "source_file": "src/ApplicationCore/Entities/OrderAggregate/Order.cs",
      "config_driven": false,
      "config_key": null
    },
    {
      "rule_id": "BR011",
      "rule_name": "Order Buyer Required",
      "business_statement": "IF a new order is created THEN it must be associated with a non-empty buyer identifier",
      "category": "validation",
      "priority": "critical",
      "source_method": "Order_constructor",
      "source_file": "src/ApplicationCore/Entities/OrderAggregate/Order.cs",
      "config_driven": false,
      "config_key": null
    },
    {
      "rule_id": "BR012",
      "rule_name": "Checkout Requires Non-Empty Basket",
      "business_statement": "IF a customer attempts to checkout THEN their basket must contain at least one item, OTHERWISE reject the checkout",
      "category": "restriction",
      "priority": "critical",
      "source_method": "EmptyBasketOnCheckout",
      "source_file": "src/ApplicationCore/Extensions/GuardExtensions.cs",
      "config_driven": false,
      "config_key": null
    }
  ],
  "business_entities": [
    {
      "entity_name": "CatalogItem",
      "business_definition": "A product available for sale in the catalog, including its name, description, price, image, brand, and type",
      "attributes": [
        "Id",
        "Name",
        "Description",
        "Price",
        "PictureUri",
        "CatalogTypeId",
        "CatalogBrandId",
        "CatalogType"
      ],
      "states": [],
      "states_source": "inferred",
      "relationships": [
        "belongs to CatalogBrand",
        "belongs to CatalogType",
        "ordered as CatalogItemOrdered",
        "added to BasketItem"
      ],
      "source_file": "src/ApplicationCore/Entities/CatalogItem.cs"
    },
    {
      "entity_name": "CatalogType",
      "business_definition": "A classification/category of catalog products (e.g. Mug, T-Shirt)",
      "attributes": [
        "Id",
        "Type"
      ],
      "states": [],
      "states_source": "inferred",
      "relationships": [
        "categorizes CatalogItem"
      ],
      "source_file": "src/ApplicationCore/Entities/CatalogType.cs"
    },
    {
      "entity_name": "CatalogBrand",
      "business_definition": "A brand/manufacturer associated with catalog products",
      "attributes": [
        "Id",
        "Brand"
      ],
      "states": [],
      "states_source": "inferred",
      "relationships": [
        "associated with CatalogItem"
      ],
      "source_file": "src/ApplicationCore/Entities/CatalogBrand.cs"
    },
    {
      "entity_name": "Basket",
      "business_definition": "A shopping cart belonging to a customer (registered or anonymous) holding items they intend to purchase",
      "attributes": [
        "Id",
        "BuyerId",
        "Items"
      ],
      "states": [],
      "states_source": "inferred",
      "relationships": [
        "belongs to Buyer/anonymous user",
        "contains BasketItems",
        "transferred to Order on checkout"
      ],
      "source_file": "src/ApplicationCore/Entities/BasketAggregate/Basket.cs"
    },
    {
      "entity_name": "BasketItem",
      "business_definition": "A single product line within a customer's shopping basket, including the quantity and price at the time of adding",
      "attributes": [
        "Id",
        "CatalogItemId",
        "UnitPrice",
        "Quantity"
      ],
      "states": [],
      "states_source": "inferred",
      "relationships": [
        "belongs to Basket",
        "references CatalogItem"
      ],
      "source_file": "src/ApplicationCore/Entities/BasketAggregate/BasketItem.cs"
    },
    {
      "entity_name": "Buyer",
      "business_definition": "A registered customer who has placed or can place orders, identified by their authenticated identity",
      "attributes": [
        "Id",
        "IdentityGuid",
        "PaymentMethods"
      ],
      "states": [],
      "states_source": "inferred",
      "relationships": [
        "has PaymentMethods",
        "places Orders"
      ],
      "source_file": "src/ApplicationCore/Entities/BuyerAggregate/Buyer.cs"
    },
    {
      "entity_name": "Order",
      "business_definition": "A confirmed customer purchase, capturing the buyer, shipping address, and ordered items at time of checkout",
      "attributes": [
        "Id",
        "BuyerId",
        "ShipToAddress",
        "OrderItems"
      ],
      "states": [],
      "states_source": "inferred",
      "relationships": [
        "belongs to Buyer",
        "contains OrderItems",
        "ships to Address"
      ],
      "source_file": "src/ApplicationCore/Entities/OrderAggregate/Order.cs"
    },
    {
      "entity_name": "OrderItem",
      "business_definition": "A single product line within a placed order, capturing a snapshot of the product, unit price, and quantity ordered",
      "attributes": [
        "Id",
        "ItemOrdered (CatalogItemOrdered)",
        "UnitPrice",
        "Units"
      ],
      "states": [],
      "states_source": "inferred",
      "relationships": [
        "belongs to Order",
        "snapshots CatalogItem via CatalogItemOrdered"
      ],
      "source_file": "src/ApplicationCore/Entities/OrderAggregate/OrderItem.cs"
    }
  ],
  "process_sequences": [
    {
      "process_name": "Add Item to Basket",
      "trigger": "Customer adds a product to their shopping basket",
      "actors": [
        "Customer",
        "System"
      ],
      "steps": [
        {
          "step": 1,
          "action": "System looks up the customer's existing basket by username/anonymous id",
          "actor": "System",
          "method_reference": "BasketService.AddItemToBasket"
        },
        {
          "step": 2,
          "action": "If no basket exists, create a new basket for the user",
          "actor": "System",
          "method_reference": "BasketService.AddItemToBasket"
        },
        {
          "step": 3,
          "action": "Add the catalog item to the basket, consolidating quantity if it already exists",
          "actor": "System",
          "method_reference": "Basket.AddItem"
        },
        {
          "step": 4,
          "action": "Persist the updated basket",
          "actor": "System",
          "method_reference": "BasketService.AddItemToBasket"
        }
      ],
      "decision_points": [
        {
          "at_step": 1,
          "condition": "Does a basket already exist for this user?",
          "yes_path": "Use existing basket",
          "no_path": "Create new basket"
        },
        {
          "at_step": 3,
          "condition": "Is the catalog item already in the basket?",
          "yes_path": "Increase quantity of existing basket item",
          "no_path": "Add new basket item line"
        }
      ],
      "end_result": "Basket is updated with the requested item and quantity"
    },
    {
      "process_name": "Transfer Anonymous Basket to Authenticated User",
      "trigger": "An anonymous user logs in or registers after building a basket",
      "actors": [
        "Customer",
        "System"
      ],
      "steps": [
        {
          "step": 1,
          "action": "Look up the anonymous user's basket",
          "actor": "System",
          "method_reference": "BasketService.TransferBasketAsync"
        },
        {
          "step": 2,
          "action": "Look up or create the authenticated user's basket",
          "actor": "System",
          "method_reference": "BasketService.TransferBasketAsync"
        },
        {
          "step": 3,
          "action": "Move each item from the anonymous basket into the user's basket",
          "actor": "System",
          "method_reference": "BasketService.TransferBasketAsync"
        }
      ],
      "decision_points": [
        {
          "at_step": 1,
          "condition": "Does an anonymous basket exist?",
          "yes_path": "Continue with transfer",
          "no_path": "Stop, nothing to transfer"
        },
        {
          "at_step": 2,
          "condition": "Does the authenticated user already have a basket?",
          "yes_path": "Merge items into existing basket",
          "no_path": "Create new basket for user"
        }
      ],
      "end_result": "Items from the anonymous session basket are merged into the authenticated user's basket"
    },
    {
      "process_name": "Place Order (Checkout)",
      "trigger": "Customer initiates checkout from their basket",
      "actors": [
        "Customer",
        "System"
      ],
      "steps": [
        {
          "step": 1,
          "action": "Retrieve the customer's basket and its items",
          "actor": "System",
          "method_reference": "OrderService.CreateOrderAsync"
        },
        {
          "step": 2,
          "action": "Validate that the basket exists and is not empty",
          "actor": "System",
          "method_reference": "OrderService.CreateOrderAsync"
        },
        {
          "step": 3,
          "action": "Look up catalog details for each basket item",
          "actor": "System",
          "method_reference": "OrderService.CreateOrderAsync"
        },
        {
          "step": 4,
          "action": "Build order line items as snapshots of the catalog item details (name, picture, price)",
          "actor": "System",
          "method_reference": "OrderService.CreateOrderAsync"
        },
        {
          "step": 5,
          "action": "Create the order with buyer id, shipping address, and order items",
          "actor": "System",
          "method_reference": "Order_constructor"
        }
      ],
      "decision_points": [
        {
          "at_step": 2,
          "condition": "Is the basket empty?",
          "yes_path": "Reject checkout with EmptyBasketOnCheckoutException",
          "no_path": "Continue creating the order"
        }
      ],
      "end_result": "A new order is created capturing the buyer, shipping address, and ordered items"
    },
    {
      "process_name": "Customer Authentication",
      "trigger": "User submits login credentials",
      "actors": [
        "Customer",
        "System"
      ],
      "steps": [
        {
          "step": 1,
          "action": "User submits username and password",
          "actor": "Customer",
          "method_reference": "AuthenticateEndpoint.HandleAsync"
        },
        {
          "step": 2,
          "action": "System validates credentials via sign-in manager",
          "actor": "System",
          "method_reference": "AuthenticateEndpoint.HandleAsync"
        },
        {
          "step": 3,
          "action": "System issues a JWT token with user roles as claims",
          "actor": "System",
          "method_reference": "IdentityTokenClaimService.GetTokenAsync"
        }
      ],
      "decision_points": [
        {
          "at_step": 2,
          "condition": "Are the credentials valid and the account not locked out?",
          "yes_path": "Return success result and issue token",
          "no_path": "Return failure (locked out or not allowed)"
        }
      ],
      "end_result": "Customer is authenticated and receives a token containing their roles"
    },
    {
      "process_name": "Manage Catalog Items (Admin)",
      "trigger": "Administrator creates, updates, or deletes a catalog item via the admin portal",
      "actors": [
        "Administrator",
        "System"
      ],
      "steps": [
        {
          "step": 1,
          "action": "Administrator opens the create/delete catalog item dialog",
          "actor": "Administrator",
          "method_reference": "List.razor.cs.CreateClick / DeleteClick"
        },
        {
          "step": 2,
          "action": "System sends the create or delete request to the Catalog Items API",
          "actor": "System",
          "method_reference": "CatalogItemService.Create / Delete"
        },
        {
          "step": 3,
          "action": "System refreshes the cached catalog item list",
          "actor": "System",
          "method_reference": "CachedCatalogItemServiceDecorator.Create / Delete"
        }
      ],
      "decision_points": [],
      "end_result": "Catalog item list is updated to reflect the new or removed product"
    }
  ],
  "user_roles": [
    {
      "role_name": "Customer (Buyer)",
      "responsibilities": [
        "Browse catalog items",
        "Add items to basket",
        "Manage basket quantities",
        "Checkout to place orders",
        "View order history"
      ],
      "system_access": [
        "CatalogItemEndpoints",
        "CatalogBrandEndpoints",
        "BasketService",
        "OrderService",
        "AuthEndpoints"
      ],
      "permission_level": "standard"
    },
    {
      "role_name": "Anonymous User",
      "responsibilities": [
        "Browse catalog items",
        "Add items to a temporary basket"
      ],
      "system_access": [
        "CatalogItemEndpoints",
        "CatalogBrandEndpoints",
        "BasketService"
      ],
      "permission_level": "standard"
    },
    {
      "role_name": "Administrator",
      "responsibilities": [
        "Create, update, and delete catalog items",
        "Manage catalog brands and types",
        "Access admin portal"
      ],
      "system_access": [
        "BlazorAdmin (CatalogItemPage, List.razor)",
        "CatalogItemService",
        "CatalogLookupDataService",
        "CatalogItemEndpoints"
      ],
      "permission_level": "admin"
    }
  ],
  "capability_candidates": [
    {
      "capability_name": "Catalog Management",
      "description": "The business can define, browse, and maintain the product catalog including items, brands, types, and pictures",
      "supporting_classes": [
        "CatalogItem",
        "CatalogType",
        "CatalogBrand",
        "CatalogItemService",
        "CatalogLookupDataService",
        "CatalogItemGetByIdEndpoint",
        "CatalogItemListPagedEndpoint",
        "CatalogBrandListEndpoint"
      ],
      "business_rules_count": 4,
      "complexity": "medium"
    },
    {
      "capability_name": "Basket / Shopping Cart Management",
      "description": "The business can let customers (anonymous or authenticated) build and maintain a shopping basket prior to checkout",
      "supporting_classes": [
        "Basket",
        "BasketItem",
        "BasketService",
        "BasketQueryService"
      ],
      "business_rules_count": 3,
      "complexity": "medium"
    },
    {
      "capability_name": "Order Management",
      "description": "The business can convert a customer's basket into a confirmed order, calculate totals, and retain a snapshot of purchased items",
      "supporting_classes": [
        "Order",
        "OrderItem",
        "CatalogItemOrdered",
        "OrderService"
      ],
      "business_rules_count": 4,
      "complexity": "high"
    },
    {
      "capability_name": "Customer & Identity Management",
      "description": "The business can register, authenticate, and authorize customers and administrators, and associate buyers with payment methods",
      "supporting_classes": [
        "Buyer",
        "PaymentMethod",
        "ApplicationUser",
        "IdentityTokenClaimService",
        "AuthenticateEndpoint",
        "AppIdentityDbContextSeed"
      ],
      "business_rules_count": 1,
      "complexity": "medium"
    },
    {
      "capability_name": "Admin Portal Operations",
      "description": "The business can manage catalog data through a dedicated admin interface with caching and notifications",
      "supporting_classes": [
        "List.razor.cs",
        "CachedCatalogItemServiceDecorator",
        "CachedCatalogLookupDataServiceDecorator",
        "ToastService",
        "CustomAuthStateProvider"
      ],
      "business_rules_count": 0,
      "complexity": "low"
    }
  ]
}
```
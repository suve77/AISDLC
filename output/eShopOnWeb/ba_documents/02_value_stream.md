# Value Stream Map
## eShopOnWeb

### Value Stream: Customer Order to Fulfillment Capture

| Stage | Actor | Description | Value-Add |
|---|---|---|---|
| 1. Browse Catalog | Customer / Anonymous User | Customer views catalog items, brands, and types | Yes |
| 2. Build Basket | Customer / Anonymous User | Customer adds products to basket; quantities consolidated automatically | Yes |
| 3. Authenticate | Customer | Customer logs in or registers; anonymous basket is transferred to their account | Yes |
| 4. Checkout | Customer | Customer initiates checkout from their basket | Yes |
| 5. Validate Basket | System | System confirms the basket is not empty before proceeding | No |
| 6. Capture Order Snapshot | System | System builds order line items as a snapshot of catalog details (name, image, price) | Yes |
| 7. Create Order | System | System creates the order, linking it to the buyer and shipping address | Yes |

**Handoff Points:**
- Stage 2 -> Stage 3: Anonymous basket contents are handed off and merged into the authenticated user's basket
- Stage 4 -> Stage 5: Basket contents are handed off to the order creation process for validation
- Stage 6 -> Stage 7: Snapshotted order line items are handed off to order creation

---

### Value Stream: Catalog Maintenance (Administrator)

| Stage | Actor | Description | Value-Add |
|---|---|---|---|
| 1. Open Admin Portal | Administrator | Administrator accesses the BlazorAdmin catalog item management screen | No |
| 2. Create/Update/Delete Item | Administrator | Administrator submits a catalog item change | Yes |
| 3. Persist Change | System | System sends the create/delete request to the Catalog Items API | Yes |
| 4. Refresh Cache | System | System refreshes the cached catalog item list so customers see up-to-date data | Yes |

**Handoff Points:**
- Stage 2 -> Stage 3: Catalog item change request is handed off from the admin UI to the Catalog Items API
- Stage 3 -> Stage 4: Persisted change is handed off to the cache refresh mechanism
# Business Process Models
## eShopOnWeb

---
### Process: Add Item to Basket
**Trigger:** Customer adds a product to their shopping basket
**Actors:** Customer, System
**End Result:** Basket is updated with the requested item and quantity

**Steps:**
1. System — Look up the customer's existing basket by username/anonymous id
   - Decision: Does a basket already exist for this user?
     - YES -> Use existing basket, go to Step 3
     - NO  -> Step 2
2. System — Create a new basket for the user
3. System — Add the catalog item to the basket
   - Decision: Is the catalog item already in the basket?
     - YES -> Increase quantity of the existing basket item
     - NO  -> Add a new basket item line
4. System — Persist the updated basket

**Business Rules Applied:** BR005, BR007

---
### Process: Transfer Anonymous Basket to Authenticated User
**Trigger:** An anonymous user logs in or registers after building a basket
**Actors:** Customer, System
**End Result:** Items from the anonymous session basket are merged into the authenticated user's basket

**Steps:**
1. System — Look up the anonymous user's basket
   - Decision: Does an anonymous basket exist?
     - YES -> Step 2
     - NO  -> Stop, nothing to transfer
2. System — Look up or create the authenticated user's basket
   - Decision: Does the authenticated user already have a basket?
     - YES -> Merge items into existing basket
     - NO  -> Create new basket for user
3. System — Move each item from the anonymous basket into the user's basket

**Business Rules Applied:** BR005

---
### Process: Place Order (Checkout)
**Trigger:** Customer initiates checkout from their basket
**Actors:** Customer, System
**End Result:** A new order is created capturing the buyer, shipping address, and ordered items

**Steps:**
1. System — Retrieve the customer's basket and its items
2. System — Validate that the basket exists and is not empty
   - Decision: Is the basket empty?
     - YES -> Reject checkout with an "empty basket" error
     - NO  -> Step 3
3. System — Look up catalog details for each basket item
4. System — Build order line items as snapshots of the catalog item details (name, picture, price)
5. System — Create the order with buyer id, shipping address, and order items

**Business Rules Applied:** BR009, BR010, BR011, BR012

---
### Process: Customer Authentication
**Trigger:** User submits login credentials
**Actors:** Customer, System
**End Result:** Customer is authenticated and receives a token containing their roles

**Steps:**
1. Customer — Submit username and password
2. System — Validate credentials via sign-in manager
   - Decision: Are the credentials valid and the account not locked out?
     - YES -> Return success result and issue token, go to Step 3
     - NO  -> Return failure (locked out or not allowed)
3. System — Issue a token containing the user's roles

**Business Rules Applied:** BR008

---
### Process: Manage Catalog Items (Admin)
**Trigger:** Administrator creates, updates, or deletes a catalog item via the admin portal
**Actors:** Administrator, System
**End Result:** Catalog item list is updated to reflect the new or removed product

**Steps:**
1. Administrator — Open the create/delete catalog item dialog
2. System — Send the create or delete request to the Catalog Items API
3. System — Refresh the cached catalog item list

**Business Rules Applied:** BR001, BR002, BR003, BR004

---
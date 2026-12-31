# Test Cases: High set

Status: drafted with AI on 2026-12-30, checked by an AI reviewer (15 findings, all applied, see `qa/docs/review-report.md`), key sections reviewed by Mahyar on 2026-12-31 (setup and run order, TC-CHK-04, TC-CHK-05, TC-AUT-04 to TC-AUT-08, TC-PER-11). TC-CAN-01 to TC-CAN-04 were reviewed by Mahyar earlier. After that earlier review, only a Blocked guard was added to TC-CAN-02 to TC-CAN-04.

Source of truth: `docs/API_CONTRACT.md`. Line numbers in this file refer to that file.
Scope: the 35 High requirements, plus REQ-STA-08 and REQ-STA-09 (test plan, section 2). Two Medium test cases are kept as extras: TC-CAN-04 (REQ-CAN-02) and TC-STA-06 (REQ-STA-03).
Nothing was tested yet. "Result" stays empty until the first manual round.

## Test data

**Accounts** (emails and passwords are in the local Postman environment, never in this file)

| Name | Role | Used for |
|---|---|---|
| QA-Customer-A | customer | Places most orders |
| QA-Customer-B | customer | Tries to reach QA-Customer-A's data |
| QA-Owner-A | restaurant | Owns QA-Restaurant-A |
| QA-Owner-B | restaurant | Owns QA-Restaurant-B, tries to reach QA-Restaurant-A's data |
| Admin | admin | The existing admin account (line 298) |
| QA-Extra-User | customer | The only account that is suspended (REQ-AUT-03) |

**Restaurants and meals**

| Name | Setup |
|---|---|
| QA-Restaurant-A | Approved (`isActive: true`), `isOpen: true`, `deliveryFee` 2.00, `minOrder` 5.00 |
| QA-Restaurant-B | Approved, `isOpen: true`, `deliveryFee` 2.00, `minOrder` 5.00 |
| QA-Meal-A1 | QA-Restaurant-A, price 12.34, available. Used for orders, totals and the allowed review |
| QA-Meal-A2 | QA-Restaurant-A, price 7.50, available. Target of QA-Owner-B's edit and delete attempts |
| QA-Meal-A3 | QA-Restaurant-A, price 6.00, available. Used only for rejected reviews, so nobody has reviewed it |
| QA-Meal-A-Off | QA-Restaurant-A, price 6.00, active, `isAvailable: false` |
| QA-Meal-A-Deleted | QA-Restaurant-A, price 6.00, `isAvailable: true`, then deleted by QA-Owner-A (soft delete, line 369) |
| QA-Meal-B1 | QA-Restaurant-B, price 10.00, available |

**Terms used in the tables**
- **Body V** (a valid create-order body, line 340): `restaurantId` = QA-Restaurant-A, `items` = `[{ menuItemId: QA-Meal-A1, quantity: 1 }]`, `deliveryAddress` = "QA-Address 1", `phone` from the environment, `paymentMethod` = "cash", `notes` = null, `promoCode` = null, `tip` = 0, `scheduledFor` = null. Subtotal 12.34 is above `minOrder`. A rejected create-order case is Body V with exactly one change.
- **Order count:** before a create-order test, note `meta.total` from `GET /restaurant/orders` as QA-Owner-A (line 370). It counts the orders of every customer at QA-Restaurant-A, so it also catches an order created for another customer. "No order is created" means `meta.total` is the same after the test.
- **An order in status X:** QA-Customer-A creates it with Body V, then QA-Owner-A moves it to X with the status buttons in the dashboard.
- **Order number:** the last 6 characters of the order id, in upper case (line 512). The browser shows it. Use it to find an order in a list.
- **IDs:** every id comes from a response. Save each one as a Postman variable.
  - Customer and owner ids: `user.id` in the login response (lines 154, 145).
  - Restaurant id: `GET /restaurant/me` as the owner (line 364).
  - Meal ids: the response of `POST /restaurant/menu-items` (line 367).
  - Order id: the response of `POST /orders` (line 331), or `GET /orders` as the customer (line 332).
  - Review id: `GET /menu-items/:id/reviews` for the meal (line 318).
- Status checks after a rejected action use `GET /orders/:id` as QA-Customer-A (line 333).

**Postman**
- `{{baseUrl}}` is the API base URL with `/api/v1` (line 46), set in the environment for the live site and for the local copy.
- Each account has its own token variable. An access token lasts 15 minutes (line 299). Before each test, refresh the token if it is older than 15 minutes (test plan, section 5). If a response is 401 `TOKEN_EXPIRED` (line 84), refresh and send the request again. That response is not a test result.
- Login, register and refresh allow 10 requests per minute per IP (line 278). Space out the Auth tests.

**Browser pages** (names from the frontend)
- Public: Restaurants page (`/restaurants`), restaurant page (`/restaurants/:id`), Meals page (`/meals`), meal page (`/meals/:id`, opened by clicking a meal).
- Customer: Checkout (`/checkout`), My orders (`/orders`), Order details (`/orders/:id`). On Order details of a delivered order, each meal has a "How was your meal?" section with the review form. When the customer has already reviewed the meal, it shows "You have already reviewed this meal." instead.
- Owner: Restaurant dashboard (`/dashboard/restaurant`), tabs Overview, Meals, Orders, Reviews.
- Admin: Admin dashboard, pages Users, Restaurants, Orders, Reviews, Meals (`/dashboard/admin/...`).
- "Log out" is in the dashboard menu, and in the account menu on the public pages.

## Setup and run order

Run the steps in this order. A test case that needs a step that failed is marked "Blocked", with the reason.

| Step | Who | What |
|---|---|---|
| S1 | Mahyar, Browser | Register QA-Customer-A, QA-Customer-B and QA-Extra-User on `/register`: "Sign up as" Customer, then "Create account" |
| S2 | Mahyar, Postman | Register QA-Owner-A with TC-AUT-11 |
| S3 | Mahyar, Browser | Register QA-Owner-B on `/register`: "Sign up as" Restaurant, then "Create account" |
| S4 | Each owner, Postman | `PATCH /restaurant/me` (line 365): `name` "QA-Restaurant-A" (QA-Owner-B: "QA-Restaurant-B"), `deliveryFee` 2.00, `minOrder` 5.00, `isOpen` true, plus `cuisine`, `address`, `phone` and `deliveryTimeMinutes` |
| S5 | Each owner, Postman | `GET /categories` (line 311) and pick an active category. `POST /restaurant/menu-items` (lines 367, 378) for each meal in the table above. QA-Meal-A-Off is created with `isAvailable` false. Then QA-Owner-A sends `DELETE /restaurant/menu-items/:id` for QA-Meal-A-Deleted (line 369). If an unapproved owner cannot create meals (Q-10), record it, and do S5 after S7 |
| S6 | Tester | TC-PER-14 and TC-PER-17 (before approval) |
| S7 | Admin, Browser | TC-PER-15 approves QA-Restaurant-A. Then, on the Restaurants page, search "QA-Restaurant-B" and click "Activate" (line 395) |
| S8 | Tester | TC-PER-16 |
| S9 | QA-Customer-B, Postman | `POST /orders` with Body V, so QA-Customer-B has one order (needed by TC-PER-01 and TC-PER-02) |
| S10 | QA-Customer-A, QA-Owner-A | Area 6 orders: D1 and D2 (Body V each, moved to `delivered`), and P1 (Body V with `items` = `[{ QA-Meal-A3, quantity 1 }]`, moved to `on_the_way`) |
| S11 | Mahyar, local copy | 1) Database check, done by Mahyar: before the seed, Mahyar checks that `MONGODB_URI` in the local `backend/.env` points to a separate local test database, never the live one. The seed writes to whichever database it points to. If this is not certain, stop: every "Local copy" test (TC-AUT-01, TC-CHK-13, TC-PER-11) is Blocked. 2) Run the seed (section 10, line 479). Repeat S1 to S5 and S7 on the local copy for QA-Customer-A, QA-Owner-A and QA-Restaurant-A. Create 51 meals QA-Meal-L01 to QA-Meal-L51 at price 1.00. The admin comes from the seed |

Then run area 2, area 1, area 3, area 4 (except TC-AUT-11), the rest of area 5, and area 6.

## 1. Order cancellation

Guard: owner cancel (`POST /restaurant/orders/:id/cancel`) is P2 (line 37). If TC-CAN-01 fails because the endpoint is missing, TC-CAN-02 to TC-CAN-04 are Blocked.

| ID | Requirement | Title | Tool | Where | Precondition | Steps | Expected result | Result |
|---|---|---|---|---|---|---|---|---|
| TC-CAN-01 | REQ-CAN-05 | Owner cancels a `preparing` order with a reason | Browser | Live site | An order in status `preparing`. Logged in as QA-Owner-A | 1) Open Restaurant dashboard, Orders tab. 2) On the order, click "Cancel order". 3) Type "QA test" in "Cancellation reason". 4) Click "Confirm cancellation" | The order status is `cancelled` (lines 449, 453) | |
| TC-CAN-02 | REQ-CAN-05 | No "Cancel order" button on an `on_the_way` order | Browser | Live site | TC-CAN-01 did not fail because the endpoint is missing (see the guard). An order in status `on_the_way`. Logged in as QA-Owner-A | 1) Open Restaurant dashboard, Orders tab. 2) Find the order by its order number | The "Cancel order" button is not shown on the order (line 449) | |
| TC-CAN-03 | REQ-CAN-05 | Server rejects owner cancel of an `on_the_way` order | Postman | Live site | TC-CAN-01 did not fail because the endpoint is missing (see the guard). The order from TC-CAN-02 | 1) `POST /restaurant/orders/:id/cancel` as QA-Owner-A, body `{ "reason": "QA test" }`. 2) `GET /orders/:id` as QA-Customer-A | 409 `ORDER_NOT_CANCELLABLE` (lines 449, 93). The order stays `on_the_way` | |
| TC-CAN-04 | REQ-CAN-02 (Medium, extra) | Owner cancel without a reason is rejected | Postman | Live site | TC-CAN-01 did not fail because the endpoint is missing (see the guard). An order in status `preparing` | 1) `POST /restaurant/orders/:id/cancel` as QA-Owner-A, body `{}`. 2) `GET /orders/:id` as QA-Customer-A | 400 `VALIDATION_ERROR` (lines 373, 77). The order stays `preparing` | |
| TC-CAN-05 | REQ-CAN-01 | Customer cancels their own `pending` order | Browser | Live site | QA-Customer-A has an order in status `pending`. Logged in as QA-Customer-A | 1) Open My orders, then the order. 2) Click "Cancel order". 3) Type "QA test" in the reason field. 4) Click "Confirm cancellation" | The order status is `cancelled` (line 450) | |
| TC-CAN-06 | REQ-CAN-01 | No "Cancel order" button on the customer's `ready` order | Browser | Live site | QA-Customer-A has an order in status `ready`. Logged in as QA-Customer-A | 1) Open My orders, then the order | The "Cancel order" button is not shown (line 450) | |
| TC-CAN-07 | REQ-CAN-01 | Server rejects customer cancel of a `ready` order | Postman | Live site | The order from TC-CAN-06 | 1) `POST /orders/:id/cancel` as QA-Customer-A, body `{ "reason": "QA test" }`. 2) `GET /orders/:id` as QA-Customer-A | 409 `ORDER_NOT_CANCELLABLE` (lines 450, 334, 93). The order stays `ready` | |
| TC-CAN-08 | REQ-CAN-01 | Customer cannot cancel another customer's order | Postman | Live site | QA-Customer-A has an order in status `pending` | 1) `POST /orders/:id/cancel` as QA-Customer-B, body `{ "reason": "QA test" }`. 2) `GET /orders/:id` as QA-Customer-A | 404 `NOT_FOUND` (line 89, Mahyar's decision). The order stays `pending` (line 450) | |
| TC-CAN-09 | REQ-CAN-03 | Admin cancels an `on_the_way` order with a reason | Browser | Live site | An order in status `on_the_way`. Logged in as Admin | 1) Open Admin dashboard, Orders. 2) Search for the order number. 3) Click "Cancel order". 4) Type "QA test" in "Cancellation reason". 5) Click "Confirm cancellation" | The order status is `cancelled` (line 451) | |
| TC-CAN-10 | REQ-CAN-03 | Server rejects admin cancel of a `delivered` order | Postman | Live site | An order in status `delivered`. The browser shows no "Cancel order" button for it | 1) `POST /admin/orders/:id/cancel` as Admin, body `{ "reason": "QA test" }`. 2) `GET /orders/:id` as QA-Customer-A | 409 `ORDER_NOT_CANCELLABLE` (lines 451, 93). The order stays `delivered` | |

## 2. Order status changes

| ID | Requirement | Title | Tool | Where | Precondition | Steps | Expected result | Result |
|---|---|---|---|---|---|---|---|---|
| TC-STA-01 | REQ-STA-01 | A new order starts as `pending` | Browser | Live site | Logged in as QA-Customer-A. The cart is empty | 1) Open the Meals page, open QA-Meal-A1, click "Add to cart". 2) Open Checkout. 3) Fill "Delivery address" and "Phone number", choose "As soon as possible" and "Cash on delivery". 4) Click "Place order". 5) Open My orders, then the new order | The order status is `pending` (line 443) | |
| TC-STA-02 | REQ-STA-02 | Owner moves `pending` to `preparing` | Browser | Live site | The order from TC-STA-01. Logged in as QA-Owner-A | 1) Open Restaurant dashboard, Orders tab. 2) Find the order by its order number and click "Accept order" | The order status is `preparing` (line 380) | |
| TC-STA-03 | REQ-STA-02 | Owner moves `preparing` to `ready` | Browser | Live site | The order from TC-STA-02 | 1) On the order, click "Mark ready" | The order status is `ready` (line 380) | |
| TC-STA-04 | REQ-STA-02 | Owner moves `ready` to `on_the_way` | Browser | Live site | The order from TC-STA-03 | 1) On the order, click "Mark on the way" | The order status is `on_the_way` (line 380) | |
| TC-STA-05 | REQ-STA-02 | Owner moves `on_the_way` to `delivered` | Browser | Live site | The order from TC-STA-04 | 1) On the order, click "Mark delivered" | The order status is `delivered` (line 380) | |
| TC-STA-06 | REQ-STA-03 (Medium, extra) | Owner cannot skip from `pending` to `delivered` | Postman | Live site | A cash order in status `pending` | 1) `PATCH /restaurant/orders/:id/status` as QA-Owner-A, body `{ "status": "delivered" }`. 2) `GET /orders/:id` as QA-Customer-A | 409 `INVALID_STATUS_TRANSITION` (lines 380, 92). The order stays `pending` | |
| TC-STA-07 | REQ-STA-06 | Owner cannot change another restaurant's order | Postman | Live site | An order in status `pending` at QA-Restaurant-A | 1) `PATCH /restaurant/orders/:id/status` as QA-Owner-B, body `{ "status": "preparing" }`. 2) `GET /orders/:id` as QA-Customer-A | 404 `NOT_FOUND` (lines 360, 89). The order stays `pending` | |
| TC-STA-08 | REQ-STA-07 | Customer cannot change an order status | Postman | Live site | QA-Customer-A has an order in status `pending` | 1) `PATCH /restaurant/orders/:id/status` as QA-Customer-A, body `{ "status": "preparing" }`. 2) `GET /orders/:id` as QA-Customer-A | 403 `FORBIDDEN` (lines 360, 87). The order stays `pending` | |
| TC-STA-09 | REQ-STA-07 | Admin cannot change an order status | Postman | Live site | An order in status `pending` | 1) `PATCH /restaurant/orders/:id/status` as Admin, body `{ "status": "preparing" }`. 2) `GET /orders/:id` as QA-Customer-A | 403 `FORBIDDEN` (lines 360, 87). The order stays `pending` | |
| TC-STA-10 | REQ-STA-08 | A cash order is not `paid` before delivery | Postman | Live site | A cash order in status `on_the_way` | 1) `GET /orders/:id` as QA-Customer-A | `paymentStatus` is `pending` (line 457) | |
| TC-STA-11 | REQ-STA-08 | A cash order becomes `paid` when delivered | Postman | Live site | The cash order from TC-STA-05, now `delivered` | 1) `GET /orders/:id` as QA-Customer-A | `paymentStatus` is `paid` (line 457) | |
| TC-STA-12 | REQ-STA-09 | A card order stays `simulated` after delivery | Postman | Live site | QA-Customer-A created an order with Body V and `paymentMethod` = "card". QA-Owner-A moved it to `delivered` | 1) `GET /orders/:id` as QA-Customer-A | `paymentStatus` is `simulated` (line 458) | |

## 3. Checkout

Checkout test cases use Postman. The rejected cases send values that the browser does not send. The allowed cases read the exact fields the server returns (line 331). The browser order flow is tested in TC-STA-01. Each rejected case starts with the order count.

| ID | Requirement | Title | Tool | Where | Precondition | Steps | Expected result | Result |
|---|---|---|---|---|---|---|---|---|
| TC-CHK-01 | REQ-CHK-12 | A valid order is created | Postman | Live site | QA-Restaurant-A and QA-Meal-A1 are set up as in Test data | 1) `POST /orders` as QA-Customer-A with Body V | 201. The response is the created order, with its `id` and one line for QA-Meal-A1, quantity 1 (line 331) | |
| TC-CHK-02 | REQ-CHK-01 | Order body with `customerId` is rejected | Postman | Live site | Order count noted (it includes orders created for QA-Customer-B) | 1) `POST /orders` as QA-Customer-A with Body V plus `"customerId"` = QA-Customer-B's id | 400 `VALIDATION_ERROR` (lines 354, 56, 77). No order is created | |
| TC-CHK-03 | REQ-CHK-01 | Order body with `total` is rejected | Postman | Live site | Order count noted | 1) `POST /orders` as QA-Customer-A with Body V plus `"total": 0` | 400 `VALIDATION_ERROR` (lines 354, 56, 77). No order is created | |
| TC-CHK-04 | REQ-CHK-02 | Totals without promo code and tip | Postman | Live site | QA-Restaurant-A `deliveryFee` 2.00 | 1) `POST /orders` as QA-Customer-A with Body V, QA-Meal-A1 quantity 2 | 201. `subtotal` 24.68, `deliveryFee` 2.00, `serviceFee` 1.23, `tax` 2.47, `discount` 0, `tip` 0, `total` 30.38 (lines 422 to 429) | |
| TC-CHK-05 | REQ-CHK-02 | Totals with a tip | Postman | Live site | QA-Restaurant-A `deliveryFee` 2.00 | 1) `POST /orders` as QA-Customer-A with Body V, QA-Meal-A1 quantity 2, `tip` 3 | 201. `subtotal` 24.68, `deliveryFee` 2.00, `serviceFee` 1.23, `tax` 2.47, `discount` 0, `tip` 3.00, `total` 33.38 (lines 422 to 429) | |
| TC-CHK-06 | REQ-CHK-03 | Order for an inactive restaurant is rejected | Postman | Live site | Admin clicked "Deactivate" for QA-Restaurant-A on the Restaurants page. Order count noted | 1) `GET /restaurant/me` as QA-Owner-A: check `isActive` is false and `isOpen` is true. 2) `POST /orders` as QA-Customer-A with Body V. 3) Admin clicks "Activate" for QA-Restaurant-A | Step 2: 400 `RESTAURANT_UNAVAILABLE` (lines 437, 80). No order is created | |
| TC-CHK-07 | REQ-CHK-03 | Order for a closed restaurant is rejected | Postman | Live site | QA-Owner-A sent `PATCH /restaurant/me` with `{ "isOpen": false }` (line 365). Order count noted | 1) `GET /restaurant/me` as QA-Owner-A: check `isActive` is true and `isOpen` is false. 2) `POST /orders` as QA-Customer-A with Body V. 3) QA-Owner-A sends `PATCH /restaurant/me` with `{ "isOpen": true }` | Step 2: 400 `RESTAURANT_UNAVAILABLE` (lines 437, 80). No order is created | |
| TC-CHK-08 | REQ-CHK-04 | Order with a meal from another restaurant is rejected | Postman | Live site | Order count noted | 1) `POST /orders` as QA-Customer-A with Body V, `items` = `[{ QA-Meal-B1, quantity 1 }]` | 400 `ITEM_UNAVAILABLE` (lines 438, 81). No order is created | |
| TC-CHK-09 | REQ-CHK-04 | Order with a deleted (inactive) meal is rejected | Postman | Live site | QA-Meal-A-Deleted is deleted and was `isAvailable: true`. Order count noted | 1) `POST /orders` as QA-Customer-A with Body V, `items` = `[{ QA-Meal-A-Deleted, quantity 1 }]` | 400 `ITEM_UNAVAILABLE` (lines 438, 81). No order is created | |
| TC-CHK-10 | REQ-CHK-04 | Order with an unavailable meal is rejected | Postman | Live site | QA-Meal-A-Off is active with `isAvailable: false`. Order count noted | 1) `POST /orders` as QA-Customer-A with Body V, `items` = `[{ QA-Meal-A-Off, quantity 1 }]` | 400 `ITEM_UNAVAILABLE` (lines 438, 81). No order is created | |
| TC-CHK-11 | REQ-CHK-09 | Negative tip is rejected | Postman | Live site | Order count noted | 1) `POST /orders` as QA-Customer-A with Body V, `tip` -1 | 400 `VALIDATION_ERROR` (lines 427, 331, 77). No order is created | |
| TC-CHK-12 | REQ-CHK-10 | Order with no lines is rejected | Postman | Live site | QA-Owner-A sent `PATCH /restaurant/me` with `{ "minOrder": 0 }` (line 365), so a subtotal of 0 cannot cause `MIN_ORDER_NOT_MET` (line 439). Order count noted | 1) `POST /orders` as QA-Customer-A with Body V, `items` = `[]`. 2) QA-Owner-A sends `PATCH /restaurant/me` with `{ "minOrder": 5 }` | Step 1: 400 `VALIDATION_ERROR` (lines 440, 77). No order is created | |
| TC-CHK-13 | REQ-CHK-10 | Order with 51 lines is rejected | Postman | Local copy | Setup step S11 is done. Order count noted on the local copy | 1) `POST /orders` as QA-Customer-A with Body V, `items` = QA-Meal-L01 to QA-Meal-L51, quantity 1 each (subtotal 51.00) | 400 `VALIDATION_ERROR` (lines 440, 77). No order is created | |
| TC-CHK-14 | REQ-CHK-10 | Quantity 0 is rejected | Postman | Live site | Order count noted | 1) `POST /orders` as QA-Customer-A with Body V, `items` = `[{ QA-Meal-A1, quantity 0 }, { QA-Meal-A3, quantity 1 }]` (subtotal 6.00, above `minOrder`) | 400 `VALIDATION_ERROR` (lines 440, 77). No order is created | |
| TC-CHK-15 | REQ-CHK-10 | Quantity 100 is rejected | Postman | Live site | Order count noted | 1) `POST /orders` as QA-Customer-A with Body V, QA-Meal-A1 quantity 100 | 400 `VALIDATION_ERROR` (lines 440, 77). No order is created | |
| TC-CHK-16 | REQ-CHK-10 | Decimal quantity is rejected | Postman | Live site | Order count noted | 1) `POST /orders` as QA-Customer-A with Body V, QA-Meal-A1 quantity 1.5 | 400 `VALIDATION_ERROR` (lines 440, 77). No order is created | |
| TC-CHK-17 | REQ-CHK-10 | Repeated meal is rejected | Postman | Live site | Order count noted | 1) `POST /orders` as QA-Customer-A with Body V, `items` = `[{ QA-Meal-A1, quantity 1 }, { QA-Meal-A1, quantity 1 }]` | 400 `VALIDATION_ERROR` (lines 440, 77). No order is created | |
| TC-CHK-18 | REQ-CHK-10 | Quantity 99 is accepted | Postman | Live site | None | 1) `POST /orders` as QA-Customer-A with Body V, QA-Meal-A1 quantity 99 | 201. The order line has quantity 99 (lines 440, 331) | |

## 4. Auth

| ID | Requirement | Title | Tool | Where | Precondition | Steps | Expected result | Result |
|---|---|---|---|---|---|---|---|---|
| TC-AUT-01 | REQ-AUT-01 | Register with role `admin` is rejected | Postman | Local copy | The database check in S11 is done. An email that is not registered on the local copy, in the environment | 1) `POST /auth/register` with name "QA-Admin-Try", that email, a valid password of 8 or more characters, `role` "admin". 2) `POST /auth/login` with the same email and password | Step 1: 400 `VALIDATION_ERROR` (lines 282, 298, 77). Step 2: 401 `INVALID_CREDENTIALS`, so no account was created (line 85) | |
| TC-AUT-02 | REQ-AUT-02 | Login with a wrong password is rejected | Postman | Live site | QA-Customer-A exists | 1) `POST /auth/login` with QA-Customer-A's email and a wrong password | 401 `INVALID_CREDENTIALS` (lines 283, 85). No `access_token` and no `refresh_token` are returned | |
| TC-AUT-03 | REQ-AUT-02 | Login with an unknown email is rejected | Postman | Live site | An email that is not registered, in the environment | 1) `POST /auth/login` with that email and any password | 401 `INVALID_CREDENTIALS` (lines 283, 85). No `access_token` and no `refresh_token` are returned | |
| TC-AUT-04 | REQ-AUT-03 | Suspended user's old access token is rejected | Postman | Live site | QA-Extra-User logged in with Postman, and the access and refresh tokens are saved. Then Admin opened Users, clicked "Suspend" for QA-Extra-User and confirmed. Run step 1 within 15 minutes of that login (line 299) | 1) `GET /auth/me` with QA-Extra-User's saved access token | 403 `ACCOUNT_SUSPENDED` (lines 301, 88). No user data is returned | |
| TC-AUT-05 | REQ-AUT-03 | Suspended user cannot refresh | Postman | Live site | Right after TC-AUT-04 | 1) `POST /auth/refresh` with QA-Extra-User's saved refresh token | No new tokens are returned. The returned code is recorded (item 3 in "Codes to record") | |
| TC-AUT-06 | REQ-AUT-03 | Suspended user cannot log in | Postman | Live site | Right after TC-AUT-05 | 1) `POST /auth/login` with QA-Extra-User's email and correct password. 2) Admin clicks "Reactivate" for QA-Extra-User | Step 1: 403 `ACCOUNT_SUSPENDED` (lines 283, 88). No tokens are returned | |
| TC-AUT-07 | REQ-AUT-04 | Reusing an old refresh token is rejected | Postman | Live site | QA-Customer-B logged in and saved refresh token R1. Then `POST /auth/refresh` with R1 returned 200 with a new pair, saved as R2 (line 284) | 1) `POST /auth/refresh` with R1 again | 401 `INVALID_REFRESH_TOKEN` (lines 299, 86). No new tokens are returned | |
| TC-AUT-08 | REQ-AUT-04 | Reuse revokes the whole session | Postman | Live site | Right after TC-AUT-07 | 1) `POST /auth/refresh` with R2. 2) Log QA-Customer-B in again and save the new tokens, because this session is now revoked | Step 1: 401 `INVALID_REFRESH_TOKEN` (lines 299, 86). No new tokens are returned | |
| TC-AUT-09 | REQ-AUT-05 | Login response has no password hash | Postman | Live site | QA-Customer-A exists | 1) `POST /auth/login` with QA-Customer-A's correct email and password. 2) Read the whole response body | The body has no password field, and no value is a bcrypt hash (a string that starts with `$2`) (line 302) | |
| TC-AUT-10 | REQ-AUT-05 | Admin user list has no password hashes | Postman | Live site | Logged in as Admin | 1) `GET /admin/users?limit=50`. 2) Read every row | No row has a password field, and no value is a bcrypt hash (lines 302, 268) | |
| TC-AUT-11 | REQ-AUT-06 | A new restaurant owner's restaurant starts hidden and closed | Postman | Live site | Setup step S2. Email and password for QA-Owner-A are in the environment | 1) `POST /auth/register` with name "QA-Owner-A", the email, the password, `role` "restaurant". 2) `GET /restaurant/me` with the returned access token | Step 1: 201 (line 282). Step 2: `isActive` is `false` and `isOpen` is `false` (line 297) | |
| TC-AUT-12 | REQ-AUT-09 | Login with correct details works | Postman | Live site | QA-Customer-A exists | 1) `POST /auth/login` with QA-Customer-A's correct email and password | 200. The body has `access_token`, `refresh_token` and `user` with `role` "customer" (lines 283, 154, 48) | |
| TC-AUT-13 | REQ-AUT-10 | Protected endpoint without a token is rejected | Postman | Live site | None | 1) `GET /orders` with no `Authorization` header | 401 `UNAUTHORIZED` (line 83). No order data is returned | |
| TC-AUT-14 | REQ-AUT-10 | Protected endpoint with an invalid token is rejected | Postman | Live site | None | 1) `GET /orders` with header `Authorization: Bearer abc` | 401 `UNAUTHORIZED` (line 83). No order data is returned | |

## 5. Permissions

TC-PER-14, TC-PER-17, TC-PER-15 and TC-PER-16 run during setup (S6 to S8), in that order. TC-PER-17 was added after the review, so its ID is out of order.

| ID | Requirement | Title | Tool | Where | Precondition | Steps | Expected result | Result |
|---|---|---|---|---|---|---|---|---|
| TC-PER-01 | REQ-PER-01 | Customer cannot open another customer's order | Postman | Live site | QA-Customer-A has at least one order | 1) `GET /orders/:id` as QA-Customer-B, with QA-Customer-A's order id | 404 `NOT_FOUND` (lines 333, 89). No order data is returned: no address, no phone | |
| TC-PER-02 | REQ-PER-02 | Order list shows only the customer's own orders | Postman | Live site | QA-Customer-A has at least one order. QA-Customer-B has the order from S9 | 1) `GET /orders?limit=50` as QA-Customer-B | Every row has `customerId` = QA-Customer-B's id. QA-Customer-A's orders are not in the list (line 332) | |
| TC-PER-03 | REQ-PER-03 | Customer cannot suspend a user | Postman | Live site | QA-Extra-User is `active` | 1) `PATCH /admin/users/:id/status` as QA-Customer-A, QA-Extra-User's id, body `{ "status": "suspended" }`. 2) Admin opens Users and finds QA-Extra-User. 3) If QA-Extra-User is suspended, Admin clicks "Reactivate" | 403 `FORBIDDEN` (lines 387, 87). QA-Extra-User stays `active` | |
| TC-PER-04 | REQ-PER-03 | Owner cannot read the admin user list | Postman | Live site | None | 1) `GET /admin/users` as QA-Owner-A | 403 `FORBIDDEN` (lines 387, 87). No user rows are returned | |
| TC-PER-05 | REQ-PER-04 | Owner cannot edit another restaurant's meal | Postman | Live site | QA-Meal-A2 exists | 1) `PATCH /restaurant/menu-items/:id` as QA-Owner-B, QA-Meal-A2's id, body `{ "name": "QA-Changed" }`. 2) `GET /menu-items/:id` for QA-Meal-A2. 3) If the name changed, QA-Owner-A renames it back to "QA-Meal-A2" | 404 `NOT_FOUND` (lines 360, 368, 89). QA-Meal-A2 keeps its name | |
| TC-PER-06 | REQ-PER-04 | Owner cannot delete another restaurant's meal | Postman | Live site | QA-Meal-A2 is in the public menu of QA-Restaurant-A | 1) `DELETE /restaurant/menu-items/:id` as QA-Owner-B, QA-Meal-A2's id. 2) `GET /restaurants/:id/menu-items` for QA-Restaurant-A | 404 `NOT_FOUND` (lines 360, 369, 89). QA-Meal-A2 is still in the public menu | |
| TC-PER-07 | REQ-PER-05 | `restaurantId` in the owner's request body is rejected | Postman | Live site | Note the names of QA-Restaurant-A and QA-Restaurant-B | 1) `PATCH /restaurant/me` as QA-Owner-B, body `{ "restaurantId": "<QA-Restaurant-A id>", "name": "QA-Changed-Name" }`. 2) `GET /restaurant/me` as QA-Owner-A and as QA-Owner-B. 3) If a name changed, its owner sets it back with `PATCH /restaurant/me` | 400 `VALIDATION_ERROR` (lines 360, 365, 56, 77). Both restaurants keep their names | |
| TC-PER-08 | REQ-PER-05 | `restaurantId` in the owner's query does not reach another restaurant | Postman | Live site | Note the names of QA-Restaurant-A and QA-Restaurant-B | 1) `PATCH /restaurant/me?restaurantId=<QA-Restaurant-A id>` as QA-Owner-B, body `{ "name": "QA-Changed-Name" }`. 2) `GET /restaurant/me` as QA-Owner-A and as QA-Owner-B. 3) If a name changed, its owner sets it back with `PATCH /restaurant/me` | QA-Restaurant-A keeps its name (line 360). The returned code is recorded (item 1 in "Codes to record") | |
| TC-PER-09 | REQ-PER-06 | Owner cannot approve their own restaurant | Postman | Live site | Admin clicked "Deactivate" for QA-Restaurant-B on the Restaurants page | 1) `PATCH /restaurant/me` as QA-Owner-B, body `{ "isActive": true }`. 2) `GET /restaurant/me` as QA-Owner-B. 3) Admin clicks "Activate" for QA-Restaurant-B | 400 `VALIDATION_ERROR` (lines 379, 365, 56, 77). QA-Restaurant-B stays `isActive: false` | |
| TC-PER-10 | REQ-PER-06 | Owner cannot set their own rating | Postman | Live site | Note `rating` of QA-Restaurant-A from `GET /restaurant/me` | 1) `PATCH /restaurant/me` as QA-Owner-A, body `{ "rating": 5 }`. 2) `GET /restaurant/me` as QA-Owner-A | 400 `VALIDATION_ERROR` (lines 379, 365, 56, 77). `rating` is unchanged | |
| TC-PER-11 | REQ-PER-07 | Admin cannot suspend their own account | Postman | Local copy | The database check in S11 is done: the local backend points to a separate local test database. Logged in as the local seed admin | 1) `PATCH /admin/users/:id/status` as Admin, the admin's own id, body `{ "status": "suspended" }`. 2) Record the status code and error code. 3) `GET /auth/me` as Admin. 4) If the admin is suspended, running the seed again does not reactivate it. Point the local backend to a new, empty local test database (do the S11 database check again), then run the seed (section 10, line 479) | The request is rejected (line 409). The admin account stays `active`: step 3 returns 200 (lines 301, 287). The returned code is recorded (item 2 in "Codes to record", Q-12) | |
| TC-PER-12 | REQ-PER-09 | Customer cannot create a menu item | Postman | Live site | None | 1) `POST /restaurant/menu-items` as QA-Customer-A, a valid body with name "QA-Meal-Try" and an active category (lines 367, 378). 2) `GET /admin/menu-items?search=QA-Meal-Try` as Admin | 403 `FORBIDDEN` (lines 360, 87). No meal named "QA-Meal-Try" exists (line 402) | |
| TC-PER-13 | REQ-PER-09 | Admin cannot edit meal content through the owner endpoint | Postman | Live site | QA-Meal-A1 exists | 1) `PATCH /restaurant/menu-items/:id` as Admin, QA-Meal-A1's id, body `{ "name": "QA-Changed" }`. 2) `GET /menu-items/:id` for QA-Meal-A1. 3) If the name changed, QA-Owner-A renames it back to "QA-Meal-A1" | 403 `FORBIDDEN` (lines 360, 87). QA-Meal-A1 keeps its name | |
| TC-PER-14 | REQ-PER-10 | An unapproved restaurant is not on the Restaurants page | Browser | Live site | Setup S1 to S5 done. `isActive` of QA-Restaurant-A is still `false`. Logged in as QA-Owner-A | 1) Click "Log out". 2) Open the Restaurants page and search "QA-Restaurant-A" | QA-Restaurant-A is not in the list (line 321) | |
| TC-PER-17 | REQ-PER-10 | An unapproved restaurant is not in the public API list | Postman | Live site | Right after TC-PER-14 | 1) `GET /restaurants?search=QA-Restaurant-A` with no token and no other query parameters. The browser page adds its own `limit`, `sort` and filters (line 514), so this request has none | QA-Restaurant-A is not in `data` (lines 321, 312) | |
| TC-PER-15 | REQ-PER-10 | An approved restaurant appears in the public list | Browser | Live site | After TC-PER-17. Logged in as Admin | 1) Open Admin dashboard, Restaurants. 2) Search "QA-Restaurant-A" and click "Activate". 3) Click "Log out". 4) Open the Restaurants page and search "QA-Restaurant-A" | QA-Restaurant-A is in the list (lines 395, 321, 312) | |
| TC-PER-16 | REQ-PER-10 | Meals of an approved restaurant appear in the public list | Browser | Live site | After TC-PER-15 | 1) Open the Meals page and search "QA-Meal-A1" | QA-Meal-A1 is in the list (lines 321, 315) | |

## 6. Reviews

Setup for this area (S10): QA-Customer-A has two `delivered` orders D1 and D2, each with only QA-Meal-A1, and one order P1 with only QA-Meal-A3 in status `on_the_way`. Nobody has reviewed QA-Meal-A1 or QA-Meal-A3 yet.
Run the cases in order. If a rejected case creates a review, mark every later case that depends on the review count Blocked, with the reason.

| ID | Requirement | Title | Tool | Where | Precondition | Steps | Expected result | Result |
|---|---|---|---|---|---|---|---|---|
| TC-REV-01 | REQ-REV-01 | Customer reviews a meal from their own delivered order | Browser | Live site | Logged in as QA-Customer-A | 1) Open My orders, then D1. 2) Under "How was your meal?", rate QA-Meal-A1 with 4 stars. 3) Click "Submit review". 4) Open the meal page of QA-Meal-A1 | The review with 4 stars is shown under "Customer Reviews" (lines 462, 335, 322) | |
| TC-REV-02 | REQ-REV-01 | Review on another customer's order is rejected | Postman | Live site | Note the review count from `GET /menu-items/:id/reviews` for QA-Meal-A1 | 1) `POST /reviews` as QA-Customer-B, body `{ orderId: D1, menuItemId: QA-Meal-A1, rating: 4 }`. 2) `GET /menu-items/:id/reviews` for QA-Meal-A1 | 400 `REVIEW_NOT_ELIGIBLE` (lines 462, 82). The review count is unchanged | |
| TC-REV-03 | REQ-REV-01 | Review on an order that is not delivered is rejected | Postman | Live site | P1 is `on_the_way`. `GET /menu-items/:id/reviews/mine` for QA-Meal-A3 as QA-Customer-A returns 404 (line 336) | 1) `POST /reviews` as QA-Customer-A, body `{ orderId: P1, menuItemId: QA-Meal-A3, rating: 4 }`. 2) `GET /menu-items/:id/reviews` for QA-Meal-A3 | 400 `REVIEW_NOT_ELIGIBLE` (lines 462, 82). QA-Meal-A3 has no reviews | |
| TC-REV-04 | REQ-REV-01 | Review of a meal that is not in the order is rejected | Postman | Live site | D1 contains only QA-Meal-A1. `GET /menu-items/:id/reviews/mine` for QA-Meal-A3 as QA-Customer-A returns 404 (line 336). If it returns 200, TC-REV-03 created a review: mark this case Blocked | 1) `POST /reviews` as QA-Customer-A, body `{ orderId: D1, menuItemId: QA-Meal-A3, rating: 4 }`. 2) `GET /menu-items/:id/reviews` for QA-Meal-A3 | 400 `REVIEW_NOT_ELIGIBLE` (lines 462, 82). QA-Meal-A3 has no reviews | |
| TC-REV-05 | REQ-REV-02 | Second review of the same meal is rejected | Postman | Live site | After TC-REV-01. Order details of D2 shows "You have already reviewed this meal." under "How was your meal?". QA-Meal-A1 has only the 4-star review. If TC-REV-02 created a review, mark this case Blocked | 1) `POST /reviews` as QA-Customer-A, body `{ orderId: D2, menuItemId: QA-Meal-A1, rating: 5 }`. 2) `GET /menu-items/:id/reviews` for QA-Meal-A1 | 409 `REVIEW_ALREADY_EXISTS` (lines 462, 91). QA-Meal-A1 still has only the 4-star review | |
| TC-REV-06 | REQ-REV-03 | Owner cannot report another restaurant's review | Postman | Live site | The review from TC-REV-01 is public. Its id comes from `GET /menu-items/:id/reviews` for QA-Meal-A1 (line 318) | 1) `POST /restaurant/reviews/:id/report` as QA-Owner-B, body `{ "reason": "QA test" }`. 2) `GET /menu-items/:id/reviews` for QA-Meal-A1 | 404 `NOT_FOUND` (lines 381, 360, 89). The review is still in the public list, so it is not reported (line 322) | |
| TC-REV-07 | REQ-REV-03 | Owner reports a review on their own restaurant | Postman | Live site | After TC-REV-06. The same review id | 1) `POST /restaurant/reviews/:id/report` as QA-Owner-A, body `{ "reason": "QA test" }` | 200. The review has `isReported: true` and `reportReason` "QA test" (lines 375, 381) | |
| TC-REV-08 | REQ-REV-06 | A reported review still counts in the rating | Postman | Live site | After TC-REV-07. The only review of QA-Meal-A1 is the reported 4-star review. If an earlier case created another review of QA-Meal-A1, mark this case Blocked | 1) `GET /menu-items/:id` for QA-Meal-A1 | `rating` is 4 and `reviewsCount` is 1 (lines 464, 465) | |

## Coverage check

| Area | High requirements | Test cases | High requirements with no test case |
|---|---|---|---|
| 1. Order cancellation | CAN-01, CAN-03, CAN-05 | 10 | None |
| 2. Order status changes | STA-01, STA-02, STA-06, STA-07 (plus STA-08, STA-09) | 12 | None |
| 3. Checkout | CHK-01, CHK-02, CHK-03, CHK-04, CHK-09, CHK-10, CHK-12 | 18 | None |
| 4. Auth | AUT-01, AUT-02, AUT-03, AUT-04, AUT-05, AUT-06, AUT-09, AUT-10 | 14 | None |
| 5. Permissions | PER-01, PER-02, PER-03, PER-04, PER-05, PER-06, PER-07, PER-09, PER-10 | 17 | None |
| 6. Reviews | REV-01, REV-02, REV-03, REV-06 | 8 | None |
| **Total** | **35 High, plus STA-08 and STA-09** | **79** | **None** |

Split conditions from "Notes for later" (High only): REQ-CHK-03 (TC-CHK-06, 07), REQ-CHK-04 (TC-CHK-08 to 10), REQ-CHK-10 (TC-CHK-12 to 18), REQ-REV-01 (TC-REV-02 to 04). REQ-STA-03 and REQ-REV-07 are Medium, so they are not split here. `WELCOME10` (REQ-CHK-07) is Medium, so it is not in this set.

Local copy only: TC-AUT-01 (a failed rule would leave an admin on the live site that nobody can suspend, line 409), TC-CHK-13 (51 extra meals would fill the live public menu), TC-PER-11 (Mahyar's decision). All three need the S11 database check first. Without it, they are Blocked.

## Codes to record

The contract gives no single code for these cases. Mahyar decided to record the returned status code and error code during the test. The rest of each expected result still applies.

| No. | Test case | What to record | Contract |
|---|---|---|---|
| 1 | TC-PER-08 | Status code and error code when an owner sends `restaurantId` as a query parameter (Q-09) | 56, 360 |
| 2 | TC-PER-11 | Status code and error code when the admin suspends an admin account (Q-12) | 409 |
| 3 | TC-AUT-05 | Status code and error code when a suspended user refreshes. Line 284 gives 403 `ACCOUNT_SUSPENDED`, but line 300 says suspending revokes all sessions, and line 86 gives 401 `INVALID_REFRESH_TOKEN` for a revoked token | 284, 300, 86 |

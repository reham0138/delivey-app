# Requirements Analysis

Source of truth: docs/API_CONTRACT.md
Note: this analysis was done after development.

## 1. Order cancellation

Status: drafted with AI, reviewed by Mahyar on 2026-12-28.

| ID | Requirement | Contract line | Risk | Why |
|---|---|---|---|---|
| REQ-CAN-01 | A customer can cancel their own order only while it is pending or preparing. Otherwise 409 `ORDER_NOT_CANCELLABLE` | 450, 334, 93 | High | A wrong rule cancels food that is already on the way |
| REQ-CAN-02 | A restaurant owner must give a reason to cancel an order | 449 | Medium | The customer does not know why the order was cancelled |
| REQ-CAN-03 | An admin can cancel any order that is not delivered or cancelled. Otherwise 409 `ORDER_NOT_CANCELLABLE` | 451, 93 | High | The admin is the only one who can stop an order that is ready or on the way |
| REQ-CAN-04 | A cancelled order must save who cancelled it, and the reason if one was given | 453 | Medium | The team cannot solve a complaint without this information |
| REQ-CAN-05 | A restaurant owner can cancel an order only while it is pending or preparing. Otherwise 409 `ORDER_NOT_CANCELLABLE` | 449, 93 | High | A wrong rule lets the owner cancel food that is already on the way, and a cancelled order is final, so it cannot be undone (line 453) |
| REQ-CAN-06 | An admin must give a reason to cancel an order | 451, 398 | Medium | The customer and the restaurant do not know why the admin cancelled the order |

### Questions
| ID | Question | Assumption |
|---|---|---|
| Q-01 | What is the payment status after a cash order is cancelled? The contract does not say. | It stays pending |
| Q-02 | Who should cancel the order if the customer refuses it at the door? The restaurant cannot cancel it when it is on the way. | The restaurant contacts the admin, and the admin cancels it with a reason |

## 2. Order status changes

Status: drafted with AI, reviewed by Mahyar on 2026-12-28.

| ID | Requirement | Contract line | Risk | Why |
|---|---|---|---|---|
| REQ-STA-01 | A new order starts as `pending` | 443 | High | Every next step starts from `pending`, so a wrong start stops the flow. There is no workaround |
| REQ-STA-02 | The restaurant owner can move an order one step forward: `pending` to `preparing` to `ready` to `on_the_way` to `delivered` | 380 | High | The owner is the only one who moves the status, so a broken step stops every order. There is no workaround |
| REQ-STA-03 | Any status value that is not the next step returns 409 `INVALID_STATUS_TRANSITION` | 380 | Medium | It does not stop the flow, but a skip to `delivered` cannot be undone, because `delivered` is final (line 453). It also marks a cash order as paid (line 457) and allows reviews too early (line 462) |
| REQ-STA-04 | Changing the status of a `delivered` or `cancelled` order returns 409 `INVALID_STATUS_TRANSITION` | 380, 453 | Medium | It does not stop the flow, but the change cannot be undone, because `delivered` and `cancelled` are final (line 453) |
| REQ-STA-05 | Every status change, including cancellation, adds one `statusHistory` entry | 453 | Medium | It does not stop the flow, but the history is the only record of when each step happened, because audit logs are out of v1 (line 31). The team cannot solve a complaint without it |
| REQ-STA-06 | An owner who changes the status of another restaurant's order gets 404 | 360 | High | Access rules protect other people's orders. Without this rule, one restaurant could change another restaurant's orders |
| REQ-STA-07 | Only the `restaurant` role can call `PATCH /restaurant/orders/:id/status`. Other roles get 403 `FORBIDDEN` | 360, 87 | High | Access rules protect other people's orders. Without this rule, a customer could mark an order as delivered, which also marks a cash order as paid (line 457) |
| REQ-STA-08 | A cash order's `paymentStatus` becomes `paid` when the order becomes `delivered` | 457 | Medium | It does not stop delivery, but the order shows a wrong payment status, and customers cannot set it themselves (line 457) |
| REQ-STA-09 | A card order's `paymentStatus` stays `simulated` after delivery | 458 | Low | It does not stop delivery. Card payment is simulated with no gateway (line 458), so a wrong value only shows a wrong payment status |

### Questions
| ID | Question | Assumption |
|---|---|---|
| Q-03 | Can the admin move an order's status, for example when the owner is suspended or does not respond? Line 451 gives the admin only cancel, and section 8 has no admin status endpoint. | No. The contract gives the admin only cancel. Known gap |
| Q-04 | Should a `statusHistory` entry save who made the change? Line 225 defines only `{ status, at }`. | No. Audit logs are out of v1 (line 31) |
| Q-05 | Can the owner move a scheduled order (`scheduledFor` in the future) to `preparing` before that time? The contract does not say. | Allowed, because the contract sets no time limit |
| Q-06 | Does an unknown status such as `abc` return 400 (line 56) or 409 (line 380)? | None, needs testing |

## 3. Checkout

Status: drafted with AI, checked by an AI reviewer, then reviewed by Mahyar on 2026-12-28.

| ID | Requirement | Contract line | Risk | Why |
|---|---|---|---|---|
| REQ-CHK-01 | A create-order body that contains `customerId`, `customerName`, prices, fees, discount, total or status is rejected with 400 | 354 | High | Without this rule, a customer could set their own price or order for someone else |
| REQ-CHK-02 | `serviceFee` = 5% of `subtotal`, `tax` = 10% of `subtotal`, and `total` = `subtotal + deliveryFee + serviceFee + tax - discount + tip`. Each computed amount is rounded to 2 decimals | 424, 425, 428, 429 | High | A wrong total means the total shown is wrong, the cash collected is wrong, and the revenue is wrong (line 472). The customer cannot fix it |
| REQ-CHK-03 | An order for a restaurant that is not `isActive` and `isOpen` returns 400 `RESTAURANT_UNAVAILABLE` | 437, 80 | High | Without this rule, a customer could order from a closed or unapproved restaurant |
| REQ-CHK-04 | An order with a meal that is from another restaurant, inactive, or not `isAvailable` returns 400 `ITEM_UNAVAILABLE` | 438, 81 | High | Without this rule, a customer could order food the restaurant cannot make |
| REQ-CHK-05 | An order whose `subtotal` is below the restaurant's `minOrder` returns 400 `MIN_ORDER_NOT_MET` | 439, 79 | Medium | Limited harm: the restaurant gets an order that is too small to deliver |
| REQ-CHK-06 | `FREESHIP` removes the delivery fee on every order when the cart has several restaurants | 431, 433 | Medium | The customer pays a delivery fee on some orders that the code should remove, but the orders still work |
| REQ-CHK-07 | `WELCOME10` gives `discount` = 10% of `subtotal` | 431 | Medium | The customer pays the wrong amount, but can still order without the code |
| REQ-CHK-08 | A `scheduledFor` time that is not in the future returns 400 `VALIDATION_ERROR` | 441, 331, 77 | Medium | Without this rule, the restaurant gets an order for a time that has passed |
| REQ-CHK-09 | `tip` must be 0 or more. Otherwise 400 `VALIDATION_ERROR` | 427, 331, 77 | High | Without this rule, a customer could lower their own total with a negative tip (line 428) |
| REQ-CHK-10 | An order has 1 to 50 lines, each `quantity` is an integer from 1 to 99, and no meal (`menuItemId`) is repeated. Otherwise 400 `VALIDATION_ERROR` | 440, 331, 77 | High | Without this rule, a customer could lower their own total with a negative or decimal quantity (line 422) |
| REQ-CHK-11 | Promo codes are case-insensitive | 431 | Low | Limited harm: a code typed in lower case is rejected, but the customer can still order without it |
| REQ-CHK-12 | A valid order from a customer returns 201 with the created order | 331 | High | This is the main flow of the app. If it fails, no customer can order, and there is no workaround |

### Questions
| ID | Question | Assumption |
|---|---|---|
| Q-07 | The API takes the tip as a number (line 427) and applies it to each order (line 433). Should the frontend divide a percentage tip between the orders when the cart has several restaurants, so the tip is not paid once per restaurant? | Yes. The frontend should divide a percentage tip, so the customer pays it once |

Left out: unknown promo codes (431), `estimatedDeliveryAt` (442), the P2 quote endpoint (330), and the start status (already REQ-STA-01).

## 4. Auth

Status: drafted with AI, checked by an AI reviewer, then reviewed by Mahyar on 2026-12-28.

| ID | Requirement | Contract line | Risk | Why |
|---|---|---|---|---|
| REQ-AUT-01 | Public registration can never create an admin. Register with role `admin` returns 400 | 298, 282, 77 | High | Without this rule, anyone could get full control of the system |
| REQ-AUT-02 | Login with a wrong email or password returns 401 `INVALID_CREDENTIALS` | 283, 85 | High | Without this rule, someone could log in to another person's account |
| REQ-AUT-03 | A suspended user gets 403 `ACCOUNT_SUSPENDED` on every authenticated request, and also on login and refresh | 301, 283, 284 | High | Without this rule, a suspended user could keep using the system with an old token |
| REQ-AUT-04 | Reusing an old refresh token revokes that session and returns 401 `INVALID_REFRESH_TOKEN` | 299, 86 | High | Without this rule, a stolen refresh token would keep working |
| REQ-AUT-05 | Password hashes are never returned in any response | 302 | High | A leaked hash helps an attacker guess the password |
| REQ-AUT-06 | Registering with role `restaurant` also creates a restaurant with `isActive: false` and `isOpen: false` | 297 | High | Without this rule, a new restaurant would be public before the admin approves it (line 321) |
| REQ-AUT-07 | Register rejects a password shorter than 8 characters with 400 | 282, 105 | Medium | Limited harm: weak passwords are easier to guess |
| REQ-AUT-08 | Registering with an email that already exists returns 409 `EMAIL_ALREADY_EXISTS` | 282, 90 | Medium | Without this rule, two accounts could have the same email, so one login (line 283) would match two accounts |
| REQ-AUT-09 | Login with the correct email and password returns 200 with `access_token` and `refresh_token` | 283, 48 | High | If it fails, no user can log in, and there is no workaround |
| REQ-AUT-10 | A protected endpoint called with a missing or invalid access token returns 401 `UNAUTHORIZED` | 83 | High | Without this rule, anyone could use protected endpoints without logging in |

### Questions
| ID | Question | Assumption |
|---|---|---|
| Q-08 | Is `role` required on register, and what happens if it is missing? Line 282 lists `role: customer or restaurant` but does not say. | Required. A missing `role` gives 400 (lines 282, 77) |

Left out: rate limit (278), access token expiry and `TOKEN_EXPIRED` (84, 299), several sessions and revoking them on suspend (300), logout always 204 (285), the P2 logout-all (286), profile, addresses and uploads (288 to 293).

## 5. Permissions

Status: drafted with AI, checked by an AI reviewer, then reviewed by Mahyar on 2026-12-28.

| ID | Requirement | Contract line | Risk | Why |
|---|---|---|---|---|
| REQ-PER-01 | A customer who opens another customer's order gets 404 | 333 | High | Without this rule, a customer could see another person's address and phone (lines 213, 218) |
| REQ-PER-02 | `GET /orders` returns only the customer's own orders | 332 | High | Without this rule, a customer could see other people's orders |
| REQ-PER-03 | Every admin endpoint requires role `admin`. Other roles get 403 `FORBIDDEN` | 387, 87 | High | Without this rule, any user could suspend users or cancel orders |
| REQ-PER-04 | An owner who changes or deletes another restaurant's menu item gets 404 | 360, 368, 369 | High | Without this rule, one restaurant could change or delete another restaurant's menu |
| REQ-PER-05 | An owner who sends another restaurant's `restaurantId` cannot change that restaurant's data | 360 | High | Without this rule, an owner could act for another restaurant |
| REQ-PER-06 | The owner cannot change `isActive`, `ownerId`, `rating` or `reviewsCount`. A request that sends one of them returns 400 | 379, 56, 365 | High | Without this rule, an owner could approve their own restaurant or fake its rating |
| REQ-PER-07 | The admin cannot suspend an admin account, including their own | 409 | High | Without this rule, the admin could lock everyone out of the admin tools |
| REQ-PER-08 | The admin can change only a meal's availability, not its content | 411 | Medium | Exception to the method: if this rule fails, the admin does something not allowed, which is usually High. It stays Medium because the admin is trusted, and the owner can correct the meal content, which belongs to the owner (line 411) |
| REQ-PER-09 | Every other owner endpoint also requires role `restaurant`. Other roles get 403 `FORBIDDEN` (order status is already REQ-STA-07) | 360, 87 | High | Without this rule, a customer could change a restaurant's profile or menu |
| REQ-PER-10 | After the admin approves a restaurant (`PATCH /admin/restaurants/:id/status` with `isActive: true`), the restaurant and its meals appear in the public lists | 395, 321, 312 | High | Without this rule, an approved restaurant stays hidden from customers, so the restaurant journey cannot finish |

### Questions
| ID | Question | Assumption |
|---|---|---|
| Q-09 | When an owner sends `restaurantId` as a query parameter, is it rejected with 400 or ignored? In a request body it gives 400, because unknown fields are rejected (line 56), but the contract does not say this for query parameters. | None, needs testing |
| Q-10 | Can an owner whose restaurant is not approved yet (`isActive: false`) create and edit menu items? Line 297 expects the owner to complete the profile before approval, but does not mention the menu. | Allowed, because the contract sets no limit |
| Q-12 | Which error code is returned when an admin tries to suspend an admin account? Line 409 does not say. | None, needs testing |

Left out: another restaurant's orders and order status (already REQ-STA-06 and REQ-STA-07), another restaurant's reviews (already REQ-REV-03), active categories only (378), categories and orders never deleted (410, 412), customer-only addresses (289), and upload roles (293).

## 6. Reviews

Status: drafted with AI, checked by an AI reviewer, then reviewed by Mahyar on 2026-12-28.

| ID | Requirement | Contract line | Risk | Why |
|---|---|---|---|---|
| REQ-REV-01 | A customer can review a meal only if it was in their own delivered order. Otherwise 400 `REVIEW_NOT_ELIGIBLE` | 462, 82 | High | Without this rule, anyone could post fake reviews and change a restaurant's rating |
| REQ-REV-02 | A second review of the same meal by the same customer returns 409 `REVIEW_ALREADY_EXISTS` | 462, 335 | High | Without this rule, one customer could push a rating up or down |
| REQ-REV-03 | An owner can report only reviews on their own restaurant. Reporting another restaurant's review returns 404 | 381, 360 | High | Without this rule, an owner could hide reviews of other restaurants from public lists (line 466) |
| REQ-REV-04 | Reported reviews are not in public lists | 322 | Medium | Limited harm: a review that an owner reported stays public until the admin acts (line 466) |
| REQ-REV-05 | When the admin hides a review, it is removed from the rating counters | 466 | Medium | The rating stays wrong until the counters are fixed. The workaround is the reconcile script (line 467) |
| REQ-REV-06 | Rating counters include every review that is not hidden, including reported ones | 465 | High | An owner could otherwise remove bad ratings just by reporting them |
| REQ-REV-07 | `rating` must be an integer from 1 to 5. Any other value returns 400 `VALIDATION_ERROR` | 463, 77 | Medium | A value out of range makes the restaurant rating wrong for everyone |
| REQ-REV-08 | The API returns `rating` = sum / count with 1 decimal, and 0 when there are no reviews | 464 | Low | The harm is small: only the displayed number is wrong |
| REQ-REV-09 | Hidden reviews are not in public lists | 322, 466 | Medium | Hiding is the admin's only way to remove a review, because reviews are never deleted (line 57). If it fails, an abusive review stays public |

### Questions
| ID | Question | Assumption |
|---|---|---|
| Q-11 | Should an admin approve a review before it is public? The contract shows it until someone reports it (lines 322, 466). | No in v1. Reviews are public until someone reports them (lines 322, 466). Known gap |

Left out: dismiss-report (466), the reconcile script (467), comment trimming and length (463, 101), `GET /menu-items/:id/reviews/mine` (336), and review editing and deleting, which are out of v1 (29).

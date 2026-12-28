# Requirements Analysis

Source of truth: docs/API_CONTRACT.md
Note: this analysis was done after development.

## 1. Order cancellation

Status: drafted with AI, reviewed by Mahyar on 2026-12-28.

| ID | Requirement | Contract line | Risk | Why |
|---|---|---|---|---|
| REQ-CAN-01 | A customer can cancel their own order while it is pending or preparing | 450 | High | A wrong rule cancels food that is already on the way |
| REQ-CAN-02 | A restaurant owner must give a reason to cancel an order | 449 | Medium | The customer does not know why the order was cancelled |
| REQ-CAN-03 | An admin can cancel any order that is not delivered or cancelled | 451 | High | The admin is the only one who can stop an order that is ready or on the way |
| REQ-CAN-04 | A cancelled order must save who cancelled it, and the reason if one was given | 453 | Medium | The team cannot solve a complaint without this information |
| REQ-CAN-05 | A restaurant owner can cancel an order only while it is pending or preparing | 449 | High | A wrong rule lets the owner cancel food that is already on the way, and a cancelled order is final, so it cannot be undone (line 453) |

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

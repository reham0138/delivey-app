# Project overview (for QA)

Written 2026-12-27 from the contract and the code at commit d1bc8d9.
Nothing here was tested on the live site. Line numbers refer to `docs/API_CONTRACT.md`.

## What it is
A training project: customers order food from restaurants. It has no real customers and no real payments.

## Which document wins
1. `docs/API_CONTRACT.md` is the source of truth.
2. `Delevery-app.md` is the older product idea. Some parts were never built or were changed. Use it only when the contract says nothing.

## Roles
| Role | Can do |
|---|---|
| Customer | Browse, order, cancel early, review delivered meals |
| Restaurant owner | Manage the menu, move orders forward, cancel early, report reviews |
| Admin | Manage users, restaurants, orders, reviews and meal availability |

**There is no driver role.** It is out of scope (line 26). The restaurant owner sets `on_the_way` and `delivered`.

## Order life
`pending -> preparing -> ready -> on_the_way -> delivered`
Only the restaurant owner moves an order, one step at a time.

| Status | Customer can cancel | Owner can cancel | Admin can cancel |
|---|---|---|---|
| pending, preparing | Yes | Yes, with a reason | Yes, with a reason |
| ready, on_the_way | No | No | Yes, with a reason |
| delivered, cancelled | No | No | No |

The code in `backend/src/modules/orders/order-rules.ts` matches this table.

## Payment
- Cash: `pending`, then `paid` automatically when the order is `delivered` (line 457).
- Card: `simulated`. No gateway and no refunds (line 458).
- In the code, cancelling an order does not change its payment status.
- Revenue counts only `delivered` orders.

## Gaps in the design
These are questions, not confirmed bugs.

1. **Customer refuses the order at the door.** The status is `on_the_way`, so the restaurant cannot cancel it. Only the admin can. If the owner marks it `delivered` instead, a cash order becomes `paid`, counts as revenue, and the customer can review it.
2. **No failed delivery status.** A refused order and a normal cancellation look the same, except for the text of the reason. `cancelledBy` says `admin`, not who caused it.
3. **"Driver tip" without a driver.** Checkout asks for a driver tip, but the system has no driver. It is not clear who receives it.
4. **Payment status after cancelling a cash order.** The contract does not define it. The code leaves it as `pending`.
5. **Two people act at the same time.** For example, the customer cancels while the owner moves the order to `ready`. The contract does not say who wins. Needs testing.

## Useful expected results from the older document
The contract says nothing about these, so they support two suspected bugs in `STATUS.md`:
- The cart must survive a refresh.
- An unknown link must show a 404 page.

## Out of scope for testing
Driver features, real card payments, refunds, notifications, password reset, and semantic search.

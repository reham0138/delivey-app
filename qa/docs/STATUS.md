# Status (2026-12-28)

Branch: qa/test-plan
Live site: https://delivey-app.onrender.com

## Done
- Corrected the testing section in README
- Requirements analysis, area 1: order cancellation (reviewed by Mahyar)
- Requirements analysis, area 2: order status changes (reviewed by Mahyar)

## Now
Requirements analysis, area 3 of 6: checkout. Not started.

## Next
1. Other areas: auth, permissions, reviews
2. Test plan, then 28 test cases
3. Bug reports, Postman, Playwright, GitHub Actions

## Notes for later
- Test cases: split REQ-STA-03 into skip ahead, go back, same status, and cancelled
- Checkout area: a client that sends `status` when creating an order gets 400 (line 354)

## Possible bugs
9 possible bugs, none confirmed on the live site.
1. The cart is empty after a refresh
2. A failed address save can cause a duplicate order
3. Register accepts 6 characters, but the API needs 8
4. An unknown link shows an empty page
5. Some POST endpoints return 201 instead of 200
6. A percentage tip is multiplied when the cart has several restaurants (check the contract)
7. An old delivery time from a saved draft is sent and rejected
8. The promo field can differ from the applied promo code
9. The name typed at checkout is not sent with the order

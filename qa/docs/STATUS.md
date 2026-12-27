# Status (2026-12-26)

Branch: qa/test-plan
Live site: https://delivey-app.onrender.com

## Done
- Corrected the testing section in README
- Code review: 5 possible bugs, not yet reproduced on the live site

## Now
Requirements analysis, area 1 of 6: order cancellation (REQ-CAN-02)

## Next
1. Other areas: order status, checkout, auth, permissions, reviews
2. Test plan, then 28 test cases
3. Bug reports, Postman, Playwright, GitHub Actions

## Possible bugs
1. The cart is empty after a refresh
2. A failed address save can cause a duplicate order
3. Register accepts 6 characters, but the API needs 8
4. An unknown link shows an empty page
5. Some POST endpoints return 201 instead of 200 
6. A percentage tip is multiplied when the cart has several restaurants (check the contract)
7. An old delivery time from a saved draft is sent and rejected
8. The promo field can differ from the applied promo code
9. The name typed at checkout is not sent with the order
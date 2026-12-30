# Status (2026-12-30)

Branch: qa/test-plan
Live site: https://delivey-app.onrender.com

## Done
- Corrected the testing section in README
- Requirements analysis, area 1: order cancellation (reviewed by Mahyar)
- Requirements analysis, area 2: order status changes (reviewed by Mahyar)
- Requirements analysis, areas 3 to 6: checkout, auth, permissions, reviews (reviewed by Mahyar). Findings and decisions are in `qa/docs/review-report.md`
- Test plan: `qa/docs/test-plan.md` (reviewed by Mahyar)

## Now
Test cases for the High set. Not started.

## Next
1. First manual round of the High set (browser and manual Postman requests), with bug reports (GitHub Issues on this fork): target 2027-01-05
2. Automated Postman checks, Playwright, GitHub Actions: no date yet

## Notes for later
- Test cases: split REQ-STA-03 into skip ahead, go back, same status, and cancelled
- Test cases: split the conditions in REQ-CHK-03, CHK-04, CHK-10, REV-01 and REV-07 into separate test cases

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

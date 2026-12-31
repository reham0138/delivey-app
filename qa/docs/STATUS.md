# Status (2026-12-31)

Branch: qa/test-cases
Live site: https://delivey-app.onrender.com

## Done
- Corrected the testing section in README
- Requirements analysis, area 1: order cancellation (reviewed by Mahyar)
- Requirements analysis, area 2: order status changes (reviewed by Mahyar)
- Requirements analysis, areas 3 to 6: checkout, auth, permissions, reviews (reviewed by Mahyar). Findings and decisions are in `qa/docs/review-report.md`
- Test plan: `qa/docs/test-plan.md` (reviewed by Mahyar)
- Test cases for the High set: `qa/docs/test-cases.md` (79 test cases, checked by the AI reviewer, key sections reviewed by Mahyar). Findings and decisions are in `qa/docs/review-report.md`

## Now
First manual round of the High set (browser and manual Postman requests). Not started. Begin with the setup steps S1 to S10 in `qa/docs/test-cases.md`. Bugs are reported as GitHub Issues on this fork. Target: 2027-01-05.
Open points:
- 3 codes to record during the test, under "Codes to record": TC-PER-08 (Q-09), TC-PER-11 (Q-12), TC-AUT-05.
- The 3 "Local copy" tests (TC-AUT-01, TC-CHK-13, TC-PER-11) need Mahyar's database check (S11) first. Without it, they are Blocked.

## Next
1. Automated Postman checks, Playwright, GitHub Actions: no date yet

## Notes for later
- Medium test cases: split REQ-STA-03 into skip ahead, go back, same status, and cancelled
- Medium test cases: `WELCOME10` (REQ-CHK-07) belongs to the Medium set. It was taken out of TC-CHK-05
- Medium test cases: split the conditions in REQ-REV-07 into separate test cases (CHK-03, CHK-04, CHK-10 and REV-01 are split in the High set)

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

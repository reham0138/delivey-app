# Test Plan

Status: decisions by Mahyar, drafted with AI, reviewed by Mahyar on 2026-12-30.

Source of truth: `docs/API_CONTRACT.md`. Requirements: `qa/docs/requirements-analysis.md` (56 rows).
This QA phase has not started testing yet. Testing done during development is described in README.md. Every activity below is planned.

## 1. Goal
Goal: check that the main v1 rules in the contract work, starting with the highest risk, and report every bug with clear steps.

Planned order:
1. Login and permissions
2. The restaurant journey: register, then admin approval (REQ-PER-10)
3. The customer journey: order, then each status step, until `delivered`

All 35 High requirements are tested first. Then Medium, then Low, as time allows.

## 2. In scope

| Area | High | Medium | Low | Total |
|---|---|---|---|---|
| 1. Order cancellation (CAN) | 3 | 3 | 0 | 6 |
| 2. Order status changes (STA) | 4 | 4 | 1 | 9 |
| 3. Checkout (CHK) | 7 | 4 | 1 | 12 |
| 4. Auth (AUT) | 8 | 2 | 0 | 10 |
| 5. Permissions (PER) | 9 | 1 | 0 | 10 |
| 6. Reviews (REV) | 4 | 4 | 1 | 9 |
| **Total** | **35** | **18** | **3** | **56** |

Payment is tested through totals (REQ-CHK-02) and payment status (REQ-STA-08, STA-09): cash and simulated card. Payment status is in scope, so REQ-STA-08 and STA-09 run together with the High set.
Any requirement not run by the end is listed by ID in the test summary as "not tested".

## 3. Out of scope

| Item | Reason |
|---|---|
| Real card payments, a payment gateway, refunds | Card is simulated, no gateway, no refunds (lines 27, 458) |
| Driver role and dispatch | Out of v1 (line 26). The owner sets `on_the_way` and `delivered` |
| Notifications, real-time sockets | Out of v1 (line 28) |
| Review editing and deleting | Out of v1 (line 29) |
| Restaurant-level stats endpoint | Out of v1 (line 30) |
| Password reset, audit logs | Out of v1 (line 31) |
| Semantic search | Separate service, out of v1 (line 32) |
| Rows under "Left out" in the requirements analysis | Not chosen as requirements |

## 4. Approach and test levels
Risk-based: High, then Medium, then Low. The order is Mahyar's decision: a manual first round, then automated Postman checks, then Playwright.

| Step | Tool | Used for |
|---|---|---|
| 1. Manual round | Browser, live site | What a user can see and do: both journeys end to end |
| 1. Manual round | Postman, by hand, live site | Rules the browser cannot reach, for example a negative tip, a wrong role, or another restaurant's ID |
| 2. Automated API checks | Postman | The step 1 Postman requests, turned into automated checks |
| 3. UI end to end | Playwright | A few main journeys: login per role, restaurant register and approval, customer order to `delivered` |

Automate a test only if it is repeated, important and stable.
- Smoke suite, on every pull request: login per role, one customer order to `delivered`, one permission check (403).
- Full regression: every night.

## 5. Environment and test data

| Run | Where | Accounts |
|---|---|---|
| Manual, Postman | Live site (see `STATUS.md`) | Test accounts created by Mahyar (below) |
| Playwright | A temporary copy inside GitHub Actions, with MongoDB and seed data, not the live site | Created by the seed (contract section 10). The admin comes from the seed (line 298) |

- Accounts on the live site: 2 customers, 2 restaurant owners, 1 admin, and 1 extra user to suspend. The admin is the existing account, because registration cannot create an admin (line 298). Mahyar creates only the 5 other accounts and keeps the details outside the repository.
- Browsers: Chrome on desktop and one mobile screen size.
- Every name we create starts with `QA-`.
- Login: access tokens last 15 minutes, and a used refresh token cannot be used again (line 299). Postman refreshes the token and saves the new pair each time.
- Login limit: 10 requests per minute per IP on login, register and refresh (line 278). Each run logs in once per role and reuses the session (`storageState` in Playwright, a token variable in Postman). Auth tests are spaced out.
- The `storageState` file is added to `.gitignore` before the first Playwright run. Emails, passwords and tokens stay in local environment files or CI secrets.

## 6. Entry and exit criteria

**Entry** (Mahyar's decision)
- Test cases for all 35 High requirements, plus REQ-STA-08 and STA-09, are written and reviewed by Mahyar.
- The live site responds, and every test account can log in.
- For Playwright: the temporary copy is running and seeded.

**Exit**
- Every High test case, plus REQ-STA-08 and STA-09, was run. A test that cannot run is marked "Blocked" with the reason.
- No serious bug is open without a written decision by Mahyar.
- Every fixed bug was retested, and the related area got a regression run.
- Small open bugs are listed as known issues in the test summary.

A serious bug stops a main journey, exposes or changes another user's data, or makes a total wrong.

**Schedule**
- First manual round of the High set, with manual Postman requests and bug reports: by 2027-01-05.
- Automated Postman checks, Playwright and CI come after it. No date yet.

## 7. Risks

| No. | Risk | What we do |
|---|---|---|
| 1 | The login limit (line 278) blocks runs with 429 `TOO_MANY_REQUESTS` | Log in once per role per run, reuse the session, and space out the Auth tests |
| 2 | Tests on the live site leave data that cannot be deleted (line 410). Delivered test orders add to the revenue stats (line 472), and test reviews change public ratings (line 465) | Use only our test accounts and names starting with `QA-`. Never suspend or change an account we did not create |
| 3 | Some rules have no known error code (Q-06, Q-09, Q-12) | Mahyar decides the expected result before the test runs |
| 4 | The code differs from the contract, because the analysis was done after development | The contract wins. Each difference is a bug, and the expected result is not changed |
| 5 | Playwright tests become flaky and block pull requests | Keep Playwright to a few journeys. Put rules and permissions in Postman |
| 6 | Time runs out before Medium and Low are tested | High first. Every untested requirement is listed by ID in the test summary |

## 8. Deliverables

| Deliverable | Location | Status |
|---|---|---|
| Test plan | `qa/docs/test-plan.md` | Done |
| Test cases (TC-...) | `qa/docs/` | Planned |
| Bug reports (BUG-01, BUG-02, ...) | GitHub Issues on this fork | Planned |
| Postman collection, without secrets | `qa/` | Planned |
| Playwright tests and GitHub Actions workflow | `qa/` | Planned |
| Test summary: results, known issues, not tested | `qa/docs/` | Planned |

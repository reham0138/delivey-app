# Crown & Anchor Delivery: QA work

Food delivery app: React frontend, NestJS + MongoDB backend.
This fork adds structured QA in `qa/`.

## Before you start
- Read `qa/docs/STATUS.md` first.
- Source of truth: `docs/API_CONTRACT.md`. Read only the section you need.
- For roles, order rules and known gaps, read `qa/docs/PROJECT_OVERVIEW.md`.

## Rules
- Do not change `docs/API_CONTRACT.md`. Report a mismatch as a bug.
- Do not change an expected result to make a test pass.
- Do not change app code unless Mahyar asks for a fix.
- Do not write passwords or tokens in any file.
- AI may draft requirements. Mahyar checks every row and makes the final decision.
- If a "Why" mentions another part of the system, such as payment or revenue, check it in the contract and cite the line. If you cannot find it, do not write it.
## Conventions
- IDs: REQ-CAN-01, TC-CAN-01, BUG-01
- One small branch per result: qa/test-plan, qa/test-cases
- Pull requests go to this fork, not to the team repository.

## Before you finish
Update `qa/docs/STATUS.md`. Replace old information; do not add a diary.
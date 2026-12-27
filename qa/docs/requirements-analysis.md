# Requirements Analysis

Source of truth: docs/API_CONTRACT.md
Note: this analysis was done after development.

## 1. Order cancellation

Status: drafted with AI, reviewed by Mahyar on 2026-12-27.
| ID | Requirement | Contract line | Risk | Why |
|---|---|---|---|---|
| REQ-CAN-01 | A customer can cancel their own order while it is pending or preparing | 450 | High | A wrong rule cancels food that is already on the way |
| REQ-CAN-02 | A restaurant owner must give a reason to cancel an order | 449 | Medium | The customer does not know why the order was cancelled |
| REQ-CAN-03 | An admin can cancel any order that is not delivered or cancelled | 451 | High | The admin is the only one who can stop an order that is ready or on the way |
| REQ-CAN-04 | A cancelled order must save who cancelled it, and the reason if one was given | 453 | Medium | The team cannot solve a complaint without this information |

### Questions
| ID | Question | Assumption |
|---|---|---|
| Q-01 | What is the payment status after a cash order is cancelled? The contract does not say. | It stays pending |
| Q-02 | Who should cancel the order if the customer refuses it at the door? The restaurant cannot cancel it when it is on the way. | The restaurant contacts the admin, and the admin cancels it with a reason |

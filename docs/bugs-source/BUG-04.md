# BUG-04 · An exact final payment can be rejected

## In plain language

A patient can pay the correct remaining amount and still be told it is too much.

## Technical details

After recording a payment of `0.10` against a `0.30` invoice, the exact remaining payment of `0.20` fails. Floating-point subtraction makes the stored balance slightly smaller than `0.20`.

**Evidence in the original audit** · Confirmed against MongoDB

[Original audit](../audit/audit-results.md) · [Balance calculation](../../src/modules/billing/controllers/billingController.js#L22) · [overpayment check](../../src/modules/billing/controllers/billingController.js#L122)

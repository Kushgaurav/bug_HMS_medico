# BUG-57 · A cancelled invoice still shows money due

## In plain language

The balance can make a cancelled bill look collectible.

## Technical details

Cancelling an unpaid invoice leaves a positive amount in the Balance column. A cancelled 100-unit invoice continued to show a balance of 100 even though the payment handler refused further payments.

**Evidence in the original audit** · Medium · MongoDB and frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Cancellation](../../src/modules/billing/controllers/billingController.js#L138) · [payment status check](../../src/modules/billing/controllers/billingController.js#L111) · [billing columns](../../public/app.js#L45)

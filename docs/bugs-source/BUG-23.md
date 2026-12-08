# BUG-23 · Discounts can make an invoice negative

## In plain language

An excessive discount can leave the bill showing a negative amount due.

## Technical details

Invoice creation accepts a discount larger than the charge plus tax. A 100-unit charge with a 120-unit discount saved a total and balance of −20 with status Unpaid.

**Evidence in the original audit** · Medium · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Invoice validation](../../src/modules/billing/validators/billingValidator.js#L3) · [invoice calculation](../../src/modules/billing/controllers/billingController.js#L39)

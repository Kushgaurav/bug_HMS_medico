# BUG-07 · Invoice totals ignore quantity

## In plain language

The invoice can charge for one item when staff entered several.

## Technical details

Invoice line calculations ignore the saved quantity. A line of three units at 50 persisted a total of 50 where 150 was due. The same calculation affects the invoice subtotal and balance.

**Evidence in the original audit** · **High** · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Invoice calculation](../../src/modules/billing/controllers/billingController.js#L5)

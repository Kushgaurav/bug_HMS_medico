# BUG-21 · A disabled lab test can still be ordered

## In plain language

A previously selected test can still be ordered after staff take it out of use.

## Technical details

A lab order can still be saved after its selected test is deactivated. The catalog omitted the deactivated test, but an order using the previously selected item entered the lab queue as Ordered.

**Evidence in the original audit** · Medium · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Catalog filter](../../src/modules/lab/controllers/labController.js#L20) · [order creation](../../src/modules/lab/controllers/labController.js#L50)

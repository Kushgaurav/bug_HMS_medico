# BUG-52 · Number inputs can corrupt totals or stock

## In plain language

Some accepted number values can produce the wrong bill or stock count.

## Technical details

Accepted numeric text can corrupt invoice totals and medication stock through the API. The validator accepts numeric strings but forwards the original values, so JavaScript concatenates text during arithmetic. Two charges that should total 30 produced an invoice for 10,200, and a five-unit restock raised stock from ten to 105.

**Evidence in the original audit** · **High** · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Validation middleware](../../src/common/middleware/validate.js#L4) · [invoice arithmetic](../../src/modules/billing/controllers/billingController.js#L5) · [restocking calculation](../../src/modules/pharmacy/controllers/pharmacyController.js#L56)

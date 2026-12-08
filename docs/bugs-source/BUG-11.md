# BUG-11 · The low-stock list misses the reorder threshold

## In plain language

A medicine can be due for replenishment and still be left off the low-stock list.

## Technical details

A medication at its exact reorder level is omitted from the low-stock list even though the handler documents an inclusive threshold. This delays the restock signal.

**Evidence in the original audit** · Medium · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Low-stock query](../../src/modules/pharmacy/controllers/pharmacyController.js#L76)

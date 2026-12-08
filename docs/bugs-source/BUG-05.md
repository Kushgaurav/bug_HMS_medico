# BUG-05 · A failed dispense can reduce stock

## In plain language

The stock count can go down even when the system saves no record of giving out the medicine.

## Technical details

Pharmacy commits stock decrements separately from the dispense record. A later write failure can leave inventory reduced and the dispense record missing.

**Evidence in the original audit** · Source confirmed · Failure handling

[Original audit](../audit/audit-results.md) · [Dispense writes](../../src/modules/pharmacy/controllers/pharmacyController.js#L125)

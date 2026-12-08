# BUG-86 · Inactive medicine can still be dispensed

## In plain language

A medicine taken out of use can still be recorded as issued.

## Technical details

A medication deactivated in the catalog can still be dispensed using an earlier selection. The item was absent from the active catalog, but a dispense recorded the medication and decremented stock.

**Evidence in the original audit** · **High** · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Active inventory filter](../../src/modules/pharmacy/controllers/pharmacyController.js#L20) · [dispense validation](../../src/modules/pharmacy/controllers/pharmacyController.js#L92)

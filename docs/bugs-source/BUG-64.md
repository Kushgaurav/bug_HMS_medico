# BUG-64 · Editing a medication can save a negative price

## In plain language

A price rejected on creation can still be saved through the edit screen.

## Technical details

Medication creation rejected a negative unit price, but editing accepted and stored it. A subsequent synthetic dispense calculated a negative charge. The update path skips the create route's price constraint.

**Evidence in the original audit** · **High** · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Pharmacy route rules](../../src/modules/pharmacy/routes/pharmacyRoutes.js#L11) · [price validation](../../src/modules/pharmacy/validators/pharmacyValidator.js#L3) · [dispense arithmetic](../../src/modules/pharmacy/controllers/pharmacyController.js#L112)

# BUG-35 · Two dispenses can use the same stock

## In plain language

Staff can both give out units when there are enough units for only one dispense.

## Technical details

Two staff can dispense against the same remaining inventory at once. Starting with five units, two separate single-line dispenses each recorded four units issued. Both succeeded and the saved inventory still showed one unit.

**Evidence in the original audit** · **High** · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Stock check](../../src/modules/pharmacy/controllers/pharmacyController.js#L100) · [stock and dispense writes](../../src/modules/pharmacy/controllers/pharmacyController.js#L125)

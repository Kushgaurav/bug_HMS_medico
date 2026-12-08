# BUG-68 · Stock setup accepts fractions that cannot be dispensed

## In plain language

The catalog can show a leftover quantity the dispensing form cannot issue.

## Technical details

Medication setup accepts fractional stock while restocking and dispensing require whole units. Starting from 1.5 units, dispensing one left 0.5 listed in inventory, and the remaining amount could not be issued.

**Evidence in the original audit** · Medium · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Pharmacy input rules](../../src/modules/pharmacy/validators/pharmacyValidator.js#L3) · [inventory model](../../src/modules/pharmacy/models/Drug.js#L3)

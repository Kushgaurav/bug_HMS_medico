# BUG-36 · An older medication form can restore spent stock

## In plain language

Changing a price from a form opened earlier can bring dispensed stock back into the count.

## Technical details

Saving an older medication detail form can undo a dispense. A dispense reduced stock from ten units to six. Later, changing only the price in a form opened before the dispense restored stock to ten and left the dispense recorded.

**Evidence in the original audit** · **High** · MongoDB and frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Medication fields](../../public/app.js#L43) · [prefilled edit form](../../public/app.js#L277) · [inventory update](../../src/modules/pharmacy/controllers/pharmacyController.js#L45)

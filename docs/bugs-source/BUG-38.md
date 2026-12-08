# BUG-38 · Orders, bills and dispenses can point to the wrong visit

## In plain language

A record can show one patient in the form and link to another patient's visit.

## Technical details

Lab orders, invoices, and dispenses can each be saved with a visit reference that belongs to a different patient from the patient selected on the form. All three synthetic records retained the inconsistent association.

**Evidence in the original audit** · **High** · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Lab orders](../../src/modules/lab/controllers/labController.js#L50) · [invoice creation](../../src/modules/billing/controllers/billingController.js#L39) · [dispense creation](../../src/modules/pharmacy/controllers/pharmacyController.js#L132)

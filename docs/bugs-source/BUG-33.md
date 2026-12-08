# BUG-33 · A result can be entered before sample collection

## In plain language

The system can record a lab result before the sample has been logged.

## Technical details

The lab saves a result before the order has a recorded sample collection. The saved order had a result and result timestamp while its status was Ordered and the collection timestamp was absent. This breaks the order's specimen-to-result trace.

**Evidence in the original audit** · **High** · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Result handler](../../src/modules/lab/controllers/labController.js#L114) · [documented order states](../../src/modules/lab/models/LabOrder.js#L14)

# BUG-34 · A replacement lab result can erase the earlier result and notes

## In plain language

Saving a correction can remove the previous result and its observation.

## Technical details

Re-entering a result overwrites the previous value and can delete its notes. After a second save, the stored order held the new result alone. The original value and unchanged observation were gone.

**Evidence in the original audit** · **High** · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Result form](../../public/app.js#L297) · [result write](../../src/modules/lab/controllers/labController.js#L126) · [result fields](../../src/modules/lab/models/LabOrder.js#L23)

# BUG-73 · Cancelled lab orders still accept results

## In plain language

The lab can save new results against a test that was already cancelled.

## Technical details

A lab result can be saved after its order has been cancelled. In the controlled test, result entry started first, cancellation succeeded, and the in-flight result then also succeeded. The saved order was Cancelled and contained the new result.

**Evidence in the original audit** · **High** · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Result write](../../src/modules/lab/controllers/labController.js#L114) · [cancellation write](../../src/modules/lab/controllers/labController.js#L134)

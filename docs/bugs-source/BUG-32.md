# BUG-32 · A lab test name can disagree with its catalog entry

## In plain language

The lab queue can show a different test name from the one actually selected.

## Technical details

The lab order form lets the selected catalog item and its displayed name disagree. An order saved the reference for one active test with the name of another. The queue displayed the saved name, which can direct the lab toward the wrong test.

**Evidence in the original audit** · **High** · MongoDB and frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Lab form and queue](../../public/app.js#L41) · [name serialization](../../public/app.js#L221) · [order creation](../../src/modules/lab/controllers/labController.js#L50)

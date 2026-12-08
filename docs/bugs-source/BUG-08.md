# BUG-08 · Visit lab orders do not reach the lab queue

## In plain language

Staff can order a test from a visit and the lab may never see it in its work list.

## Technical details

The visit's **Add lab order** action saves an entry in the chart and reports success. It creates no matching order in the laboratory queue, so the collection and results workflow never sees it.

**Evidence in the original audit** · **High** · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Chart order handler](../../src/modules/emr/controllers/emrController.js#L99) · [operational lab order handler](../../src/modules/lab/controllers/labController.js#L50)

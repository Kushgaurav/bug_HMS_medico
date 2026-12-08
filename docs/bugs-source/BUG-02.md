# BUG-02 · Lab result leaves the order pending

## In plain language

The lab can save a result and still show the test as work that needs finishing.

## Technical details

Entering a result after collecting a sample returns success. The saved lab order stays at `sample_collected`, so completed work can remain in pending queues.

**Evidence in the original audit** · Confirmed against MongoDB

[Original audit](../audit/audit-results.md) · [Result handler](../../src/modules/lab/controllers/labController.js#L114) · [lab order state model](../../src/modules/lab/models/LabOrder.js#L14)

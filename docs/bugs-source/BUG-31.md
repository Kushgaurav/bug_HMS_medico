# BUG-31 · An old visit form can overwrite a newer edit

## In plain language

Saving a note from a form left open earlier can undo someone else's new diagnosis.

## Technical details

Saving a visit from an older form can undo a separate clinical edit. After a clinician updated the diagnosis, an older form saved a notes-only edit and restored the previous diagnosis. Both saves succeeded.

**Evidence in the original audit** · **High** · MongoDB and frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Prefilled edit form](../../public/app.js#L277) · [submission](../../public/app.js#L376) · [visit update](../../src/modules/emr/controllers/emrController.js#L65)

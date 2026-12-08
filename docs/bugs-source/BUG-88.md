# BUG-88 · A linked lab order is missing from the visit card

## In plain language

The patient's Lab results tab can show a result while the associated visit says it has no lab orders.

## Technical details

A lab order with a valid link to a visit appears in the patient's Lab results tab, while that same visit's history card says **No lab orders**. The encounter view reads only embedded entries and ignores linked operational orders.

**Evidence in the original audit** · **High** · MongoDB and frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Lab order write](../../src/modules/lab/controllers/labController.js#L50) · [visit link](../../src/modules/lab/models/LabOrder.js#L9) · [encounter history display](../../public/workspace.js#L95) · [patient Lab tab request](../../public/workspace.js#L129)

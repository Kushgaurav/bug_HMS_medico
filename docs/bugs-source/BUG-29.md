# BUG-29 · Editing a visit can move it to another patient

## In plain language

A visit and its prescriptions can end up in a different patient's chart.

## Technical details

The visit edit form lets staff change the patient on an existing chart entry. Saving the change moved the visit and its existing prescription from the original patient chart into the newly selected patient's history. A patient selection mistake can move clinical history across charts.

**Evidence in the original audit** · **High** · MongoDB and frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Visit form](../../public/app.js#L40) · [edit form](../../public/app.js#L277) · [visit update](../../src/modules/emr/controllers/emrController.js#L65)

# BUG-69 · Patient history ignores its Doctor filter

## In plain language

The chosen doctor can have no effect on the visits displayed.

## Technical details

Patient history shows a Doctor filter but omits it from the history request. With two clinician records in the fixture, a filtered history still displayed both.

**Evidence in the original audit** · Medium · Frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Medical records filters](../../public/app.js#L40) · [history request](../../public/app.js#L165) · [history handler](../../src/modules/emr/controllers/emrController.js#L45)

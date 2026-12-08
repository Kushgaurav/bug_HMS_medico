# BUG-26 · Pickers can miss records outside the first page

## In plain language

A patient or clinician can exist in the directory but be impossible to find in a form.

## Technical details

Record pickers search a single response of up to 100 records. With 101 patients, the picker reported **No matching records** for a patient outside the first page and made no search request. This can block booking, lab, dispensing, and billing forms that require patient selection.

**Evidence in the original audit** · Medium · Frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Reference request](../../public/workspace.js#L26) · [picker matching](../../public/workspace.js#L37)

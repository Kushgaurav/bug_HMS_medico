# BUG-85 · The last availability row cannot be cleared

## In plain language

After saving a weekly schedule, staff cannot restore the empty schedule through the editor.

## Technical details

A newly created clinician can have an empty availability schedule. After adding a row, the editor prevents removing the last row and the schedule update rejects an empty array, so the schedule cannot return to its original empty state through the normal control.

**Evidence in the original audit** · Low · MongoDB and frontend source confirmed

[Original audit](../audit/audit-results.md) · [Remove-item action](../../public/app.js#L335) · [schedule validation](../../src/modules/doctors/validators/doctorValidator.js#L29)

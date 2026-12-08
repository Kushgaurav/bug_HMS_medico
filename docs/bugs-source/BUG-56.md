# BUG-56 · A patient can have a future birth date

## In plain language

An invalid birth date can make the chart show a negative age.

## Technical details

Patient registration accepts a date of birth in the future. The chart computes a negative age from the saved date.

**Evidence in the original audit** · Medium · MongoDB and frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Patient date validation](../../src/modules/patients/validators/patientValidator.js#L3) · [patient age display](../../public/workspace.js#L73)

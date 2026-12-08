# BUG-28 · Patient search misses common name formats

## In plain language

Typing a full name or changing capitalization can hide a patient who is already listed.

## Technical details

The patient directory and workspace search miss common name queries. A synthetic patient was found by a case-matching first name, but lowercase and full-name queries both returned zero results.

**Evidence in the original audit** · Medium · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Workspace search](../../public/app.js#L352) · [patient search](../../src/modules/patients/controllers/patientController.js#L14)

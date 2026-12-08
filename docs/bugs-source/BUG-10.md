# BUG-10 · The care-team Department filter uses specialty

## In plain language

Searching for a department can hide staff who work in that department.

## Technical details

The care-team department filter searches the specialization field. It omits staff whose department and specialty differ, and a department filter overwrites a supplied specialization.

**Evidence in the original audit** · Medium · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Care-team filters](../../src/modules/doctors/controllers/doctorController.js#L16)

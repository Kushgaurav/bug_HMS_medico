# BUG-13 · Dashboard patient and staff counts are swapped

## In plain language

The dashboard can display the staff count under Patients and the patient count under Care team.

## Technical details

The dashboard swaps the patient and care-team counts. A fixture with eight patients and seven staff renders seven patients and eight staff.

**Evidence in the original audit** · Medium · Frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Dashboard data binding](../../public/app.js#L135)

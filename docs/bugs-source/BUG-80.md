# BUG-80 · A phone edit can split an allergy entry

## In plain language

Changing the phone number can turn one existing allergy into two separate entries.

## Technical details

Editing a patient's phone can change an untouched allergy entry. The edit form joins the stored list with commas and splits every submitted list at commas. In the test, a single existing allergy entry containing a comma became two entries after saving only a phone edit.

**Evidence in the original audit** · **High** · Frontend harness and MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Edit form initialization](../../public/app.js#L277) · [list serialization](../../public/app.js#L221) · [patient save](../../src/modules/patients/controllers/patientController.js#L55)

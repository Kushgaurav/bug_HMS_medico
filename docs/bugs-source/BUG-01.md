# BUG-01 · Patient list skips records

## In plain language

Some patients disappear when staff move to the next page of the directory.

## Technical details

The patient directory returned only seven of eight distinct demo patients across two pages of four, even though the API reported eight total. The offset adds one to the page size before multiplying.

**Evidence in the original audit** · Confirmed against MongoDB

[Original audit](../audit/audit-results.md) · [Patient directory pagination](../../src/modules/patients/controllers/patientController.js#L30)

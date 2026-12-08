# BUG-83 · A date filter can miss an appointment on that day

## In plain language

In some time zones, choosing the scheduled date can leave the appointment out of the results.

## Technical details

The appointment date filter can omit an appointment stored for the selected local day when the record contains a full timestamp. On a server west of UTC, date-only input was parsed at UTC midnight and then rounded using the previous local day. The date-only filter missed the fixture, while a full timestamp for the desired day found it.

**Evidence in the original audit** · Medium · MongoDB confirmed under a time-zone condition

[Original audit](../audit/audit-results.md) · [Date filter](../../src/modules/appointments/controllers/appointmentController.js#L70) · [dashboard date request](../../public/workspace.js#L244)

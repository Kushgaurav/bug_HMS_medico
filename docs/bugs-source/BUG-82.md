# BUG-82 · One patient can have overlapping visits

## In plain language

The same patient can be booked for two clinicians at the same time.

## Technical details

The same patient can be booked into overlapping visits with different clinicians. Two ordinary bookings saved for one synthetic patient, and rescheduling one visit to an overlapping time also succeeded. The conflict checks are scoped to the clinician.

**Evidence in the original audit** · Medium · MongoDB confirmed, scheduling policy to review

[Original audit](../audit/audit-results.md) · [Booking conflict check](../../src/modules/appointments/controllers/appointmentController.js#L20) · [rescheduling conflict check](../../src/modules/appointments/controllers/appointmentController.js#L126)

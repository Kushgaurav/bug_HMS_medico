# BUG-20 · Reopening an appointment can double-book a doctor

## In plain language

Putting a cancelled visit back on the schedule can reserve a time already taken.

## Technical details

Changing a cancelled visit back to Scheduled can double-book a doctor. The test saved two scheduled visits for the same doctor at 09:00–09:30 and 09:15–09:45. The status update skips the overlap check applied during booking and rescheduling.

**Evidence in the original audit** · **High** · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Booking checks](../../src/modules/appointments/controllers/appointmentController.js#L20) · [status update](../../src/modules/appointments/controllers/appointmentController.js#L183)

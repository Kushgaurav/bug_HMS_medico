# BUG-37 · Overlapping bookings can both be saved

## In plain language

Two appointments with intersecting times can both end up on a doctor's schedule.

## Technical details

Overlapping bookings with different start times can both succeed when staff submit them concurrently. The overlap check ran before either booking was saved and the database index allowed both starts.

**Evidence in the original audit** · **High** · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Booking overlap check](../../src/modules/appointments/controllers/appointmentController.js#L20) · [database index](../../src/modules/appointments/models/Appointment.js#L36)

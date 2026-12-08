# BUG-22 · Bookings ignore saved working hours

## In plain language

Staff can schedule a visit for a time the doctor's calendar says they are unavailable.

## Technical details

Booking and rescheduling ignore the doctor's saved weekly availability. A doctor with a 09:00–12:00 schedule could be booked at 16:00, and an existing visit could be moved to 15:00 on the same weekday.

**Evidence in the original audit** · Medium · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Availability update](../../src/modules/doctors/controllers/doctorController.js#L73) · [booking](../../src/modules/appointments/controllers/appointmentController.js#L12) · [rescheduling](../../src/modules/appointments/controllers/appointmentController.js#L112)

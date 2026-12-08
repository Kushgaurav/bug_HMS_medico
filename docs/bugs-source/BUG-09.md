# BUG-09 · Back-to-back bookings are blocked

## In plain language

A new visit cannot start exactly when the previous one ends.

## Technical details

Appointment booking and rescheduling both return HTTP 409 for adjacent visits that share only a boundary. This blocks back-to-back slots.

**Evidence in the original audit** · Medium · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Overlap rule](../../src/modules/appointments/controllers/appointmentController.js#L4)

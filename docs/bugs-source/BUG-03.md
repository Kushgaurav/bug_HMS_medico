# BUG-03 · Appointments can end before they start

## In plain language

Staff can accidentally book a visit that ends before it begins.

## Technical details

Appointment creation returns HTTP 201 when the end time is earlier than the start time. The validator checks the time format without comparing the endpoints.

**Evidence in the original audit** · Confirmed against MongoDB

[Original audit](../audit/audit-results.md) · [Appointment validators](../../src/modules/appointments/validators/appointmentValidator.js#L5)

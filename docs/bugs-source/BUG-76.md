# BUG-76 · Impossible dates can be changed to a different day

## In plain language

Entering a date such as February 30 can save a different date without warning.

## Technical details

The API accepts an impossible calendar date and stores a different date. A February 30 appointment became March 2, and a February 30 birth date in a leap year became March 1. API clients can silently book the wrong day or corrupt demographics.

**Evidence in the original audit** · Medium · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Appointment date schema](../../src/modules/appointments/validators/appointmentValidator.js#L5) · [patient date schema](../../src/modules/patients/validators/patientValidator.js#L3)

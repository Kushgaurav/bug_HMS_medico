# BUG-40 · A patient's appointment list can hide newer visits

## In plain language

A long chart history can crowd out newer appointments from the tab.

## Technical details

The patient chart's Appointments tab silently drops records after the first 100 in oldest-first order. With 100 completed visits and one future booking, it displayed the completed visits and omitted the future booking.

**Evidence in the original audit** · Medium · MongoDB and frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Chart fetch and rendering](../../public/workspace.js#L119) · [appointment ordering](../../src/modules/appointments/controllers/appointmentController.js#L89)

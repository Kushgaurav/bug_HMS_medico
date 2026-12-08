# BUG-24 · The Upcoming list can show past visits

## In plain language

The dashboard can fill the upcoming list with old visits and hide future ones.

## Technical details

The **Upcoming appointments** panel can show only past visits and omit future visits. With five past and two future appointments still marked Scheduled, the API returned the five oldest past visits and the dashboard rendered them under Upcoming. The Scheduled visits count uses the same unbounded-by-date query.

**Evidence in the original audit** · Medium · MongoDB and frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Dashboard query](../../public/app.js#L132) · [appointment sort](../../src/modules/appointments/controllers/appointmentController.js#L70)

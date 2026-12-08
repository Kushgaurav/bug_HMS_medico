# BUG-65 · Saving a booking can reopen the wrong chart

## In plain language

The booking can go to the chosen patient while the screen shows the patient it started from.

## Technical details

Saving a patient-chart action can return the user to a different patient from the one sent in the saved request. A chart-launched booking started with one patient, the form selection changed to another, and the success flow reopened the original chart. Staff can leave with the wrong understanding of whose appointment was booked.

**Evidence in the original audit** · **High** · Frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Prefilled chart action](../../public/workspace.js#L140) · [record submission and chart reopen](../../public/app.js#L375)

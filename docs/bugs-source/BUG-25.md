# BUG-25 · An appointment can display a day early

## In plain language

In some time zones, staff can see the visit on the day before its booked date.

## Technical details

An appointment displays one day early in time zones west of UTC. With the browser set to Los Angeles, a visit stored for 10 December displayed 9 December in both the list formatter and the patient chart.

**Evidence in the original audit** · Medium · Frontend harness confirmed

[Original audit](../audit/audit-results.md) · [List date formatter](../../public/app.js#L28) · [chart appointment dates](../../public/workspace.js#L100)

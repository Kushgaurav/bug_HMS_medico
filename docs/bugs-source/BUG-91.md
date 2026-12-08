# BUG-91 · The chart can advance age a day early

## In plain language

In some time zones, age can increase before the patient's birthday.

## Technical details

The patient chart can show an age one year too high on the day before a birthday. In the Pacific time-zone fixture, a stored date-only birthday was converted to the previous local day, so the chart already showed the next age.

**Evidence in the original audit** · Medium · Frontend harness confirmed under a time-zone condition

[Original audit](../audit/audit-results.md) · [Patient age calculation](../../public/workspace.js#L73) · [chart age display](../../public/workspace.js#L114)

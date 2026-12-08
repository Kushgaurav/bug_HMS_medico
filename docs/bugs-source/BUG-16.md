# BUG-16 · Lab technicians see an unavailable order action

## In plain language

The patient chart gives lab technicians a button for a task they cannot complete.

## Technical details

The chart offers **Order a test** to lab technicians, but the order-creation route is restricted to doctors and administrators. The UI links technicians to a workflow their role cannot complete.

**Evidence in the original audit** · Medium · Frontend harness and source confirmed

[Original audit](../audit/audit-results.md) · [Chart actions](../../public/workspace.js#L86) · [lab order permissions](../../src/modules/lab/routes/labRoutes.js#L19)

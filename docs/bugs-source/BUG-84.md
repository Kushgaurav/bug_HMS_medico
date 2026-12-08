# BUG-84 · A completed visit can be cancelled

## In plain language

The standard cancellation action can change a visit already recorded as completed.

## Technical details

The standard cancellation action can mark a Completed appointment as Cancelled. The test kept the completion note but replaced the status, obscuring whether the visit occurred.

**Evidence in the original audit** · Medium · MongoDB confirmed, correction policy to review

[Original audit](../audit/audit-results.md) · [Cancellation rule](../../src/modules/appointments/controllers/appointmentController.js#L168) · [status update](../../src/modules/appointments/controllers/appointmentController.js#L183)

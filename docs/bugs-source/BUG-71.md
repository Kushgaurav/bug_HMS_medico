# BUG-71 · Menus offer actions that cannot succeed

## In plain language

The portal can invite staff to take an action that the record's current status prevents.

## Technical details

Record detail menus offer actions the server rejects for the current state. Examples include rescheduling cancelled visits, collecting an already collected sample, recording payment on a paid invoice, and retrying a sent notification.

**Evidence in the original audit** · Low · Frontend harness, API and source confirmed

[Original audit](../audit/audit-results.md) · [Detail actions](../../public/app.js#L245) · [appointment state check](../../src/modules/appointments/controllers/appointmentController.js#L112) · [sample state check](../../src/modules/lab/controllers/labController.js#L98) · [payment state check](../../src/modules/billing/controllers/billingController.js#L111) · [retry state check](../../src/modules/notifications/controllers/notificationController.js#L119)

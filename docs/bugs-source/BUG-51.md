# BUG-51 · A simulated notification looks delivered

## In plain language

Staff can think an email or SMS was sent when the app only simulated it.

## Technical details

The Notifications workspace displays **Sent** with a send timestamp after simulated delivery. The local test created a Sent notification through the console-only sender. The normal workspace presents the status without labeling the simulation, so staff can mistake it for delivery of an email or SMS.

**Evidence in the original audit** · Medium · MongoDB and source confirmed

[Original audit](../audit/audit-results.md) · [Notification status column](../../public/app.js#L46) · [status write](../../src/modules/notifications/controllers/notificationController.js#L40) · [simulated sender](../../src/modules/notifications/utils/sender.js#L1)

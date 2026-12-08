# BUG-97 · Phone fields accept text that is not a phone number

## In plain language

Contact numbers can be saved with no usable digits.

## Technical details

Patient and care-team forms accept phone values made entirely of letters. The SMS validator also accepts a one-digit value with enough separators, and the simulator marks the notification Sent. Invalid contacts can therefore persist through ordinary intake or notification entry.

**Evidence in the original audit** · Medium · MongoDB and simulator confirmed

[Original audit](../audit/audit-results.md) · [Patient phone rule](../../src/modules/patients/validators/patientValidator.js#L8) · [care-team phone rule](../../src/modules/doctors/validators/doctorValidator.js#L8) · [SMS phone rule](../../src/modules/notifications/validators/notificationValidator.js#L12)

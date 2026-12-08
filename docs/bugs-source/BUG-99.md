# BUG-99 · Confirmation dialogs hide which record is affected

## In plain language

Before confirming an important change, staff can lose the information identifying the target.

## Technical details

Consequential actions discard record identity when they replace the details dialog. Appointment cancellation, lab result entry, and payment entry all opened without the patient's name or an equivalent record identifier. The lab form also omitted the test name, and the payment form omitted the current balance. Staff lose the context they need to verify the target before committing a change.

**Evidence in the original audit** · Medium · Frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Record action forms](../../public/app.js#L288) · [generic confirmation dialog](../../public/app.js#L305)

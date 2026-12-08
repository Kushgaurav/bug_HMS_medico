# BUG-30 · Cleared allergies can remain on the chart

## In plain language

Removing the last allergy or condition can leave the old alert visible.

## Technical details

Clearing the last allergy or chronic condition from the patient edit form reports success but leaves the old entries saved. The form omits both fields when cleared, so the chart can continue displaying a stale clinical alert. A direct update with empty lists cleared the synthetic record.

**Evidence in the original audit** · **High** · MongoDB and frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Patient fields](../../public/app.js#L37) · [form serialization](../../public/app.js#L221) · [patient update](../../src/modules/patients/controllers/patientController.js#L55)

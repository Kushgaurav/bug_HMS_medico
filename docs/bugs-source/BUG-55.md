# BUG-55 · Required clinical fields accept spaces alone

## In plain language

Staff can save a prescription or result that looks empty when reopened.

## Technical details

Required clinical fields accept whitespace alone. The portal saved a prescription with an empty-looking medication name and a lab result with empty-looking content. The lab order also received a result timestamp.

**Evidence in the original audit** · Medium · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Prescription schema](../../src/modules/emr/validators/emrValidator.js#L25) · [result schema](../../src/modules/lab/validators/labValidator.js#L22) · [result save](../../src/modules/lab/controllers/labController.js#L114)

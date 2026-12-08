# BUG-12 · Visit history shows older visits first

## In plain language

Staff looking for the latest visit can be shown an older one first.

## Technical details

Patient visit history places older visits ahead of newer visits. This regresses the newest-first ordering present before the exercise changes.

**Evidence in the original audit** · Medium · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Visit history query](../../src/modules/emr/controllers/emrController.js#L45)

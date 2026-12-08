# BUG-92 · Retrying a visit save can add a duplicate

## In plain language

Submitting the same intended encounter again can create a second history entry.

## Technical details

Retrying the same successful visit creation creates a duplicate encounter. Two identical submissions for one synthetic appointment created two distinct visit records, both retained in the database. A user who retries after a lost response can add duplicate entries to visit history.

**Evidence in the original audit** · Medium · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Visit creation](../../src/modules/emr/controllers/emrController.js#L4) · [appointment link](../../src/modules/emr/models/MedicalRecord.js#L23)

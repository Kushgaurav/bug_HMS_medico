# BUG-06 · Adding a prescription removes the previous one

## In plain language

A new prescription can erase another prescription from the same visit.

## Technical details

Adding a second prescription silently deletes the first from the visit. Both requests return success, and the saved record contains only the second prescription. This can leave the care team with an incomplete medication list.

**Evidence in the original audit** · **High** · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Prescription handler](../../src/modules/emr/controllers/emrController.js#L81)

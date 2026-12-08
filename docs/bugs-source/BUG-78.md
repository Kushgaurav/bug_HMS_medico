# BUG-78 · A follow-up can precede the visit

## In plain language

The chart can show a follow-up date earlier than the encounter it follows.

## Technical details

A new visit record accepted a follow-up date earlier than the visit date. The encounter chart presents the saved date as a follow-up, which can misstate the sequence of care.

**Evidence in the original audit** · Medium · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Visit date fields](../../src/modules/emr/validators/emrValidator.js#L3) · [visit save](../../src/modules/emr/controllers/emrController.js#L4) · [chart presentation](../../public/workspace.js#L92)

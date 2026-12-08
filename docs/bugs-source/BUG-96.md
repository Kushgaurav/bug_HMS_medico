# BUG-96 · Look-alike picker results cannot be distinguished

## In plain language

Two patients or clinicians can have identical choices even when they are different people.

## Technical details

Patient and doctor suggestions can be visually identical for different records. Two synthetic patients sharing a name and phone but with different dates of birth had the same visible label and option contents. Two different doctors sharing a name and specialty also looked identical despite belonging to different departments. Staff can select the wrong record without a visible way to distinguish the options.

**Evidence in the original audit** · **High** · Frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Picker labels](../../public/workspace.js#L14) · [suggestion rendering](../../public/workspace.js#L37)

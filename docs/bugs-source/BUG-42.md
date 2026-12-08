# BUG-42 · A slow reply can open the wrong record

## In plain language

The screen can replace the record the user just chose with an earlier one.

## Technical details

A delayed details response can replace the currently open record after the list changes. The test reopened the same row position for a different visit. When the earlier response arrived, it replaced both the visible details and the row used by edit and other actions.

**Evidence in the original audit** · **High** · Frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Detail loading](../../public/app.js#L261) · [action target lookup](../../public/app.js#L288)

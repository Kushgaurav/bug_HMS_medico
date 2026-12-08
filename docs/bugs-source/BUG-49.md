# BUG-49 · Arrow Down can leave picker suggestions closed

## In plain language

After closing suggestions with Escape, the keyboard shortcut may fail to reopen them.

## Technical details

In a record picker, pressing Escape closes the suggestions. Pressing Down Arrow with focus still in the input then tries to focus a hidden suggestion and leaves the list closed. A keyboard user has to type again or leave and refocus the field to reopen it.

**Evidence in the original audit** · Medium · Frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Picker focus and typing](../../public/workspace.js#L259) · [keyboard handling](../../public/workspace.js#L309)

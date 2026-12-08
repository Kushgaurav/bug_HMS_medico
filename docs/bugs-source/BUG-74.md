# BUG-74 · One failed dashboard request hides available work

## In plain language

A whole panel can disappear even when part of its work list loaded successfully.

## Technical details

The dashboard hides available work when one subsection request fails. A successful Pending laboratory work query and a successful Outstanding invoices query each returned a row, but their companion queries failed. Both panels showed only an unavailable message and hid the rows.

**Evidence in the original audit** · Medium · Frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Queue rendering](../../public/workspace.js#L240) · [queue request and availability logic](../../public/workspace.js#L244)

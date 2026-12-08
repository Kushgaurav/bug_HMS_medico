# BUG-79 · The dashboard Book appointment button only opens the list

## In plain language

Staff have to click again before they reach the booking form.

## Technical details

The dashboard action labeled **Book appointment** opens the unfiltered Appointments list. The booking form opens only after the user takes a second action on that page.

**Evidence in the original audit** · Low · Frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Dashboard shortcut](../../public/app.js#L124) · [list creation action](../../public/app.js#L329)

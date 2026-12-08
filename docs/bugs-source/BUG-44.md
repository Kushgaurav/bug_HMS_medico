# BUG-44 · Account settings can fail in a renewable session

## In plain language

A user may be able to keep working elsewhere while Account settings refuses to open.

## Technical details

Opening Account settings after the access session expires can fail despite the session still being renewable. The client excludes all account endpoints from automatic renewal. A normal directory request in the same session successfully renewed it.

**Evidence in the original audit** · Medium · Frontend harness and source confirmed

[Original audit](../audit/audit-results.md) · [Renewal logic](../../public/app.js#L75) · [account settings action](../../public/app.js#L336)

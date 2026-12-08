# BUG-46 · A refresh can restore old filters

## In plain language

The address bar can keep the old search options after the user changes the list.

## Technical details

Applying or clearing workspace filters leaves the URL at the previous filter state. On a billing link filtered to Unpaid, switching to Paid or clearing filters appeared to work, but reloading restored Unpaid. A copied link also retains the old filter.

**Evidence in the original audit** · Medium · Frontend harness confirmed

[Original audit](../audit/audit-results.md) · [URL parsing](../../public/app.js#L103) · [clear filters action](../../public/app.js#L330) · [apply filters action](../../public/app.js#L352)

# BUG-27 · One failed directory load can hide later picker options

## In plain language

After a temporary error, a form may still show only one patient even when the directory works again.

## Technical details

A temporary patient-directory error can leave later pickers unable to find other patients. A chart action cached the current patient as the entire result. The next lookup used that single entry and made no request after the directory became available again.

**Evidence in the original audit** · Medium · Frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Cache lookup](../../public/workspace.js#L26) · [chart form fallback](../../public/workspace.js#L140)

# BUG-15 · The first patient page is labeled zero

## In plain language

The directory calls its first page Page 0.

## Technical details

The patient directory labels the first page **Page 0**. The API uses one-based pagination. This is separate from the missing records in BUG-01.

**Evidence in the original audit** · Low · Frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Page label](../../public/app.js#L186)

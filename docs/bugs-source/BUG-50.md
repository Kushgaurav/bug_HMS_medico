# BUG-50 · Every service response time shows zero

## In plain language

The status page gives staff no useful timing for the individual services.

## Technical details

The Service status page labels its values **Response time**, but the server sends 0 ms for every module. It also assigns all modules the same database-connection status, so the page cannot identify a degraded individual workflow.

**Evidence in the original audit** · Medium · Authenticated API and source confirmed

[Original audit](../audit/audit-results.md) · [Status presentation](../../public/app.js#L142) · [status endpoint](../../src/app.js#L110)

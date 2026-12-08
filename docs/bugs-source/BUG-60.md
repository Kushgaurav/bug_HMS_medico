# BUG-60 · The app can stay disconnected after a database close

## In plain language

A database interruption can leave the app unable to reconnect on its own.

## Technical details

After the database driver's connection was explicitly closed, the lazy connector returned its cached startup promise and left the connection closed. The readiness endpoint returned 503 and a care-team request returned 500. Readiness recovered after an explicit reconnection.

**Evidence in the original audit** · Medium · Reconnect scenario confirmed against MongoDB

[Original audit](../audit/audit-results.md) · [Cached connection promise](../../src/config/db.js#L8) · [readiness check](../../src/app.js#L63) · [lazy connection middleware](../../src/app.js#L80)

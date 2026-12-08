# BUG-59 · Early requests can see incomplete demo data

## In plain language

The first user can see an empty list while setup is still creating its records.

## Technical details

During lazy startup, the API can serve a successful but incomplete list while demo seeding is still underway. With the staff write delayed, a concurrent request returned zero care-team entries. The initial request returned seven after seeding finished.

**Evidence in the original audit** · Medium · Concurrent startup confirmed against MongoDB

[Original audit](../audit/audit-results.md) · [Connection and seed initialization](../../src/config/db.js#L8) · [lazy API connection](../../src/app.js#L80)

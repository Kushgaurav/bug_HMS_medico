# BUG-61 · Reset can create demo records before it is confirmed

## In plain language

The setup command can change the database even though it says confirmation is missing.

## Technical details

The demo reset command can write records before rejecting a missing confirmation. With automatic demo seeding enabled and an empty test database, an unconfirmed reset exited with an error but inserted eight patient and seven staff records during the initial connection.

**Evidence in the original audit** · Medium · CLI and MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Command order](../../scripts/seed.mjs#L9) · [automatic seed on connection](../../src/config/db.js#L13)

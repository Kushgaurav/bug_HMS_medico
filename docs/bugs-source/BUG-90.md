# BUG-90 · A failed sign-up can still create an account

## In plain language

After an apparent failure, a retry can report that the account already exists.

## Technical details

Registration can report failure after an account is already created. With the signing setting absent, signup returned a server error. After restoring the setting, retrying signup returned a duplicate-account error, and sign-in succeeded with the original credentials.

**Evidence in the original audit** · Medium · MongoDB confirmed in a misconfigured test instance

[Original audit](../audit/audit-results.md) · [Token signing](../../src/modules/auth/controllers/authController.js#L6) · [registration write order](../../src/modules/auth/controllers/authController.js#L21) · [server startup](../../src/server.js#L5)
